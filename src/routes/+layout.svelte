<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&family=Inter:wght@400;500;600;700&display=swap"
		rel="stylesheet"
	/>
	<title>LLM Visualizer</title>
</svelte:head>

<div class="min-h-screen bg-bg text-text font-sans">
	<header class="border-b border-border px-6 py-4">
		<div class="mx-auto max-w-4xl flex items-center gap-3">
			<div class="h-8 w-8 rounded-lg bg-accent flex items-center justify-center text-white text-sm font-bold">
				LM
			</div>
			<h1 class="text-lg font-semibold tracking-tight">LLM Visualizer</h1>
		</div>
	</header>
	<main class="mx-auto max-w-4xl px-6 py-10">
		{@render children()}
	</main>
</div>
