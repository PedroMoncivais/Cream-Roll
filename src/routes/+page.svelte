<script>
  import CategoryGrid from "$lib/components/ui/CategoryGrid.svelte";
  import Carousel from "$lib/components/ui/Carousel.svelte";
  import ProductCard from "$lib/components/ui/ProductCard.svelte";

  const categories = [
    { name: "Bellinis", image: "/images/Bellinis.jpg", url: "/productos" },
    {
      name: "Cheesecakes",
      image: "/images/cheesecakesChocolate.jpg",
      url: "/productos",
    },
    { name: "On Top", image: "/images/cakes.png", url: "/productos" },
    { name: "Dedos de Queso", image: "/images/Dedos.jpg", url: "/productos" },
  ];

  const carouselItems = [
    {
      title: "Cafeterías",
      description:
        "Eleva la experiencia de tu barra de café con repostería irresistible y lista para exhibir que enamorará a tus clientes.",
      image: "/images/Cafeterias.webp",
      cta: "Comprar ahora",
      label: "Nuevo Ingreso",
      url: "/productos",
    },
    {
      title: "Restaurantes",
      description:
        "Cierra cada comida con broche de oro. Ofrece postres de calidad premium y estandariza tu menú sin saturar tu cocina.",
      image: "/images/Restaurantes.webp",
      cta: "Ver ofertas",
      label: "Tiempo Limitado",
      url: "/productos",
    },
    {
      title: "Distribuidores",
      description:
        "Experimenta la manera más fácil, rápida y segura de renovar tu stock de postres.",
      image: "/images/Distribuidores.webp",
      cta: "Empezar",
      label: "B2B Solutions",
      url: "/distribucion",
    },
    {
      title: "Eventos",
      description:
        "Cubre pedidos de alto volumen sin sacrificar el sabor artesanal. Nos adaptamos a las necesidades de tu próxima gran celebración.",
      image: "/images/Eventos.webp",
      cta: "Ver ofertas",
      label: "Tiempo Limitado",
      url: "/contacto",
    },
  ];

  const featuredProducts = [
    {
      id: 1,
      name: "Cheesecake de Chocolate",
      description: "Base de galleta, relleno cremoso con chocolate belga.",
      image: "/images/cheesecakesChocolate.jpg",
      category: "Cheesecakes",
    },
    {
      id: 2,
      name: "Bellini Clásico",
      description: "Pastel en capas con crema ligera y frutos rojos.",
      image: "/images/Bellinis.jpg",
      category: "Bellinis",
    },
    {
      id: 3,
      name: "Cheesecake de Kiwi",
      description: "Sabor tropical con base crujiente y topping de kiwi.",
      image: "/images/cheesecakes Kiwi.webp",
      category: "Cheesecakes",
    },
    {
      id: 4,
      name: "Cheesecake Banana",
      description: "Delicioso mix de plátano y queso crema premium.",
      image: "/images/cheesecakeBanana.webp",
      category: "Cheesecakes",
    },
  ];

  const proposal = [
    {
      title: "Productos de Calidad",
      description:
        "Pastelería artesanal con los más altos estándares de sabor y presentación que deleitarán a tus clientes.",
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />',
    },
    {
      title: "Estandarización y Optimización",
      description:
        "Garantizamos productos uniformes que optimizan los recursos de tu cocina y reducen tiempos de preparación.",
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 4a2 2 0 114 0v1a1 1 0 001 1h3a1 1 0 011 1v3a1 1 0 01-1 1h-1a2 2 0 100 4h1a1 1 0 011 1v3a1 1 0 01-1 1h-3a1 1 0 01-1-1v-1a2 2 0 10-4 0v1a1 1 0 01-1 1H7a1 1 0 01-1-1v-3a1 1 0 00-1-1H4a2 2 0 110-4h1a1 1 0 001-1V7a1 1 0 011-1h3a1 1 0 001-1V4z" />',
    },
    {
      title: "Ticket Promedio",
      description:
        "Nuestra propuesta está diseñada para aumentar el valor promedio de cada transacción en tu negocio.",
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />',
    },
    {
      title: "Cero Mermas",
      description:
        "Suministro On Demand que elimina la necesidad de grandes inventarios y el riesgo de desperdicio.",
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />',
    },
  ];

  const heroImages = [
    "/images/bakery.png",
    "/images/PasteldeBtabel.jpg",
    "/images/cheesecakesChocolate.jpg",
    "/images/Bellinis.jpg",
  ];

  let heroIndex = $state(0);

  $effect(() => {
    const interval = setInterval(() => {
      heroIndex = (heroIndex + 1) % heroImages.length;
    }, 6000);
    return () => clearInterval(interval);
  });
</script>

<svelte:head>
  <title>Cream &amp; Roll — Pastelería On Demand</title>
  <meta
    name="description"
    content="Cream & Roll, pastelería y repostería On Demand para cafeterías, restaurantes y distribuidores. Calidad premium."
  />
</svelte:head>

<!-- HERO SECTION WITH CAROUSEL -->
<section
  class="relative h-[70vh] md:h-[85vh] w-full overflow-hidden flex items-center"
>
  {#each heroImages as img, i}
    <div
      class="absolute inset-0 transition-opacity duration-[2000ms] ease-in-out"
      style="
        background-image: url('{img}');
        background-size: cover;
        background-position: center;
        opacity: {heroIndex === i ? '1' : '0'};
      "
    ></div>
  {/each}

  <div class="absolute inset-0 bg-black/40 backdrop-blur-[1px]"></div>

  <div class="max-w-7xl mx-auto px-4 relative z-10 w-full">
    <div class="max-w-3xl animate-fade-in-up">
      <span
        class="text-brand font-bold tracking-[0.3em] uppercase text-xs mb-4 block"
      >
        Experiencias que Inspiran
      </span>
      <h1
        class="text-5xl md:text-8xl font-heading font-black text-white tracking-tighter leading-tight drop-shadow-2xl"
      >
        Cream <span class="text-brand">&amp;</span> Roll
      </h1>
      <p
        class="text-white/90 mt-6 text-lg md:text-2xl font-light leading-relaxed max-w-2xl drop-shadow-lg"
      >
        Pastelería y repostería realmente On Demand
      </p>
      <div class="mt-10 flex flex-wrap gap-4">
        <a
          href="#productos"
          class="bg-brand hover:bg-red-900 text-white px-10 py-4 rounded-full font-bold shadow-xl transition-all hover:scale-105 active:scale-95"
        >
          Explorar Menú
        </a>
        <a
          href="/nosotros"
          class="bg-white/10 hover:bg-white/20 backdrop-blur-md text-white border border-white/30 px-10 py-4 rounded-full font-bold transition-all hover:scale-105 active:scale-95"
        >
          Nuestra Historia
        </a>
      </div>
    </div>
  </div>
</section>

<!-- NUESTRA PROPUESTA -->
<section class="py-24 relative overflow-hidden">
  <div class="max-w-7xl mx-auto px-4 relative z-10">
    <div class="text-center mb-16">
      <span
        class="text-brand font-bold tracking-widest uppercase text-xs mb-3 block px-4 py-1.5 rounded-full bg-white shadow-sm w-fit mx-auto border border-stone-200"
      >
        ¿Por qué elegirnos?
      </span>
      <h2
        class="text-4xl md:text-6xl font-heading font-black text-heading tracking-tighter"
      >
        Nuestra <span class="text-brand">Propuesta</span>
      </h2>
      <p class="mt-4 text-stone-500 max-w-2xl mx-auto text-lg">
        Cream & Roll no es solo repostería; es una solución integral diseñada
        para potenciar la rentabilidad de tu negocio.
      </p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
      {#each proposal as item}
        <div
          class="glass-card p-8 rounded-[2.5rem] hover:translate-y-[-8px] transition-all duration-500 group border-white/40"
        >
          <div
            class="w-14 h-14 bg-brand/10 rounded-2xl flex items-center justify-center text-brand mb-6 group-hover:bg-brand group-hover:text-white transition-colors duration-500 shadow-sm"
          >
            <svg
              class="w-7 h-7"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              {@html item.icon}
            </svg>
          </div>
          <h3
            class="text-xl font-heading font-extrabold text-heading mb-4 leading-tight"
          >
            {item.title}
          </h3>
          <p class="text-stone-500 leading-relaxed text-sm">
            {item.description}
          </p>
        </div>
      {/each}
    </div>
  </div>
</section>
<!-- CATEGORÍAS MASONRY -->
<CategoryGrid {categories} />

<!-- PRODUCTOS DESTACADOS -->
<section
  id="productos"
  class="py-20 md:py-28 bg-white/50 backdrop-blur-sm relative"
>
  <div class="max-w-7xl mx-auto px-4 z-10 relative">
    <div class="text-center mb-16">
      <span
        class="text-brand font-bold tracking-widest uppercase text-xs mb-3 block ring-1 ring-red-800/20 w-fit mx-auto px-4 py-1 rounded-full bg-white shadow-sm"
      >
        Nuestra selección
      </span>
      <h2 class="text-3xl md:text-5xl font-heading font-extrabold text-heading">
        Productos Destacados
      </h2>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 md:gap-10">
      {#each featuredProducts as product}
        <ProductCard {product} />
      {/each}
    </div>

    <div class="text-center mt-12">
      <a
        href="/productos"
        class="inline-flex items-center gap-2 bg-brand hover:bg-red-900 text-white px-10 py-4 rounded-full font-bold shadow-lg transition-all hover:scale-105 active:scale-95"
      >
        Ver catálogo completo
        <svg
          class="w-5 h-5"
          fill="none"
          stroke="currentColor"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M14 5l7 7m0 0l-7 7m7-7H3"
          />
        </svg>
      </a>
    </div>
  </div>
</section>

<hr class="border-stone-200/60 max-w-7xl mx-auto opacity-50" />

<!-- CARRUSEL PROMOCIONES -->
<Carousel items={carouselItems} />
