<script lang="ts">
	import { Badge } from '#lib/components/ui/badge/index.js';
	import { Button } from '#lib/components/ui/button/index.js';
	import { resolve } from '$app/paths';
	import '../app.css';
	import { onMount } from 'svelte';
	import { version } from '$app/env';
	import { enhance } from '$app/forms';
	import { invalidate } from '$app/navigation';
	import { canAccessAdmin } from '#lib/rbac.js';
	import { app } from '#lib/stores/app.svelte.js';

	let { children, data } = $props();

	onMount(() => {
		// 別端末でロールが変わっても、タブに戻ったときヘッダーに反映する。
		// オフライン時に読み直すとエラー画面になるため、オンラインのときだけ。
		const refreshUser = () => {
			if (document.visibilityState === 'visible' && navigator.onLine) invalidate('app:user');
		};
		document.addEventListener('visibilitychange', refreshUser);
		registerServiceWorker();
		return () => document.removeEventListener('visibilitychange', refreshUser);
	});

	function registerServiceWorker() {
		if (!('serviceWorker' in navigator)) return;

		// URLをビルドごとに変え、Cloudflareやブラウザに残った旧版の再登録を避ける。
		navigator.serviceWorker
			.register(`/service-worker.js?v=${encodeURIComponent(version)}`, {
				scope: '/',
				// SvelteKit 3 は Service Worker を ES モジュールとしてバンドルする。
				type: 'module',
				updateViaCache: 'none'
			})
			.catch((error: unknown) => console.error('Service Workerの登録に失敗しました', error));
	}
</script>

<svelte:head>
	<title>Lowest Finder</title>
</svelte:head>

<div class="min-h-dvh">
	<header class="sticky top-0 z-10 border-b bg-background">
		<div class="mx-auto flex max-w-3xl items-center justify-between gap-2 px-4 py-2">
			<a class="flex shrink-0 items-center gap-2 font-bold whitespace-nowrap" href={resolve('/')}>
				<span
					class="grid size-7 place-items-center rounded-lg bg-primary font-extrabold text-primary-foreground"
					>¥</span
				>
				<span>Lowest Finder</span>
			</a>
			{#if data.user}
				<div class="flex flex-wrap items-center justify-end gap-2 text-sm">
					{#if !data.user.passwordTemporary}
						{#if canAccessAdmin(data.user.role)}
							<a class="text-muted-foreground hover:text-foreground" href={resolve('admin/users')}
								>管理</a
							>
						{/if}
						<a class="text-muted-foreground hover:text-foreground" href={resolve('account')}
							>アカウント</a
						>
					{/if}
					<Badge>@{data.user.username}</Badge>
					<form
						method="POST"
						action="/logout"
						use:enhance={({ cancel }) => {
							// ログアウトすると端末のデータ(未送信の変更を含む)は消える。
							if (app.pending > 0 && !confirm(`未送信の変更が${app.pending}件あります。ログアウトすると失われます。ログアウトしますか?`)) cancel();
						}}
					>
						<Button type="submit" size="sm" variant="outline">ログアウト</Button>
					</form>
				</div>
			{:else}
				<div class="flex items-center gap-2 text-sm">
					<Badge variant="outline">ゲスト</Badge>
					<Button href={resolve('login')} size="sm" variant="outline">ログイン</Button>
				</div>
			{/if}
		</div>
	</header>

	<main class="mx-auto max-w-3xl p-4">
		{@render children()}
	</main>
</div>
