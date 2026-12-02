<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '#lib/components/ui/card/index.js';
	import { RadioGroup, RadioGroupItem } from '#lib/components/ui/radio-group/index.js';
	import { resolve } from '$app/paths';
	import { enhance, type SubmitFunction } from '$app/forms';
	import { goto } from '$app/navigation';
	import { signupWithPasskey, isPasskeyCancel } from '#lib/admin/client.js';
	import type { ActionData, PageData } from './$types';

	let { form, data }: { form: ActionData; data: PageData } = $props();

	let method = $state<'passkey' | 'password'>('passkey');
	let passkeyError = $state<string | null>(null);
	let busy = $state(false);

	/** パスキーで登録する場合はフォームアクションを送らず API で登録する。 */
	const submit: SubmitFunction = ({ cancel, formData }) => {
		if (method !== 'passkey') return;
		cancel();
		signup(formData);
	};

	async function signup(fd: FormData) {
		passkeyError = null;
		busy = true;
		try {
			await signupWithPasskey(String(fd.get('username') ?? ''), String(fd.get('invite') ?? ''));
			await goto(resolve('/'), { refreshAll: true });
		} catch (err) {
			if (!isPasskeyCancel(err)) {
				passkeyError = err instanceof Error ? err.message : '登録に失敗しました。';
			}
		} finally {
			busy = false;
		}
	}
</script>

<svelte:head><title>会員登録 — Lowest Finder</title></svelte:head>

<Card class="mx-auto mt-8 max-w-sm">
	<CardHeader>
		<CardTitle><h1 class="text-xl font-semibold">会員登録</h1></CardTitle>
		<CardDescription>登録するとデータがサーバーに保存され、他の端末からも見られます。</CardDescription>
	</CardHeader>
	<CardContent class="flex flex-col gap-3">
		<form method="POST" use:enhance={submit} class="flex flex-col gap-3">
			{#if form?.error}<p class="text-sm text-destructive">{form.error}</p>{/if}
			{#if passkeyError}<p class="text-sm text-destructive">{passkeyError}</p>{/if}
			{#if data.inviteLink?.unusable}<p class="text-sm text-destructive">{data.inviteLink.unusable}</p>{/if}
			{#if data.requireInvite && data.inviteLink && !data.inviteLink.unusable}
				<input type="hidden" name="invite" value={data.inviteLink.code} />
				<p class="text-sm">
					{data.inviteLink.issuer ? `${data.inviteLink.issuer} さんからの` : ''}招待で登録します。
				</p>
			{:else if data.requireInvite}
				<label class="grid gap-1.5 text-sm font-medium">
					招待コード
					<Input name="invite" type="text" autocomplete="off" placeholder="既存ユーザーから受け取ったコード" required />
				</label>
			{:else}
				<p class="text-sm">最初のアカウントです。招待コードなしで登録できます。</p>
			{/if}
			<label class="grid gap-1.5 text-sm font-medium">
				ユーザー名(3〜32文字, 英数字と _ . -)
				<Input name="username" type="text" autocomplete="username" value={form?.username ?? ''} required />
			</label>

			<fieldset class="grid gap-2">
				<legend class="mb-2 text-sm font-medium">ログイン方法</legend>
				<RadioGroup bind:value={method}>
					<label class="flex items-center gap-2 text-sm"
						><RadioGroupItem value="passkey" /> パスキー(指紋・顔認証など)</label
					>
					<label class="flex items-center gap-2 text-sm"><RadioGroupItem value="password" /> パスワード</label>
				</RadioGroup>
			</fieldset>

			{#if method === 'password'}
				<label class="grid gap-1.5 text-sm font-medium">
					パスワード(8文字以上)
					<Input name="password" type="password" autocomplete="new-password" required />
				</label>
			{:else}
				<p class="text-sm text-muted-foreground">
					登録後、アカウント画面からパスワードやほかの端末のパスキーも追加できます。
				</p>
			{/if}
			<Button type="submit" disabled={busy}>{busy ? '確認中…' : '登録する'}</Button>
		</form>

		<p class="text-center text-sm text-muted-foreground">
			すでにアカウントがある場合は <a class="text-foreground underline underline-offset-4" href={resolve('login')}
				>ログイン</a
			>
		</p>
	</CardContent>
</Card>
