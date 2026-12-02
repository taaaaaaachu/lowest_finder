<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { Card, CardContent } from '#lib/components/ui/card/index.js';
	import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '#lib/components/ui/table/index.js';
	import { NativeSelect, NativeSelectOption } from '#lib/components/ui/native-select/index.js';
	import { Alert, AlertDescription } from '#lib/components/ui/alert/index.js';
	import { resolve } from '$app/paths';
	import { onMount } from 'svelte';
	import { goto, invalidate } from '$app/navigation';
	import { page } from '$app/state';
	import {
		listUsers,
		setUserRole,
		deleteUser,
		resetUserPassword,
		issueResetLink,
		revokeResetLink,
		type AdminUser
	} from '#lib/admin/client.js';
	import { canSetRole, canDeleteUser, canResetPassword, type Role } from '#lib/rbac.js';
	import { formatDateTime } from '#lib/format.js';

	let users = $state<AdminUser[]>([]);
	let error = $state<string | null>(null);
	let notice = $state<string | null>(null);
	/** 発行直後のリセットリンク。URL はこのときしか見られない。 */
	let issued = $state<{ username: string; url: string } | null>(null);
	let copied = $state(false);

	const me = $derived(page.data.user as { id: string; username: string; role: Role });

	const ROLE_LABEL: Record<Role, string> = {
		super_admin: 'スーパー管理者',
		admin: '管理者',
		user: '一般ユーザー'
	};
	const ALL_ROLES: Role[] = ['super_admin', 'admin', 'user'];

	onMount(reload);

	async function reload() {
		try {
			users = await listUsers();
		} catch (e) {
			error = e instanceof Error ? e.message : '一覧の取得に失敗しました。';
		}
	}

	/** me が u のロールを newRole に変えられるか(UI表示用。最終判定はサーバー)。 */
	function roleOptions(u: AdminUser): Role[] {
		return ALL_ROLES.filter((r) => r === u.role || canSetRole(me.role, u.role, r));
	}

	async function changeRole(u: AdminUser, newRole: Role) {
		if (newRole === u.role) return;
		error = null;
		try {
			await setUserRole(u.id, newRole);
			notice = `${u.username} を ${ROLE_LABEL[newRole]} にしました。`;
			// 自分のロールを変えたらヘッダー等の表示も更新する。
			if (u.id === me.id) await invalidate('app:user');
			await reload();
		} catch (e) {
			error = e instanceof Error ? e.message : 'ロール変更に失敗しました。';
			await reload();
		}
	}

	async function promote(u: AdminUser) {
		await changeRole(u, 'admin');
	}

	async function remove(u: AdminUser) {
		const self = u.id === me.id;
		const msg = self
			? '自分のアカウントを削除しますか?この操作は取り消せません。'
			: `${u.username} を削除しますか?この操作は取り消せません。`;
		if (!confirm(msg)) return;
		error = null;
		try {
			const res = await deleteUser(u.id);
			if (res.selfDeleted) {
				// 自分を消したらセッションも消えている。トップへ。
				await goto(resolve('/'), { refreshAll: true });
				return;
			}
			notice = `${u.username} を削除しました。`;
			await reload();
		} catch (e) {
			error = e instanceof Error ? e.message : '削除に失敗しました。';
		}
	}

	async function resetPassword(u: AdminUser) {
		const pw = prompt(`${u.username} の仮パスワード(8文字以上)を入力
登録済みのパスキーはすべて削除され、次のログインでパスワードの変更が必要になります。`);
		if (pw === null) return;
		error = null;
		try {
			await resetUserPassword(u.id, pw);
			notice = `${u.username} に仮パスワードを設定し、パスキーを削除しました(次のログインでパスワードの変更が必要)。`;
			await reload();
		} catch (e) {
			error = e instanceof Error ? e.message : 'パスワード変更に失敗しました。';
		}
	}

	async function issueLink(u: AdminUser) {
		const msg = u.resetLinkExpiresAt
			? `${u.username} のリセットリンクを再発行しますか?\n未使用の古いリンクは使えなくなります。`
			: `${u.username} のリセットリンクを発行しますか?\n本人がリンクを使うと、パスワードとパスキーがすべて置き換わります。`;
		if (!confirm(msg)) return;
		error = null;
		notice = null;
		try {
			const res = await issueResetLink(u.id);
			issued = { username: u.username, url: res.url };
			copied = false;
			await reload();
		} catch (e) {
			error = e instanceof Error ? e.message : 'リセットリンクの発行に失敗しました。';
		}
	}

	async function revokeLink(u: AdminUser) {
		if (!confirm(`${u.username} のリセットリンクを取り消しますか?`)) return;
		error = null;
		try {
			await revokeResetLink(u.id);
			if (issued?.username === u.username) issued = null;
			notice = `${u.username} のリセットリンクを取り消しました。`;
			await reload();
		} catch (e) {
			error = e instanceof Error ? e.message : 'リセットリンクの取り消しに失敗しました。';
		}
	}

	async function copyIssued() {
		if (!issued) return;
		await navigator.clipboard.writeText(issued.url);
		copied = true;
	}
</script>

<svelte:head><title>ユーザー管理 — Lowest Finder</title></svelte:head>

<h1 class="mb-4 text-2xl font-semibold">ユーザー管理</h1>
{#if error}<p class="mb-4 text-sm text-destructive">{error}</p>{/if}
{#if notice}<p class="mb-4 text-sm text-green-600">{notice}</p>{/if}
{#if issued}
	<Alert class="mb-4 border-amber-600/50">
		<AlertDescription class="flex flex-col gap-2 text-foreground">
			<p>
				<strong>{issued.username}</strong> のリセットリンク(24時間有効・1回限り)。この URL はいましか表示されません。本人に渡してください。
			</p>
			<div class="flex w-full flex-wrap items-center gap-2">
				<Input
					type="text"
					class="min-w-48 flex-1"
					readonly
					value={issued.url}
					onfocus={(e) => e.currentTarget.select()}
				/>
				<Button type="button" variant="outline" onclick={copyIssued}>{copied ? 'コピーしました' : 'コピー'}</Button>
				<Button type="button" variant="link" onclick={() => (issued = null)}>閉じる</Button>
			</div>
		</AlertDescription>
	</Alert>
{/if}

<Card class="mb-4">
	<CardContent>
		<Table>
			<TableHeader>
				<TableRow
					><TableHead>ユーザー名</TableHead><TableHead>ロール</TableHead><TableHead>登録日</TableHead><TableHead
						>操作</TableHead
					></TableRow
				>
			</TableHeader>
			<TableBody>
				{#each users as u (u.id)}
					<TableRow>
						<TableCell>
							{u.username}
							{#if u.id === me.id}<span class="text-xs text-muted-foreground">(あなた)</span>{/if}
						</TableCell>
						<TableCell>
							{#if me.role === 'super_admin'}
								<NativeSelect value={u.role} onchange={(e) => changeRole(u, e.currentTarget.value as Role)}>
									{#each roleOptions(u) as r (r)}
										<NativeSelectOption value={r}>{ROLE_LABEL[r]}</NativeSelectOption>
									{/each}
								</NativeSelect>
							{:else}
								{ROLE_LABEL[u.role]}
							{/if}
						</TableCell>
						<TableCell>
							{formatDateTime(u.createdAt)}
							{#if u.resetLinkExpiresAt}
								<span class="block text-xs text-amber-700 dark:text-amber-500"
									>リンク発行中(〜{formatDateTime(u.resetLinkExpiresAt)})</span
								>
							{/if}
						</TableCell>
						<TableCell>
							<div class="flex flex-wrap gap-1">
								{#if me.role === 'admin' && canSetRole(me.role, u.role, 'admin')}
									<Button type="button" size="sm" variant="outline" onclick={() => promote(u)}>管理者にする</Button>
								{/if}
								{#if u.id !== me.id && canResetPassword(me.role, u.role)}
									<Button type="button" size="sm" variant="outline" onclick={() => resetPassword(u)}>仮パスワード</Button>
									<Button type="button" size="sm" variant="outline" onclick={() => issueLink(u)}>リセットリンク</Button>
									{#if u.resetLinkExpiresAt}
										<Button type="button" size="sm" variant="outline" onclick={() => revokeLink(u)}>リンク取り消し</Button>
									{/if}
								{/if}
								{#if canDeleteUser(me.role, u.role)}
									<Button
										type="button"
										size="sm"
										variant="ghost"
										class="text-destructive hover:text-destructive"
										onclick={() => remove(u)}>削除</Button
									>
								{/if}
							</div>
						</TableCell>
					</TableRow>
				{/each}
			</TableBody>
		</Table>
	</CardContent>
</Card>

<p class="text-sm text-muted-foreground">
	※ スーパー管理者は常に1人以上必要です。最後のスーパー管理者の降格・削除はできません。
</p>
