<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { Card, CardContent, CardHeader, CardTitle } from '#lib/components/ui/card/index.js';
	import { Separator } from '#lib/components/ui/separator/index.js';
	import { resolve } from '$app/paths';
	import { onMount } from 'svelte';
	import { enhance } from '$app/forms';
	import { goto } from '$app/navigation';
	import { browserSupportsWebAuthnAutofill } from '@simplewebauthn/browser';
	import { loginWithPasskey, isPasskeyCancel } from '#lib/admin/client.js';
	import type { ActionData } from './$types';

	let { form }: { form: ActionData } = $props();

	let passkeyError = $state<string | null>(null);
	let busy = $state(false);

	async function passkeyLogin(useBrowserAutofill: boolean) {
		try {
			await loginWithPasskey(useBrowserAutofill);
			await goto(resolve('/'), { refreshAll: true });
		} catch (err) {
			if (isPasskeyCancel(err)) return;
			passkeyError = err instanceof Error ? err.message : 'パスキーでログインできませんでした。';
		}
	}

	async function onPasskeyButton() {
		passkeyError = null;
		busy = true;
		await passkeyLogin(false);
		busy = false;
	}

	// ユーザー名欄のオートフィルにパスキーを出す(対応ブラウザのみ)。
	onMount(async () => {
		if (await browserSupportsWebAuthnAutofill()) passkeyLogin(true);
	});
</script>

<svelte:head><title>ログイン — Lowest Finder</title></svelte:head>

<Card class="mx-auto mt-8 max-w-sm">
	<CardHeader>
		<CardTitle><h1 class="text-xl font-semibold">ログイン</h1></CardTitle>
	</CardHeader>
	<CardContent class="flex flex-col gap-3">
		<Button type="button" class="w-full" onclick={onPasskeyButton} disabled={busy}
			>{busy ? '確認中…' : 'パスキーでログイン'}</Button
		>

		{#if passkeyError}
			<p class="text-sm text-destructive">{passkeyError}</p>
		{/if}

		<div class="flex items-center gap-2 text-xs text-muted-foreground">
			<Separator class="flex-1" />または パスワードでログイン<Separator class="flex-1" />
		</div>

		<form method="POST" use:enhance class="flex flex-col gap-3">
			{#if form?.error}<p class="text-sm text-destructive">{form.error}</p>{/if}
			<label class="grid gap-1.5 text-sm font-medium">
				ユーザー名
				<Input
					name="username"
					type="text"
					autocomplete="username webauthn"
					value={form?.username ?? ''}
					required
				/>
			</label>
			<label class="grid gap-1.5 text-sm font-medium">
				パスワード
				<Input name="password" type="password" autocomplete="current-password" required />
			</label>
			<Button type="submit" variant="outline">ログイン</Button>
		</form>

		<p class="text-center text-sm text-muted-foreground">
			アカウントがない場合は <a class="text-foreground underline underline-offset-4" href={resolve('register')}
				>会員登録</a
			>
		</p>
	</CardContent>
</Card>
