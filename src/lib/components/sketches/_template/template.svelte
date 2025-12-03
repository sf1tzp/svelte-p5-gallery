<script lang="ts">
    import { onMount, onDestroy } from 'svelte';
    import type p5Type from 'p5';
    import { createSketch, type SketchController } from './script.svelte';
    import SketchCard from '$lib/components/sketches/SketchCard.svelte';

    // Optional: Import icons for controls
    // import SomeIcon from '@lucide/svelte/icons/some-icon';

    // Optional: Import UI components for controls
    // import { Label } from "$lib/components/ui/label/index.js";
    // import * as RadioGroup from "$lib/components/ui/radio-group/index.js";

    interface Props {
        // Add your sketch-specific props here
        // Example: initialSpeed?: number;
    }

    let { /* your props */ }: Props = $props();

    let container: HTMLDivElement;
    let p5Instance: p5Type;
    let sketchController: SketchController | null = null;

    /** isActive is managed by SketchCard via carousel context */
    let isActive = $state(false);

    // Your reactive state for controls
    // let someValue = $state(0.5);

    // Handle pause/resume based on visibility from SketchCard
    $effect(() => {
        if (sketchController) {
            if (isActive) {
                sketchController.resume();
            } else {
                sketchController.pause();
            }
        }
    });

    onMount(async () => {
        const p5 = (await import('p5')).default;
        const { sketch, getController } = createSketch(container, {
            // Pass your config getters here
            // getSpeed: () => someValue,
        });
        p5Instance = new p5(sketch);
        sketchController = getController();
        if (!isActive) {
            sketchController.pause();
        }
    });

    onDestroy(() => {
        if (p5Instance) {
            p5Instance.remove();
        }
    });
</script>

{#snippet controls()}
    <!-- Your sketch-specific controls here -->
    <!-- Example:
    <div class="flex justify-start mx-2 mt-8 gap-4">
        <span class="text-muted-foreground font-mono">Your controls here</span>
    </div>
    -->
{/snippet}

<SketchCard title="your-sketch-name" {controls} bind:isActive>
    {#snippet children()}
        <div bind:this={container} class="size-full overflow-clip touch-pan-y"></div>
    {/snippet}
</SketchCard>
