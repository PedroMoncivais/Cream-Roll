<script>
  let images = [
    "/images/bakery.png",
    "/images/Cafeterias.webp",
    "/images/Distribuidores.webp",
    "/images/Restaurantes.webp",
    "/images/PasteldeBtabel.jpg",
    "/images/Cheesecake.webp",
  ];

  let currentIndex = $state(0);
  let nextIndex = $state(1);
  let isTransitioning = $state(false);

  $effect(() => {
    const interval = setInterval(() => {
      isTransitioning = true;
      setTimeout(() => {
        currentIndex = (currentIndex + 1) % images.length;
        nextIndex = (currentIndex + 1) % images.length;
        isTransitioning = false;
      }, 1000); // Wait for fade out
    }, 6000);

    return () => clearInterval(interval);
  });
</script>

<div
  class="fixed inset-0 -z-10 overflow-hidden pointer-events-none bg-stone-100"
>
  <!-- Current Image -->
  {#each images as image, i}
    <div
      class="absolute inset-0 transition-opacity duration-[2000ms] ease-in-out"
      style="
        background-image: url('{image}');
        background-size: cover;
        background-position: center;
        opacity: {currentIndex === i ? '0.4' : '0'};
      "
    ></div>
  {/each}

  <!-- Overlays to ensure readability -->
  <div
    class="absolute inset-0 bg-gradient-to-br from-white/60 via-orange-50/30 to-stone-100/60 backdrop-blur-[2px]"
  ></div>

  <div
    class="absolute inset-0 opacity-[0.05]"
    style="background-image:radial-gradient(circle,#000 1px,transparent 0);background-size:40px 40px;"
  ></div>
</div>

<style>
  div {
    will-change: opacity;
  }
</style>
