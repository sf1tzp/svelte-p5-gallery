<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import { ModeWatcher } from "mode-watcher";

	import Socials from '$lib/components/socials.svelte';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<ModeWatcher />
<div class="h-dvh flex flex-col flex-1 justify-between sm:justify-start">
	{@render children()}
	<Socials/>
</div>