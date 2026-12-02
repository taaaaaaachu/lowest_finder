<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Card, CardContent, CardHeader, CardTitle } from '#lib/components/ui/card/index.js';
	import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '#lib/components/ui/table/index.js';
	import { NativeSelect, NativeSelectOption } from '#lib/components/ui/native-select/index.js';
	import { Badge } from '#lib/components/ui/badge/index.js';
	import { onMount } from 'svelte';
	import {
		listInvites,
		createInvite,
		revokeInvite,
		deleteInvite,
		type AdminInvite
	} from '#lib/admin/client.js';
	import { formatDateTime } from '#lib/format.js';
	import InviteLinkShare from '#lib/components/InviteLinkShare.svelte';

	let invites = $state<AdminInvite[]>([]);
	let expiry = $state('168');
	let creating = $state(false);
	let error = $state<string | null>(null);
	let lastCode = $state<string | null>(null);
	let copied = $state(false);
	/** 招待リンクを開いている行の id。 */
	let linkOpenId = $state<string | null>(null);

	const EXPIRY_OPTIONS = [
		{ value: '1', label: '1時間' },
		{ value: '24', label: '1日' },
		{ value: '168', label: '7日' },
		{ value: '720', label: '30日' },
		{ value: 'none', label: '無期限' }
	];

	const STATE_LABEL: Record<AdminInvite['state'], string> = {
		active: '有効',
		used: '使用済み',
		expired: '期限切れ',
		revoked: '無効化'
	};

	onMount(reload);

	async function reload() {
		try {
			invites = await listInvites();
		} catch (e) {
			error = e instanceof Error ? e.message : '一覧の取得に失敗しました。';
		}
	}

	async function issue() {
		creating = true;
		error = null;
		copied = false;
		try {
			const hours = expiry === 'none' ? null : Number(expiry);
			const res = await createInvite(hours);
			lastCode = res.code;
			await reload();
		} catch (e) {
			error = e instanceof Error ? e.message : '発行に失敗しました。';
		} finally {
			creating = false;
		}
	}

	async function copy(code: string) {
		try {
			await navigator.clipboard.writeText(code);
			copied = true;
			setTimeout(() => (copied = false), 1500);
		} catch {
			/* 無視 */
		}
	}

	async function revoke(inv: AdminInvite) {
		if (!confirm(`招待コード ${inv.code} を無効化しますか?(記録は残ります)`)) return;
		error = null;
		try {
			await revokeInvite(inv.id);
			await reload();
		} catch (e) {
			error = e instanceof Error ? e.message : '無効化に失敗しました。';
		}
	}

	async function remove(inv: AdminInvite) {
		if (!confirm(`招待コード ${inv.code} を完全に削除しますか?(記録も消えます)`)) return;
		error = null;
		try {
			await deleteInvite(inv.id);
			await reload();
		} catch (e) {
			error = e instanceof Error ? e.message : '削除に失敗しました。';
		}
	}

	function expiryText(inv: AdminInvite): string {
		if (inv.expiresAt === null) return '無期限';
		return `〜${formatDateTime(inv.expiresAt)}`;
	}
</script>

<svelte:head><title>招待管理 — Lowest Finder</title></svelte:head>

<h1 class="mb-4 text-2xl font-semibold">招待管理</h1>

<Card class="mb-4">
	<CardHeader>
		<CardTitle>招待コードを発行</CardTitle>
	</CardHeader>
	<CardContent class="flex flex-col gap-3">
		<div class="flex flex-wrap items-end gap-2">
			<label class="grid gap-1.5 text-sm font-medium">
				有効期限
				<NativeSelect bind:value={expiry}>
					{#each EXPIRY_OPTIONS as opt (opt.value)}
						<NativeSelectOption value={opt.value}>{opt.label}</NativeSelectOption>
					{/each}
				</NativeSelect>
			</label>
			<Button type="button" onclick={issue} disabled={creating}>
				{creating ? '発行中…' : '発行'}
			</Button>
		</div>
		{#if lastCode}
			<div class="flex flex-wrap items-center gap-2 text-sm">
				<span>発行しました:</span>
				<code class="rounded bg-muted px-1.5 py-0.5 font-semibold">{lastCode}</code>
				<Button type="button" size="sm" variant="outline" onclick={() => copy(lastCode!)}
					>{copied ? 'コピー済' : 'コピー'}</Button
				>
			</div>
			<InviteLinkShare code={lastCode} />
		{/if}
	</CardContent>
</Card>

{#if error}<p class="mb-4 text-sm text-destructive">{error}</p>{/if}

<Card class="mb-4">
	<CardHeader>
		<CardTitle>招待コード一覧</CardTitle>
	</CardHeader>
	<CardContent>
		{#if invites.length === 0}
			<p class="py-6 text-center text-muted-foreground">まだ招待コードはありません。</p>
		{:else}
			<Table>
				<TableHeader>
					<TableRow
						><TableHead>コード</TableHead><TableHead>状態</TableHead><TableHead>期限</TableHead><TableHead
							>発行者</TableHead
						><TableHead>使用者</TableHead><TableHead></TableHead></TableRow
					>
				</TableHeader>
				<TableBody>
					{#each invites as inv (inv.id)}
						<TableRow class={inv.state === 'active' ? undefined : 'text-muted-foreground'}>
							<TableCell><code>{inv.code}</code></TableCell>
							<TableCell>
								<Badge
									variant={inv.state === 'revoked' ? 'destructive' : inv.state === 'active' ? 'default' : 'secondary'}
									class={inv.state === 'active' ? 'bg-green-600 text-white' : undefined}
									>{STATE_LABEL[inv.state]}</Badge
								>
							</TableCell>
							<TableCell>{expiryText(inv)}</TableCell>
							<TableCell>{inv.issuer ?? '(削除済)'}</TableCell>
							<TableCell>{inv.invitee ?? '—'}</TableCell>
							<TableCell>
								<div class="flex flex-wrap gap-1">
									{#if inv.state === 'active'}
										<Button
											type="button"
											size="sm"
											variant="outline"
											onclick={() => (linkOpenId = linkOpenId === inv.id ? null : inv.id)}
										>
											リンク
										</Button>
										<Button type="button" size="sm" variant="outline" onclick={() => revoke(inv)}>無効化</Button>
									{/if}
									<Button
										type="button"
										size="sm"
										variant="ghost"
										class="text-destructive hover:text-destructive"
										onclick={() => remove(inv)}>削除</Button
									>
								</div>
							</TableCell>
						</TableRow>
						{#if linkOpenId === inv.id && inv.state === 'active'}
							<TableRow><TableCell colspan={6}><InviteLinkShare code={inv.code} /></TableCell></TableRow>
						{/if}
					{/each}
				</TableBody>
			</Table>
		{/if}
	</CardContent>
</Card>
