<script>
  const channels = [
    {
      title: 'WhatsApp',
      subtitle: 'Ventas y Pedidos',
      description: 'Respuesta inmediata para pedidos urgentes o dudas sobre productos.',
      icon: '<path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>',
      cta: 'Chatear ahora',
      href: 'https://wa.me/5217228220821',
      color: 'bg-[#25D366]'
    },
    {
      title: 'Correo',
      subtitle: 'Catálogos y Alianzas',
      description: 'Envíanos tus requerimientos para cotizaciones B2B y proyectos especiales.',
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>',
      cta: 'Enviar Email',
      href: 'mailto:ventas@creamandroll.com.mx',
      color: 'bg-brand'
    },
    {
      title: 'Teléfono',
      subtitle: 'Atención al Cliente',
      description: '¿Prefieres hablar? Llámanos directamente de lunes a viernes de 9am a 6pm.',
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>',
      cta: 'Llamar ahora',
      href: 'tel:+527228220821',
      color: 'bg-stone-800'
    }
  ];
</script>

<svelte:head>
  <title>Contacto — Cream &amp; Roll</title>
  <meta name="description" content="Contáctanos para pedidos, cotizaciones y soporte. Estamos listos para ayudarte." />
</svelte:head>

<div class="relative min-h-[85vh] py-20 md:py-32 overflow-hidden">
  
  <div class="max-w-7xl mx-auto px-4 relative z-10">
    <!-- HEADER -->
    <div class="text-center mb-20 max-w-3xl mx-auto">
      <span class="text-brand font-bold tracking-widest uppercase text-xs mb-3 block px-4 py-1.5 rounded-full bg-white shadow-sm w-fit mx-auto border border-stone-200">
        ¿Cómo podemos ayudarte?
      </span>
      <h1 class="text-5xl md:text-7xl font-heading font-black text-heading tracking-tighter mb-6">
        Hablemos de <span class="text-brand">Negocios</span>
      </h1>
      <p class="text-xl text-stone-500 leading-relaxed font-light">
        Selecciona el canal que prefieras para ponerte en contacto con nuestro equipo. Estamos listos para surtir tu vitrina o evento hoy mismo.
      </p>
    </div>

    <!-- CARDS GRID -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 max-w-6xl mx-auto">
      {#each channels as channel}
        <div class="glass-card p-10 rounded-[3rem] flex flex-col items-center text-center group hover:translate-y-[-10px] transition-all duration-500 border-white/50">
          <div class="w-20 h-20 {channel.color} text-white rounded-3xl flex items-center justify-center mb-8 shadow-lg group-hover:scale-110 transition-transform duration-500">
            <svg class="w-10 h-10" fill={channel.title === 'WhatsApp' ? 'currentColor' : 'none'} stroke={channel.title === 'WhatsApp' ? 'none' : 'currentColor'} viewBox="0 0 24 24">
              {@html channel.icon}
            </svg>
          </div>
          
          <span class="text-brand font-black uppercase text-xs tracking-widest mb-2">
            {channel.subtitle}
          </span>
          <h2 class="text-3xl font-heading font-black text-heading mb-4 leading-none uppercase tracking-tighter">
            {channel.title}
          </h2>
          <p class="text-stone-500 text-sm mb-10 leading-relaxed">
            {channel.description}
          </p>
          
          <a
            href={channel.href}
            target={channel.href.startsWith('http') ? '_blank' : undefined}
            rel={channel.href.startsWith('http') ? 'noopener noreferrer' : undefined}
            class="w-full py-4 rounded-2xl bg-white border border-stone-200 text-heading font-black text-sm uppercase tracking-widest hover:bg-brand hover:text-white hover:border-brand transition-all duration-300 shadow-sm active:scale-95 mt-auto"
          >
            {channel.cta}
          </a>
        </div>
      {/each}
    </div>

    <!-- FOOTNOTE -->
    <div class="mt-20 text-center">
      <p class="text-stone-400 text-sm italic">
        Horario de atención: Lunes a Viernes 9:00 AM — 6:00 PM CST
      </p>
    </div>
  </div>
</div>
