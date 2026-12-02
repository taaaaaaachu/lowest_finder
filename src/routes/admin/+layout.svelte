<script lang="ts">
	import { resolve } from '$app/paths';
	import { page } from '$app/state';

	let { children } = $props();

	const tabs = [
		{ href: '/admin/users', label: 'ユーザー管理' },
		{ href: '/admin/invites', label: '招待管理' }
	] as const;
</script>

<nav class="mb-4 flex gap-1 border-b">
	{#each tabs as tab (tab.href)}
		{@const active = page.url.pathname === tab.href}
		<a
			href={resolve(tab.href)}
			class={[
				'-mb-px border-b-2 px-3 py-2 text-sm',
				active
					? 'border-primary font-semibold text-foreground'
					: 'border-transparent text-muted-foreground hover:text-foreground'
			]}
			aria-current={active ? 'page' : undefined}>{tab.label}</a
		>
	{/each}
</nav>

{@render children()}
