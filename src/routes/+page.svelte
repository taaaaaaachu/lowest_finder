<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '#lib/components/ui/card/index.js';
	import { Alert, AlertDescription } from '#lib/components/ui/alert/index.js';
	import X from '@lucide/svelte/icons/x';
	import ChevronLeft from '@lucide/svelte/icons/chevron-left';
	import ChevronRight from '@lucide/svelte/icons/chevron-right';
	import { resolve } from '$app/paths';
	import { onMount } from 'svelte';
	import { page } from '$app/state';
	import { app } from '#lib/stores/app.svelte.js';
	import { IndexedDbRepository } from '#lib/repo/indexeddb.js';
	import { MemberRepository } from '#lib/repo/member.js';
	import { scrapeUrl } from '#lib/repo/api.js';
	import { scrapeSequentially } from '#lib/scrapeAll.js';
	import type { Item } from '#lib/types.js';
	import type { ItemInput, Snapshot } from '#lib/repo/types.js';
	import ItemForm from '#lib/components/ItemForm.svelte';
	import ItemTable from '#lib/components/ItemTable.svelte';

	let ready = $state(false);

	// グループ作成フォーム
	let newTitle = $state('');
	let newUnit = $state('');

	// 商品編集中の対象(null なら追加モード)
	let editingItem = $state<Item | null>(null);

	// 取り込み待ちのゲストデータ(会員ログイン直後にゲストデータがあれば提示)
	let pendingImport = $state<{ snapshot: Snapshot; groups: number; items: number } | null>(null);
	let importing = $state(false);

	const user = $derived(page.data.user);

	onMount(() => {
		start();
		if (!user) return;
		// 通信回復・画面復帰で未送信の変更を送り、最新を取り直す。
		const sync = () => {
			if (app.repo instanceof MemberRepository) void app.repo.sync();
		};
		const syncIfVisible = () => {
			if (document.visibilityState === 'visible') sync();
		};
		window.addEventListener('online', sync);
		document.addEventListener('visibilitychange', syncIfVisible);
		return () => {
			window.removeEventListener('online', sync);
			document.removeEventListener('visibilitychange', syncIfVisible);
		};
	});

	async function start() {
		if (user) {
			// 会員モード: 端末のローカルDBで読み書きし、サーバーと同期する(オフラインでも記録可)。
			const repo = new MemberRepository(user.id, {
				onSync: (s) => {
					app.offline = s.offline;
					app.pending = s.pending;
					app.authRequired = s.authRequired;
					void app.refresh();
				},
				onRejected: (message) => app.error = `サーバーに反映できなかった変更を取り消しました: ${message}`
			});
			await app.setRepository(repo);
			// 端末のデータが消されにくくする(未送信の変更を守るため)。
			void navigator.storage?.persist?.();
			void repo.sync();
			await maybeOfferImport();
		} else {
			// ゲストモード: IndexedDB のみ(完全クライアント完結)。
			await app.setRepository(new IndexedDbRepository());
		}
		ready = true;
	}

	// ゲスト用 IndexedDB にデータが残っていれば、会員データへの取り込みを提示する。
	async function maybeOfferImport() {
		const guest = new IndexedDbRepository();
		const snapshot = await guest.exportAll();
		if (snapshot.groups.length > 0 || snapshot.items.length > 0) {
			pendingImport = {
				snapshot,
				groups: snapshot.groups.length,
				items: snapshot.items.length
			};
		}
	}

	async function confirmImport() {
		if (!pendingImport || !(app.repo instanceof MemberRepository)) return;
		importing = true;
		try {
			await app.repo.importSnapshot(pendingImport.snapshot);
			// 取り込んだゲストデータは二重表示を避けるため消す。
			await new IndexedDbRepository().clearAll();
			pendingImport = null;
			await app.reloadGroups();
		} catch (e) {
			app.error = e instanceof Error ? e.message : '取り込みに失敗しました。';
		} finally {
			importing = false;
		}
	}

	function dismissImport() {
		// 取り込まない場合はゲストデータをそのまま残す(次回また提示)。
		pendingImport = null;
	}

	async function createGroup(e: SubmitEvent) {
		e.preventDefault();
		if (!newTitle.trim()) return;
		await app.addGroup({ title: newTitle.trim(), unitLabel: newUnit.trim() });
		newTitle = '';
		newUnit = '';
	}

	async function handleAddItem(input: ItemInput) {
		await app.addItem(input);
	}

	async function handleUpdateItem(input: ItemInput) {
		if (!editingItem) return;
		await app.updateItem(editingItem.id, {
			name: input.name,
			volume: input.volume,
			price: input.price,
			url: input.url
		});
		editingItem = null;
	}

	async function handleDeleteItem(item: Item) {
		if (!confirm(`「${item.name || '(名前なし)'}」を削除しますか?`)) return;
		if (editingItem?.id === item.id) editingItem = null;
		await app.deleteItem(item.id);
	}

	// 価格取得中のアイテムID
	let scrapingId = $state<string | null>(null);

	// 1件取得して価格を更新する。取得できなければ例外を投げる。
	async function scrapeAndApply(item: Item) {
		const res = await scrapeUrl(item.url!);
		if (res.price === null) {
			throw new Error('このページから価格を取得できませんでした。手入力で価格を更新してください。');
		}
		await app.updateItem(item.id, { price: res.price, lastFetchedAt: Date.now() });
	}

	async function handleScrape(item: Item) {
		if (!item.url) return;
		scrapingId = item.id;
		app.error = null;
		try {
			await scrapeAndApply(item);
		} catch (e) {
			app.error = e instanceof Error ? e.message : '価格の取得に失敗しました。';
		} finally {
			scrapingId = null;
		}
	}

	// グループ内一括取得の進捗(null なら非実行)。
	let bulk = $state<{ done: number; total: number; cancelled: boolean } | null>(null);

	async function handleScrapeAll() {
		const targets = app.sortedItems.filter((i) => i.url);
		if (targets.length === 0) return;
		bulk = { done: 0, total: targets.length, cancelled: false };
		// 画面を離れて別の一括取得が始まっても混ざらないよう、この実行の状態を掴んでおく。
		const run = bulk;
		app.error = null;
		try {
			const failed = await scrapeSequentially(targets, scrapeAndApply, (done) => run.done = done, () => run.cancelled);

			if (failed.length > 0) {
				app.error = `${failed.length}件の価格を取得できませんでした: ${failed.map((i) => i.name || '(名前なし)').join('、')}`;
			}
		} finally {
			if (bulk === run) bulk = null;
		}
	}

	function cancelScrapeAll() {
		if (bulk) bulk.cancelled = true;
	}

	async function handleDeleteGroup() {
		const g = app.selectedGroup;
		if (!g) return;
		if (!confirm(`グループ「${g.title}」と配下の商品をすべて削除しますか?`)) return;
		await app.deleteGroup(g.id);
	}

	// グループ編集(タイトル・単位ラベル)。
	let editingGroup = $state(false);
	let editTitle = $state('');
	let editUnit = $state('');

	function startEditGroup() {
		const g = app.selectedGroup;
		if (!g) return;
		editTitle = g.title;
		editUnit = g.unitLabel;
		editingGroup = true;
	}

	function cancelEditGroup() {
		editingGroup = false;
	}

	async function saveEditGroup(e: SubmitEvent) {
		e.preventDefault();
		const g = app.selectedGroup;
		if (!g || !editTitle.trim()) return;
		await app.updateGroup(g.id, { title: editTitle.trim(), unitLabel: editUnit.trim() });
		editingGroup = false;
	}

	function backToList() {
		cancelScrapeAll();
		bulk = null;
		app.selectedGroupId = null;
		app.items = [];
		editingItem = null;
		editingGroup = false;
	}

	function openGroup(id: string) {
		editingGroup = false;
		app.selectGroup(id);
	}
</script>

{#if !ready}
	<p class="py-8 text-center text-muted-foreground">読み込み中…</p>
{:else}
	{#if pendingImport}
		<Card class="mb-4">
			<CardHeader>
				<CardTitle>ゲストデータの取り込み</CardTitle>
				<CardDescription>
					この端末に保存されたゲストデータ({pendingImport.groups}グループ / {pendingImport.items}商品)を、あなたのアカウントに取り込みますか?
				</CardDescription>
			</CardHeader>
			<CardContent class="flex gap-2">
				<Button type="button" onclick={confirmImport} disabled={importing}>
					{importing ? '取り込み中…' : '取り込む'}
				</Button>
				<Button type="button" variant="outline" onclick={dismissImport} disabled={importing}>あとで</Button>
			</CardContent>
		</Card>
	{/if}

	{#if app.authRequired}
		<Alert class="mb-4 border-amber-600/50 text-amber-700 dark:text-amber-500">
			<AlertDescription class="text-inherit">
				<p>
					ログインの有効期限が切れています。
					<a class="underline underline-offset-4" href={resolve('login')}>再ログイン</a>
					すると未送信の変更({app.pending}件)を送信します。
				</p>
			</AlertDescription>
		</Alert>
	{:else if app.offline}
		<Alert class="mb-4 border-amber-600/50 text-amber-700 dark:text-amber-500">
			<AlertDescription class="text-inherit">
				オフラインです。変更は端末に保存し、通信が戻ったら送信します{app.pending
					? `(未送信 ${app.pending}件)`
					: ''}。
			</AlertDescription>
		</Alert>
	{/if}

	{#if app.error}
		<Alert variant="destructive" class="mb-4 flex items-start justify-between gap-2">
			<AlertDescription>{app.error}</AlertDescription>
			<Button
				type="button"
				size="icon-sm"
				variant="ghost"
				aria-label="閉じる"
				onclick={() => (app.error = null)}
			>
				<X />
			</Button>
		</Alert>
	{/if}

	{#if app.selectedGroup}
		{@const g = app.selectedGroup}
		<div class="mb-3 flex flex-wrap items-center gap-2">
			<Button type="button" variant="outline" class="shrink-0" onclick={backToList}>
				<ChevronLeft />グループ一覧
			</Button>
			<!-- 狭い画面ではタイトルを 1 行目に置き、ボタンは次の行に回す。 -->
			<h1 class="order-first w-full truncate text-2xl font-semibold sm:order-none sm:w-auto sm:min-w-0 sm:flex-1">
				{g.title}
			</h1>
			{#if !editingGroup}
				<Button type="button" variant="outline" class="shrink-0" onclick={startEditGroup}>編集</Button>
			{/if}
			<Button
				type="button"
				variant="ghost"
				class="shrink-0 text-destructive hover:text-destructive"
				onclick={handleDeleteGroup}>グループ削除</Button
			>
		</div>
		{#if editingGroup}
			<Card class="mb-3">
				<CardContent>
					<form class="flex flex-col gap-3" onsubmit={saveEditGroup}>
						<label class="grid gap-1.5 text-sm font-medium">
							タイトル *
							<Input type="text" bind:value={editTitle} placeholder="食器用洗剤" />
						</label>
						<label class="grid gap-1.5 text-sm font-medium">
							単位ラベル(任意・表示用)
							<Input type="text" bind:value={editUnit} placeholder="ml" />
						</label>
						<div class="flex gap-2">
							<Button type="submit" disabled={!editTitle.trim()}>保存</Button>
							<Button type="button" variant="outline" onclick={cancelEditGroup}>キャンセル</Button>
						</div>
					</form>
				</CardContent>
			</Card>
		{/if}
		<p class="mb-4 text-sm text-muted-foreground">
			単価の安い順に並びます。単位はこのグループ内で揃えてください(単位変換はしません)。
		</p>

		{#if bulk}
			<Card size="sm" class="mb-4">
				<CardContent class="flex items-center gap-3 text-sm">
					<progress class="min-w-0 flex-1 accent-primary" max={bulk.total} value={bulk.done}></progress>
					<span>価格取得中… {bulk.done} / {bulk.total}</span>
					<Button type="button" size="sm" variant="outline" onclick={cancelScrapeAll} disabled={bulk.cancelled}>
						{bulk.cancelled ? '中止中…' : '中止'}
					</Button>
				</CardContent>
			</Card>
		{:else if user && !app.offline && app.items.some((i) => i.url)}
			<Button
				type="button"
				variant="outline"
				class="mb-4"
				onclick={handleScrapeAll}
				disabled={scrapingId !== null}
			>
				一括価格取得
			</Button>
		{/if}

		<ItemTable
			items={app.sortedItems}
			unitLabel={g.unitLabel}
			onedit={(item) => (editingItem = item)}
			ondelete={handleDeleteItem}
			onscrape={user && !app.offline && !bulk ? handleScrape : undefined}
			{scrapingId}
			{editingItem}
			onsubmitEdit={handleUpdateItem}
			oncancelEdit={() => (editingItem = null)}
		/>

		<Card class="mt-5">
			<CardHeader>
				<CardTitle>商品を追加</CardTitle>
			</CardHeader>
			<CardContent>
				<ItemForm groupId={g.id} unitLabel={g.unitLabel} onsubmit={handleAddItem} />
			</CardContent>
		</Card>
	{:else}
		<h1 class="mb-1 text-2xl font-semibold">グループ</h1>
		<p class="mb-4 text-sm text-muted-foreground">
			比較したい商品の括り(例: 食器用洗剤)を作り、中に容量違いの商品を登録します。
		</p>

		{#if app.groups.length === 0}
			<p class="py-8 text-center text-muted-foreground">まだグループがありません。</p>
		{:else}
			<ul class="mb-4 flex flex-col gap-2">
				{#each app.groups as group (group.id)}
					<li>
						<button
							type="button"
							class="flex w-full items-center gap-2.5 rounded-lg border bg-card px-4 py-3 text-left transition-colors hover:bg-muted"
							onclick={() => openGroup(group.id)}
						>
							<span class="flex-1 font-semibold">{group.title}</span>
							{#if group.unitLabel.trim()}<span class="text-xs text-muted-foreground"
									>単位: {group.unitLabel}</span
								>{/if}
							<ChevronRight class="size-5 text-muted-foreground" />
						</button>
					</li>
				{/each}
			</ul>
		{/if}

		<Card class="mt-5">
			<CardHeader>
				<CardTitle>グループを追加</CardTitle>
			</CardHeader>
			<CardContent>
				<form class="flex flex-col gap-3" onsubmit={createGroup}>
					<label class="grid gap-1.5 text-sm font-medium">
						タイトル *
						<Input type="text" bind:value={newTitle} placeholder="食器用洗剤" />
					</label>
					<label class="grid gap-1.5 text-sm font-medium">
						単位ラベル(任意・表示用)
						<Input type="text" bind:value={newUnit} placeholder="ml" />
					</label>
					<Button type="submit" class="self-start" disabled={!newTitle.trim()}>追加</Button>
				</form>
			</CardContent>
		</Card>
	{/if}
{/if}
