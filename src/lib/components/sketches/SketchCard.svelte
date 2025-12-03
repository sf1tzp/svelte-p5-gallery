<script lang="ts" module>
    /**
     * Props for the SketchCard component
     * Each sketch should implement controls as a snippet for its specific UI
     */
    export interface SketchCardProps {
        /** Title displayed in the card header */
        title: string;
        /** Whether the sketch is currently active (auto-managed, bindable for sketch components) */
        isActive: boolean;
        /** Snippet for sketch-specific controls */
        controls?: import('svelte').Snippet;
        /** Snippet for the sketch canvas content */
        children: import('svelte').Snippet;
    }
</script>

<script lang="ts">
    import { getEmblaContext } from '$lib/components/ui/carousel/context.svelte.js';
    import { getCarouselItemContext } from '$lib/components/ui/carousel/context.svelte.js';
    import * as Card from '$lib/components/ui/card/index.js';

    let { title, controls, children, isActive = $bindable() }: SketchCardProps = $props();

    // Get carousel context to determine visibility
    const carouselContext = getEmblaContext('SketchCard');

    // Get this item's index from the carousel item context (set automatically by Carousel.Item)
    const itemContext = getCarouselItemContext('SketchCard');

    // Derive whether this sketch is currently active/visible
    $effect(() => {
        carouselContext.selectedIndex;
        isActive = carouselContext.selectedIndex === itemContext.index;
    });
</script>

<Card.Root class="max-w-lg h-vh mx-4 mb-4 sm:mx-auto">
    <Card.Header>
        <Card.Title class="font-light text-center text-ld font-mono">{title}</Card.Title>
    </Card.Header>
    <Card.Content class="flex flex-col px-4">
        <div class="w-full h-100 sm:h-128">
            {@render children()}
        </div>
        {#if controls}
            {@render controls()}
        {/if}
    </Card.Content>
</Card.Root>
