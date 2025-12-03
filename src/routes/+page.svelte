<script>
    import MosaicMorph from "$lib/components/sketches/mosaic-morph/mosaic-morph.svelte";
    import * as Carousel from "$lib/components/ui/carousel/index.js";
</script>

<Carousel.Root class="mx-auto w-full max-w-lg" opts={{ startIndex: 0 }}>
  <Carousel.Content>
      <Carousel.Item>
        <MosaicMorph />
      </Carousel.Item>
  </Carousel.Content>
</Carousel.Root>