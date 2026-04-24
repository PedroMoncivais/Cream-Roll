<script>
  import { page } from '$app/stores';

  let menuOpen = $state(false);
  let scrolled = $state(false);

  const navLinks = [
    { href: '/productos',    label: 'Productos' },
    { href: '/distribucion', label: 'Distribución' },
    { href: '/galeria',      label: 'Galería' },
    { href: '/nosotros',     label: 'Sobre nosotros' },
    { href: '/soporte',      label: 'Preguntas' },
    { href: '/contacto',     label: 'Contacto' },
  ];

  $effect(() => {
    const onScroll = () => { scrolled = window.scrollY > 10; };
    window.addEventListener('scroll', onScroll);
    return () => window.removeEventListener('scroll', onScroll);
  });

  function isActive(href) {
    return $page.url.pathname === href;
  }
</script>

<header
  class="fixed top-0 left-0 right-0 z-50 transition-all duration-300
         {scrolled ? 'bg-white/80 shadow-sm' : 'bg-white/10'}
         backdrop-blur-xl backdrop-saturate-150 border-b border-black/10"
>
  <div class="max-w-7xl mx-auto flex items-center justify-between px-4 py-1 gap-4">

    <!-- BRAND -->
    <a href="/" class="flex items-center shrink-0 py-2">
      <img src="/images/Logo1.png" class="h-12 md:h-16 w-auto object-contain" alt="Cream & Roll" />
    </a>

    <!-- NAV DESKTOP -->
    <nav class="hidden lg:flex items-center gap-6 text-sm font-bold text-stone-700 uppercase tracking-widest">
      {#each navLinks as link}
        <a
          href={link.href}
          class="hover:text-brand transition-colors {isActive(link.href) ? 'text-brand' : ''}"
        >
          {link.label}
        </a>
      {/each}
    </nav>

    <!-- MOBILE MENU BUTTON -->
    <button
      class="p-2 rounded-lg lg:hidden hover:bg-stone-100 transition-colors"
      onclick={() => menuOpen = !menuOpen}
      aria-label="Menú"
    >
      {#if menuOpen}
        <svg class="w-6 h-6 text-stone-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      {:else}
        <svg class="w-6 h-6 text-stone-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-width="2" d="M5 7h14M5 12h14M5 17h14" />
        </svg>
      {/if}
    </button>
  </div>

  <!-- NAV MOBILE -->
  {#if menuOpen}
    <nav class="lg:hidden border-t border-stone-200 px-4 py-6 bg-white space-y-4">
      <a href="/" class="block text-lg font-bold text-stone-800 hover:text-brand transition-colors"
         onclick={() => menuOpen = false}>Inicio</a>
      {#each navLinks as link}
        <a
          href={link.href}
          class="block text-lg font-bold hover:text-brand transition-colors
                 {isActive(link.href) ? 'text-brand' : 'text-stone-800'}"
          onclick={() => menuOpen = false}
        >
          {link.label}
        </a>
      {/each}
    </nav>
  {/if}
</header>

<!-- Spacer -->
<div class="h-16 md:h-20"></div>
