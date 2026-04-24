<script>
  import SectionBadge from '$lib/components/ui/SectionBadge.svelte';

  const values = [
    {
      icon: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>`,
      title: 'Calidad',
      description: 'Selección rigurosa de cada insumo para garantizar una experiencia sensorial inigualable.',
      rotate: 'group-hover:rotate-12',
    },
    {
      icon: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>`,
      title: 'Experiencia',
      description: 'Años perfeccionando nuestra logística y recetas para servir con excelencia B2B.',
      rotate: 'group-hover:-rotate-12',
      offset: true,
    },
    {
      icon: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>`,
      title: 'Confiabilidad',
      description: 'Cumplimiento impecable en tiempos y suministros, siendo socios de tu crecimiento.',
      rotate: 'group-hover:rotate-12',
    },
  ];
</script>

<svelte:head>
  <title>Nuestra Historia — Cream &amp; Roll</title>
  <meta name="description" content="Conoce la historia, visión y valores de Cream & Roll, tu aliado de repostería B2B." />
</svelte:head>

<div class="bg-gray-50/50 overflow-hidden">

  <!-- HERO -->
  <section class="relative min-h-[60vh] flex items-center pt-0 overflow-hidden">
    <div class="absolute inset-0 z-0">
      <img
        src="/images/bakery.png"
        class="w-full h-full object-cover scale-105 animate-slow-zoom"
        alt="Nuestra historia hero"
      />
      <div class="absolute inset-0 bg-gradient-to-t from-gray-50 via-gray-50/40 to-black/30 backdrop-blur-[2px]"></div>
    </div>

    <div class="max-w-7xl mx-auto px-4 relative z-10 w-full text-center py-24">
      <div class="max-w-4xl mx-auto space-y-8">
        <SectionBadge label="Establecidos con Propósito" centered />
        <h1 class="text-5xl md:text-8xl font-heading font-black text-heading leading-none tracking-tighter drop-shadow-sm">
          Nuestra <span class="text-brand italic font-light">Historia</span>
        </h1>

        <!-- Glass panel -->
        <div class="mt-12 bg-white/40 backdrop-blur-3xl p-10 md:p-16 rounded-[4rem] border border-white/40 shadow-2xl relative overflow-hidden group">
          <div class="absolute top-0 right-0 w-32 h-32 bg-brand/5 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2"></div>
          <p class="text-xl md:text-3xl font-light text-stone-900/90 leading-relaxed italic relative z-10">
            "Cream &amp; Roll surge de la necesidad de dar a nuestros clientes
            <span class="text-brand font-bold">soluciones inmediatas</span> para el suministro de sus
            ingredientes y/o productos."
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- VISIÓN -->
  <section class="py-32 relative">
    <div class="max-w-7xl mx-auto px-4 grid grid-cols-1 lg:grid-cols-2 gap-20 items-center">
      <div class="space-y-12">
        <div>
          <span class="text-brand font-black uppercase text-xs tracking-widest mb-4 block">Nuestro Futuro</span>
          <h2 class="text-4xl md:text-6xl font-heading font-black text-heading leading-tight tracking-tighter uppercase">
            Nuestra <span class="text-brand italic font-light">Visión</span>
          </h2>
        </div>

        <p class="text-2xl text-stone-500/80 font-light leading-relaxed">
          Estamos decididos en convertirnos en la
          <span class="text-heading font-bold italic">mejor y más confiable opción</span>
          para cafeterías y restaurantes al momento de que busquen ingredientes y/o productos terminados para su negocio.
        </p>

        <div class="flex gap-10">
          <div class="text-center">
            <span class="block text-4xl font-black text-brand mb-1">100%</span>
            <span class="text-[10px] font-black uppercase tracking-widest text-stone-400">Compromiso</span>
          </div>
          <div class="w-px h-12 bg-stone-300/40"></div>
          <div class="text-center">
            <span class="block text-4xl font-black text-brand mb-1">On</span>
            <span class="text-[10px] font-black uppercase tracking-widest text-stone-400">Demand</span>
          </div>
        </div>
      </div>

      <div class="relative">
        <div class="absolute -top-20 -right-20 w-64 h-64 bg-brand/5 blur-[100px] rounded-full"></div>
        <div class="relative rounded-[5rem] overflow-hidden shadow-2xl border-8 border-white group">
          <img
            src="/images/Logo.png"
            class="w-full h-full object-cover transition-transform duration-1000 group-hover:scale-105"
            alt="Cream & Roll Logo"
          />
          <div class="absolute inset-0 bg-brand/10 group-hover:bg-transparent transition-colors duration-500"></div>
        </div>
      </div>
    </div>
  </section>

  <!-- VALORES -->
  <section class="py-32 bg-stone-900 relative overflow-hidden">
    <div class="absolute inset-0 opacity-10">
      <div class="absolute top-0 left-0 w-full h-full" style="background:radial-gradient(circle at center,rgba(185,28,28,0.2) 0%,transparent 70%)"></div>
    </div>

    <div class="max-w-7xl mx-auto px-4 relative z-10 text-center space-y-20">
      <div>
        <span class="text-white/40 font-black uppercase text-xs tracking-[0.4em] mb-4 block">El Corazón de Cream &amp; Roll</span>
        <h2 class="text-4xl md:text-7xl font-heading font-black text-white italic tracking-tighter">
          Nuestros <span class="text-brand">Valores</span>
        </h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        {#each values as val, i}
          <div class="p-12 rounded-[4rem] bg-white/5 border border-white/10 backdrop-blur-xl group hover:bg-white/10 transition-all duration-500 {i === 1 ? 'md:mt-12' : ''}">
            <div class="w-16 h-16 bg-brand rounded-3xl mb-8 flex items-center justify-center transform {val.rotate} transition-transform duration-500 shadow-[0_10px_30px_rgba(185,28,28,0.3)] mx-auto">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                {@html val.icon}
              </svg>
            </div>
            <h3 class="text-3xl font-black text-white mb-4 uppercase tracking-tighter">{val.title}</h3>
            <p class="text-white/60 font-light leading-relaxed">{val.description}</p>
          </div>
        {/each}
      </div>
    </div>
  </section>

  <!-- PROCESO -->
  <section class="py-32 bg-white">
    <div class="max-w-7xl mx-auto px-4 space-y-20">
      <div>
        <span class="text-brand font-black uppercase text-xs tracking-widest mb-4 block">Del Taller a tu Negocio</span>
        <h2 class="text-5xl md:text-8xl font-heading font-black text-heading leading-tight tracking-tighter uppercase">
          Nuestro <span class="text-brand italic font-light">Proceso</span>
        </h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-12 auto-rows-[450px]">
        <!-- Producción -->
        <div class="relative group overflow-hidden rounded-[4rem] shadow-xl border border-stone-200/40 h-full">
          <img
            src="/images/desserts.png"
            class="absolute inset-0 w-full h-full object-cover transition-transform duration-1000 group-hover:scale-110"
            alt="Producción artesanal"
          />
          <div class="absolute inset-0 bg-black/40 group-hover:bg-black/20 transition-all duration-700"></div>
          <div class="absolute bottom-12 left-12 z-10">
            <h3 class="text-white text-5xl font-black uppercase tracking-tighter drop-shadow-2xl italic leading-none">
              Producción <br/>Artesanal
            </h3>
          </div>
        </div>

        <!-- Distribución -->
        <div class="relative group overflow-hidden rounded-[4rem] shadow-xl border border-stone-200/40 h-full">
          <img
            src="/images/Distribuidores.webp"
            class="absolute inset-0 w-full h-full object-cover transition-transform duration-1000 group-hover:scale-110"
            alt="Logística"
          />
          <div class="absolute inset-0 bg-black/40 group-hover:bg-black/20 transition-all duration-700"></div>
          <div class="absolute bottom-12 left-12 z-10">
            <h3 class="text-white text-5xl font-black uppercase tracking-tighter drop-shadow-2xl italic leading-none">
              Logística de <br/>Confianza
            </h3>
          </div>
        </div>
      </div>
    </div>
  </section>

</div>
