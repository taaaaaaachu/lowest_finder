<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '#lib/components/ui/card/index.js';
	import { refreshAll } from '$app/navigation';
	import { formatDateTime } from '#lib/format.js';
	import {
		ApiError,
		REAUTH_REQUIRED,
		addPasskey,
		deletePasskey,
		isPasskeyCancel,
		reauthenticate,
		removeOwnPassword,
		renamePasskey,
		setOwnPassword
	} from '#lib/admin/client.js';
	import type { PageData } from './$types';

	let { data }: { data: PageData } = $props();
	const creds = $derived(data.credentials);
	/** パスワードなしで最後の1つなら、そのパスキーは消せない。 */
	const lastPasskeyLocked = $derived(!creds.hasPassword && creds.passkeys.length <= 1);

	let error = $state<string | null>(null);
	let notice = $state<string | null>(null);
	let busy = $state(false);

	/** 本人確認が要ると言われた操作。確認できたら再実行する。 */
	let pending = $state<{ action: () => Promise<unknown>; done: string } | null>(null);
	let reauthPassword = $state('');

	/** 操作を実行して画面を更新する。428 なら本人確認を挟んでから再実行する。 */
	async function run(action: () => Promise<unknown>, done: string): Promise<boolean> {
		error = null;
		notice = null;
		busy = true;
		try {
			await action();
			await refreshAll();
			notice = done;
			return true;
		} catch (err) {
			if (err instanceof ApiError && err.status === REAUTH_REQUIRED) {
				pending = { action, done };
			} else if (!isPasskeyCancel(err)) {
				error = err instanceof Error ? err.message : '操作に失敗しました。';
			}
			return false;
		} finally {
			busy = false;
		}
	}

	async function confirmIdentity(password?: string) {
		if (!pending) return;
		const { action, done } = pending;
		error = null;
		busy = true;
		try {
			await reauthenticate(password);
		} catch (err) {
			if (!isPasskeyCancel(err)) error = err instanceof Error ? err.message : '本人確認できませんでした。';
			return;
		} finally {
			busy = false;
		}
		pending = null;
		reauthPassword = '';
		await run(action, done);
	}

	// --- パスキー ---
	let newPasskeyName = $state('');

	async function onAddPasskey(e: SubmitEvent) {
		e.preventDefault();
		const name = newPasskeyName;
		if (await run(() => addPasskey(name), 'パスキーを追加しました。')) newPasskeyName = '';
	}

	function onRename(id: string, current: string) {
		const name = prompt('パスキーの名前', current);
		if (name === null || name.trim() === current) return;
		run(() => renamePasskey(id, name), 'パスキーの名前を変更しました。');
	}

	function onDeletePasskey(id: string, name: string) {
		if (!confirm(`パスキー「${name}」を削除しますか?\nこの端末以外のログインはすべてログアウトされます。`)) return;
		run(() => deletePasskey(id), 'パスキーを削除しました。');
	}

	// --- パスワード ---
	let currentPassword = $state('');
	let newPassword = $state('');
	let newPassword2 = $state('');

	async function onSetPassword(e: SubmitEvent) {
		e.preventDefault();
		if (newPassword !== newPassword2) {
			error = '新しいパスワード(確認)が一致しません。';
			return;
		}
		const pw = newPassword;
		const current = creds.hasPassword ? currentPassword : undefined;
		const ok = await run(
			() => setOwnPassword(pw, current),
			creds.hasPassword ? 'パスワードを変更しました。' : 'パスワードを設定しました。'
		);
		if (ok) currentPassword = newPassword = newPassword2 = '';
	}

	function onRemovePassword() {
		if (!confirm('パスワードを削除して、パスキーでしかログインできないようにしますか?\nこの端末以外のログインはすべてログアウトされます。')) return;
		run(removeOwnPassword, 'パスワードを削除しました。パスキーでログインしてください。');
	}
</script>

<svelte:head><title>アカウント — Lowest Finder</title></svelte:head>

<h1 class="text-2xl font-semibold">アカウント</h1>
<p class="mb-4 text-sm text-muted-foreground">
	ユーザー名: <strong class="text-foreground">{data.user.username}</strong>
</p>

{#if error}<p class="mb-4 text-sm text-destructive">{error}</p>{/if}
{#if notice}<p class="mb-4 text-sm text-green-600">{notice}</p>{/if}

{#if pending}
	<Card class="mb-4 border-amber-600/50">
		<CardHeader>
			<CardTitle>本人確認</CardTitle>
			<CardDescription>ログイン方法を変更するため、本人確認をしてください。</CardDescription>
		</CardHeader>
		<CardContent class="flex flex-col gap-3">
			{#if creds.passkeys.length > 0}
				<Button type="button" disabled={busy} onclick={() => confirmIdentity()}>パスキーで確認</Button>
			{/if}
			{#if creds.hasPassword}
				<form class="flex flex-col gap-3" onsubmit={(e) => (e.preventDefault(), confirmIdentity(reauthPassword))}>
					<label class="grid gap-1.5 text-sm font-medium">
						現在のパスワード
						<Input type="password" autocomplete="current-password" bind:value={reauthPassword} required />
					</label>
					<Button type="submit" variant="outline" disabled={busy}>パスワードで確認</Button>
				</form>
			{/if}
			<Button type="button" variant="link" class="self-start px-0" onclick={() => (pending = null)}>やめる</Button>
		</CardContent>
	</Card>
{/if}

<Card class="mb-4">
	<CardHeader>
		<CardTitle>パスキー</CardTitle>
		<CardDescription>指紋・顔認証などで、パスワードを入力せずにログインできます。</CardDescription>
	</CardHeader>
	<CardContent class="flex flex-col gap-3">
		{#if creds.passkeys.length > 0}
			<ul class="flex flex-col divide-y">
				{#each creds.passkeys as pk (pk.id)}
					<li class="flex flex-wrap items-center justify-between gap-2 py-2">
						<div class="flex min-w-0 flex-col gap-0.5">
							<strong>{pk.name}</strong>
							<span class="text-xs text-muted-foreground">
								登録 {formatDateTime(pk.createdAt)} ・ 最終使用 {pk.lastUsedAt ? formatDateTime(pk.lastUsedAt) : '未使用'}
							</span>
						</div>
						<div class="flex gap-1.5">
							<Button type="button" size="sm" variant="outline" disabled={busy} onclick={() => onRename(pk.id, pk.name)}
								>名前変更</Button
							>
							<Button
								type="button"
								size="sm"
								variant="ghost"
								class="text-destructive hover:text-destructive"
								disabled={busy || lastPasskeyLocked}
								title={lastPasskeyLocked ? 'パスワードがないため、最後のパスキーは削除できません' : undefined}
								onclick={() => onDeletePasskey(pk.id, pk.name)}
							>
								削除
							</Button>
						</div>
					</li>
				{/each}
			</ul>
		{:else}
			<p class="text-sm text-muted-foreground">まだ登録されていません。</p>
		{/if}
		<form class="flex gap-2" onsubmit={onAddPasskey}>
			<Input type="text" placeholder="名前(例: iPhone)" maxlength={50} bind:value={newPasskeyName} />
			<Button type="submit" disabled={busy}>パスキーを追加</Button>
		</form>
	</CardContent>
</Card>

<Card class="mb-4">
	<CardHeader>
		{#if creds.hasPassword}
			<CardTitle>パスワード変更</CardTitle>
			<CardDescription>変更すると、この端末以外のログインはすべてログアウトされます。</CardDescription>
		{:else}
			<CardTitle>パスワード設定</CardTitle>
			<CardDescription
				>いまはパスキーでのみログインできます。パスワードを設定すると、パスワードでもログインできるようになります。</CardDescription
			>
		{/if}
	</CardHeader>
	<CardContent>
		<form onsubmit={onSetPassword} class="flex flex-col gap-3">
			{#if creds.hasPassword}
				<label class="grid gap-1.5 text-sm font-medium">
					現在のパスワード
					<Input type="password" autocomplete="current-password" bind:value={currentPassword} required />
				</label>
			{/if}
			<label class="grid gap-1.5 text-sm font-medium">
				新しいパスワード(8文字以上)
				<Input type="password" autocomplete="new-password" bind:value={newPassword} required />
			</label>
			<label class="grid gap-1.5 text-sm font-medium">
				新しいパスワード(確認)
				<Input type="password" autocomplete="new-password" bind:value={newPassword2} required />
			</label>
			<Button type="submit" class="self-start" disabled={busy}>
				{creds.hasPassword ? 'パスワードを変更' : 'パスワードを設定'}
			</Button>
		</form>
	</CardContent>
</Card>

{#if creds.hasPassword}
	<Card class="mb-4">
		<CardHeader>
			<CardTitle>パスワードの削除</CardTitle>
			<CardDescription>
				{creds.passkeys.length > 0
					? 'パスワードを削除すると、パスキーでしかログインできなくなります。'
					: 'パスワードを削除するには、先にパスキーを登録してください。'}
			</CardDescription>
		</CardHeader>
		{#if creds.passkeys.length > 0}
			<CardContent>
				<Button type="button" variant="destructive" disabled={busy} onclick={onRemovePassword}>パスワードを削除</Button>
			</CardContent>
		{/if}
	</Card>
{/if}
