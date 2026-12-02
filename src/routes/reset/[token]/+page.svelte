<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '#lib/components/ui/card/index.js';
	import { Separator } from '#lib/components/ui/separator/index.js';
	import { resolve } from '$app/paths';
	import { enhance } from '$app/forms';
	import { goto } from '$app/navigation';
	import { page } from '$app/state';
	import { isPasskeyCancel, resetWithPasskey } from '#lib/admin/client.js';
	import type { ActionData, PageData } from './$types';

	let { data, form }: { data: PageData; form: ActionData } = $props();

	let passkeyName = $state('');
	let passkeyError = $state<string | null>(null);
	let busy = $state(false);

	async function onPasskey(e: SubmitEvent) {
		e.preventDefault();
		passkeyError = null;
		busy = true;
		try {
			await resetWithPasskey(page.params.token!, passkeyName);
			await goto(resolve('/'), { refreshAll: true });
		} catch (err) {
			if (!isPasskeyCancel(err)) {
				passkeyError = err instanceof Error ? err.message : 'パスキーを登録できませんでした。';
			}
		} finally {
			busy = false;
		}
	}
</script>

<svelte:head><title>ログイン方法の再設定 — Lowest Finder</title></svelte:head>

<Card class="mx-auto my-8 max-w-md">
	<CardHeader>
		<CardTitle><h1 class="text-xl font-semibold">ログイン方法の再設定</h1></CardTitle>
		{#if data.username !== null}
			<CardDescription>
				<strong class="text-foreground">{data.username}</strong> の新しいパスワードを設定するか、パスキーを登録してください。
				登録済みのパスキーはすべて削除され、ほかの端末のログインもすべてログアウトされます。
			</CardDescription>
		{/if}
	</CardHeader>
	<CardContent class="flex flex-col gap-3">
		{#if data.username === null}
			<p class="text-sm text-destructive">
				このリンクは使えません(期限切れ・使用済み・取り消し済み)。管理者に再発行を依頼してください。
			</p>
		{:else}
			<h2 class="font-semibold">新しいパスワードを設定</h2>
			<form method="POST" use:enhance class="flex flex-col gap-3">
				{#if form?.error}<p class="text-sm text-destructive">{form.error}</p>{/if}
				<input type="text" name="username" autocomplete="username" value={data.username} hidden readonly />
				<label class="grid gap-1.5 text-sm font-medium">
					新しいパスワード(8文字以上)
					<Input name="password" type="password" autocomplete="new-password" required />
				</label>
				<label class="grid gap-1.5 text-sm font-medium">
					新しいパスワード(確認)
					<Input name="password2" type="password" autocomplete="new-password" required />
				</label>
				<Button type="submit">パスワードを設定してログイン</Button>
			</form>

			<Separator class="my-2" />
			<h2 class="font-semibold">またはパスキーを登録</h2>
			{#if passkeyError}<p class="text-sm text-destructive">{passkeyError}</p>{/if}
			<form class="flex gap-2" onsubmit={onPasskey}>
				<Input type="text" placeholder="名前(例: iPhone)" maxlength={50} bind:value={passkeyName} />
				<Button type="submit" variant="outline" disabled={busy}>パスキーを登録</Button>
			</form>
		{/if}
	</CardContent>
</Card>
