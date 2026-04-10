<script lang="ts">
	import { corpus } from '$lib/stores/corpus';

	let text = $state('');
	let charCount = $derived(text.length);

	function handleTrain() {
		if (!text.trim()) return;
		corpus.set(text);
		// Future: navigate to tokenization / training visualization
	}
</script>

<div class="space-y-8">
	<div class="space-y-2">
		<h2 class="text-3xl font-bold tracking-tight">Training Corpus</h2>
		<p class="text-text-muted text-base leading-relaxed">
			Paste or type the raw text data that will be used to train the model. This is the
			<span class="text-accent font-medium">corpus</span> &mdash; the foundation an LLM learns from.
		</p>
	</div>

	<div class="relative group">
		<textarea
			bind:value={text}
			placeholder="Paste your training data here...&#10;&#10;For example, try pasting a few paragraphs from a book, Wikipedia article, or any text you'd like the model to learn from."
			rows={16}
			class="w-full resize-y rounded-xl border border-border bg-surface px-5 py-4
				font-mono text-sm leading-relaxed text-text placeholder-text-muted/50
				outline-none transition-all duration-200
				focus:border-border-focus focus:shadow-[0_0_20px_var(--color-accent-glow)]"
		></textarea>
		<div class="absolute bottom-3 right-4 text-xs text-text-muted font-mono">
			{charCount.toLocaleString()} chars
		</div>
	</div>

	<div class="flex items-center justify-between">
		<p class="text-xs text-text-muted">
			Next step: tokenization &rarr; embeddings &rarr; training
		</p>
		<button
			onclick={handleTrain}
			disabled={!text.trim()}
			class="rounded-lg bg-accent px-6 py-2.5 text-sm font-semibold text-white
				transition-all duration-200
				hover:brightness-110 hover:shadow-[0_0_20px_var(--color-accent-glow)]
				disabled:opacity-30 disabled:cursor-not-allowed disabled:hover:shadow-none"
		>
			Train &rarr;
		</button>
	</div>
</div>
