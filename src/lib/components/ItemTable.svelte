<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Badge } from '#lib/components/ui/badge/index.js';
	import type { Item } from '#lib/types.js';
	import type { ItemInput } from '#lib/repo/types.js';
	import { unitPrice } from '#lib/domain/unitPrice.js';
	import { formatPrice, formatUnitPrice, formatDateTime } from '#lib/format.js';
	import ItemForm from './ItemForm.svelte';

	interface Props {
		/** 単価順にソート済みの想定。 */
		items: Item[];
		unitLabel: string;
		onedit: (item: Item) => void;
		ondelete: (item: Item) => void;
		/** URL から価格取得(会員モードのみ渡す)。未指定なら取得ボタンを出さない。 */
		onscrape?: (item: Item) => void;
		/** 価格取得中のアイテムID。 */
		scrapingId?: string | null;
		/** 編集中のアイテム。指定した行の直下に編集フォームを展開する。 */
		editingItem?: Item | null;
		onsubmitEdit: (input: ItemInput) => Promise<void> | void;
		oncancelEdit: () => void;
	}

	let {
		items,
		unitLabel,
		onedit,
		ondelete,
		onscrape,
		scrapingId = null,
		editingItem = null,
		onsubmitEdit,
		oncancelEdit
	}: Props = $props();

	// 最安(単価が算出できる先頭)を強調するため、最小単価を求める。
	const cheapestId = $derived.by(() => {
		let bestId: string | null = null;
		let best = Number.POSITIVE_INFINITY;
		for (const it of items) {
			const up = unitPrice(it);
			if (up !== null && up < best) {
				best = up;
				bestId = it.id;
			}
		}
		return bestId;
	});
</script>

{#if items.length === 0}
	<p class="py-6 text-center text-muted-foreground">まだ商品がありません。下のフォームから追加してください。</p>
{:else}
	<ul class="flex flex-col gap-2">
		{#each items as item (item.id)}
			{@const up = unitPrice(item)}
			{@const best = item.id === cheapestId}
			<li
				class={[
					'flex items-center justify-between gap-3 rounded-lg border px-3 py-2.5',
					best ? 'border-green-600 bg-green-50 dark:bg-green-950/40' : 'bg-card'
				]}
			>
				<div class="min-w-0">
					<div class="flex items-baseline gap-2">
						<span class="text-lg font-bold">{formatUnitPrice(up, unitLabel)}</span>
						{#if best}<Badge class="bg-green-600 text-white">最安</Badge>{/if}
					</div>
					<div class="mt-0.5 flex flex-wrap gap-x-2.5 gap-y-1 text-sm">
						<span class="font-semibold">{item.name || '(名前なし)'}</span>
						<span class="text-muted-foreground">
							{item.volume.toLocaleString('ja-JP')}{unitLabel.trim()} · {formatPrice(item.price)}
						</span>
					</div>
					{#if item.url}
						<div class="mt-1 flex flex-wrap gap-2.5 text-xs">
							<!-- 外部の商品ページ(アプリ内のルートではない)なので resolve() は使えない。 -->
							<!-- eslint-disable-next-line svelte/no-navigation-without-resolve -->
							<a class="underline underline-offset-4" href={item.url} target="_blank" rel="noopener noreferrer"
								>商品ページ ↗</a
							>
							{#if item.lastFetchedAt}
								<span class="text-muted-foreground">取得: {formatDateTime(item.lastFetchedAt)}</span>
							{/if}
						</div>
					{/if}
				</div>
				<div class="flex shrink-0 flex-col gap-1">
					{#if onscrape && item.url}
						<Button
							type="button"
							size="sm"
							variant="outline"
							onclick={() => onscrape(item)}
							disabled={scrapingId === item.id}
						>
							{scrapingId === item.id ? '取得中…' : '価格取得'}
						</Button>
					{/if}
					<Button type="button" size="sm" variant="outline" onclick={() => onedit(item)} aria-label="編集"
						>編集</Button
					>
					<Button
						type="button"
						size="sm"
						variant="ghost"
						class="text-destructive hover:text-destructive"
						onclick={() => ondelete(item)}
						aria-label="削除"
					>
						削除
					</Button>
				</div>
			</li>
			{#if editingItem?.id === item.id}
				<li class="rounded-lg border bg-card p-3">
					{#key editingItem.id}
						<ItemForm
							groupId={editingItem.groupId}
							{unitLabel}
							item={editingItem}
							onsubmit={onsubmitEdit}
							oncancel={oncancelEdit}
						/>
					{/key}
				</li>
			{/if}
		{/each}
	</ul>
{/if}
