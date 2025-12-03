<script lang="ts">
    import * as Card from '$lib/components/ui/card/index.js';
    import Bot from '@lucide/svelte/icons/bot';

</script>

<Card.Root class="max-w-lg h-vh mx-4 mb-4 sm:mx-auto">
    <Card.Header>
        <Card.Title class="font-light text-center text-ld font-mono">Placeholder</Card.Title>
    </Card.Header>
    <Card.Content class="flex flex-col px-4">
        <div class="w-full h-100 sm:h-128">
            <Bot class="size-96 pl-24"/>
        </div>
    </Card.Content>
</Card.Root>
