<script lang="ts">
	import type { HTMLAttributes } from "svelte/elements";
	import { getEmblaContext, setCarouselItemContext, getNextItemIndex } from "./context.svelte.js";
	import { cn, type WithElementRef } from "$lib/utils.js";

	let {
		ref = $bindable(null),
		class: className,
		children,
		...restProps
	}: WithElementRef<HTMLAttributes<HTMLDivElement>> = $props();

	const emblaCtx = getEmblaContext("<Carousel.Item/>");

	// Assign a unique index to this carousel item and provide it via context
	const itemIndex = getNextItemIndex();
	setCarouselItemContext(itemIndex);
</script>

<div
	bind:this={ref}
	data-slot="carousel-item"
	role="group"
	aria-roledescription="slide"
	class={cn(
		"min-w-0 shrink-0 grow-0 basis-full",
		emblaCtx.orientation === "horizontal" ? "ps-4" : "pt-4",
		className
	)}
	data-embla-slide=""
	{...restProps}
>
	{@render children?.()}
</div>
