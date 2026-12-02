<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { untrack } from 'svelte';
	import type { Item } from '#lib/types.js';
	import type { ItemInput } from '#lib/repo/types.js';
	import { evaluateExpression, normalizeNumericInput, type EvalResult } from '#lib/domain/expression.js';

	interface Props {
		groupId: string;
		unitLabel: string;
		/** 編集対象。指定時は編集モード。 */
		item?: Item | null;
		onsubmit: (input: ItemInput) => Promise<void> | void;
		oncancel?: () => void;
	}

	let { groupId, unitLabel, item = null, onsubmit, oncancel }: Props = $props();

	// 入力欄は開いた時点の item を初期値にした下書き。item が後から変わっても入力中の値は上書きしない。
	const initial = untrack(() => item);
	let name = $state(initial?.name ?? '');
	let volume = $state(initial ? String(initial.volume) : '');
	let price = $state(initial ? String(initial.price) : '');
	let url = $state(initial?.url ?? '');
	let submitting = $state(false);
	let localError = $state<string | null>(null);

	const isEdit = $derived(item !== null);

	// 価格・内容量は計算式(例: 100 * 3)も受け付ける。入力するたびに評価する。
	const volumeResult = $derived(evaluateExpression(volume));
	const priceResult = $derived(evaluateExpression(price));

	/** 入力が計算式(単なる数値ではない)かどうか。式のときだけプレビューを出す。 */
	function isExpression(input: string): boolean {
		return /[+\-*/()]/.test(input.trim().replace(/^[+-]/, ''));
	}

	async function handleSubmit(e: SubmitEvent) {
		e.preventDefault();
		localError = null;
		if (!volumeResult.ok || volumeResult.value <= 0) {
			localError = '内容量は 0 より大きい数値(または計算式)を入力してください。';
			return;
		}
		if (!priceResult.ok || priceResult.value < 0) {
			localError = '価格は 0 以上の数値(または計算式)を入力してください。';
			return;
		}
		submitting = true;
		try {
			await onsubmit({
				groupId,
				name: name.trim() || null,
				volume: volumeResult.value,
				price: priceResult.value,
				url: url.trim() || null
			});
			if (!isEdit) {
				// 追加モードは続けて入力できるようリセット。
				name = '';
				volume = '';
				price = '';
				url = '';
			}
		} finally {
			submitting = false;
		}
	}
</script>

<!-- 計算式のときだけ、欄の下に「= 結果」または不正メッセージを即時表示する。 -->
{#snippet calcPreview(raw: string, result: EvalResult)}
	{#if isExpression(raw)}
		{#if result.ok}
			<span class="text-xs font-semibold text-foreground tabular-nums"
				>= {result.value.toLocaleString('ja-JP', { maximumFractionDigits: 4 })}</span
			>
		{:else if result.reason === 'invalid'}
			<span class="text-xs font-normal text-destructive">式が正しくありません</span>
		{/if}
	{/if}
{/snippet}

<form class="flex flex-col gap-3" onsubmit={handleSubmit}>
	<div class="grid grid-cols-2 gap-3">
		<label class="grid content-start gap-1.5 text-sm font-medium">
			名前 / ラベル(任意)
			<Input type="text" bind:value={name} placeholder="詰替、本体 など" />
		</label>
		<label class="grid content-start gap-1.5 text-sm font-medium">
			内容量{unitLabel.trim() ? `(${unitLabel.trim()})` : ''} *
			<Input
				type="text"
				inputmode="text"
				bind:value={volume}
				oninput={() => (volume = normalizeNumericInput(volume))}
				placeholder="1380 または 690*2"
			/>
			{@render calcPreview(volume, volumeResult)}
		</label>
		<label class="grid content-start gap-1.5 text-sm font-medium">
			価格(円)*
			<Input
				type="text"
				inputmode="text"
				bind:value={price}
				oninput={() => (price = normalizeNumericInput(price))}
				placeholder="300 または 1000*1.1"
			/>
			{@render calcPreview(price, priceResult)}
		</label>
		<label class="col-span-2 grid content-start gap-1.5 text-sm font-medium">
			URL(任意)
			<Input type="url" bind:value={url} placeholder="https://..." />
		</label>
	</div>

	{#if localError}
		<p class="text-sm text-destructive">{localError}</p>
	{/if}

	<div class="flex gap-2">
		<Button type="submit" disabled={submitting}>
			{isEdit ? '保存' : '追加'}
		</Button>
		{#if oncancel}
			<Button type="button" variant="outline" onclick={oncancel} disabled={submitting}>キャンセル</Button>
		{/if}
	</div>
</form>
