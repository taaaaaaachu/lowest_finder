<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '#lib/components/ui/card/index.js';
	import { Separator } from '#lib/components/ui/separator/index.js';
	import { resolve } from '$app/paths';
	import { goto } from '$app/navigation';
	import {
		ApiError,
		REAUTH_REQUIRED,
		addPasskey,
		isPasskeyCancel,
		reauthenticate,
		setOwnPassword
	} from '#lib/admin/client.js';

	let error = $state<string | null>(null);
	let busy = $state(false);
	/** ログインから時間が経って本人確認が要ると言われた操作。仮パスワードで確認してから再実行する。 */
	let pending = $state<(() => Promise<unknown>) | null>(null);
	let temporaryPassword = $state('');

	let newPassword = $state('');
	let newPassword2 = $state('');
	let passkeyName = $state('');

	async function run(action: () => Promise<unknown>) {
		error = null;
		busy = true;
		try {
			await action();
			await goto(resolve('/'), { refreshAll: true });
		} catch (err) {
			if (err instanceof ApiError && err.status === REAUTH_REQUIRED) {
				pending = action;
			} else if (!isPasskeyCancel(err)) {
				error = err instanceof Error ? err.message : '操作に失敗しました。';
			}
		} finally {
			busy = false;
		}
	}

	async function confirmIdentity(e: SubmitEvent) {
		e.preventDefault();
		if (!pending) return;
		const action = pending;
		error = null;
		try {
			await reauthenticate(temporaryPassword);
		} catch (err) {
			error = err instanceof Error ? err.message : '本人確認できませんでした。';
			return;
		}
		pending = null;
		temporaryPassword = '';
		await run(action);
	}

	function onSetPassword(e: SubmitEvent) {
		e.preventDefault();
		if (newPassword !== newPassword2) {
			error = '新しいパスワード(確認)が一致しません。';
			return;
		}
		const pw = newPassword;
		run(() => setOwnPassword(pw));
	}

	function onAddPasskey(e: SubmitEvent) {
		e.preventDefault();
		const name = passkeyName;
		run(() => addPasskey(name));
	}
</script>

<svelte:head><title>パスワードの変更 — Lowest Finder</title></svelte:head>

<Card class="mx-auto my-8 max-w-md">
	<CardHeader>
		<CardTitle><h1 class="text-xl font-semibold">パスワードの変更</h1></CardTitle>
		<CardDescription>
			管理者が設定した仮パスワードでログインしています。続けるには、新しいパスワードを設定するか、パスキーを登録してください。
		</CardDescription>
	</CardHeader>
	<CardContent class="flex flex-col gap-3">
		{#if error}<p class="text-sm text-destructive">{error}</p>{/if}

		{#if pending}
			<form
				class="flex flex-col gap-3 rounded-lg border border-amber-600/50 p-3"
				onsubmit={confirmIdentity}
			>
				<p class="text-sm text-amber-700 dark:text-amber-500">ログインから時間が経ったため、本人確認をしてください。</p>
				<label class="grid gap-1.5 text-sm font-medium">
					仮パスワード
					<Input type="password" autocomplete="current-password" bind:value={temporaryPassword} required />
				</label>
				<Button type="submit" disabled={busy}>確認して続ける</Button>
			</form>
		{/if}

		<h2 class="mt-2 font-semibold">新しいパスワードを設定</h2>
		<form class="flex flex-col gap-3" onsubmit={onSetPassword}>
			<label class="grid gap-1.5 text-sm font-medium">
				新しいパスワード(8文字以上)
				<Input type="password" autocomplete="new-password" bind:value={newPassword} required />
			</label>
			<label class="grid gap-1.5 text-sm font-medium">
				新しいパスワード(確認)
				<Input type="password" autocomplete="new-password" bind:value={newPassword2} required />
			</label>
			<Button type="submit" disabled={busy}>パスワードを設定</Button>
		</form>

		<Separator class="my-2" />
		<h2 class="font-semibold">またはパスキーを登録</h2>
		<p class="text-sm text-muted-foreground">
			パスキーを登録すると仮パスワードは削除され、パスキーでログインするようになります。
		</p>
		<form class="flex gap-2" onsubmit={onAddPasskey}>
			<Input type="text" placeholder="名前(例: iPhone)" maxlength={50} bind:value={passkeyName} />
			<Button type="submit" variant="outline" disabled={busy}>パスキーを登録</Button>
		</form>
	</CardContent>
</Card>
