<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '#lib/components/ui/card/index.js';
	import { resolve } from '$app/paths';
	import { formatDateTime } from '#lib/format.js';
	import type { PageData } from './$types';

	let { data }: { data: PageData } = $props();
</script>

<svelte:head><title>Lowest Finder への招待</title></svelte:head>

<Card class="mx-auto my-8 max-w-md">
	<CardHeader>
		<CardTitle><h1 class="text-xl font-semibold">Lowest Finder への招待</h1></CardTitle>
		{#if data.invite.issuer}<CardDescription>{data.invite.issuer} さんからの招待です。</CardDescription>{/if}
	</CardHeader>
	<CardContent class="flex flex-col gap-3">
		{#if data.unusable}
			<p class="text-sm text-destructive">{data.unusable}招待した人に再発行を依頼してください。</p>
		{:else if data.loggedIn}
			<p class="text-sm">このリンクは新しくアカウントを登録するためのものです。既にログインしています。</p>
			<a class="text-sm underline underline-offset-4" href={resolve('/')}>トップへ</a>
		{:else}
			<p class="text-sm text-muted-foreground">
				この招待で会員登録できます{data.invite.expiresAt !== null
					? `(${formatDateTime(data.invite.expiresAt)} まで)`
					: ''}。
			</p>
			<!-- クエリ付きの移動先なので GET フォームで送る。 -->
			<form method="GET" action={resolve('/register')} class="flex flex-col">
				<input type="hidden" name="invite" value={data.code} />
				<Button type="submit">アカウントを登録する</Button>
			</form>
			<p class="text-center text-sm text-muted-foreground">
				すでにアカウントがある場合は <a class="text-foreground underline underline-offset-4" href={resolve('/login')}
					>ログイン</a
				>
			</p>
		{/if}
	</CardContent>
</Card>
