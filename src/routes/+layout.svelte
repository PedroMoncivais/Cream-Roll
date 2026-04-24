<script>
  import './layout.css';
  import Navbar from '$lib/components/layout/Navbar.svelte';
  import Footer from '$lib/components/layout/Footer.svelte';
  import BackgroundCarousel from '$lib/components/layout/BackgroundCarousel.svelte';
  import WhatsAppButton from '$lib/components/ui/WhatsAppButton.svelte';

  let { children } = $props();
</script>

<svelte:head>
  <title>Cream &amp; Roll — Pastelería On Demand</title>
  <meta name="description" content="Cream & Roll: Tu aliado de confianza para repostería y pastelería de calidad. Dulzura en cada bocado. Pedidos especiales, venta a granel y distribución a cafeterías." />
  <meta name="keywords" content="pastelería, repostería, pasteles, postres, cream and roll, distribución de postres, cafeterías, pedidos especiales, pastelería on demand" />
  <meta name="robots" content="index, follow" />
  
  <!-- Open Graph / Social Media -->
  <meta property="og:title" content="Cream & Roll — Pastelería On Demand" />
  <meta property="og:description" content="Descubre nuestra exquisita selección de pasteles y postres. Calidad premium para eventos, cafeterías y antojos. ¡Haz tu pedido hoy!" />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://creamandroll.com.mx" />
  <meta property="og:image" content="/images/Logo1.png" />
  
  <!-- AI & Search Engine Structured Data -->
  {@html `<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Bakery",
    "name": "Cream & Roll",
    "description": "Pastelería On Demand, repostería y distribución de postres de alta calidad.",
    "url": "https://creamandroll.com.mx",
    "logo": "https://creamandroll.com.mx/images/Logo1.png",
    "telephone": "+52-1-722-822-0821",
    "address": {
      "@type": "PostalAddress",
      "addressCountry": "MX"
    },
    "sameAs": [
      "https://www.facebook.com/share/18GEjuJNnT/?mibextid=wwXIfr",
      "https://www.instagram.com/creamnroll_pd?igsh=b3Q0eWpxemhjd2dp"
    ]
  }
  </script>`}
</svelte:head>

<BackgroundCarousel />

<Navbar />

<main>
  {@render children()}
</main>

<Footer />

<WhatsAppButton />
