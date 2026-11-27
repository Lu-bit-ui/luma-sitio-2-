<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>LUMA — Protección sin pausa</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-cream: #F5EFE8;
      --bg-card: #FAF7F4;
      --bg-pill: #EFE6DC;
      --brown-dark: #2C1D16;
      --brown-mid: #5C493E;
      --brown-accent: #8C4A27;
      --brown-gold: #A67549;
      --border-soft: #E5DBD0;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: var(--bg-cream);
      color: var(--brown-dark);
      overflow-x: hidden;
    }

    .font-serif-luma {
      font-family: 'Cormorant Garamond', Georgia, serif;
    }

    /* Sombra ambiental sutil estilo luz natural */
    .sunlight-overlay {
      background: radial-gradient(circle at 15% 20%, rgba(255, 252, 247, 0.55) 0%, rgba(245, 239, 232, 0.2) 55%, rgba(226, 214, 200, 0.45) 100%);
    }

    .nav-link {
      position: relative;
      padding-bottom: 4px;
      transition: color 0.2s ease;
    }

    .nav-link.active {
      color: var(--brown-accent);
      font-weight: 500;
    }

    .nav-link.active::after {
      content: '';
      position: absolute;
      left: 0;
      right: 0;
      bottom: 0;
      height: 1.5px;
      background-color: var(--brown-accent);
    }

    .page-section {
      display: none;
      animation: fadeIn 0.25s ease-out;
    }

    .page-section.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Contenedor de imagen de alta definición */
    .luma-photo-slot {
      background-color: #E8DDD0;
      background-size: cover;
      background-position: center;
      position: relative;
      overflow: hidden;
    }

    .luma-photo-slot img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center;
      display: block;
      image-rendering: auto;
      transform: translateZ(0);
      transition: transform 0.4s ease;
    }

    article:hover .luma-photo-slot img {
      transform: scale(1.03);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-[#8C4A27] selection:text-white">

  <!-- =====================================================================
       CONFIGURACIÓN DE IMÁGENES EN ALTA CALIDAD (GOOGLE DRIVE LH3)
       ===================================================================== -->
  <script>
    const LUMA_IMAGES = {
      logo: "https://lh3.googleusercontent.com/d/1BBIlb7JBEgjvfLYJczUf5eYKp4DIo2g9=w1200",
      heroInicio: "",
      cajaRosa: "https://lh3.googleusercontent.com/d/1nXonvZi2KY0U_uy7YIEh5LLbyujEldxT=w1600",     // FACIAL (Face protection)
      cajaDorada: "https://lh3.googleusercontent.com/d/1kaOcZ2n-TilOupA0krQnWhCNOGDQSYNF=w1600",   // CORPORAL (Body protection)
      cajaNaranja: "https://lh3.googleusercontent.com/d/1UkQmnF21Wa7Txe5M9b9ZF_SiwF1XPjRw=w1600",  // POST SOLAR (Recover after sun)
      quienesSomos: "https://lh3.googleusercontent.com/d/1gbdXPDwbWZe2GQfBYKmzBBfmVZnNyWXZ=w1600", // METIENDO EN EL BOLSO
      fondoEducacion: ""
    };
  </script>

  <!-- Notificación Toast (reemplaza alert) -->
  <div id="toast" class="fixed bottom-6 right-6 z-50 hidden bg-[#2C1D16] text-[#FAF7F4] px-5 py-3 rounded-xl shadow-lg text-sm flex items-center gap-3 transition-all">
    <span class="w-2 h-2 rounded-full bg-[#D99B66]"></span>
    <span id="toast-message">Producto agregado al carrito</span>
  </div>

  <!-- =====================================================================
       HEADER / NAVEGACIÓN PRINCIPAL
       ===================================================================== -->
  <header class="w-full bg-[#F5EFE8]/95 backdrop-blur-sm border-b border-[#E5DBD0] sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-4 sm:px-8 h-20 flex items-center justify-between">
     
      <!-- Logo LUMA -->
      <button onclick="navigateTo('inicio')" class="flex items-center group focus:outline-none" aria-label="Ir al inicio">
        <img id="header-logo" src="https://lh3.googleusercontent.com/d/1BBIlb7JBEgjvfLYJczUf5eYKp4DIo2g9=w1200" alt="LUMA" class="h-12 w-auto object-contain mix-blend-multiply">
      </button>

      <!-- Menú Desktop -->
      <nav class="hidden md:flex items-center gap-8 text-[15px] text-[#3B2A22]">
        <button onclick="navigateTo('inicio')" data-nav="inicio" class="nav-link active">Inicio</button>
        <button onclick="navigateTo('productos')" data-nav="productos" class="nav-link">Productos</button>
        <button onclick="navigateTo('quienes-somos')" data-nav="quienes-somos" class="nav-link">Quiénes somos</button>
        <button onclick="navigateTo('donde-encontrarnos')" data-nav="donde-encontrarnos" class="nav-link">Dónde nos encontrás</button>
        <button onclick="navigateTo('educacion')" data-nav="educacion" class="nav-link">Educación</button>
        <button onclick="navigateTo('carrito')" data-nav="carrito" class="relative p-2 text-[#8C4A27] hover:opacity-80 transition" aria-label="Ver carrito">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.7" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
          </svg>
          <!-- Badge oculto cuando el carrito tiene 0 items -->
          <span id="cart-badge" class="hidden absolute -top-0.5 -right-0.5 bg-[#8C4A27] text-white text-[10px] font-semibold w-4 h-4 rounded-full flex items-center justify-center">0</span>
        </button>
      </nav>

      <!-- Controles Mobile -->
      <div class="flex items-center gap-3 md:hidden">
        <button onclick="navigateTo('carrito')" class="relative p-2 text-[#8C4A27]" aria-label="Carrito">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.7" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
          </svg>
          <span id="cart-badge-mobile" class="hidden absolute top-0 right-0 bg-[#8C4A27] text-white text-[10px] font-semibold w-4 h-4 rounded-full flex items-center justify-center">0</span>
        </button>
        <button onclick="toggleMobileMenu()" class="p-2 text-[#2C1D16]" aria-label="Menú">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Menú desplegable Mobile -->
    <div id="mobile-menu" class="hidden md:hidden bg-[#FAF7F4] border-b border-[#E5DBD0] px-6 py-4 space-y-3 text-sm">
      <button onclick="navigateTo('inicio'); toggleMobileMenu()" class="block w-full text-left py-1.5 font-medium text-[#2C1D16]">Inicio</button>
      <button onclick="navigateTo('productos'); toggleMobileMenu()" class="block w-full text-left py-1.5 font-medium text-[#2C1D16]">Productos</button>
      <button onclick="navigateTo('quienes-somos'); toggleMobileMenu()" class="block w-full text-left py-1.5 font-medium text-[#2C1D16]">Quiénes somos</button>
      <button onclick="navigateTo('donde-encontrarnos'); toggleMobileMenu()" class="block w-full text-left py-1.5 font-medium text-[#2C1D16]">Dónde nos encontrás</button>
      <button onclick="navigateTo('educacion'); toggleMobileMenu()" class="block w-full text-left py-1.5 font-medium text-[#2C1D16]">Educación</button>
    </div>
  </header>

  <!-- =====================================================================
       CONTENIDO PRINCIPAL (VISTAS)
       ===================================================================== -->
  <main class="flex-grow">

    <!-- ===================================================================
         PÁGINA 1: INICIO (Bloque superior color marrón chocolate)
         =================================================================== -->
    <section id="page-inicio" class="page-section active">
      <!-- Hero Banner marrón chocolate -->
      <div id="slot-hero-inicio" class="w-full bg-[#3E2417] text-[#FAF7F4] relative overflow-hidden">
        <!-- Luz ambiental cálida sutil sobre el marrón chocolate -->
        <div class="absolute inset-0 bg-gradient-to-br from-[#4D2E1E]/80 via-[#3E2417] to-[#2B180F] pointer-events-none"></div>
        <div class="max-w-7xl mx-auto px-6 sm:px-12 py-14 sm:py-20 grid grid-cols-1 lg:grid-cols-12 items-center gap-8 relative z-10">
          <div class="lg:col-span-8 space-y-4">
            <div class="space-y-2">
              <p class="text-xs sm:text-sm tracking-wide text-[#EFE6DC]/90">Protección sin pausa.</p>
              <div class="w-10 h-[1.5px] bg-[#C58F63]"></div>
            </div>
            <h1 class="font-serif-luma text-4xl sm:text-5xl lg:text-[54px] font-semibold leading-[1.08] tracking-tight text-white">
              LUMA, protección<br>
              que acompaña tu rutina<br>
              en cada <span class="text-[#D4A579] font-normal">momento del día</span>
            </h1>
          </div>
        </div>
      </div>

      <!-- Sección Conocé nuestros productos (Inicio) -->
      <div class="sunlight-overlay py-12 sm:py-16">
        <div class="max-w-7xl mx-auto px-6 sm:px-12">
          <div class="flex items-end justify-between mb-8">
            <div>
              <div class="flex items-center gap-3 mb-1">
                <span class="text-[11px] font-semibold uppercase tracking-[0.14em] text-[#8C4A27]">PRODUCTOS</span>
                <span class="w-8 h-[1px] bg-[#C58F63]"></span>
              </div>
              <h2 class="font-serif-luma text-3xl sm:text-[42px] font-semibold text-[#231712] leading-tight">
                Conocé nuestros productos
              </h2>
            </div>

            <!-- Ornamento sol derecho -->
            <div class="hidden sm:flex items-center text-[#A67549]">
              <span class="w-24 h-[1px] bg-[#C58F63]"></span>
              <svg class="w-10 h-6" viewBox="0 0 60 30" fill="none">
                <path d="M18 26C18 19.373 23.373 14 30 14C36.627 14 42 19.373 42 26" stroke="currentColor" stroke-width="1.5"/>
                <path d="M24 26C24 22.686 26.686 20 30 20C33.314 20 36 22.686 36 26" stroke="currentColor" stroke-width="1.5"/>
                <path d="M30 10V4M22 12L18 7M38 12L42 7M16 17L11 14M44 17L49 14" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
                <path d="M2 26H58" stroke="currentColor" stroke-width="1.2"/>
              </svg>
            </div>
          </div>

          <!-- Grilla de 3 Productos (1° Facial, 2° Corporal, 3° Post solar) -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-7">
           
            <!-- 1. Caja Rosa: Ampollas Face protection -->
            <article class="bg-[#FAF7F4] rounded-2xl p-4 sm:p-5 border border-[#EAE0D5] shadow-[0_8px_24px_rgba(44,29,22,0.04)] flex flex-col justify-between">
              <div>
                <div id="slot-inicio-rosa" class="luma-photo-slot w-full aspect-[4/3] rounded-xl mb-4 flex items-center justify-center border border-[#E5DBD0]">
                  <img src="https://lh3.googleusercontent.com/d/1nXonvZi2KY0U_uy7YIEh5LLbyujEldxT=w1600" alt="Ampollas Face protection FPS 50" loading="eager">
                </div>
                <span class="inline-block bg-[#EFE6DC] text-[#78533B] text-xs font-medium px-3 py-1 rounded-full mb-2.5">
                  Face protection
                </span>
                <h3 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-1">
                  Ampollas Face protection
                </h3>
                <p class="text-sm text-[#5C493E] leading-relaxed mb-5">
                  Kit de 6 ampollas de protector solar facial FPS 50 de 5 ml.
                </p>
              </div>
              <div class="flex items-center justify-between pt-2">
                <span class="font-serif-luma text-2xl font-semibold text-[#8C4A27]">$49.183,16</span>
                <button onclick="navigateTo('productos')" class="w-9 h-9 rounded-full border border-[#D4B89E] text-[#8C4A27] flex items-center justify-center hover:bg-[#8C4A27] hover:text-white transition" aria-label="Ver Ampollas Face protection">
                  →
                </button>
              </div>
            </article>

            <!-- 2. Caja Dorada: Ampollas Body protection -->
            <article class="bg-[#FAF7F4] rounded-2xl p-4 sm:p-5 border border-[#EAE0D5] shadow-[0_8px_24px_rgba(44,29,22,0.04)] flex flex-col justify-between">
              <div>
                <div id="slot-inicio-dorada" class="luma-photo-slot w-full aspect-[4/3] rounded-xl mb-4 flex items-center justify-center border border-[#E5DBD0]">
                  <img src="https://lh3.googleusercontent.com/d/1kaOcZ2n-TilOupA0krQnWhCNOGDQSYNF=w1600" alt="Ampollas Body protection FPS 30" loading="eager">
                </div>
                <span class="inline-block bg-[#EFE6DC] text-[#78533B] text-xs font-medium px-3 py-1 rounded-full mb-2.5">
                  Body protection
                </span>
                <h3 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-1">
                  Ampollas Body protection
                </h3>
                <p class="text-sm text-[#5C493E] leading-relaxed mb-5">
                  Kit de 6 ampollas de protector solar corporal FPS 30 de 20 ml.
                </p>
              </div>
              <div class="flex items-center justify-between pt-2">
                <span class="font-serif-luma text-2xl font-semibold text-[#8C4A27]">$52.232,29</span>
                <button onclick="navigateTo('productos')" class="w-9 h-9 rounded-full border border-[#D4B89E] text-[#8C4A27] flex items-center justify-center hover:bg-[#8C4A27] hover:text-white transition" aria-label="Ver Ampollas Body protection">
                  →
                </button>
              </div>
            </article>

            <!-- 3. Caja Naranja: Ampollas Recover after sun -->
            <article class="bg-[#FAF7F4] rounded-2xl p-4 sm:p-5 border border-[#EAE0D5] shadow-[0_8px_24px_rgba(44,29,22,0.04)] flex flex-col justify-between">
              <div>
                <div id="slot-inicio-naranja" class="luma-photo-slot w-full aspect-[4/3] rounded-xl mb-4 flex items-center justify-center border border-[#E5DBD0]">
                  <img src="https://lh3.googleusercontent.com/d/1UkQmnF21Wa7Txe5M9b9ZF_SiwF1XPjRw=w1600" alt="Ampollas Recover after sun" loading="eager">
                </div>
                <span class="inline-block bg-[#EFE6DC] text-[#78533B] text-xs font-medium px-3 py-1 rounded-full mb-2.5">
                  Recover after sun
                </span>
                <h3 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-1">
                  Ampollas Recover after sun
                </h3>
                <p class="text-sm text-[#5C493E] leading-relaxed mb-5">
                  Kit de 6 ampollas de loción post solar reparadora de 20 ml.
                </p>
              </div>
              <div class="flex items-center justify-between pt-2">
                <span class="font-serif-luma text-2xl font-semibold text-[#8C4A27]">$35.907,30</span>
                <button onclick="navigateTo('productos')" class="w-9 h-9 rounded-full border border-[#D4B89E] text-[#8C4A27] flex items-center justify-center hover:bg-[#8C4A27] hover:text-white transition" aria-label="Ver Ampollas Recover after sun">
                  →
                </button>
              </div>
            </article>

          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================
         PÁGINA 2: PRODUCTOS
         =================================================================== -->
    <section id="page-productos" class="page-section sunlight-overlay py-12 sm:py-16">
      <div class="max-w-7xl mx-auto px-6 sm:px-12">
       
        <!-- Encabezado Productos + 3 pilares -->
        <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-8 mb-10">
          <div class="max-w-xl">
            <div class="flex items-center gap-3 mb-2">
              <span class="text-[11px] font-semibold uppercase tracking-[0.14em] text-[#8C4A27]">PRODUCTOS</span>
              <span class="w-10 h-[1px] bg-[#C58F63]"></span>
            </div>
            <h1 class="font-serif-luma text-4xl sm:text-5xl font-semibold text-[#231712] mb-3">
              Conocé nuestros productos
            </h1>
            <p class="text-sm sm:text-[15px] text-[#5C493E] leading-relaxed">
              Fórmulas en formato monodosis, pensadas para acompañar tu rutina en cada momento del día. Protección práctica, efectiva y consciente.
            </p>
          </div>

          <!-- 3 Íconos de beneficios -->
          <div class="grid grid-cols-3 divide-x divide-[#DFD3C5] text-center">
            <div class="px-4 sm:px-6 flex flex-col items-center">
              <svg class="w-6 h-6 text-[#A67549] mb-2" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                <circle cx="12" cy="12" r="4"/>
                <path stroke-linecap="round" d="M12 2v2m0 16v2M4.93 4.93l1.41 1.41m11.32 11.32l1.41 1.41M2 12h2m16 0h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41"/>
              </svg>
              <span class="text-xs text-[#3B2A22] leading-snug">Protección<br>en cualquier lugar</span>
            </div>
            <div class="px-4 sm:px-6 flex flex-col items-center">
              <svg class="w-6 h-6 text-[#A67549] mb-2" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 3c-4.5 4.5-6 8.5-6 11a6 6 0 0012 0c0-2.5-1.5-6.5-6-11z"/>
              </svg>
              <span class="text-xs text-[#3B2A22] leading-snug">Formato monodosis<br>y portátil</span>
            </div>
            <div class="px-4 sm:px-6 flex flex-col items-center">
              <svg class="w-6 h-6 text-[#A67549] mb-2" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"/>
                <path stroke-linecap="round" stroke-linejoin="round" d="M2 21c0-3 1.85-5.36 5.08-6C9.5 14.52 12 13 13 12"/>
              </svg>
              <span class="text-xs text-[#3B2A22] leading-snug">Envase reciclable<br>y consciente</span>
            </div>
          </div>
        </div>

        <!-- Tarjetas detalladas de Productos -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-7">
         
          <!-- Producto 1: POST SOLAR (Caja Naranja) -->
          <article class="bg-[#FAF7F4] rounded-2xl p-5 border border-[#EAE0D5] shadow-[0_8px_24px_rgba(44,29,22,0.04)] flex flex-col justify-between">
            <div>
              <div id="slot-prod-naranja" class="luma-photo-slot w-full aspect-[4/3] rounded-xl mb-4 flex items-center justify-center border border-[#E5DBD0]">
                <img src="https://lh3.googleusercontent.com/d/1UkQmnF21Wa7Txe5M9b9ZF_SiwF1XPjRw=w1600" alt="Ampollas Recover after sun" loading="eager">
              </div>

              <div class="flex items-center justify-between mb-3">
                <span class="bg-[#EFE6DC] text-[#78533B] text-[11px] font-semibold uppercase tracking-wider px-3 py-1 rounded-full">
                  POST SOLAR
                </span>
                <span class="flex items-center gap-1.5 text-xs font-medium text-[#2E7D52]">
                  <span class="w-2 h-2 rounded-full bg-[#2E7D52]"></span>
                  En stock
                </span>
              </div>

              <h2 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-1">
                Ampollas Recover after sun
              </h2>
              <p class="text-sm text-[#5C493E] leading-relaxed mb-4">
                Kit de 6 ampollas de loción post solar reparadora e hidratante.
              </p>

              <!-- Especificaciones -->
              <div class="grid grid-cols-3 gap-2 py-3 border-y border-[#EAE0D5] text-[11px] text-[#5C493E] mb-4">
                <div class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-[#A67549] shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M12 2.69l5.66 5.66a8 8 0 1 1-11.31 0z"/></svg>
                  <span>Contenido<br><strong class="text-[#231712] font-medium">20 ml c/u</strong></span>
                </div>
                <div class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-[#A67549] shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>
                  <span>Cantidad<br><strong class="text-[#231712] font-medium">6 ampollas</strong></span>
                </div>
                <div class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-[#A67549] shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"/></svg>
                  <span>Material<br><strong class="text-[#231712] font-medium">Plástico reciclable</strong></span>
                </div>
              </div>
            </div>

            <div>
              <p class="font-serif-luma text-2xl font-semibold text-[#8C4A27] mb-4">$35.907,30</p>
              <div class="flex items-center justify-between gap-3">
                <button onclick="addToCart('recover')" class="flex-1 bg-[#7C4121] hover:bg-[#663419] text-white text-sm font-medium py-2.5 px-4 rounded-xl transition">
                  Agregar al carrito
                </button>
                <button onclick="openProductModal('recover')" class="text-xs font-medium text-[#8C4A27] underline underline-offset-4 hover:opacity-80 flex items-center gap-1">
                  Ver más fotos <span>→</span>
                </button>
              </div>
            </div>
          </article>

          <!-- Producto 2: FACE PROTECTION (Caja Rosa) -->
          <article class="bg-[#FAF7F4] rounded-2xl p-5 border border-[#EAE0D5] shadow-[0_8px_24px_rgba(44,29,22,0.04)] flex flex-col justify-between">
            <div>
              <div id="slot-prod-rosa" class="luma-photo-slot w-full aspect-[4/3] rounded-xl mb-4 flex items-center justify-center border border-[#E5DBD0]">
                <img src="https://lh3.googleusercontent.com/d/1nXonvZi2KY0U_uy7YIEh5LLbyujEldxT=w1600" alt="Ampollas Face protection FPS 50" loading="eager">
              </div>

              <div class="flex items-center justify-between mb-3">
                <span class="bg-[#EFE6DC] text-[#78533B] text-[11px] font-semibold uppercase tracking-wider px-3 py-1 rounded-full">
                  FACE PROTECTION
                </span>
                <span class="flex items-center gap-1.5 text-xs font-medium text-[#2E7D52]">
                  <span class="w-2 h-2 rounded-full bg-[#2E7D52]"></span>
                  En stock
                </span>
              </div>

              <h2 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-1">
                Ampollas Face protection
              </h2>
              <p class="text-sm text-[#5C493E] leading-relaxed mb-4">
                Kit de 6 ampollas de protector solar facial FPS 50.
              </p>

              <!-- Especificaciones -->
              <div class="grid grid-cols-3 gap-2 py-3 border-y border-[#EAE0D5] text-[11px] text-[#5C493E] mb-4">
                <div class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-[#A67549] shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M12 2.69l5.66 5.66a8 8 0 1 1-11.31 0z"/></svg>
                  <span>Contenido<br><strong class="text-[#231712] font-medium">5 ml c/u</strong></span>
                </div>
                <div class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-[#A67549] shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>
                  <span>Cantidad<br><strong class="text-[#231712] font-medium">6 ampollas</strong></span>
                </div>
                <div class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-[#A67549] shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"/></svg>
                  <span>Material<br><strong class="text-[#231712] font-medium">Plástico reciclable</strong></span>
                </div>
              </div>
            </div>

            <div>
              <p class="font-serif-luma text-2xl font-semibold text-[#8C4A27] mb-4">$49.183,16</p>
              <div class="flex items-center justify-between gap-3">
                <button onclick="addToCart('face')" class="flex-1 bg-[#7C4121] hover:bg-[#663419] text-white text-sm font-medium py-2.5 px-4 rounded-xl transition">
                  Agregar al carrito
                </button>
                <button onclick="openProductModal('face')" class="text-xs font-medium text-[#8C4A27] underline underline-offset-4 hover:opacity-80 flex items-center gap-1">
                  Ver más fotos <span>→</span>
                </button>
              </div>
            </div>
          </article>

          <!-- Producto 3: BODY PROTECTION (Caja Dorada) -->
          <article class="bg-[#FAF7F4] rounded-2xl p-5 border border-[#EAE0D5] shadow-[0_8px_24px_rgba(44,29,22,0.04)] flex flex-col justify-between">
            <div>
              <div id="slot-prod-dorada" class="luma-photo-slot w-full aspect-[4/3] rounded-xl mb-4 flex items-center justify-center border border-[#E5DBD0]">
                <img src="https://lh3.googleusercontent.com/d/1kaOcZ2n-TilOupA0krQnWhCNOGDQSYNF=w1600" alt="Ampollas Body protection FPS 30" loading="eager">
              </div>

              <div class="flex items-center justify-between mb-3">
                <span class="bg-[#EFE6DC] text-[#78533B] text-[11px] font-semibold uppercase tracking-wider px-3 py-1 rounded-full">
                  BODY PROTECTION
                </span>
                <span class="flex items-center gap-1.5 text-xs font-medium text-[#2E7D52]">
                  <span class="w-2 h-2 rounded-full bg-[#2E7D52]"></span>
                  En stock
                </span>
              </div>

              <h2 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-1">
                Ampollas Body protection
              </h2>
              <p class="text-sm text-[#5C493E] leading-relaxed mb-4">
                Kit de 6 ampollas de protector solar corporal FPS 30.
              </p>

              <!-- Especificaciones -->
              <div class="grid grid-cols-3 gap-2 py-3 border-y border-[#EAE0D5] text-[11px] text-[#5C493E] mb-4">
                <div class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-[#A67549] shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M12 2.69l5.66 5.66a8 8 0 1 1-11.31 0z"/></svg>
                  <span>Contenido<br><strong class="text-[#231712] font-medium">20 ml c/u</strong></span>
                </div>
                <div class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-[#A67549] shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>
                  <span>Cantidad<br><strong class="text-[#231712] font-medium">6 ampollas</strong></span>
                </div>
                <div class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-[#A67549] shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"/></svg>
                  <span>Material<br><strong class="text-[#231712] font-medium">Plástico reciclable</strong></span>
                </div>
              </div>
            </div>

            <div>
              <p class="font-serif-luma text-2xl font-semibold text-[#8C4A27] mb-4">$52.232,29</p>
              <div class="flex items-center justify-between gap-3">
                <button onclick="addToCart('body')" class="flex-1 bg-[#7C4121] hover:bg-[#663419] text-white text-sm font-medium py-2.5 px-4 rounded-xl transition">
                  Agregar al carrito
                </button>
                <button onclick="openProductModal('body')" class="text-xs font-medium text-[#8C4A27] underline underline-offset-4 hover:opacity-80 flex items-center gap-1">
                  Ver más fotos <span>→</span>
                </button>
              </div>
            </div>
          </article>

        </div>
      </div>
    </section>

    <!-- ===================================================================
         PÁGINA 3: QUIÉNES SOMOS
         =================================================================== -->
    <section id="page-quienes-somos" class="page-section sunlight-overlay py-12 sm:py-16">
      <div class="max-w-7xl mx-auto px-6 sm:px-12">
       
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center mb-12">
          <div class="lg:col-span-6 space-y-4">
            <span class="block text-[11px] font-semibold uppercase tracking-[0.16em] text-[#8C4A27]">
              NUESTRA HISTORIA
            </span>
            <h1 class="font-serif-luma text-4xl sm:text-5xl lg:text-[54px] font-semibold text-[#231712] leading-[1.08]">
              El cuidado solar no debería interrumpir <span class="text-[#A66332]">tu ritmo</span>
            </h1>
            <p class="text-sm sm:text-[15px] text-[#5C493E] leading-relaxed max-w-lg pt-2">
              LUMA nació para transformar la forma en que la protección solar se suma a la rutina diaria. Creamos ampollas monodosis para acompañarte en movimiento con practicidad, innovación y cuidado consciente.
            </p>
          </div>

          <!-- Foto metiendo en el bolso -->
          <div class="lg:col-span-6 flex justify-center lg:justify-end">
            <div id="slot-quienes-somos" class="luma-photo-slot w-full max-w-[380px] aspect-[3/4] rounded-2xl shadow-md border border-[#E5DBD0] flex items-center justify-center overflow-hidden">
              <img src="https://lh3.googleusercontent.com/d/1gbdXPDwbWZe2GQfBYKmzBBfmVZnNyWXZ=w1600" alt="Persona guardando ampolla LUMA en el bolso" loading="eager">
            </div>
          </div>
        </div>

        <!-- 3 Tarjetas de Misión, Mirada y Promesa -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div class="bg-[#FAF7F4] rounded-2xl p-6 sm:p-7 border border-[#EAE0D5]">
            <div class="flex items-center justify-between mb-3">
              <span class="text-[11px] font-semibold uppercase tracking-[0.14em] text-[#8C4A27]">NUESTRA MISIÓN</span>
              <svg class="w-10 h-5 text-[#A67549]" viewBox="0 0 60 30" fill="none">
                <path d="M18 26C18 19.373 23.373 14 30 14C36.627 14 42 19.373 42 26" stroke="currentColor" stroke-width="1.5"/>
                <path d="M24 26C24 22.686 26.686 20 30 20C33.314 20 36 22.686 36 26" stroke="currentColor" stroke-width="1.5"/>
                <path d="M30 10V4M22 12L18 7M38 12L42 7" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
                <path d="M2 26H58" stroke="currentColor" stroke-width="1.2"/>
              </svg>
            </div>
            <h2 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-2">
              Cuidado práctico y consciente
            </h2>
            <p class="text-sm text-[#5C493E] leading-relaxed">
              Facilitamos la protección diaria con soluciones simples, portátiles y responsables.
            </p>
          </div>

          <div class="bg-[#FAF7F4] rounded-2xl p-6 sm:p-7 border border-[#EAE0D5]">
            <div class="flex items-center justify-between mb-3">
              <span class="text-[11px] font-semibold uppercase tracking-[0.14em] text-[#8C4A27]">NUESTRA MIRADA</span>
              <svg class="w-10 h-5 text-[#A67549]" viewBox="0 0 60 30" fill="none">
                <path d="M18 26C18 19.373 23.373 14 30 14C36.627 14 42 19.373 42 26" stroke="currentColor" stroke-width="1.5"/>
                <path d="M24 26C24 22.686 26.686 20 30 20C33.314 20 36 22.686 36 26" stroke="currentColor" stroke-width="1.5"/>
                <path d="M30 10V4M22 12L18 7M38 12L42 7" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
                <path d="M2 26H58" stroke="currentColor" stroke-width="1.2"/>
              </svg>
            </div>
            <h2 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-2">
              Innovación que te acompaña
            </h2>
            <p class="text-sm text-[#5C493E] leading-relaxed">
              Creamos un formato monodosis pensado para adaptarse a una vida activa.
            </p>
          </div>

          <div class="bg-[#FAF7F4] rounded-2xl p-6 sm:p-7 border border-[#EAE0D5]">
            <div class="flex items-center justify-between mb-3">
              <span class="text-[11px] font-semibold uppercase tracking-[0.14em] text-[#8C4A27]">NUESTRA PROMESA</span>
              <svg class="w-10 h-5 text-[#A67549]" viewBox="0 0 60 30" fill="none">
                <path d="M18 26C18 19.373 23.373 14 30 14C36.627 14 42 19.373 42 26" stroke="currentColor" stroke-width="1.5"/>
                <path d="M24 26C24 22.686 26.686 20 30 20C33.314 20 36 22.686 36 26" stroke="currentColor" stroke-width="1.5"/>
                <path d="M30 10V4M22 12L18 7M38 12L42 7" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
                <path d="M2 26H58" stroke="currentColor" stroke-width="1.2"/>
              </svg>
            </div>
            <h2 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-2">
              Protección sin pausa
            </h2>
            <p class="text-sm text-[#5C493E] leading-relaxed">
              Cuidar tu piel, estés donde estés, de forma práctica, efectiva y consciente.
            </p>
          </div>
        </div>

      </div>
    </section>

    <!-- ===================================================================
         PÁGINA 4: DÓNDE NOS ENCONTRÁS
         =================================================================== -->
    <section id="page-donde-encontrarnos" class="page-section sunlight-overlay py-12 sm:py-16">
      <div class="max-w-7xl mx-auto px-6 sm:px-12">
       
        <div class="mb-8">
          <span class="block text-[11px] font-semibold uppercase tracking-[0.16em] text-[#8C4A27] mb-1">
            UBICACIÓN
          </span>
          <h1 class="font-serif-luma text-4xl sm:text-5xl font-semibold text-[#231712] mb-2">
            Encontrá LUMA cerca tuyo
          </h1>
          <p class="text-sm sm:text-[15px] text-[#5C493E]">
            Descubrí nuestros puntos de venta seleccionados en CABA y GBA, además de la opción de compra online desde nuestro e-commerce.
          </p>
        </div>

        <!-- Mapa SVG ilustrativo CABA y GBA + Lista de Zonas -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 mb-10">
         
          <!-- Mapa -->
          <div class="lg:col-span-7 bg-[#FAF7F4] rounded-2xl p-3 border border-[#EAE0D5] relative overflow-hidden">
            <div class="w-full h-[360px] sm:h-[420px] rounded-xl overflow-hidden relative bg-[#EFE5D8]">
              <svg viewBox="0 0 600 420" class="w-full h-full object-cover" xmlns="http://www.w3.org/2000/svg">
                <!-- Río de la Plata -->
                <path d="M240 0 L600 0 L600 420 L480 420 C420 350 360 270 320 200 C280 130 250 60 240 0 Z" fill="#C9D8DC"/>
                <text x="415" y="135" fill="#465D64" font-family="Cormorant Garamond, serif" font-style="italic" font-size="18">Río de</text>
                <text x="410" y="155" fill="#465D64" font-family="Cormorant Garamond, serif" font-style="italic" font-size="18">la Plata</text>

                <!-- Rutas y avenidas sutiles -->
                <g stroke="#DFCBB5" stroke-width="1.5" fill="none">
                  <path d="M0 120 L310 180"/>
                  <path d="M0 240 L370 250"/>
                  <path d="M90 0 L260 420"/>
                  <path d="M180 0 L340 420"/>
                  <path d="M40 360 L430 290"/>
                </g>

                <!-- Polígono CABA -->
                <path d="M210 125 L265 110 L315 155 L360 220 L380 285 L295 365 L235 310 L195 235 Z" fill="#E3C7A8" fill-opacity="0.55" stroke="#B68B63" stroke-width="1.8"/>

                <!-- Etiquetas localidades -->
                <g fill="#4F3D32" font-family="Plus Jakarta Sans, sans-serif" font-size="11" font-weight="500">
                  <text x="195" y="65">San Isidro</text>
                  <text x="205" y="92">Vicente López</text>
                  <text x="145" y="155">San Martín</text>
                  <text x="115" y="205">Tres de Febrero</text>
                  <text x="135" y="300">Morón</text>
                  <text x="65" y="218" fill="#8C6A4F">GBA</text>
                  <text x="260" y="228" font-size="15" font-weight="700" fill="#2C1D16">CABA</text>
                  <text x="370" y="330">Avellaneda</text>
                  <text x="355" y="378">Lanús</text>
                </g>

                <!-- Pines de ubicación -->
                <g fill="#9E582C" stroke="#FAF7F4" stroke-width="1.2">
                  <circle cx="175" cy="58" r="6"/><circle cx="238" cy="105" r="6"/>
                  <circle cx="272" cy="95" r="6"/><circle cx="176" cy="108" r="6"/>
                  <circle cx="198" cy="136" r="6"/><circle cx="260" cy="142" r="6"/>
                  <circle cx="308" cy="148" r="6"/><circle cx="236" cy="168" r="6"/>
                  <circle cx="280" cy="178" r="6"/><circle cx="298" cy="192" r="6"/>
                  <circle cx="332" cy="178" r="6"/><circle cx="338" cy="208" r="6"/>
                  <circle cx="212" cy="200" r="6"/><circle cx="226" cy="238" r="6"/>
                  <circle cx="284" cy="242" r="6"/><circle cx="322" cy="242" r="6"/>
                  <circle cx="348" cy="226" r="6"/><circle cx="342" cy="272" r="6"/>
                  <circle cx="236" cy="274" r="6"/><circle cx="262" cy="292" r="6"/>
                  <circle cx="180" cy="252" r="6"/><circle cx="196" cy="304" r="6"/>
                  <circle cx="258" cy="336" r="6"/>
                </g>
              </svg>

              <!-- Etiqueta flotante: 80 puntos de venta seleccionados -->
              <div class="absolute bottom-4 left-4 bg-[#FAF7F4]/95 backdrop-blur-sm border border-[#E5DBD0] px-4 py-2 rounded-xl shadow-sm flex items-center gap-2 text-xs font-medium text-[#2C1D16]">
                <span class="w-2.5 h-2.5 rounded-full bg-[#9E582C]"></span>
                <span>80 puntos de venta seleccionados</span>
              </div>
            </div>
          </div>

          <!-- Zonas donde nos encontrás -->
          <div class="lg:col-span-5 bg-[#FAF7F4] rounded-2xl p-6 border border-[#EAE0D5] flex flex-col justify-between">
            <div>
              <h2 class="font-serif-luma text-2xl sm:text-3xl font-semibold text-[#231712] mb-3">
                Zonas donde nos encontrás
              </h2>
              <ul id="zonas-list" class="divide-y divide-[#EAE0D5] text-sm text-[#2C1D16]">
                <li onclick="selectZona('Palermo')" class="py-2.5 flex items-center justify-between cursor-pointer hover:text-[#8C4A27] transition">
                  <span class="flex items-center gap-2.5"><span class="text-[#9E582C]">📍</span> Palermo</span>
                  <span class="w-7 h-7 rounded-full border border-[#DFD3C5] flex items-center justify-center text-xs text-[#8C4A27]">→</span>
                </li>
                <li onclick="selectZona('Belgrano')" class="py-2.5 flex items-center justify-between cursor-pointer hover:text-[#8C4A27] transition">
                  <span class="flex items-center gap-2.5"><span class="text-[#9E582C]">📍</span> Belgrano</span>
                  <span class="w-7 h-7 rounded-full border border-[#DFD3C5] flex items-center justify-center text-xs text-[#8C4A27]">→</span>
                </li>
                <li onclick="selectZona('Recoleta')" class="py-2.5 flex items-center justify-between cursor-pointer hover:text-[#8C4A27] transition">
                  <span class="flex items-center gap-2.5"><span class="text-[#9E582C]">📍</span> Recoleta</span>
                  <span class="w-7 h-7 rounded-full border border-[#DFD3C5] flex items-center justify-center text-xs text-[#8C4A27]">→</span>
                </li>
                <li onclick="selectZona('Caballito')" class="py-2.5 flex items-center justify-between cursor-pointer hover:text-[#8C4A27] transition">
                  <span class="flex items-center gap-2.5"><span class="text-[#9E582C]">📍</span> Caballito</span>
                  <span class="w-7 h-7 rounded-full border border-[#DFD3C5] flex items-center justify-center text-xs text-[#8C4A27]">→</span>
                </li>
                <li onclick="selectZona('Vicente López')" class="py-2.5 flex items-center justify-between cursor-pointer hover:text-[#8C4A27] transition">
                  <span class="flex items-center gap-2.5"><span class="text-[#9E582C]">📍</span> Vicente López</span>
                  <span class="w-7 h-7 rounded-full border border-[#DFD3C5] flex items-center justify-center text-xs text-[#8C4A27]">→</span>
                </li>
                <li onclick="selectZona('San Isidro')" class="py-2.5 flex items-center justify-between cursor-pointer hover:text-[#8C4A27] transition">
                  <span class="flex items-center gap-2.5"><span class="text-[#9E582C]">📍</span> San Isidro</span>
                  <span class="w-7 h-7 rounded-full border border-[#DFD3C5] flex items-center justify-center text-xs text-[#8C4A27]">→</span>
                </li>
                <li onclick="selectZona('Ramos Mejía')" class="py-2.5 flex items-center justify-between cursor-pointer hover:text-[#8C4A27] transition">
                  <span class="flex items-center gap-2.5"><span class="text-[#9E582C]">📍</span> Ramos Mejía</span>
                  <span class="w-7 h-7 rounded-full border border-[#DFD3C5] flex items-center justify-center text-xs text-[#8C4A27]">→</span>
                </li>
                <li onclick="selectZona('Quilmes')" class="py-2.5 flex items-center justify-between cursor-pointer hover:text-[#8C4A27] transition">
                  <span class="flex items-center gap-2.5"><span class="text-[#9E582C]">📍</span> Quilmes</span>
                  <span class="w-7 h-7 rounded-full border border-[#DFD3C5] flex items-center justify-center text-xs text-[#8C4A27]">→</span>
                </li>
              </ul>
            </div>

            <!-- Cobertura actual: 80 puntos de venta -->
            <div class="mt-4 bg-[#EFE6DC] rounded-xl p-3.5 flex items-center gap-3">
              <span class="text-lg text-[#9E582C]">📍</span>
              <div>
                <p id="cobertura-titulo" class="text-xs font-semibold text-[#231712]">Cobertura actual: 80 puntos de venta</p>
                <p id="cobertura-sub" class="text-xs text-[#5C493E]">Presencia en CABA y GBA.</p>
              </div>
            </div>
          </div>

        </div>

        <!-- Nuestras cadenas aliadas -->
        <div class="border-t border-[#DFD3C5] pt-8">
          <div class="w-8 h-[1.5px] bg-[#C58F63] mb-3"></div>
          <h2 class="font-serif-luma text-2xl sm:text-3xl font-semibold text-[#231712] mb-1">
            Nuestras cadenas aliadas
          </h2>
          <p class="text-sm text-[#5C493E] mb-6">
            Seleccionamos cadenas estratégicas para una cobertura inicial alineada con el perfil de nuestra marca.
          </p>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
            <!-- OPEN FARMA -->
            <div class="bg-[#FAF7F4] rounded-2xl p-5 border border-[#EAE0D5] flex items-center justify-between">
              <div class="flex items-center gap-4">
                <div class="w-11 h-11 rounded-xl bg-[#E6F7F4] flex items-center justify-center text-[#00A88F] font-bold text-xl">
                  +
                </div>
                <div>
                  <p class="font-bold text-lg tracking-tight text-[#00A88F]">openfarma</p>
                  <p class="text-xs text-[#5C493E]">40 puntos de venta seleccionados</p>
                </div>
              </div>
              <button onclick="showToast('OPEN FARMA: 40 puntos de venta seleccionados en CABA y GBA')" class="w-9 h-9 rounded-full border border-[#DFD3C5] text-[#8C4A27] flex items-center justify-center hover:bg-[#8C4A27] hover:text-white transition">
                →
              </button>
            </div>

            <!-- FARMAPLUS -->
            <div class="bg-[#FAF7F4] rounded-2xl p-5 border border-[#EAE0D5] flex items-center justify-between">
              <div class="flex items-center gap-4">
                <div class="w-11 h-11 rounded-xl bg-[#18499E] flex items-center justify-center text-[#65C130] font-bold text-2xl">
                  +
                </div>
                <div>
                  <p class="font-bold text-lg tracking-tight text-[#18499E]">FarmaPlus</p>
                  <p class="text-xs text-[#5C493E]">40 puntos de venta seleccionados</p>
                </div>
              </div>
              <button onclick="showToast('FARMAPLUS: 40 puntos de venta seleccionados en CABA y GBA')" class="w-9 h-9 rounded-full border border-[#DFD3C5] text-[#8C4A27] flex items-center justify-center hover:bg-[#8C4A27] hover:text-white transition">
                →
              </button>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- ===================================================================
         PÁGINA 5: EDUCACIÓN
         =================================================================== -->
    <section id="page-educacion" class="page-section">
      <!-- Bloque superior Educación -->
      <div id="slot-fondo-educacion" class="sunlight-overlay py-14 sm:py-20 border-b border-[#E5DBD0]">
        <div class="max-w-7xl mx-auto px-6 sm:px-12">
          <div class="max-w-xl mb-10">
            <span class="block text-[11px] font-semibold uppercase tracking-[0.16em] text-[#8C4A27] mb-2">
              EDUCACIÓN
            </span>
            <h1 class="font-serif-luma text-4xl sm:text-5xl lg:text-[56px] font-semibold text-[#231712] leading-[1.06] mb-3">
              Rutinas sencillas<br>y guiadas
            </h1>
            <p class="text-sm sm:text-[15px] text-[#5C493E] leading-relaxed">
              La clave está en mantener la piel bien hidratada, limpia y protegida con pasos claros.
            </p>
          </div>

          <!-- 3 Tarjetas: Base, Mañana, Noche -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="bg-[#FAF7F4]/95 backdrop-blur-sm rounded-2xl p-6 sm:p-7 border border-[#EAE0D5]">
              <div class="flex items-center justify-between mb-3">
                <span class="text-[11px] font-semibold uppercase tracking-[0.14em] text-[#8C4A27]">BASE</span>
                <svg class="w-10 h-5 text-[#A67549]" viewBox="0 0 60 30" fill="none">
                  <path d="M18 26C18 19.373 23.373 14 30 14C36.627 14 42 19.373 42 26" stroke="currentColor" stroke-width="1.5"/>
                  <path d="M24 26C24 22.686 26.686 20 30 20C33.314 20 36 22.686 36 26" stroke="currentColor" stroke-width="1.5"/>
                  <path d="M30 10V4M22 12L18 7M38 12L42 7" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
                  <path d="M2 26H58" stroke="currentColor" stroke-width="1.2"/>
                </svg>
              </div>
              <h2 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-2">
                Protección diaria
              </h2>
              <p class="text-sm text-[#5C493E] leading-relaxed">
                Aplicá protector solar todas las mañanas sobre la piel limpia y seca para mantener una defensa constante frente a la radiación.
              </p>
            </div>

            <div class="bg-[#FAF7F4]/95 backdrop-blur-sm rounded-2xl p-6 sm:p-7 border border-[#EAE0D5]">
              <div class="flex items-center justify-between mb-3">
                <span class="text-[11px] font-semibold uppercase tracking-[0.14em] text-[#8C4A27]">MAÑANA</span>
                <svg class="w-10 h-5 text-[#A67549]" viewBox="0 0 60 30" fill="none">
                  <path d="M18 26C18 19.373 23.373 14 30 14C36.627 14 42 19.373 42 26" stroke="currentColor" stroke-width="1.5"/>
                  <path d="M24 26C24 22.686 26.686 20 30 20C33.314 20 36 22.686 36 26" stroke="currentColor" stroke-width="1.5"/>
                  <path d="M30 10V4M22 12L18 7M38 12L42 7" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
                  <path d="M2 26H58" stroke="currentColor" stroke-width="1.2"/>
                </svg>
              </div>
              <h2 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-2">
                Reaplicación
              </h2>
              <p class="text-sm text-[#5C493E] leading-relaxed">
                Si estás al aire libre, renová la fotoprotección cada dos o tres horas y después del agua o la transpiración.
              </p>
            </div>

            <div class="bg-[#FAF7F4]/95 backdrop-blur-sm rounded-2xl p-6 sm:p-7 border border-[#EAE0D5]">
              <div class="flex items-center justify-between mb-3">
                <span class="text-[11px] font-semibold uppercase tracking-[0.14em] text-[#8C4A27]">NOCHE</span>
                <svg class="w-10 h-5 text-[#A67549]" viewBox="0 0 60 30" fill="none">
                  <path d="M18 26C18 19.373 23.373 14 30 14C36.627 14 42 19.373 42 26" stroke="currentColor" stroke-width="1.5"/>
                  <path d="M24 26C24 22.686 26.686 20 30 20C33.314 20 36 22.686 36 26" stroke="currentColor" stroke-width="1.5"/>
                  <path d="M30 10V4M22 12L18 7M38 12L42 7" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
                  <path d="M2 26H58" stroke="currentColor" stroke-width="1.2"/>
                </svg>
              </div>
              <h2 class="font-serif-luma text-2xl font-semibold text-[#231712] mb-2">
                Recuperación post-solar
              </h2>
              <p class="text-sm text-[#5C493E] leading-relaxed">
                Después de la exposición al sol, usá una loción post-solar para hidratar, calmar y ayudar a recuperar el confort de la piel.
              </p>
            </div>
          </div>
        </div>
      </div>

      <!-- Bloque inferior: GUÍA AVANZADA LUMA -->
      <div class="bg-[#F5EFE8] py-14 sm:py-16">
        <div class="max-w-7xl mx-auto px-6 sm:px-12">
          <div class="text-center max-w-2xl mx-auto mb-10">
            <span class="block text-[11px] font-semibold uppercase tracking-[0.16em] text-[#8C4A27] mb-1">
              GUÍA AVANZADA LUMA
            </span>
            <h2 class="font-serif-luma text-3xl sm:text-4xl font-semibold text-[#231712] mb-2">
              Entendiendo tu piel paso a paso
            </h2>
            <p class="text-sm text-[#5C493E]">
              Conceptos fundamentales para construir hábitos saludables de cuidado dermatológico.
            </p>
          </div>

          <!-- 4 tarjetas numeradas 01 a 04 -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-5 mb-8">
            <div class="bg-[#FAF7F4] rounded-2xl p-6 border border-[#EAE0D5] flex items-start gap-4">
              <span class="w-9 h-9 rounded-full bg-[#EFE6DC] text-[#5C493E] font-serif-luma text-base font-semibold flex items-center justify-center shrink-0">01</span>
              <div>
                <h3 class="font-serif-luma text-xl font-semibold text-[#231712] mb-1">Cantidad adecuada: ni poca ni excesiva</h3>
                <p class="text-xs sm:text-sm text-[#5C493E] leading-relaxed">
                  Para que el protector solar sea eficaz, aplicá una cantidad suficiente en rostro y cuello. Una cobertura pareja ayuda a evitar zonas desprotegidas y mejora el rendimiento del producto.
                </p>
              </div>
            </div>

            <div class="bg-[#FAF7F4] rounded-2xl p-6 border border-[#EAE0D5] flex items-start gap-4">
              <span class="w-9 h-9 rounded-full bg-[#EFE6DC] text-[#5C493E] font-serif-luma text-base font-semibold flex items-center justify-center shrink-0">02</span>
              <div>
                <h3 class="font-serif-luma text-xl font-semibold text-[#231712] mb-1">Protección diaria: más allá de la playa</h3>
                <p class="text-xs sm:text-sm text-[#5C493E] leading-relaxed">
                  La exposición solar también ocurre en la rutina urbana. Incorporar fotoprotección todos los días ayuda a prevenir el fotoenvejecimiento y a cuidar la piel frente a la radiación acumulada.
                </p>
              </div>
            </div>

            <div class="bg-[#FAF7F4] rounded-2xl p-6 border border-[#EAE0D5] flex items-start gap-4">
              <span class="w-9 h-9 rounded-full bg-[#EFE6DC] text-[#5C493E] font-serif-luma text-base font-semibold flex items-center justify-center shrink-0">03</span>
              <div>
                <h3 class="font-serif-luma text-xl font-semibold text-[#231712] mb-1">Zonas sensibles: no las olvides</h3>
                <p class="text-xs sm:text-sm text-[#5C493E] leading-relaxed">
                  Orejas, escote, cuello y manos suelen quedar fuera de la rutina, aunque reciben mucha exposición. Incluir estas áreas mejora la protección integral y reduce el riesgo de daño solar.
                </p>
              </div>
            </div>

            <div class="bg-[#FAF7F4] rounded-2xl p-6 border border-[#EAE0D5] flex items-start gap-4">
              <span class="w-9 h-9 rounded-full bg-[#EFE6DC] text-[#5C493E] font-serif-luma text-base font-semibold flex items-center justify-center shrink-0">04</span>
              <div>
                <h3 class="font-serif-luma text-xl font-semibold text-[#231712] mb-1">Después del sol: calma e hidratación</h3>
                <p class="text-xs sm:text-sm text-[#5C493E] leading-relaxed">
                  Luego de una jornada de exposición, la piel puede necesitar alivio y recuperación. Una loción post-solar ayuda a refrescar, hidratar y acompañar el restablecimiento del confort cutáneo.
                </p>
              </div>
            </div>
          </div>

          <!-- Banner Asistente Virtual LUMA -->
          <div class="bg-[#663E26] text-[#FAF7F4] rounded-2xl p-8 sm:p-10 text-center">
            <span class="block text-[11px] font-semibold uppercase tracking-[0.16em] text-[#D4A579] mb-2">
              ASISTENTE VIRTUAL LUMA
            </span>
            <h3 class="font-serif-luma text-3xl sm:text-4xl font-semibold mb-2">
              ¿Qué tipo de rutina necesita tu piel hoy?
            </h3>
            <p class="text-xs sm:text-sm text-[#EFE6DC]/85 mb-6">
              Respondé con una palabra para descubrir tu recomendación ideal:
            </p>
            <div class="flex flex-wrap items-center justify-center gap-3">
              <button onclick="selectRoutine('deshidratada')" class="bg-[#FAF7F4] text-[#2C1D16] hover:bg-[#EFE6DC] font-medium text-xs sm:text-sm px-6 py-2.5 rounded-full transition">
                Deshidratada
              </button>
              <button onclick="selectRoutine('sensible')" class="bg-[#FAF7F4] text-[#2C1D16] hover:bg-[#EFE6DC] font-medium text-xs sm:text-sm px-6 py-2.5 rounded-full transition">
                Sensible o roja
              </button>
              <button onclick="selectRoutine('urbana')" class="bg-[#FAF7F4] text-[#2C1D16] hover:bg-[#EFE6DC] font-medium text-xs sm:text-sm px-6 py-2.5 rounded-full transition">
                Urbana / expuesta
              </button>
            </div>
            <div id="routine-result" class="hidden mt-6 max-w-xl mx-auto bg-[#4E2E1B] border border-[#8C5A3C] rounded-xl p-4 text-sm text-[#FAF7F4]"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================
         PÁGINA 6: TU CARRITO (Inicia vacío)
         =================================================================== -->
    <section id="page-carrito" class="page-section sunlight-overlay py-12 sm:py-16">
      <div class="max-w-7xl mx-auto px-6 sm:px-12">
       
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-8">
          <div>
            <div class="flex items-center gap-3 mb-1">
              <span class="text-[11px] font-semibold uppercase tracking-[0.16em] text-[#8C4A27]">CARRITO</span>
              <span class="w-10 h-[1px] bg-[#C58F63]"></span>
            </div>
            <h1 class="font-serif-luma text-4xl sm:text-5xl font-semibold text-[#231712] mb-1">
              Tu carrito
            </h1>
            <p class="text-sm text-[#5C493E]">
              Revisá los productos seleccionados antes de finalizar tu compra.
            </p>
          </div>

          <div class="inline-flex items-center gap-2 bg-[#FAF7F4] border border-[#E5DBD0] px-4 py-2.5 rounded-full text-xs font-medium text-[#2C1D16] self-start sm:self-auto">
            <span>🛍️</span>
            <span id="cart-count-pill">0 productos agregados</span>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
         
          <!-- Lista de productos en el carrito -->
          <div id="cart-items-container" class="lg:col-span-8 space-y-4"></div>

          <!-- Resumen de compra -->
          <div class="lg:col-span-4 bg-[#FAF7F4] rounded-2xl p-6 sm:p-7 border border-[#EAE0D5]">
            <h2 class="font-serif-luma text-2xl sm:text-3xl font-semibold text-[#231712] mb-5">
              Resumen de compra
            </h2>

            <div class="space-y-3 text-sm border-b border-[#EAE0D5] pb-4 mb-4">
              <div class="flex justify-between text-[#5C493E]">
                <span id="summary-count">Productos (0)</span>
                <span id="summary-subtotal" class="font-semibold text-[#231712]">$0,00</span>
              </div>
              <div class="flex justify-between text-[#5C493E]">
                <span>Envío</span>
                <span>A calcular</span>
              </div>
            </div>

            <div class="flex items-baseline justify-between mb-6">
              <span class="font-serif-luma text-xl font-semibold text-[#231712]">Total</span>
              <span id="summary-total" class="font-serif-luma text-2xl sm:text-3xl font-semibold text-[#231712]">$0,00</span>
            </div>

            <button onclick="checkout()" class="w-full bg-[#7C4121] hover:bg-[#663419] text-white font-medium text-sm py-3 rounded-xl transition mb-3">
              Iniciar compra
            </button>

            <button onclick="navigateTo('productos')" class="w-full text-center text-xs font-medium text-[#8C4A27] underline underline-offset-4 hover:opacity-80 py-1.5">
              Seguir comprando →
            </button>

            <div class="mt-5 pt-4 border-t border-[#EAE0D5] flex items-start gap-2.5 text-[11px] text-[#5C493E]">
              <span>🔒</span>
              <span>Tus datos se procesan de forma segura.<br>Pago seguro y confiable.</span>
            </div>
          </div>

        </div>

      </div>
    </section>

  </main>

  <!-- =====================================================================
       FOOTER (Teléfono con "+" adelante)
       ===================================================================== -->
  <footer class="w-full bg-[#EFE6DC] border-t border-[#DFD3C5] py-7">
    <div class="max-w-7xl mx-auto px-6 sm:px-12 grid grid-cols-1 sm:grid-cols-3 gap-6 text-xs sm:text-sm">
      <div>
        <img id="footer-logo" src="https://lh3.googleusercontent.com/d/1BBIlb7JBEgjvfLYJczUf5eYKp4DIo2g9=w1200" alt="LUMA" class="h-8 w-auto object-contain mix-blend-multiply mb-1">
        <p id="footer-col-1" class="text-[#5C493E] text-xs mt-0.5">Skincare para una rutina clara y confiable.</p>
      </div>
      <div>
        <p class="font-serif-luma font-bold text-base text-[#231712]">Teléfono</p>
        <p id="footer-col-2" class="text-[#5C493E] text-xs mt-0.5">+11 5473 2987</p>
      </div>
      <div class="sm:text-right">
        <p class="font-serif-luma font-bold text-base text-[#231712]">Contacto</p>
        <p class="text-[#5C493E] text-xs mt-0.5">info@luma.com</p>
      </div>
    </div>
  </footer>

  <!-- Modal detalle producto ("Ver más fotos") -->
  <div id="product-modal" class="fixed inset-0 z-50 hidden bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-[#FAF7F4] max-w-lg w-full rounded-2xl p-6 border border-[#EAE0D5] shadow-xl">
      <div class="flex items-center justify-between mb-4">
        <span id="modal-tag" class="bg-[#EFE6DC] text-[#78533B] text-xs font-semibold px-3 py-1 rounded-full"></span>
        <button onclick="closeProductModal()" class="text-[#5C493E] hover:text-[#231712] text-lg font-bold">✕</button>
      </div>
      <div id="modal-photo" class="luma-photo-slot w-full aspect-[4/3] rounded-xl mb-4 border border-[#E5DBD0] flex items-center justify-center">
        <span class="text-xs text-[#7D6658]">Vista de producto LUMA</span>
      </div>
      <h3 id="modal-title" class="font-serif-luma text-2xl font-semibold text-[#231712] mb-1"></h3>
      <p id="modal-desc" class="text-sm text-[#5C493E] mb-4"></p>
      <div class="flex items-center justify-between">
        <span id="modal-price" class="font-serif-luma text-2xl font-semibold text-[#8C4A27]"></span>
        <button id="modal-add-btn" class="bg-[#7C4121] hover:bg-[#663419] text-white text-sm font-medium px-5 py-2.5 rounded-xl transition">
          Agregar al carrito
        </button>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       LÓGICA JAVASCRIPT (NAVEGACIÓN, IMÁGENES, CARRITO, INTERACCIÓN)
       ===================================================================== -->
  <script>
    const PRODUCTS = {
      recover: {
        id: 'recover',
        tag: 'POST SOLAR',
        name: 'Ampollas Recover after sun',
        shortDesc: 'Kit de 6 ampollas de loción post solar reparadora de 20 ml.',
        fullDesc: 'Kit de 6 ampollas de loción post solar reparadora e hidratante.',
        content: '20 ml c/u',
        qtyText: '6 ampollas',
        material: 'Plástico reciclable',
        price: 35907.30,
        imageKey: 'cajaNaranja',
        slotLabel: 'Foto caja naranja (Recover after sun)'
      },
      face: {
        id: 'face',
        tag: 'FACE PROTECTION',
        name: 'Ampollas Face protection',
        shortDesc: 'Kit de 6 ampollas de protector solar facial FPS 50 de 5 ml.',
        fullDesc: 'Kit de 6 ampollas de protector solar facial FPS 50.',
        content: '5 ml c/u',
        qtyText: '6 ampollas',
        material: 'Plástico reciclable',
        price: 49183.16,
        imageKey: 'cajaRosa',
        slotLabel: 'Foto caja rosa (Face protection FPS 50)'
      },
      body: {
        id: 'body',
        tag: 'BODY PROTECTION',
        name: 'Ampollas Body protection',
        shortDesc: 'Kit de 6 ampollas de protector solar corporal FPS 30 de 20 ml.',
        fullDesc: 'Kit de 6 ampollas de protector solar corporal FPS 30.',
        content: '20 ml c/u',
        qtyText: '6 ampollas',
        material: 'Plástico reciclable',
        price: 52232.29,
        imageKey: 'cajaDorada',
        slotLabel: 'Foto caja dorada (Body protection FPS 30)'
      }
    };

    // Estado inicial del carrito VACÍO al ingresar a la web
    let cart = [];

    function formatARS(num) {
      return '$' + num.toLocaleString('es-AR', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    }

    // Aplica imágenes en alta definición en cada contenedor
    function applyUserImages() {
      const headerLogo = document.getElementById('header-logo');
      const footerLogo = document.getElementById('footer-logo');
      if (headerLogo && LUMA_IMAGES.logo) headerLogo.src = LUMA_IMAGES.logo;
      if (footerLogo && LUMA_IMAGES.logo) footerLogo.src = LUMA_IMAGES.logo;

      const mapping = [
        { id: 'slot-inicio-naranja', key: 'cajaNaranja', alt: 'Ampollas Recover after sun' },
        { id: 'slot-inicio-rosa', key: 'cajaRosa', alt: 'Ampollas Face protection FPS 50' },
        { id: 'slot-inicio-dorada', key: 'cajaDorada', alt: 'Ampollas Body protection FPS 30' },
        { id: 'slot-prod-naranja', key: 'cajaNaranja', alt: 'Ampollas Recover after sun' },
        { id: 'slot-prod-rosa', key: 'cajaRosa', alt: 'Ampollas Face protection FPS 50' },
        { id: 'slot-prod-dorada', key: 'cajaDorada', alt: 'Ampollas Body protection FPS 30' },
        { id: 'slot-quienes-somos', key: 'quienesSomos', alt: 'Persona guardando ampolla LUMA en el bolso' }
      ];

      mapping.forEach(item => {
        const el = document.getElementById(item.id);
        const url = LUMA_IMAGES[item.key];
        if (el && url && url.trim() !== '') {
          el.style.backgroundImage = 'none';
          el.innerHTML = `<img src="${url.trim()}" alt="${item.alt}" loading="eager" decoding="async">`;
        }
      });
    }

    function navigateTo(pageId) {
      document.querySelectorAll('.page-section').forEach(sec => sec.classList.remove('active'));
      const target = document.getElementById('page-' + pageId);
      if (target) target.classList.add('active');

      document.querySelectorAll('.nav-link').forEach(link => {
        link.classList.toggle('active', link.dataset.nav === pageId);
      });

      const f1 = document.getElementById('footer-col-1');
      const f2 = document.getElementById('footer-col-2');
      f1.textContent = pageId === 'donde-encontrarnos'
        ? 'Bienestar para una rutina clara y confiable.'
        : 'Skincare para una rutina clara y confiable.';
      f2.textContent = '+11 5473 2987';

      if (pageId === 'carrito') renderCart();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function toggleMobileMenu() {
      document.getElementById('mobile-menu').classList.toggle('hidden');
    }

    function showToast(msg) {
      const toast = document.getElementById('toast');
      document.getElementById('toast-message').textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => toast.classList.add('hidden'), 3000);
    }

    function updateCartBadges() {
      const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
      ['cart-badge', 'cart-badge-mobile'].forEach(id => {
        const badge = document.getElementById(id);
        if (!badge) return;
        badge.textContent = totalItems;
        badge.classList.toggle('hidden', totalItems === 0);
      });
    }

    function addToCart(productId) {
      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.quantity += 1;
      } else {
        cart.push({ id: productId, quantity: 1 });
      }
      updateCartBadges();
      renderCart();
      showToast(`Agregaste "${PRODUCTS[productId].name}" al carrito`);
    }

    function updateQty(productId, delta) {
      const idx = cart.findIndex(item => item.id === productId);
      if (idx === -1) return;
      cart[idx].quantity += delta;
      if (cart[idx].quantity <= 0) {
        cart.splice(idx, 1);
      }
      updateCartBadges();
      renderCart();
    }

    function removeFromCart(productId) {
      cart = cart.filter(item => item.id !== productId);
      updateCartBadges();
      renderCart();
    }

    function renderCart() {
      const container = document.getElementById('cart-items-container');
      const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
      const totalPrice = cart.reduce((sum, item) => sum + PRODUCTS[item.id].price * item.quantity, 0);

      document.getElementById('cart-count-pill').textContent =
        totalItems === 1 ? '1 producto agregado' : `${totalItems} productos agregados`;
      document.getElementById('summary-count').textContent = `Productos (${totalItems})`;
      document.getElementById('summary-subtotal').textContent = formatARS(totalPrice);
      document.getElementById('summary-total').textContent = formatARS(totalPrice);

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="bg-[#FAF7F4] rounded-2xl p-10 border border-[#EAE0D5] text-center">
            <p class="font-serif-luma text-2xl text-[#231712] mb-2">Tu carrito está vacío</p>
            <p class="text-sm text-[#5C493E] mb-5">Explorá nuestras ampollas monodosis para sumar a tu rutina diaria.</p>
            <button onclick="navigateTo('productos')" class="bg-[#7C4121] hover:bg-[#663419] text-white text-sm font-medium px-6 py-2.5 rounded-xl transition">
              Ver productos
            </button>
          </div>`;
        return;
      }

      container.innerHTML = cart.map(item => {
        const p = PRODUCTS[item.id];
        const imgUrl = LUMA_IMAGES[p.imageKey];
        const slotContent = imgUrl && imgUrl.trim() !== ''
          ? `<img src="${imgUrl.trim()}" alt="${p.name}" loading="eager" decoding="async">`
          : `<span class="text-xs text-[#7D6658] px-3 text-center">${p.slotLabel}</span>`;

        return `
          <div class="bg-[#FAF7F4] rounded-2xl p-5 border border-[#EAE0D5] flex flex-col sm:flex-row gap-5">
            <div class="luma-photo-slot w-full sm:w-52 aspect-[4/3] rounded-xl shrink-0 border border-[#E5DBD0] flex items-center justify-center">
              ${slotContent}
            </div>
            <div class="flex-1 flex flex-col justify-between">
              <div>
                <span class="inline-block bg-[#EFE6DC] text-[#78533B] text-[10px] font-semibold uppercase tracking-wider px-2.5 py-1 rounded-full mb-2">
                  ${p.tag}
                </span>
                <h3 class="font-serif-luma text-2xl font-semibold text-[#231712]">${p.name}</h3>
                <p class="text-xs sm:text-sm text-[#5C493E] mb-3">${p.fullDesc}</p>
                <div class="grid grid-cols-3 gap-2 py-2.5 border-y border-[#EAE0D5] text-[11px] text-[#5C493E] mb-4">
                  <span>Contenido:<br><strong class="text-[#231712]">${p.content}</strong></span>
                  <span>Cantidad:<br><strong class="text-[#231712]">${p.qtyText}</strong></span>
                  <span>Material:<br><strong class="text-[#231712]">${p.material}</strong></span>
                </div>
              </div>

              <div class="flex flex-wrap items-end justify-between gap-4">
                <div>
                  <span class="block text-[11px] text-[#5C493E]">Precio unitario</span>
                  <span class="font-serif-luma text-xl font-semibold text-[#8C4A27]">${formatARS(p.price)}</span>
                </div>

                <div>
                  <span class="block text-[11px] text-[#5C493E] text-center mb-1">Cantidad</span>
                  <div class="inline-flex items-center bg-[#EFE6DC] rounded-full px-2 py-1 gap-3 text-sm">
                    <button onclick="updateQty('${p.id}', -1)" class="w-6 h-6 flex items-center justify-center text-[#5C493E] hover:text-[#231712]">−</button>
                    <span class="font-semibold text-[#231712] min-w-[16px] text-center">${item.quantity}</span>
                    <button onclick="updateQty('${p.id}', 1)" class="w-6 h-6 flex items-center justify-center text-[#5C493E] hover:text-[#231712]">+</button>
                  </div>
                </div>

                <div class="text-right">
                  <span class="block text-[11px] text-[#5C493E]">Subtotal</span>
                  <span class="font-serif-luma text-xl font-semibold text-[#8C4A27]">${formatARS(p.price * item.quantity)}</span>
                </div>
              </div>

              <div class="mt-3">
                <button onclick="removeFromCart('${p.id}')" class="text-xs text-[#8C4A27] underline underline-offset-4 hover:opacity-80">
                  🗑 Eliminar
                </button>
              </div>
            </div>
          </div>`;
      }).join('');
    }

    function checkout() {
      if (cart.length === 0) {
        showToast('Agregá al menos un producto para iniciar la compra');
        return;
      }
      showToast('Iniciando proceso de compra segura LUMA...');
    }

    function selectZona(zona) {
      document.getElementById('cobertura-titulo').textContent = `Zona seleccionada: ${zona}`;
      document.getElementById('cobertura-sub').textContent = `Disponible en puntos seleccionados de OPEN FARMA y FARMAPLUS (${zona}).`;
    }

    function selectRoutine(tipo) {
      const box = document.getElementById('routine-result');
      const textos = {
        deshidratada: 'Recomendación LUMA: Combiná Ampollas Face protection FPS 50 durante el día y Ampollas Recover after sun por la noche para restaurar la hidratación.',
        sensible: 'Recomendación LUMA: Aplicá Ampollas Face protection FPS 50 cada 2 horas y calmá la piel al finalizar el día con Ampollas Recover after sun.',
        urbana: 'Recomendación LUMA: Llevá tus Ampollas Face protection FPS 50 (5 ml) en el bolso para reaplicar fácilmente en tu rutina diaria.'
      };
      box.textContent = textos[tipo];
      box.classList.remove('hidden');
    }

    function openProductModal(productId) {
      const p = PRODUCTS[productId];
      document.getElementById('modal-tag').textContent = p.tag;
      document.getElementById('modal-title').textContent = p.name;
      document.getElementById('modal-desc').textContent = p.fullDesc;
      document.getElementById('modal-price').textContent = formatARS(p.price);

      const photoEl = document.getElementById('modal-photo');
      const url = LUMA_IMAGES[p.imageKey];
      if (url && url.trim() !== '') {
        photoEl.style.backgroundImage = 'none';
        photoEl.innerHTML = `<img src="${url.trim()}" alt="${p.name}" loading="eager" decoding="async">`;
      } else {
        photoEl.style.backgroundImage = '';
        photoEl.innerHTML = `<span class="text-xs text-[#7D6658]">${p.slotLabel}</span>`;
      }

      document.getElementById('modal-add-btn').onclick = () => {
        addToCart(productId);
        closeProductModal();
      };
      document.getElementById('product-modal').classList.remove('hidden');
    }

    function closeProductModal() {
      document.getElementById('product-modal').classList.add('hidden');
    }

    window.addEventListener('DOMContentLoaded', () => {
      applyUserImages();
      updateCartBadges();
      renderCart();
    });
  </script>
</body>
</html>
