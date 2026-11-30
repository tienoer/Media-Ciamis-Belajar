<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="MCB (Media Ciamis Belajar) - Dari Guru Ciamis, Untuk Pendidikan Ciamis. Portal Media Pembelajaran Digital dan Game Edukasi Guru Kabupaten Ciamis." />
  <title>MCB — Media Ciamis Belajar | Portal Media Pembelajaran Guru Ciamis</title>

  <!-- Google Fonts: Inter & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest/dist/umd/lucide.min.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'Inter', 'sans-serif'],
          },
          colors: {
            mcbBlue: {
              50: '#eff6ff',
              100: '#dbeafe',
              500: '#2563eb',
              600: '#1d4ed8',
              700: '#1e40af',
              800: '#1e3a8a',
              900: '#172554',
            },
            mcbGreen: {
              50: '#f0fdf4',
              100: '#dcfce7',
              500: '#16a34a',
              600: '#15803d',
              700: '#166534',
            },
            mcbYellow: {
              50: '#fefce8',
              100: '#fef9c3',
              400: '#facc15',
              500: '#eab308',
              600: '#ca8a04',
            }
          }
        }
      }
    };
  </script>

  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
      overflow-x: hidden;
    }

    h1, h2, h3, h4, .font-display {
      font-family: 'Plus Jakarta Sans', 'Inter', sans-serif;
    }

    /* Custom subtle pattern for educational vibe */
    .edu-pattern {
      background-image: radial-gradient(#bfdbfe 1px, transparent 1px), radial-gradient(#bbf7d0 1px, transparent 1px);
      background-size: 28px 28px;
      background-position: 0 0, 14px 14px;
    }

    /* Smooth card hover */
    .game-card {
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.2s ease, border-color 0.2s ease;
    }
    .game-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 14px 28px -8px rgba(30, 58, 138, 0.14), 0 4px 10px -4px rgba(22, 163, 74, 0.08);
      border-color: #93c5fd;
    }

    /* Hide scrollbar on horizontal filter pills */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-slate-50 text-slate-900">

  <!-- =========================================================
       TOP NAVBAR & MOBILE DRAWER
       ========================================================= -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 sm:h-[72px] gap-2">
        <!-- Brand Logo MCB -->
        <button onclick="navigateTo('beranda')" class="flex items-center gap-2.5 text-left group focus:outline-none">
          <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-blue-700 via-blue-600 to-green-600 p-0.5 shadow-sm flex items-center justify-center overflow-hidden shrink-0">
            <img
              src="1001937816.png"
              alt="Logo MCB Media Ciamis Belajar"
              class="w-full h-full object-contain bg-white rounded-[10px] p-0.5"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="hidden w-full h-full bg-white rounded-[10px] items-center justify-center font-extrabold text-blue-700 text-xs">MCB</div>
          </div>
          <div class="leading-tight">
            <div class="flex items-center gap-1.5">
              <span class="font-display font-extrabold text-lg sm:text-xl tracking-tight text-blue-800 group-hover:text-blue-600 transition">MCB</span>
              <span class="hidden sm:inline-block text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-green-100 text-green-700 border border-green-200">Ciamis</span>
            </div>
            <p class="text-[11px] sm:text-xs font-medium text-slate-500 truncate max-w-[165px] sm:max-w-none">Media Ciamis Belajar</p>
          </div>
        </button>

        <!-- Desktop Navigation -->
        <nav class="hidden lg:flex items-center gap-1">
          <button data-nav="beranda" onclick="navigateTo('beranda')" class="nav-link px-3 py-2 rounded-lg text-sm font-semibold text-slate-700 hover:text-blue-700 hover:bg-blue-50 transition">Beranda</button>
          <button data-nav="jelajah" onclick="navigateTo('jelajah')" class="nav-link px-3 py-2 rounded-lg text-sm font-semibold text-slate-700 hover:text-blue-700 hover:bg-blue-50 transition">Jelajah Game</button>
          <button data-nav="buat-game" onclick="navigateTo('buat-game')" class="nav-link px-3 py-2 rounded-lg text-sm font-semibold text-slate-700 hover:text-blue-700 hover:bg-blue-50 transition">Buat Game</button>
          <button data-nav="mabar" onclick="navigateTo('mabar')" class="nav-link px-3 py-2 rounded-lg text-sm font-semibold text-slate-700 hover:text-blue-700 hover:bg-blue-50 transition flex items-center gap-1">
            <span>Mabar Yuk</span>
            <span class="w-2 h-2 rounded-full bg-amber-400 inline-block"></span>
          </button>
          <button data-nav="galeri" onclick="navigateTo('galeri')" class="nav-link px-3 py-2 rounded-lg text-sm font-semibold text-slate-700 hover:text-blue-700 hover:bg-blue-50 transition">Galeri Karya</button>
          <button data-nav="web-belajar" onclick="navigateTo('web-belajar')" class="nav-link px-3 py-2 rounded-lg text-sm font-semibold text-slate-700 hover:text-blue-700 hover:bg-blue-50 transition">Web Belajar</button>
          <button data-nav="komunitas" onclick="navigateTo('komunitas')" class="nav-link px-3 py-2 rounded-lg text-sm font-semibold text-slate-700 hover:text-blue-700 hover:bg-blue-50 transition">Komunitas</button>
        </nav>

        <!-- Right Action Buttons -->
        <div class="flex items-center gap-2">
          <button data-nav="ruang-guru" onclick="navigateTo('ruang-guru')" class="nav-link hidden sm:inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-sm font-semibold bg-blue-50 text-blue-700 hover:bg-blue-100 border border-blue-200 transition">
            <i data-lucide="graduation-cap" class="w-4 h-4"></i>
            <span>Ruang Guru</span>
          </button>

          <button data-nav="admin" onclick="navigateTo('admin')" class="nav-link hidden md:inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition" title="Dashboard Administrator">
            <i data-lucide="shield-check" class="w-4 h-4 text-green-600"></i>
            <span>Admin</span>
          </button>

          <button onclick="openAuthOrCreateModal()" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-sm font-bold bg-gradient-to-r from-green-600 to-emerald-600 hover:from-green-700 hover:to-emerald-700 text-white shadow-sm transition active:scale-[0.98]">
            <i data-lucide="plus-circle" class="w-4 h-4 text-amber-300"></i>
            <span class="hidden sm:inline">Kirim Karya</span>
            <span class="sm:hidden">Kirim</span>
          </button>

          <!-- Mobile Menu Button -->
          <button id="mobileMenuBtn" onclick="toggleMobileMenu()" class="lg:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 border border-slate-200" aria-label="Buka Menu">
            <i data-lucide="menu" class="w-5 h-5"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Dropdown Drawer -->
    <div id="mobileMenu" class="hidden lg:hidden bg-white border-t border-slate-200 px-4 py-3 space-y-1 shadow-lg">
      <button onclick="navigateTo('beranda'); toggleMobileMenu();" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-slate-700 hover:bg-blue-50 hover:text-blue-700">
        <i data-lucide="home" class="w-4 h-4"></i> Beranda
      </button>
      <button onclick="navigateTo('jelajah'); toggleMobileMenu();" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-slate-700 hover:bg-blue-50 hover:text-blue-700">
        <i data-lucide="gamepad-2" class="w-4 h-4"></i> Jelajah Game Edukasi
      </button>
      <button onclick="navigateTo('buat-game'); toggleMobileMenu();" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-slate-700 hover:bg-blue-50 hover:text-blue-700">
        <i data-lucide="wand-2" class="w-4 h-4"></i> Buat Game / Soal
      </button>
      <button onclick="navigateTo('mabar'); toggleMobileMenu();" class="w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-sm font-semibold text-slate-700 hover:bg-amber-50 hover:text-amber-800">
        <span class="flex items-center gap-3"><i data-lucide="users" class="w-4 h-4"></i> Mabar Yuk (Multiplayer)</span>
        <span class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-amber-100 text-amber-700">SERU</span>
      </button>
      <button onclick="navigateTo('galeri'); toggleMobileMenu();" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-slate-700 hover:bg-blue-50 hover:text-blue-700">
        <i data-lucide="layout-grid" class="w-4 h-4"></i> Galeri Karya Guru Ciamis
      </button>
      <button onclick="navigateTo('web-belajar'); toggleMobileMenu();" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-slate-700 hover:bg-blue-50 hover:text-blue-700">
        <i data-lucide="globe" class="w-4 h-4"></i> Direktori Web Belajar
      </button>
      <button onclick="navigateTo('komunitas'); toggleMobileMenu();" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold text-slate-700 hover:bg-blue-50 hover:text-blue-700">
        <i data-lucide="message-circle-heart" class="w-4 h-4"></i> Komunitas & Ulasan
      </button>
      <div class="pt-2 mt-2 border-t border-slate-100 grid grid-cols-2 gap-2">
        <button onclick="navigateTo('ruang-guru'); toggleMobileMenu();" class="flex items-center justify-center gap-2 px-3 py-2.5 rounded-xl text-sm font-bold bg-blue-50 text-blue-700 border border-blue-200">
          <i data-lucide="graduation-cap" class="w-4 h-4"></i> Ruang Guru
        </button>
        <button onclick="navigateTo('admin'); toggleMobileMenu();" class="flex items-center justify-center gap-2 px-3 py-2.5 rounded-xl text-sm font-bold bg-slate-100 text-slate-800 border border-slate-200">
          <i data-lucide="shield-check" class="w-4 h-4 text-green-600"></i> Admin MCB
        </button>
      </div>
    </div>
  </header>

  <!-- =========================================================
       TOAST / MESSAGE BANNER (NO BROWSER ALERT)
       ========================================================= -->
  <div id="toastContainer" class="fixed bottom-5 right-4 left-4 sm:left-auto z-50 flex flex-col gap-2 max-w-sm pointer-events-none"></div>

  <!-- =========================================================
       MAIN DYNAMIC PAGE CONTAINER
       ========================================================= -->
  <main class="flex-1">

    <!-- =======================================================
         1. HALAMAN BERANDA
         ======================================================= -->
    <section id="page-beranda" class="page-section">
      <!-- Hero Banner -->
      <div class="relative overflow-hidden bg-gradient-to-br from-blue-900 via-blue-800 to-green-800 text-white edu-pattern">
        <div class="absolute inset-0 bg-gradient-to-t from-blue-950/75 via-blue-900/50 to-transparent"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 sm:py-14 lg:py-16">
          <div class="grid lg:grid-cols-12 gap-8 items-center">
            <!-- Left Hero Copy -->
            <div class="lg:col-span-7 space-y-5 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/15 backdrop-blur border border-white/25 text-xs sm:text-sm font-semibold text-amber-300">
                <i data-lucide="sparkles" class="w-4 h-4"></i>
                <span>Dari Guru Ciamis, Untuk Pendidikan Ciamis.</span>
              </div>

              <h1 class="font-display text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight leading-tight">
                SELAMAT DATANG DI <span class="text-amber-300">MCB</span>
              </h1>

              <p class="text-base sm:text-lg text-blue-100 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                Ruang Berbagi Game dan Media Pembelajaran Digital Guru Kabupaten Ciamis. Mainkan langsung di HP Android tanpa instal aplikasi, atau bagikan inovasi pembelajaran terbaikmu.
              </p>

              <!-- Search Bar -->
              <form onsubmit="handleHeroSearch(event)" class="max-w-2xl mx-auto lg:mx-0 pt-1">
                <div class="flex flex-col sm:flex-row gap-2 bg-white p-1.5 rounded-2xl shadow-xl">
                  <div class="relative flex-1 flex items-center">
                    <i data-lucide="search" class="w-5 h-5 text-slate-400 ml-3 shrink-0"></i>
                    <input
                      id="heroSearchInput"
                      type="text"
                      placeholder="Cari game Matematika, IPAS, Bahasa Sunda, Kelas 4..."
                      class="w-full px-3 py-2.5 text-slate-800 placeholder-slate-400 text-sm sm:text-base focus:outline-none bg-transparent"
                    />
                  </div>
                  <button type="submit" class="px-5 py-2.5 rounded-xl bg-blue-700 hover:bg-blue-800 text-white font-bold text-sm sm:text-base transition flex items-center justify-center gap-2 shrink-0">
                    <span>Cari Media</span>
                    <i data-lucide="arrow-right" class="w-4 h-4"></i>
                  </button>
                </div>
              </form>

              <!-- Primary CTA Buttons -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-3 pt-1">
                <button onclick="navigateTo('jelajah')" class="px-5 py-3 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-sm sm:text-base shadow-lg shadow-amber-500/20 transition flex items-center gap-2 active:scale-[0.98]">
                  <i data-lucide="play-circle" class="w-5 h-5"></i>
                  <span>Jelajahi Game</span>
                </button>
                <button onclick="navigateTo('ruang-guru')" class="px-5 py-3 rounded-xl bg-white/15 hover:bg-white/25 backdrop-blur border border-white/30 text-white font-bold text-sm sm:text-base transition flex items-center gap-2">
                  <i data-lucide="graduation-cap" class="w-5 h-5 text-amber-300"></i>
                  <span>Ruang Guru</span>
                </button>
                <button onclick="openAuthOrCreateModal()" class="px-5 py-3 rounded-xl bg-green-600 hover:bg-green-500 text-white font-bold text-sm sm:text-base shadow-lg shadow-green-900/30 transition flex items-center gap-2">
                  <i data-lucide="upload-cloud" class="w-5 h-5 text-amber-200"></i>
                  <span>Kirim Karya</span>
                </button>
              </div>
            </div>

            <!-- Right Visual Showcase with MCB Logo & Edu Illustration -->
            <div class="lg:col-span-5">
              <div class="bg-white/95 text-slate-900 rounded-3xl p-5 sm:p-6 shadow-2xl border-4 border-amber-300/80 max-w-md mx-auto">
                <div class="flex items-center justify-between mb-3">
                  <span class="inline-flex items-center gap-1.5 text-xs font-bold px-2.5 py-1 rounded-full bg-blue-100 text-blue-800">
                    <i data-lucide="map-pin" class="w-3.5 h-3.5 text-green-600"></i> Kab. Ciamis, Jawa Barat
                  </span>
                  <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-amber-100 text-amber-800">Siap HP Android</span>
                </div>

                <div class="bg-gradient-to-b from-blue-50 to-green-50 rounded-2xl p-4 flex flex-col items-center justify-center border border-blue-100">
                  <img
                    src="1001937816.png"
                    alt="Logo Resmi MCB Media Ciamis Belajar"
                    class="w-44 sm:w-52 h-auto object-contain drop-shadow-md"
                    onerror="this.outerHTML='<div class=\'py-8 text-center font-display font-extrabold text-2xl text-blue-800\'>MEDIA CIAMIS BELAJAR (MCB)</div>'"
                  />
                  <p class="mt-2 text-xs font-semibold text-slate-600 text-center">
                    Portal Kolaborasi Digital Guru PAUD, SD/MI, SMP/MTs & SMA/SMK/MA
                  </p>
                </div>

                <!-- Quick Featured Game Launcher -->
                <div id="heroFeaturedGameBox" class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-3">
                  <!-- Filled dynamically -->
                </div>
              </div>
            </div>
          </div>

          <!-- Stats Bar -->
          <div id="homeStatsGrid" class="mt-10 grid grid-cols-1 sm:grid-cols-3 gap-4">
            <!-- Filled dynamically -->
          </div>
        </div>
      </div>

      <!-- Pengumuman Terbaru dari Admin / Komunitas -->
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 -mt-5 relative z-10">
        <div id="announcementStrip" class="bg-amber-50 border border-amber-300 rounded-2xl px-4 py-3 shadow-sm flex flex-col sm:flex-row items-start sm:items-center justify-between gap-2">
          <!-- Filled dynamically -->
        </div>
      </div>

      <!-- Main Beranda Content -->
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 space-y-12">

        <!-- 1. Game Terbaru -->
        <div>
          <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
            <div>
              <span class="text-xs font-extrabold uppercase tracking-wider text-green-600">Update Segar</span>
              <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900">Game Terbaru</h2>
            </div>
            <button onclick="navigateTo('jelajah')" class="inline-flex items-center gap-1.5 text-sm font-bold text-blue-700 hover:text-blue-900 bg-blue-50 hover:bg-blue-100 px-3.5 py-2 rounded-xl transition">
              <span>Lihat Semua</span>
              <i data-lucide="chevron-right" class="w-4 h-4"></i>
            </button>
          </div>
          <div id="berandaGameTerbaru" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
        </div>

        <!-- 2. Game Paling Populer -->
        <div>
          <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
            <div>
              <span class="text-xs font-extrabold uppercase tracking-wider text-amber-600">Favorit Siswa & Guru</span>
              <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900">Game Paling Populer</h2>
            </div>
            <button onclick="navigateTo('mabar')" class="inline-flex items-center gap-1.5 text-sm font-bold text-amber-800 hover:text-amber-950 bg-amber-100 hover:bg-amber-200 px-3.5 py-2 rounded-xl transition">
              <i data-lucide="users" class="w-4 h-4"></i>
              <span>Main Bareng (Mabar Yuk)</span>
            </button>
          </div>
          <div id="berandaGamePopuler" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
        </div>

        <!-- 3. Media Pembelajaran Pilihan -->
        <div class="bg-gradient-to-br from-blue-50 via-white to-green-50 border border-blue-100 rounded-3xl p-5 sm:p-8">
          <div class="flex flex-wrap items-center justify-between gap-3 mb-6">
            <div>
              <span class="inline-flex items-center gap-1 text-xs font-extrabold uppercase tracking-wider text-blue-700">
                <i data-lucide="award" class="w-3.5 h-3.5 text-amber-500"></i> Kurasi Tim MCB
              </span>
              <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 mt-0.5">Media Pembelajaran Pilihan</h2>
              <p class="text-sm text-slate-600 mt-1">Rekomendasi media interaktif, simulasi, dan LKPD digital pilihan untuk kelas.</p>
            </div>
            <button onclick="navigateTo('galeri')" class="inline-flex items-center gap-1.5 text-sm font-bold text-white bg-blue-700 hover:bg-blue-800 px-4 py-2.5 rounded-xl transition">
              <span>Galeri Karya Guru</span>
              <i data-lucide="arrow-up-right" class="w-4 h-4"></i>
            </button>
          </div>
          <div id="berandaMediaPilihan" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>
        </div>

        <!-- 4. Karya Guru Kabupaten Ciamis -->
        <div>
          <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
            <div>
              <span class="text-xs font-extrabold uppercase tracking-wider text-blue-600">Inovasi Lokal Ciamis</span>
              <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900">Karya Guru Kabupaten Ciamis</h2>
            </div>
            <button onclick="navigateTo('galeri')" class="inline-flex items-center gap-1.5 text-sm font-bold text-green-700 hover:text-green-900 bg-green-50 hover:bg-green-100 px-3.5 py-2 rounded-xl transition">
              <span>Buka Galeri Lengkap</span>
              <i data-lucide="chevron-right" class="w-4 h-4"></i>
            </button>
          </div>
          <div id="berandaKaryaGuru" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
        </div>

      </div>
    </section>

    <!-- =======================================================
         2. HALAMAN JELAJAH GAME EDUKASI (KATEGORI & FILTER)
         ======================================================= -->
    <section id="page-jelajah" class="page-section hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
          <div>
            <span class="text-xs font-extrabold uppercase tracking-wider text-blue-600">Pencarian & Filter Cerdas</span>
            <h1 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900">Jelajah Game Edukasi MCB</h1>
            <p class="text-sm text-slate-600 mt-1">Saring berdasarkan jenjang, kelas & fase SD, mata pelajaran, dan jenis permainan.</p>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="resetGameFilters()" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-slate-200 hover:bg-slate-300 text-slate-800 transition flex items-center gap-1.5">
              <i data-lucide="rotate-ccw" class="w-4 h-4"></i> Reset Filter
            </button>
            <button onclick="navigateTo('buat-game')" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-green-600 hover:bg-green-700 text-white transition flex items-center gap-1.5">
              <i data-lucide="plus" class="w-4 h-4"></i> Buat Game
            </button>
          </div>
        </div>

        <!-- Filter Panel -->
        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-6 shadow-sm mb-7 space-y-4">
          <!-- Row 1: Search & Jenis Permainan -->
          <div class="grid grid-cols-1 md:grid-cols-12 gap-3">
            <div class="md:col-span-5 relative flex items-center">
              <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5"></i>
              <input
                id="filterSearch"
                type="text"
                oninput="renderFilteredGames()"
                placeholder="Cari judul game, topik, atau nama guru..."
                class="w-full pl-10 pr-3 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none"
              />
            </div>

            <div class="md:col-span-4">
              <select id="filterJenis" onchange="renderFilteredGames()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-medium bg-white focus:ring-2 focus:ring-blue-500 outline-none">
                <option value="ALL">Semua Jenis Permainan</option>
                <option value="Kuis interaktif">Kuis interaktif</option>
                <option value="Tebak gambar">Tebak gambar</option>
                <option value="Susun kata">Susun kata</option>
                <option value="Puzzle">Puzzle</option>
                <option value="Drag and drop">Drag and drop</option>
                <option value="Mencocokkan pasangan">Mencocokkan pasangan</option>
                <option value="Petualangan edukasi">Petualangan edukasi</option>
                <option value="Game kompetisi">Game kompetisi</option>
                <option value="Permainan kelompok">Permainan kelompok</option>
              </select>
            </div>

            <div class="md:col-span-3">
              <select id="filterSort" onchange="renderFilteredGames()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-medium bg-white focus:ring-2 focus:ring-blue-500 outline-none">
                <option value="newest">Terbaru</option>
                <option value="popular">Paling Populer</option>
                <option value="title">Judul (A - Z)</option>
              </select>
            </div>
          </div>

          <!-- Row 2: Jenjang Pills -->
          <div>
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">Jenjang Pendidikan</label>
            <div id="jenjangFilterGroup" class="flex flex-wrap gap-2">
              <!-- Populated by JS -->
            </div>
          </div>

          <!-- Row 3: Khusus SD (Kelas 1-6 & Fase A, B, C) -->
          <div id="sdSpecificFilters" class="bg-blue-50/80 border border-blue-200 rounded-2xl p-3.5 sm:p-4 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold uppercase tracking-wider text-blue-800 flex items-center gap-1.5">
                <i data-lucide="school" class="w-4 h-4 text-green-600"></i> Filter Khusus SD/MI (Kelas 1–6 & Fase A, B, C)
              </span>
              <span class="text-[11px] font-semibold text-blue-700 bg-white px-2 py-0.5 rounded-full border border-blue-200">Kurikulum Merdeka</span>
            </div>

            <div class="grid sm:grid-cols-2 gap-3">
              <div>
                <span class="block text-xs font-semibold text-slate-700 mb-1.5">Pilih Kelas SD:</span>
                <div id="kelasSdGroup" class="flex flex-wrap gap-1.5">
                  <!-- Kelas 1-6 pills -->
                </div>
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-700 mb-1.5">Pilih Fase SD:</span>
                <div id="faseSdGroup" class="flex flex-wrap gap-1.5">
                  <!-- Fase A, B, C pills -->
                </div>
              </div>
            </div>
          </div>

          <!-- Row 4: Mata Pelajaran -->
          <div>
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">Mata Pelajaran</label>
            <div id="mapelFilterGroup" class="flex gap-2 overflow-x-auto no-scrollbar pb-1">
              <!-- Populated by JS -->
            </div>
          </div>
        </div>

        <!-- Result Count & Grid -->
        <div class="flex items-center justify-between mb-4">
          <p id="gameResultCount" class="text-sm font-semibold text-slate-600"></p>
        </div>
        <div id="jelajahGamesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
      </div>
    </section>

    <!-- =======================================================
         3. FITUR BUAT GAME & BANK SOAL INTERAKTIF
         ======================================================= -->
    <section id="page-buat-game" class="page-section hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
          <div>
            <span class="text-xs font-extrabold uppercase tracking-wider text-green-600">Studio Pembuat Game MCB</span>
            <h1 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900">Buat Game Edukasi Interaktif</h1>
            <p class="text-sm text-slate-600 mt-1">Susun soal pilihan ganda, benar/salah, tebak gambar, menjodohkan, atau susun kata — langsung bisa dimainkan di HP siswa.</p>
          </div>
          <div class="flex flex-wrap gap-2">
            <button onclick="openPreviewCurrentBuilder()" class="px-4 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold text-sm transition flex items-center gap-2 shadow-sm">
              <i data-lucide="eye" class="w-4 h-4"></i> Pratinjau Game
            </button>
            <button onclick="publishBuiltGame()" class="px-4 py-2.5 rounded-xl bg-green-600 hover:bg-green-700 text-white font-bold text-sm transition flex items-center gap-2 shadow-sm">
              <i data-lucide="send" class="w-4 h-4"></i> Publikasikan ke MCB
            </button>
          </div>
        </div>

        <div class="grid lg:grid-cols-12 gap-6">
          <!-- Left Column: Game Settings & CSV Import -->
          <div class="lg:col-span-5 space-y-5">
            <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-4">
              <h2 class="font-display font-bold text-lg text-slate-900 flex items-center gap-2">
                <i data-lucide="sliders" class="w-5 h-5 text-blue-600"></i> Identitas & Pengaturan Game
              </h2>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Judul Game *</label>
                <input id="builderTitle" type="text" placeholder="Contoh: Petualangan Pecahan Kelas 4" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-blue-500 outline-none" />
              </div>

              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Jenjang</label>
                  <select id="builderJenjang" onchange="toggleBuilderSdFields()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
                    <option value="PAUD/TK">PAUD/TK</option>
                    <option value="SD/MI" selected>SD/MI</option>
                    <option value="SMP/MTs">SMP/MTs</option>
                    <option value="SMA/SMK/MA">SMA/SMK/MA</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Mata Pelajaran</label>
                  <select id="builderMapel" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
                    <!-- Populated by JS -->
                  </select>
                </div>
              </div>

              <div id="builderSdBox" class="grid grid-cols-2 gap-3 bg-blue-50 p-3 rounded-xl border border-blue-100">
                <div>
                  <label class="block text-xs font-bold text-blue-900 mb-1">Kelas SD</label>
                  <select id="builderKelas" class="w-full px-3 py-2 rounded-lg border border-blue-200 text-sm bg-white outline-none">
                    <option value="Kelas 1">Kelas 1</option>
                    <option value="Kelas 2">Kelas 2</option>
                    <option value="Kelas 3">Kelas 3</option>
                    <option value="Kelas 4" selected>Kelas 4</option>
                    <option value="Kelas 5">Kelas 5</option>
                    <option value="Kelas 6">Kelas 6</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-bold text-blue-900 mb-1">Fase Kurikulum</label>
                  <select id="builderFase" class="w-full px-3 py-2 rounded-lg border border-blue-200 text-sm bg-white outline-none">
                    <option value="Fase A">Fase A (Kelas 1-2)</option>
                    <option value="Fase B" selected>Fase B (Kelas 3-4)</option>
                    <option value="Fase C">Fase C (Kelas 5-6)</option>
                  </select>
                </div>
              </div>

              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Jenis Permainan</label>
                  <select id="builderJenis" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
                    <option value="Kuis interaktif">Kuis interaktif</option>
                    <option value="Tebak gambar">Tebak gambar</option>
                    <option value="Susun kata">Susun kata</option>
                    <option value="Puzzle">Puzzle</option>
                    <option value="Drag and drop">Drag and drop</option>
                    <option value="Mencocokkan pasangan">Mencocokkan pasangan</option>
                    <option value="Petualangan edukasi">Petualangan edukasi</option>
                    <option value="Game kompetisi">Game kompetisi</option>
                    <option value="Permainan kelompok">Permainan kelompok</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Waktu (Detik / Soal)</label>
                  <input id="builderTime" type="number" min="10" max="120" value="25" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
                </div>
              </div>

              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Skor per Soal Benar</label>
                  <input id="builderScore" type="number" min="10" max="1000" step="10" value="100" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Efek Audio / Suara</label>
                  <select id="builderAudio" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
                    <option value="on">Aktif (Suara Interaktif)</option>
                    <option value="off">Hening</option>
                  </select>
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Deskripsi Singkat</label>
                <textarea id="builderDesc" rows="2" placeholder="Jelaskan tujuan belajar atau petunjuk bermain..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm outline-none"></textarea>
              </div>
            </div>

            <!-- CSV / Excel Import Card -->
            <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">
              <h3 class="font-display font-bold text-base text-slate-900 flex items-center gap-2">
                <i data-lucide="file-spreadsheet" class="w-5 h-5 text-green-600"></i> Impor Soal dari CSV / Excel
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed">
                Format kolom CSV: <code class="bg-slate-100 px-1.5 py-0.5 rounded text-blue-700">pertanyaan,opsi1,opsi2,opsi3,opsi4,jawaban_benar</code> (jawaban benar dimulai dari 1–4).
              </p>
              <div class="flex flex-wrap items-center gap-2">
                <label class="cursor-pointer inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 text-xs font-bold transition">
                  <i data-lucide="upload" class="w-4 h-4"></i> Pilih File CSV
                  <input type="file" accept=".csv,.txt" onchange="handleCsvUpload(event)" class="hidden" />
                </label>
                <button onclick="downloadSampleCsv()" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold transition">
                  <i data-lucide="download" class="w-3.5 h-3.5"></i> Contoh CSV
                </button>
              </div>
            </div>
          </div>

          <!-- Right Column: Question Creator & List -->
          <div class="lg:col-span-7 space-y-5">
            <!-- Add New Question Form -->
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <h2 class="font-display font-bold text-lg text-slate-900 flex items-center gap-2">
                  <i data-lucide="help-circle" class="w-5 h-5 text-green-600"></i> Tambah Butir Soal
                </h2>
                <select id="qTypeSelect" onchange="renderQuestionInputs()" class="px-3 py-1.5 rounded-xl border border-blue-200 bg-blue-50 text-blue-800 text-xs sm:text-sm font-bold outline-none">
                  <option value="mcq">Pilihan Ganda</option>
                  <option value="tf">Benar atau Salah</option>
                  <option value="image_guess">Tebak Gambar (Emoji/Ilustrasi)</option>
                  <option value="match">Menjodohkan Pasangan</option>
                  <option value="word_order">Susun Kata / Huruf</option>
                </select>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Teks Pertanyaan / Instruksi *</label>
                <input id="qPromptInput" type="text" placeholder="Tulis pertanyaan di sini..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-blue-500 outline-none" />
              </div>

              <!-- Dynamic Question Fields -->
              <div id="qDynamicFields" class="space-y-3"></div>

              <button onclick="addQuestionToBuilder()" class="w-full sm:w-auto px-5 py-2.5 rounded-xl bg-blue-700 hover:bg-blue-800 text-white font-bold text-sm transition flex items-center justify-center gap-2">
                <i data-lucide="plus-circle" class="w-4 h-4"></i> Tambahkan Soal ke Daftar
              </button>
            </div>

            <!-- Question List -->
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
              <div class="flex items-center justify-between mb-4">
                <h3 class="font-display font-bold text-base text-slate-900">
                  Daftar Soal Tersusun (<span id="builderQCount" class="text-blue-700">0</span>)
                </h3>
                <button onclick="clearBuilderQuestions()" class="text-xs font-semibold text-red-600 hover:underline">Hapus Semua Soal</button>
              </div>
              <div id="builderQuestionsList" class="space-y-3"></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================
         4. FITUR MABAR YUK (PERMAINAN BERSAMA / MULTIPLAYER)
         ======================================================= -->
    <section id="page-mabar" class="page-section hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <div class="bg-gradient-to-r from-blue-800 via-blue-700 to-green-700 rounded-3xl p-6 sm:p-8 text-white mb-8 shadow-lg">
          <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
            <div class="space-y-2 max-w-2xl">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-400 text-slate-950 text-xs font-extrabold uppercase">
                <i data-lucide="zap" class="w-3.5 h-3.5"></i> Mabar Yuk — Ruang Kelas Interaktif
              </span>
              <h1 class="font-display text-2xl sm:text-4xl font-extrabold">Main Bareng di Kelas Pakai HP!</h1>
              <p class="text-sm sm:text-base text-blue-100">
                Guru mengendalikan jalannya permainan dari layar depan/HP, sementara siswa bergabung memakai <strong>Kode Room</strong> dengan mode Kelompok, Dua Tim, atau Kompetisi Individu.
              </p>
            </div>
            <div class="bg-white/15 backdrop-blur rounded-2xl p-4 border border-white/25 text-center shrink-0">
              <p class="text-xs uppercase tracking-wider text-amber-200 font-bold">Kode Room Aktif</p>
              <p id="mabarRoomCodeDisplay" class="font-display text-3xl sm:text-4xl font-extrabold tracking-widest text-amber-300 mt-1">CMS-2026</p>
              <button onclick="generateNewMabarCode()" class="mt-2 text-xs font-bold underline text-white hover:text-amber-200">Acak Kode Baru</button>
            </div>
          </div>
        </div>

        <div class="grid lg:grid-cols-12 gap-6">
          <!-- Guru Host Panel -->
          <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
            <div class="flex items-center justify-between">
              <h2 class="font-display font-bold text-lg text-slate-900 flex items-center gap-2">
                <i data-lucide="crown" class="w-5 h-5 text-amber-500"></i> Panel Guru (Pengendali Permainan)
              </h2>
              <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-green-100 text-green-700">Mode Host</span>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Pilih Paket Game</label>
              <select id="mabarGameSelect" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none"></select>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Mode Permainan</label>
              <div class="grid grid-cols-3 gap-2">
                <button type="button" onclick="setMabarMode('Kelompok')" data-mabar-mode="Kelompok" class="mabar-mode-btn py-2.5 px-2 rounded-xl border-2 border-blue-600 bg-blue-50 text-blue-800 font-bold text-xs sm:text-sm">Kelompok</button>
                <button type="button" onclick="setMabarMode('Dua Tim')" data-mabar-mode="Dua Tim" class="mabar-mode-btn py-2.5 px-2 rounded-xl border border-slate-200 bg-white text-slate-700 font-bold text-xs sm:text-sm">Dua Tim</button>
                <button type="button" onclick="setMabarMode('Kompetisi')" data-mabar-mode="Kompetisi" class="mabar-mode-btn py-2.5 px-2 rounded-xl border border-slate-200 bg-white text-slate-700 font-bold text-xs sm:text-sm">Kompetisi</button>
              </div>
            </div>

            <div class="pt-2 flex flex-wrap gap-2">
              <button onclick="startMabarSession()" class="flex-1 py-3 px-4 rounded-xl bg-green-600 hover:bg-green-700 text-white font-bold text-sm transition flex items-center justify-center gap-2">
                <i data-lucide="play" class="w-4 h-4"></i> Mulai Ronde Soal
              </button>
              <button onclick="addSimulatedStudent()" class="py-3 px-4 rounded-xl bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 font-bold text-sm transition flex items-center gap-1.5">
                <i data-lucide="user-plus" class="w-4 h-4"></i> + Simulasi Siswa
              </button>
            </div>

            <!-- Live Host Question Stage -->
            <div id="mabarLiveStage" class="hidden mt-4 p-4 rounded-2xl bg-slate-900 text-white space-y-3">
              <div class="flex items-center justify-between text-xs text-amber-300 font-bold">
                <span id="mabarRoundInfo">Soal 1</span>
                <span id="mabarModeBadge" class="px-2 py-0.5 rounded bg-white/10">Mode: Kelompok</span>
              </div>
              <p id="mabarCurrentQuestion" class="font-display font-bold text-base sm:text-lg"></p>
              <div id="mabarCurrentOptions" class="grid grid-cols-1 sm:grid-cols-2 gap-2"></div>
              <div class="flex items-center justify-between pt-2 border-t border-slate-800">
                <button onclick="nextMabarQuestion()" class="px-4 py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold text-xs sm:text-sm">
                  Soal Berikutnya →
                </button>
                <button onclick="resetMabarScores()" class="text-xs text-slate-400 hover:text-white">Reset Skor</button>
              </div>
            </div>
          </div>

          <!-- Siswa Join & Papan Peringkat -->
          <div class="lg:col-span-6 space-y-5">
            <!-- Siswa Join Box -->
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-3">
              <h2 class="font-display font-bold text-lg text-slate-900 flex items-center gap-2">
                <i data-lucide="smartphone" class="w-5 h-5 text-blue-600"></i> Gabung Sebagai Siswa / Tim (HP)
              </h2>
              <div class="grid sm:grid-cols-3 gap-2.5">
                <input id="studentJoinName" type="text" placeholder="Nama Siswa / Kelompok" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
                <select id="studentJoinTeam" class="px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
                  <option value="Tim Biru Ciamis">Tim Biru Ciamis</option>
                  <option value="Tim Hijau Galuh">Tim Hijau Galuh</option>
                  <option value="Individu">Individu</option>
                </select>
                <button onclick="joinMabarRoom()" class="px-4 py-2.5 rounded-xl bg-blue-700 hover:bg-blue-800 text-white font-bold text-sm transition">
                  Masuk Room
                </button>
              </div>
            </div>

            <!-- Live Leaderboard -->
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
              <div class="flex items-center justify-between mb-4">
                <h3 class="font-display font-bold text-lg text-slate-900 flex items-center gap-2">
                  <i data-lucide="trophy" class="w-5 h-5 text-amber-500"></i> Papan Peringkat & Skor Langsung
                </h3>
                <span id="mabarPlayerCount" class="text-xs font-bold text-slate-500">0 Peserta</span>
              </div>
              <div id="mabarLeaderboard" class="space-y-2.5"></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================
         5. GALERI KARYA GURU CIAMIS
         ======================================================= -->
    <section id="page-galeri" class="page-section hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
          <div>
            <span class="text-xs font-extrabold uppercase tracking-wider text-green-600">Katalog Inovasi & Media</span>
            <h1 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900">Galeri Karya Guru Kabupaten Ciamis</h1>
            <p class="text-sm text-slate-600 mt-1">Game edukasi, video pembelajaran, presentasi interaktif, LKPD digital, poster, dan inovasi sekolah.</p>
          </div>
          <button onclick="openAuthOrCreateModal()" class="px-4 py-2.5 rounded-xl bg-green-600 hover:bg-green-700 text-white font-bold text-sm transition inline-flex items-center gap-2 self-start md:self-auto">
            <i data-lucide="upload-cloud" class="w-4 h-4"></i> Kirim Karya Baru
          </button>
        </div>

        <!-- Gallery Category Pills -->
        <div id="galeriCategoryPills" class="flex gap-2 overflow-x-auto no-scrollbar pb-3 mb-6"></div>

        <!-- Gallery Grid -->
        <div id="galeriWorksGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
      </div>
    </section>

    <!-- =======================================================
         6. DIREKTORI WEB BELAJAR
         ======================================================= -->
    <section id="page-web-belajar" class="page-section hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <div class="mb-6">
          <span class="text-xs font-extrabold uppercase tracking-wider text-blue-600">Referensi Platform Edukasi</span>
          <h1 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900">Direktori Web Belajar Pilihan</h1>
          <p class="text-sm text-slate-600 mt-1">Akses cepat menuju platform belajar interaktif dan simulasi gratis pendukung pembelajaran di Ciamis.</p>
        </div>

        <div id="webBelajarGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5"></div>
      </div>
    </section>

    <!-- =======================================================
         7. KOMUNITAS, ULASAN & KIRIM IDE
         ======================================================= -->
    <section id="page-komunitas" class="page-section hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <div class="bg-gradient-to-r from-green-700 to-emerald-800 rounded-3xl p-6 sm:p-8 text-white mb-8 flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
          <div class="space-y-2 max-w-2xl">
            <span class="inline-block text-xs font-extrabold uppercase tracking-wider px-3 py-1 rounded-full bg-white/15 text-amber-300">Komunitas Guru Ciamis</span>
            <h1 class="font-display text-2xl sm:text-3xl font-extrabold">Kolaborasi, Ulasan & Berbagi Ide Inovasi</h1>
            <p class="text-sm sm:text-base text-green-100">
              Sampaikan saran, beri rating media pembelajaran, kirim ide inovasi kelas, dan terhubung langsung dengan sesama guru se-Kabupaten Ciamis.
            </p>
          </div>
          <a
            href="https://whatsapp.com/"
            target="_blank"
            rel="noopener noreferrer"
            class="px-5 py-3.5 rounded-2xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-sm sm:text-base shadow-lg transition flex items-center gap-2 shrink-0"
          >
            <i data-lucide="message-square" class="w-5 h-5"></i>
            <span>Gabung Grup WA Guru Ciamis</span>
          </a>
        </div>

        <div class="grid lg:grid-cols-12 gap-6">
          <!-- Kirim Ide & Ulasan Form -->
          <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
            <h2 class="font-display font-bold text-lg text-slate-900">Kirim Ide Inovasi / Ulasan</h2>
            <form onsubmit="submitCommunityReview(event)" class="space-y-3.5">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Nama Lengkap & Peran</label>
                <input id="revName" type="text" required placeholder="Contoh: Ibu Rina Wati, S.Pd. (Guru SD)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Asal Sekolah / Kecamatan</label>
                <input id="revSchool" type="text" required placeholder="Contoh: SDN 1 Ciamis — Kec. Ciamis" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Jenis Kiriman</label>
                  <select id="revType" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
                    <option value="Ulasan & Saran">Ulasan & Saran</option>
                    <option value="Ide Inovasi Kelas">Ide Inovasi Kelas</option>
                    <option value="Request Media">Request Media</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Rating (1–5)</label>
                  <select id="revRating" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
                    <option value="5">★★★★★ (5/5)</option>
                    <option value="4">★★★★☆ (4/5)</option>
                    <option value="3">★★★☆☆ (3/5)</option>
                  </select>
                </div>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Pesan / Ide Inovasi</label>
                <textarea id="revMessage" rows="3" required placeholder="Bagikan pengalaman menggunakan MCB atau ide media pembelajaran..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none"></textarea>
              </div>
              <button type="submit" class="w-full py-3 rounded-xl bg-blue-700 hover:bg-blue-800 text-white font-bold text-sm transition">
                Kirim ke Komunitas MCB
              </button>
            </form>
          </div>

          <!-- Reviews & Ideas Stream -->
          <div class="lg:col-span-7 space-y-4">
            <h2 class="font-display font-bold text-lg text-slate-900">Suara Guru & Ide Inovasi Terbaru</h2>
            <div id="communityReviewsList" class="space-y-3.5"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================
         8. FITUR RUANG GURU (LOGIN, PROFIL & DASHBOARD KARYA)
         ======================================================= -->
    <section id="page-ruang-guru" class="page-section hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <!-- Auth / Login Switcher if not logged in -->
        <div id="guruAuthCard" class="max-w-2xl mx-auto bg-white rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-md space-y-5">
          <div class="flex items-center gap-3">
            <div class="w-12 h-12 rounded-2xl bg-blue-100 text-blue-700 flex items-center justify-center">
              <i data-lucide="graduation-cap" class="w-6 h-6"></i>
            </div>
            <div>
              <h1 class="font-display text-2xl font-extrabold text-slate-900">Ruang Guru MCB</h1>
              <p class="text-sm text-slate-600">Masuk atau daftar akun guru Kabupaten Ciamis untuk mengelola karya & media belajar.</p>
            </div>
          </div>

          <div class="flex gap-2 p-1 rounded-xl bg-slate-100">
            <button id="tabLoginGuru" onclick="switchGuruAuthTab('login')" class="flex-1 py-2 rounded-lg text-sm font-bold bg-white text-blue-700 shadow-sm">Masuk Akun</button>
            <button id="tabRegisterGuru" onclick="switchGuruAuthTab('register')" class="flex-1 py-2 rounded-lg text-sm font-bold text-slate-600">Registrasi Guru Baru</button>
          </div>

          <!-- Login Form -->
          <form id="guruLoginForm" onsubmit="handleGuruLogin(event)" class="space-y-4">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Pilih Akun Guru Terdaftar (Demo Cepat) atau Ketik Email</label>
              <select id="quickGuruSelect" onchange="fillQuickGuru()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-blue-50/60 mb-2 outline-none">
                <!-- Populated by JS -->
              </select>
              <input id="loginGuruEmail" type="email" required placeholder="nama.guru@ciamis.sch.id" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
            </div>
            <button type="submit" class="w-full py-3 rounded-xl bg-blue-700 hover:bg-blue-800 text-white font-bold text-sm transition">
              Masuk ke Ruang Guru
            </button>
          </form>

          <!-- Register Form -->
          <form id="guruRegisterForm" onsubmit="handleGuruRegister(event)" class="hidden space-y-3.5">
            <div class="grid sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Nama Lengkap & Gelar *</label>
                <input id="regGuruName" type="text" required placeholder="Contoh: Hendra Wijaya, S.Pd." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Email Guru *</label>
                <input id="regGuruEmail" type="email" required placeholder="hendra@ciamis.sch.id" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
              </div>
            </div>
            <div class="grid sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Nama Sekolah *</label>
                <input id="regGuruSchool" type="text" required placeholder="SDN 1 Ciamis" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Kecamatan *</label>
                <select id="regGuruKecamatan" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
                  <!-- Populated by JS -->
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Jenjang Mengajar *</label>
                <select id="regGuruJenjang" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
                  <option value="PAUD/TK">PAUD/TK</option>
                  <option value="SD/MI" selected>SD/MI</option>
                  <option value="SMP/MTs">SMP/MTs</option>
                  <option value="SMA/SMK/MA">SMA/SMK/MA</option>
                </select>
              </div>
            </div>
            <button type="submit" class="w-full py-3 rounded-xl bg-green-600 hover:bg-green-700 text-white font-bold text-sm transition">
              Daftar & Buka Ruang Guru
            </button>
          </form>
        </div>

        <!-- Logged-in Guru Dashboard -->
        <div id="guruDashboardView" class="hidden space-y-6">
          <!-- Profile Header Card -->
          <div class="bg-white rounded-3xl border border-slate-200 p-5 sm:p-6 shadow-sm flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div class="flex items-center gap-4">
              <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-blue-600 to-green-600 text-white font-display font-extrabold text-xl flex items-center justify-center shrink-0" id="guruAvatarInitials">GC</div>
              <div>
                <div class="flex flex-wrap items-center gap-2">
                  <h1 id="guruProfileName" class="font-display text-xl sm:text-2xl font-extrabold text-slate-900"></h1>
                  <span id="guruVerifiedBadge" class="text-xs font-bold px-2.5 py-0.5 rounded-full"></span>
                </div>
                <p id="guruProfileMeta" class="text-sm text-slate-600 mt-0.5"></p>
              </div>
            </div>
            <div class="flex flex-wrap gap-2">
              <button onclick="openGuruAddMediaModal()" class="px-4 py-2.5 rounded-xl bg-green-600 hover:bg-green-700 text-white font-bold text-sm transition flex items-center gap-1.5">
                <i data-lucide="plus-circle" class="w-4 h-4"></i> Tambah Game / Media
              </button>
              <button onclick="handleGuruLogout()" class="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm transition flex items-center gap-1.5">
                <i data-lucide="log-out" class="w-4 h-4"></i> Keluar
              </button>
            </div>
          </div>

          <!-- Guru Stats -->
          <div id="guruStatsRow" class="grid grid-cols-1 sm:grid-cols-3 gap-4"></div>

          <!-- Guru My Works Table / Cards -->
          <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
            <div class="flex items-center justify-between mb-4">
              <h2 class="font-display font-bold text-lg text-slate-900">Daftar Karya & Game Saya</h2>
              <button onclick="navigateTo('buat-game')" class="text-xs sm:text-sm font-bold text-blue-700 hover:underline">+ Buat Kuis Interaktif</button>
            </div>
            <div id="guruWorksList" class="space-y-3"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================
         9. FITUR ADMINISTRATOR MCB
         ======================================================= -->
    <section id="page-admin" class="page-section hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-6">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 bg-slate-900 text-white rounded-3xl p-6">
          <div>
            <span class="inline-flex items-center gap-1.5 text-xs font-extrabold uppercase tracking-wider text-amber-300">
              <i data-lucide="shield-check" class="w-4 h-4"></i> Panel Pengelola Pusat MCB
            </span>
            <h1 class="font-display text-2xl sm:text-3xl font-extrabold mt-1">Dashboard Administrator Kabupaten Ciamis</h1>
            <p class="text-sm text-slate-300 mt-1">Verifikasi guru, moderasi karya, kelola kecamatan & pengumuman, serta pantau statistik permainan.</p>
          </div>
          <div class="flex flex-wrap gap-2">
            <button onclick="exportBackupJson()" class="px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-bold text-xs sm:text-sm transition flex items-center gap-1.5">
              <i data-lucide="database-backup" class="w-4 h-4"></i> Backup Data JSON
            </button>
          </div>
        </div>

        <!-- Admin KPI Cards -->
        <div id="adminStatsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-4"></div>

        <!-- Admin Tabs -->
        <div class="flex gap-2 overflow-x-auto no-scrollbar pb-1">
          <button onclick="switchAdminTab('karya')" data-admin-tab="karya" class="admin-tab-btn px-4 py-2 rounded-xl text-sm font-bold bg-blue-700 text-white">Moderasi Karya</button>
          <button onclick="switchAdminTab('guru')" data-admin-tab="guru" class="admin-tab-btn px-4 py-2 rounded-xl text-sm font-bold bg-white text-slate-700 border border-slate-200">Akun & Verifikasi Guru</button>
          <button onclick="switchAdminTab('wilayah')" data-admin-tab="wilayah" class="admin-tab-btn px-4 py-2 rounded-xl text-sm font-bold bg-white text-slate-700 border border-slate-200">Kecamatan, Kategori & Berita</button>
          <button onclick="switchAdminTab('ulasan')" data-admin-tab="ulasan" class="admin-tab-btn px-4 py-2 rounded-xl text-sm font-bold bg-white text-slate-700 border border-slate-200">Ulasan Pengguna</button>
        </div>

        <!-- Tab 1: Moderasi Karya -->
        <div id="adminTab-karya" class="admin-panel bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
          <h2 class="font-display font-bold text-lg text-slate-900 mb-4">Kelola & Moderasi Karya Guru</h2>
          <div id="adminWorksList" class="space-y-3"></div>
        </div>

        <!-- Tab 2: Akun & Verifikasi Guru -->
        <div id="adminTab-guru" class="admin-panel hidden bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
          <h2 class="font-display font-bold text-lg text-slate-900 mb-4">Daftar Akun Guru & Status Verifikasi</h2>
          <div id="adminGuruList" class="space-y-3"></div>
        </div>

        <!-- Tab 3: Kecamatan, Kategori & Berita -->
        <div id="adminTab-wilayah" class="admin-panel hidden grid lg:grid-cols-2 gap-6">
          <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
            <h2 class="font-display font-bold text-lg text-slate-900">Berita & Pengumuman Beranda</h2>
            <form onsubmit="updateAdminAnnouncement(event)" class="space-y-3">
              <textarea id="adminAnnouncementInput" rows="3" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none"></textarea>
              <button type="submit" class="px-4 py-2.5 rounded-xl bg-green-600 hover:bg-green-700 text-white font-bold text-sm">Simpan Pengumuman</button>
            </form>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
            <h2 class="font-display font-bold text-lg text-slate-900">Tambah Kecamatan Kabupaten Ciamis</h2>
            <form onsubmit="addKecamatanAdmin(event)" class="flex gap-2">
              <input id="newKecamatanInput" type="text" placeholder="Contoh: Kawali / Banjarsari / Cijeungjing" class="flex-1 px-3.5 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
              <button type="submit" class="px-4 py-2 rounded-xl bg-blue-700 hover:bg-blue-800 text-white font-bold text-sm">Tambah</button>
            </form>
            <div id="adminKecamatanChips" class="flex flex-wrap gap-1.5 pt-2"></div>
          </div>
        </div>

        <!-- Tab 4: Ulasan Pengguna -->
        <div id="adminTab-ulasan" class="admin-panel hidden bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
          <h2 class="font-display font-bold text-lg text-slate-900 mb-4">Moderasi Ulasan & Ide Komunitas</h2>
          <div id="adminReviewsList" class="space-y-3"></div>
        </div>
      </div>
    </section>

  </main>

  <!-- =========================================================
       FOOTER
       ========================================================= -->
  <footer class="bg-slate-900 text-slate-300 mt-12 border-t-4 border-amber-400">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
        <div class="md:col-span-2 space-y-3">
          <div class="flex items-center gap-3">
            <img
              src="1001937816.png"
              alt="Logo MCB"
              class="w-12 h-12 rounded-xl bg-white p-1 object-contain"
              onerror="this.style.display='none'"
            />
            <div>
              <h3 class="font-display font-extrabold text-white text-lg">MCB — Media Ciamis Belajar</h3>
              <p class="text-xs font-semibold text-amber-300">Dari Guru Ciamis, Untuk Pendidikan Ciamis.</p>
            </div>
          </div>
          <p class="text-sm text-slate-400 leading-relaxed max-w-lg">
            Platform berbagi media pembelajaran digital, game edukasi interaktif, dan kolaborasi guru di seluruh jenjang pendidikan Kabupaten Ciamis, Jawa Barat.
          </p>
        </div>

        <div>
          <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider mb-3">Menu Utama</h4>
          <ul class="space-y-2 text-sm">
            <li><button onclick="navigateTo('jelajah')" class="hover:text-amber-300 transition">Jelajah Game Edukasi</button></li>
            <li><button onclick="navigateTo('buat-game')" class="hover:text-amber-300 transition">Buat Game Interaktif</button></li>
            <li><button onclick="navigateTo('mabar')" class="hover:text-amber-300 transition">Mabar Yuk (Kelas)</button></li>
            <li><button onclick="navigateTo('galeri')" class="hover:text-amber-300 transition">Galeri Karya Guru</button></li>
            <li><button onclick="navigateTo('web-belajar')" class="hover:text-amber-300 transition">Web Belajar</button></li>
          </ul>
        </div>

        <div>
          <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider mb-3">Guru & Pengelola</h4>
          <ul class="space-y-2 text-sm">
            <li><button onclick="navigateTo('ruang-guru')" class="hover:text-amber-300 transition">Ruang Guru</button></li>
            <li><button onclick="navigateTo('komunitas')" class="hover:text-amber-300 transition">Kirim Ide & Ulasan</button></li>
            <li><button onclick="navigateTo('admin')" class="hover:text-amber-300 transition">Dashboard Admin</button></li>
          </ul>
        </div>
      </div>

      <div class="border-t border-slate-800 mt-8 pt-6 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
        <p>© 2026 MCB (Media Ciamis Belajar) — Kabupaten Ciamis, Jawa Barat.</p>
        <p>Dioptimalkan untuk HP Android, Tablet & Desktop</p>
      </div>
    </div>
  </footer>

  <!-- =========================================================
       MODAL PEMUTAR GAME EDUKASI INTERAKTIF (PLAYABLE ENGINE)
       ========================================================= -->
  <div id="gamePlayerModal" class="hidden fixed inset-0 z-50 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-3 sm:p-5 overflow-y-auto">
    <div class="bg-white text-slate-900 rounded-3xl w-full max-w-2xl shadow-2xl overflow-hidden my-auto border-2 border-blue-200">
      <!-- Top Bar -->
      <div class="bg-gradient-to-r from-blue-700 to-green-700 text-white px-5 py-4 flex items-center justify-between gap-3">
        <div class="min-w-0">
          <p id="playerGameMeta" class="text-[11px] font-bold uppercase tracking-wider text-amber-200 truncate"></p>
          <h3 id="playerGameTitle" class="font-display font-extrabold text-lg sm:text-xl truncate"></h3>
        </div>
        <div class="flex items-center gap-3 shrink-0">
          <div class="bg-white/15 px-3 py-1 rounded-xl text-center">
            <span class="block text-[10px] uppercase text-blue-100">Skor</span>
            <span id="playerScoreDisplay" class="font-display font-extrabold text-base text-amber-300">0</span>
          </div>
          <button onclick="closeGamePlayer()" class="p-2 rounded-xl bg-white/15 hover:bg-white/25 transition" aria-label="Tutup Game">
            <i data-lucide="x" class="w-5 h-5"></i>
          </button>
        </div>
      </div>

      <!-- Progress & Timer Bar -->
      <div class="bg-slate-100 px-5 py-2.5 flex items-center justify-between text-xs font-bold border-b border-slate-200">
        <span id="playerProgressText" class="text-slate-700">Soal 1 / 3</span>
        <span id="playerTimerText" class="px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-800 flex items-center gap-1">
          <i data-lucide="clock" class="w-3.5 h-3.5"></i> <span id="playerSecondsLeft">25</span>d
        </span>
      </div>

      <!-- Stage Body -->
      <div id="playerStageBody" class="p-5 sm:p-6 space-y-5"></div>
    </div>
  </div>

  <!-- =========================================================
       MODAL TAMBAH / EDIT KARYA GURU
       ========================================================= -->
  <div id="guruMediaModal" class="hidden fixed inset-0 z-50 bg-slate-950/75 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white rounded-3xl w-full max-w-xl p-6 shadow-2xl space-y-4 my-auto">
      <div class="flex items-center justify-between">
        <h3 id="guruMediaModalTitle" class="font-display font-extrabold text-lg text-slate-900">Tambah Karya / Game Baru</h3>
        <button onclick="closeGuruMediaModal()" class="p-1.5 rounded-lg hover:bg-slate-100"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>

      <form id="guruMediaForm" onsubmit="saveGuruMedia(event)" class="space-y-3.5">
        <input type="hidden" id="editWorkId" />
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Judul Karya / Game *</label>
          <input id="workTitleInput" type="text" required placeholder="Contoh: LKPD Interaktif Ekosistem Sawah Ciamis" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Jenis Karya</label>
            <select id="workCategoryInput" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
              <option value="Game Edukasi">Game Edukasi</option>
              <option value="Video Pembelajaran">Video Pembelajaran</option>
              <option value="Presentasi Interaktif">Presentasi Interaktif</option>
              <option value="LKPD Digital">LKPD Digital</option>
              <option value="Poster Pendidikan">Poster Pendidikan</option>
              <option value="Media Berbasis Teknologi">Media Berbasis Teknologi</option>
              <option value="Inovasi Sekolah">Inovasi Sekolah</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Jenjang</label>
            <select id="workJenjangInput" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none">
              <option value="PAUD/TK">PAUD/TK</option>
              <option value="SD/MI" selected>SD/MI</option>
              <option value="SMP/MTs">SMP/MTs</option>
              <option value="SMA/SMK/MA">SMA/SMK/MA</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Kelas / Fase</label>
            <input id="workKelasInput" type="text" value="Kelas 4 • Fase B" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Mata Pelajaran</label>
            <select id="workMapelInput" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none"></select>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Tautan Media / Dokumen (Opsional)</label>
          <input id="workLinkInput" type="url" placeholder="https://..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none" />
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Deskripsi Karya *</label>
          <textarea id="workDescInput" rows="2" required placeholder="Jelaskan manfaat dan cara penggunaan media pembelajaran ini..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm outline-none"></textarea>
        </div>

        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeGuruMediaModal()" class="px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">Batal</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl bg-green-600 hover:bg-green-700 text-white font-bold text-sm">Simpan Karya</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =========================================================
       APPLICATION JAVASCRIPT STATE & LOGIC
       ========================================================= -->
  <script>
    // =========================================================
    // 1. MASTER DATA & IN-MEMORY STATE (WITH SAMPLE GAMES)
    // =========================================================
    const JENJANG_LIST = ['Semua Jenjang', 'PAUD/TK', 'SD/MI', 'SMP/MTs', 'SMA/SMK/MA'];
    const KELAS_SD_LIST = ['Semua Kelas', 'Kelas 1', 'Kelas 2', 'Kelas 3', 'Kelas 4', 'Kelas 5', 'Kelas 6'];
    const FASE_SD_LIST = ['Semua Fase', 'Fase A', 'Fase B', 'Fase C'];
    const MAPEL_LIST = [
      'Semua Mata Pelajaran',
      'Matematika',
      'Bahasa Indonesia',
      'IPAS',
      'Pendidikan Pancasila',
      'Pendidikan Agama',
      'Bahasa Inggris',
      'PJOK',
      'Seni Budaya',
      'Informatika',
      'Muatan Lokal'
    ];
    const GALERI_CATEGORIES = [
      'Semua Karya',
      'Game Edukasi',
      'Video Pembelajaran',
      'Presentasi Interaktif',
      'LKPD Digital',
      'Poster Pendidikan',
      'Media Berbasis Teknologi',
      'Inovasi Sekolah'
    ];

    const state = {
      currentPage: 'beranda',
      announcement: 'Pengumuman MCB: Pendaftaran & pengiriman karya media pembelajaran digital Guru Kabupaten Ciamis semester berjalan telah dibuka! Yuk bagikan inovasi terbaikmu.',
      kecamatanList: [
        'Ciamis', 'Cijeungjing', 'Sadananya', 'Cidolog', 'Cihaurbeuti', 'Panumbangan',
        'Panjalu', 'Kawali', 'Panawangan', 'Cipaku', 'Jatinagara', 'Rajadesa',
        'Sukadana', 'Rancah', 'Tambaksari', 'Lakbok', 'Pamarican', 'Purwadadi',
        'Banjarsari', 'Banyusari', 'Cigugur', 'Cisaga', 'Sindangkasih', 'Baregbeg',
        'Sukamantri', 'Lumbung', 'Mangunjaya'
      ],
      participatingSchoolsCount: 148,
      activeFilters: {
        jenjang: 'Semua Jenjang',
        kelasSd: 'Semua Kelas',
        faseSd: 'Semua Fase',
        mapel: 'Semua Mata Pelajaran',
        jenis: 'ALL',
        sort: 'newest',
        search: ''
      },
      activeGalleryCategory: 'Semua Karya',
      currentGuru: null,
      guruAccounts: [
        {
          id: 'g1',
          name: 'ETI, S.Pd.SD',
          email: 'eti.sdn3bangunharja@ciamis.sch.id',
          school: 'SDN 3 Bangunharja',
          kecamatan: 'Ciamis',
          jenjang: 'SD/MI',
          verified: true
        },
        {
          id: 'g2',
          name: 'SHOFIYAH MAQBULLAH, S.Pd.',
          email: 'shofiyah.sdn3bangunharja@ciamis.sch.id',
          school: 'SDN 3 Bangunharja',
          kecamatan: 'Ciamis',
          jenjang: 'SD/MI',
          verified: true
        },
        {
          id: 'g3',
          name: 'Widi Budianur, S.Pd.',
          email: 'widi.sdn3bangunharja@ciamis.sch.id',
          school: 'SDN 3 Bangunharja',
          kecamatan: 'Ciamis',
          jenjang: 'SD/MI',
          verified: true
        }
      ],
      works: [
        {
          id: 'w1',
          title: 'Petualangan Pecahan Galuh',
          category: 'Game Edukasi',
          jenisPermainan: 'Kuis interaktif',
          jenjang: 'SD/MI',
          kelas: 'Kelas 4',
          fase: 'Fase B',
          mapel: 'Matematika',
          author: 'ETI, S.Pd.SD',
          school: 'SDN 3 Bangunharja',
          kecamatan: 'Ciamis',
          plays: 482,
          featured: true,
          popular: true,
          status: 'approved',
          createdAt: 1732700000000,
          emoji: '🧮',
          gradient: 'from-blue-600 to-cyan-500',
          desc: 'Latihan pecahan senilai dan membandingkan pecahan dengan cerita khas Tatar Galuh Ciamis.',
          timePerQuestion: 25,
          scorePerQuestion: 100,
          questions: [
            {
              type: 'mcq',
              prompt: 'Ibu membeli 1 kue bolu lalu dipotong 4 sama besar. 2 potong diberikan ke adik. Berapa bagian untuk adik?',
              options: ['1/4 bagian', '2/4 bagian', '3/4 bagian', '4/2 bagian'],
              correctIndex: 1
            },
            {
              type: 'tf',
              prompt: 'Pecahan 1/2 senilai dengan pecahan 2/4. Benar atau Salah?',
              options: ['Benar', 'Salah'],
              correctIndex: 0
            },
            {
              type: 'mcq',
              prompt: 'Manakah pecahan yang paling besar nilainya?',
              options: ['1/8', '1/6', '1/2', '1/4'],
              correctIndex: 2
            }
          ]
        },
        {
          id: 'w2',
          title: 'Tebak Ekosistem Alam Ciamis',
          category: 'Game Edukasi',
          jenisPermainan: 'Tebak gambar',
          jenjang: 'SD/MI',
          kelas: 'Kelas 5',
          fase: 'Fase C',
          mapel: 'IPAS',
          author: 'SHOFIYAH MAQBULLAH, S.Pd.',
          school: 'SDN 3 Bangunharja',
          kecamatan: 'Kawali',
          plays: 615,
          featured: true,
          popular: true,
          status: 'approved',
          createdAt: 1732800000000,
          emoji: '🌿',
          gradient: 'from-green-600 to-emerald-500',
          desc: 'Kenali komponen biotik, abiotik, dan rantai makanan di sawah serta hutan sekitar Ciamis.',
          timePerQuestion: 25,
          scorePerQuestion: 120,
          questions: [
            {
              type: 'image_guess',
              prompt: 'Perhatikan ilustrasi berikut! Hewan ini berperan sebagai pemangsa tikus di sawah:',
              visual: '🦉🌾🐭',
              options: ['Burung Hantu', 'Kupu-kupu', 'Cacing Tanah', 'Belalang'],
              correctIndex: 0
            },
            {
              type: 'mcq',
              prompt: 'Air, cahaya matahari, dan tanah pada ekosistem sawah termasuk komponen...',
              options: ['Biotik', 'Abiotik', 'Pengurai', 'Konsumen I'],
              correctIndex: 1
            }
          ]
        },
        {
          id: 'w3',
          title: 'Susun Kata Bahasa Sunda & Indonesia',
          category: 'Game Edukasi',
          jenisPermainan: 'Susun kata',
          jenjang: 'SD/MI',
          kelas: 'Kelas 2',
          fase: 'Fase A',
          mapel: 'Muatan Lokal',
          author: 'ETI, S.Pd.SD',
          school: 'SDN 3 Bangunharja',
          kecamatan: 'Panjalu',
          plays: 329,
          featured: false,
          popular: true,
          status: 'approved',
          createdAt: 1732900000000,
          emoji: '🔤',
          gradient: 'from-amber-500 to-orange-500',
          desc: 'Susun huruf menjadi kosakata Bahasa Sunda dan Bahasa Indonesia sehari-hari.',
          timePerQuestion: 30,
          scorePerQuestion: 100,
          questions: [
            {
              type: 'word_order',
              prompt: 'Susun huruf acak ini menjadi nama danau terkenal di Panjalu, Ciamis:',
              scrambled: ['S', 'I', 'T', 'U', 'L', 'E', 'N', 'G', 'K'],
              answer: 'SITULENGKUNG'
            },
            {
              type: 'mcq',
              prompt: 'Kata "wilujeng enjing" dalam Bahasa Sunda berarti...',
              options: ['Selamat pagi', 'Selamat siang', 'Selamat malam', 'Terima kasih'],
              correctIndex: 0
            }
          ]
        },
        {
          id: 'w4',
          title: 'Kuis Logika & Berpikir Komputasional',
          category: 'Game Edukasi',
          jenisPermainan: 'Game kompetisi',
          jenjang: 'SMP/MTs',
          kelas: 'Kelas 7',
          fase: 'Fase D',
          mapel: 'Informatika',
          author: 'Dedi Mulyadi, S.Kom.',
          school: 'SMPN 1 Ciamis',
          kecamatan: 'Ciamis',
          plays: 540,
          featured: true,
          popular: true,
          status: 'approved',
          createdAt: 1732950000000,
          emoji: '💻',
          gradient: 'from-indigo-600 to-blue-600',
          desc: 'Tantangan dekomposisi, pola, abstraksi, dan algoritma untuk siswa SMP/MTs.',
          timePerQuestion: 25,
          scorePerQuestion: 150,
          questions: [
            {
              type: 'mcq',
              prompt: 'Memecah masalah besar yang kompleks menjadi bagian-bagian kecil agar mudah diselesaikan disebut...',
              options: ['Dekomposisi', 'Enkripsi', 'Kompilasi', 'Iterasi'],
              correctIndex: 0
            },
            {
              type: 'tf',
              prompt: 'Algoritma adalah urutan langkah logis dan sistematis untuk menyelesaikan masalah. Benar atau Salah?',
              options: ['Benar', 'Salah'],
              correctIndex: 0
            }
          ]
        },
        {
          id: 'w5',
          title: 'LKPD Digital Pengamalan Pancasila',
          category: 'LKPD Digital',
          jenisPermainan: 'Mencocokkan pasangan',
          jenjang: 'SD/MI',
          kelas: 'Kelas 4',
          fase: 'Fase B',
          mapel: 'Pendidikan Pancasila',
          author: 'Widi Budianur, S.Pd.',
          school: 'SDN 3 Bangunharja',
          kecamatan: 'Ciamis',
          plays: 218,
          featured: true,
          popular: false,
          status: 'approved',
          createdAt: 1732990000000,
          emoji: '🇮🇩',
          gradient: 'from-red-600 to-amber-500',
          desc: 'Lembar kerja peserta didik interaktif tentang gotong royong dan musyawarah di sekolah.',
          timePerQuestion: 25,
          scorePerQuestion: 100,
          questions: [
            {
              type: 'mcq',
              prompt: 'Musyawarah memilih ketua kelas mencerminkan pengamalan sila ke...',
              options: ['Sila ke-2', 'Sila ke-3', 'Sila ke-4', 'Sila ke-5'],
              correctIndex: 2
            }
          ]
        },
        {
          id: 'w6',
          title: 'Video Animasi Siklus Air & Hujan',
          category: 'Video Pembelajaran',
          jenisPermainan: 'Petualangan edukasi',
          jenjang: 'SD/MI',
          kelas: 'Kelas 5',
          fase: 'Fase C',
          mapel: 'IPAS',
          author: 'ETI, S.Pd.SD',
          school: 'SDN 3 Bangunharja',
          kecamatan: 'Kawali',
          plays: 194,
          featured: false,
          popular: false,
          status: 'approved',
          createdAt: 1733010000000,
          emoji: '🌧️',
          gradient: 'from-sky-600 to-teal-500',
          desc: 'Penjelasan visual evaporasi, kondensasi, dan presipitasi disertai kuis cek pemahaman.',
          timePerQuestion: 25,
          scorePerQuestion: 100,
          questions: [
            {
              type: 'mcq',
              prompt: 'Proses perubahan uap air menjadi titik-titik awan di langit disebut...',
              options: ['Evaporasi', 'Kondensasi', 'Presipitasi', 'Infiltrasi'],
              correctIndex: 1
            }
          ]
        },
        {
          id: 'w7',
          title: 'Poster Literasi Numerasi Sekolah Ramah Anak',
          category: 'Poster Pendidikan',
          jenisPermainan: 'Permainan kelompok',
          jenjang: 'PAUD/TK',
          kelas: 'TK B',
          fase: 'Fondasi',
          mapel: 'Seni Budaya',
          author: 'Siti Rahmawati, S.Pd.',
          school: 'TK Pertiwi Panjalu',
          kecamatan: 'Panjalu',
          plays: 142,
          featured: false,
          popular: false,
          status: 'pending',
          createdAt: 1733020000000,
          emoji: '🎨',
          gradient: 'from-emerald-600 to-lime-500',
          desc: 'Media visual warna-warni untuk mengenalkan warna, bentuk, dan keceriaan belajar anak usia dini.',
          timePerQuestion: 25,
          scorePerQuestion: 100,
          questions: [
            {
              type: 'image_guess',
              prompt: 'Bentuk geometris apakah yang memiliki 3 sisi dan 3 sudut?',
              visual: '🔺',
              options: ['Segitiga', 'Persegi', 'Lingkaran', 'Persegi Panjang'],
              correctIndex: 0
            }
          ]
        }
      ],
      webBelajarList: [
        { name: 'Wordwall', desc: 'Buat kuis, roda acak, dan permainan kosakata interaktif dengan cepat.', url: 'https://wordwall.net/', badge: 'Game Interaktif', color: 'bg-blue-600' },
        { name: 'Canva for Education', desc: 'Desain poster, infografis, presentasi, dan LKPD menarik gratis untuk guru.', url: 'https://www.canva.com/education/', badge: 'Desain & Slide', color: 'bg-cyan-600' },
        { name: 'Quizizz', desc: 'Evaluasi formatif seru dengan mode kuis langsung maupun tugas mandiri.', url: 'https://quizizz.com/', badge: 'Kuis & Evaluasi', color: 'bg-indigo-600' },
        { name: 'Kahoot!', desc: 'Permainan kuis kompetitif untuk menghidupkan suasana kelas.', url: 'https://kahoot.com/', badge: 'Kuis Kelas', color: 'bg-purple-600' },
        { name: 'PhET Simulations', desc: 'Simulasi interaktif sains dan matematika berbasis riset laboratorium.', url: 'https://phet.colorado.edu/', badge: 'Simulasi Sains', color: 'bg-amber-600' },
        { name: 'GeoGebra', desc: 'Visualisasi aljabar, geometri, dan grafik matematika secara dinamis.', url: 'https://www.geogebra.org/', badge: 'Matematika Visual', color: 'bg-green-600' },
        { name: 'Scratch', desc: 'Belajar pemrograman visual dan membuat cerita/game interaktif siswa.', url: 'https://scratch.mit.edu/', badge: 'Coding Siswa', color: 'bg-orange-600' },
        { name: 'Rumah Belajar / Kemdikbud', desc: 'Sumber belajar digital, laboratorium maya, dan kelas digital resmi.', url: 'https://sumber.belajar.kemdikbud.go.id/', badge: 'Portal Resmi', color: 'bg-emerald-700' }
      ],
      reviews: [
        {
          id: 'r1',
          name: 'Asep Kurniawan, S.Pd.',
          school: 'SDN 1 Ciamis • Kec. Ciamis',
          type: 'Ulasan & Saran',
          rating: 5,
          message: 'Sangat membantu saat mengajar di kelas! Anak-anak langsung antusias memainkan kuis pecahan pakai HP masing-masing.',
          time: 'Baru saja'
        },
        {
          id: 'r2',
          name: 'Nani Suryani, M.Pd.',
          school: 'SDN 2 Kawali • Kec. Kawali',
          type: 'Ide Inovasi Kelas',
          rating: 5,
          message: 'Ide seru: padukan fitur Mabar Yuk mode Dua Tim untuk lomba cepat tepat IPAS antarbaris tempat duduk di kelas.',
          time: '2 jam lalu'
        }
      ],
      // Builder state
      builderQuestions: [
        {
          type: 'mcq',
          prompt: 'Ibu kota Kabupaten Ciamis adalah...',
          options: ['Ciamis', 'Bandung', 'Garut', 'Tasikmalaya'],
          correctIndex: 0
        }
      ],
      // Mabar state
      mabar: {
        roomCode: 'CMS-2026',
        mode: 'Kelompok',
        activeGameId: null,
        questionIndex: 0,
        players: [
          { id: 'p1', name: 'Kelompok Galuh A', team: 'Tim Biru Ciamis', score: 300 },
          { id: 'p2', name: 'Kelompok Tatar B', team: 'Tim Hijau Galuh', score: 250 },
          { id: 'p3', name: 'Raka (Kelas 4)', team: 'Tim Biru Ciamis', score: 200 }
        ]
      },
      // Game player active session
      playerSession: {
        work: null,
        qIdx: 0,
        score: 0,
        timerId: null,
        secondsLeft: 25,
        wordChoice: []
      }
    };

    // =========================================================
    // 2. TOAST NOTIFICATION & NAVIGATION
    // =========================================================
    function showToast(message, type = 'info') {
      const container = document.getElementById('toastContainer');
      const id = 'toast-' + Date.now() + Math.random().toString(36).slice(2, 6);
      const styles = {
        success: 'bg-green-700 text-white border-green-500',
        error: 'bg-red-700 text-white border-red-500',
        warning: 'bg-amber-400 text-slate-950 border-amber-500',
        info: 'bg-blue-800 text-white border-blue-600'
      };
      const el = document.createElement('div');
      el.id = id;
      el.className = `${styles[type] || styles.info} border px-4 py-3 rounded-2xl shadow-xl text-xs sm:text-sm font-bold flex items-center justify-between gap-3 pointer-events-auto transition-all duration-300`;
      el.innerHTML = `<span>${escapeHtml(message)}</span><button onclick="document.getElementById('${id}')?.remove()" class="opacity-80 hover:opacity-100">✕</button>`;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transform = 'translateY(8px)';
        setTimeout(() => el.remove(), 300);
      }, 3600);
    }

    function navigateTo(pageId) {
      state.currentPage = pageId;
      document.querySelectorAll('.page-section').forEach(sec => sec.classList.add('hidden'));
      const target = document.getElementById('page-' + pageId);
      if (target) target.classList.remove('hidden');

      // Highlight desktop nav
      document.querySelectorAll('.nav-link').forEach(btn => {
        const active = btn.getAttribute('data-nav') === pageId;
        btn.classList.toggle('text-blue-700', active);
        btn.classList.toggle('bg-blue-50', active);
      });

      window.scrollTo({ top: 0, behavior: 'smooth' });

      // Refresh view-specific content
      if (pageId === 'beranda') renderBeranda();
      if (pageId === 'jelajah') renderFilteredGames();
      if (pageId === 'buat-game') renderBuilderView();
      if (pageId === 'mabar') renderMabarView();
      if (pageId === 'galeri') renderGaleriView();
      if (pageId === 'web-belajar') renderWebBelajarView();
      if (pageId === 'komunitas') renderKomunitasView();
      if (pageId === 'ruang-guru') renderRuangGuruView();
      if (pageId === 'admin') renderAdminView();

      lucide.createIcons();
    }

    function toggleMobileMenu() {
      const menu = document.getElementById('mobileMenu');
      menu.classList.toggle('hidden');
      lucide.createIcons();
    }

    function openAuthOrCreateModal() {
      if (!state.currentGuru) {
        showToast('Silakan masuk atau daftar di Ruang Guru terlebih dahulu, atau buat game langsung!', 'info');
        navigateTo('ruang-guru');
      } else {
        openGuruAddMediaModal();
      }
    }

    // =========================================================
    // 3. BERANDA RENDERING
    // =========================================================
    function handleHeroSearch(e) {
      e.preventDefault();
      const val = document.getElementById('heroSearchInput').value.trim();
      state.activeFilters.search = val;
      document.getElementById('filterSearch').value = val;
      navigateTo('jelajah');
    }

    function renderBeranda() {
      const approvedWorks = state.works.filter(w => w.status === 'approved');
      const gamesOnly = approvedWorks.filter(w => w.category === 'Game Edukasi' || (w.questions && w.questions.length > 0));
      const totalPlays = state.works.reduce((sum, w) => sum + (w.plays || 0), 0);

      // Stats Grid
      document.getElementById('homeStatsGrid').innerHTML = `
        <div class="bg-white/15 backdrop-blur border border-white/20 rounded-2xl p-4 flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-amber-400 text-slate-950 flex items-center justify-center shrink-0">
            <i data-lucide="gamepad-2" class="w-6 h-6"></i>
          </div>
          <div>
            <p class="text-2xl sm:text-3xl font-display font-extrabold text-white">${approvedWorks.length} Karya</p>
            <p class="text-xs sm:text-sm text-blue-100">${totalPlays.toLocaleString('id-ID')} kali dimainkan siswa</p>
          </div>
        </div>
        <div class="bg-white/15 backdrop-blur border border-white/20 rounded-2xl p-4 flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-green-500 text-white flex items-center justify-center shrink-0">
            <i data-lucide="users" class="w-6 h-6"></i>
          </div>
          <div>
            <p class="text-2xl sm:text-3xl font-display font-extrabold text-white">${state.guruAccounts.length} Guru</p>
            <p class="text-xs sm:text-sm text-blue-100">Kontributor aktif Kabupaten Ciamis</p>
          </div>
        </div>
        <div class="bg-white/15 backdrop-blur border border-white/20 rounded-2xl p-4 flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-blue-500 text-white flex items-center justify-center shrink-0">
            <i data-lucide="school" class="w-6 h-6"></i>
          </div>
          <div>
            <p class="text-2xl sm:text-3xl font-display font-extrabold text-white">${state.participatingSchoolsCount} Sekolah</p>
            <p class="text-xs sm:text-sm text-blue-100">${state.kecamatanList.length} Kecamatan terhubung</p>
          </div>
        </div>
      `;

      // Announcement strip
      document.getElementById('announcementStrip').innerHTML = `
        <div class="flex items-center gap-2.5 text-xs sm:text-sm font-semibold text-amber-950">
          <span class="px-2.5 py-0.5 rounded-lg bg-amber-400 text-slate-950 font-extrabold text-xs shrink-0">INFO MCB</span>
          <span>${escapeHtml(state.announcement)}</span>
        </div>
        <button onclick="navigateTo('komunitas')" class="text-xs font-bold text-blue-700 hover:underline shrink-0">Kirim Ide →</button>
      `;

      // Featured quick box in hero
      const topGame = [...gamesOnly].sort((a, b) => b.plays - a.plays)[0];
      if (topGame) {
        document.getElementById('heroFeaturedGameBox').innerHTML = `
          <div class="min-w-0">
            <span class="text-[10px] font-extrabold uppercase tracking-wider text-green-700">Game Unggulan Hari Ini</span>
            <p class="font-display font-bold text-sm text-slate-900 truncate">${escapeHtml(topGame.title)}</p>
            <p class="text-xs text-slate-500 truncate">${escapeHtml(topGame.mapel)} • ${escapeHtml(topGame.kelas)}</p>
          </div>
          <button onclick="launchGameById('${topGame.id}')" class="px-4 py-2.5 rounded-xl bg-blue-700 hover:bg-blue-800 text-white font-extrabold text-xs shrink-0 flex items-center gap-1 shadow">
            <i data-lucide="play" class="w-3.5 h-3.5 fill-current"></i> MAIN
          </button>
        `;
      }

      // Game Terbaru
      const newest = [...gamesOnly].sort((a, b) => b.createdAt - a.createdAt).slice(0, 3);
      document.getElementById('berandaGameTerbaru').innerHTML = newest.map(g => renderGameCardHtml(g)).join('');

      // Game Paling Populer
      const popular = [...gamesOnly].sort((a, b) => b.plays - a.plays).slice(0, 3);
      document.getElementById('berandaGamePopuler').innerHTML = popular.map(g => renderGameCardHtml(g)).join('');

      // Media Pembelajaran Pilihan
      const featuredMedia = approvedWorks.filter(w => w.featured).slice(0, 3);
      document.getElementById('berandaMediaPilihan').innerHTML = featuredMedia.map(w => renderWorkHighlightCardHtml(w)).join('');

      // Karya Guru Kabupaten Ciamis
      document.getElementById('berandaKaryaGuru').innerHTML = approvedWorks.slice(0, 4).map(w => `
        <div class="bg-white rounded-2xl border border-slate-200 p-4 flex flex-col justify-between shadow-sm hover:border-blue-300 transition">
          <div>
            <div class="flex items-center justify-between gap-2 mb-2">
              <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-green-50 text-green-700 border border-green-200">${escapeHtml(w.category)}</span>
              <span class="text-[11px] font-semibold text-slate-500">${escapeHtml(w.jenjang)}</span>
            </div>
            <h3 class="font-display font-bold text-base text-slate-900 line-clamp-1">${escapeHtml(w.title)}</h3>
            <p class="text-xs text-slate-600 mt-1 line-clamp-2">${escapeHtml(w.desc)}</p>
          </div>
          <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-xs">
            <div class="truncate pr-2">
              <p class="font-bold text-slate-800 truncate">${escapeHtml(w.author)}</p>
              <p class="text-slate-500 truncate">${escapeHtml(w.school)} (${escapeHtml(w.kecamatan)})</p>
            </div>
            <button onclick="launchGameById('${w.id}')" class="px-3 py-1.5 rounded-lg bg-blue-700 hover:bg-blue-800 text-white font-bold shrink-0">MAIN</button>
          </div>
        </div>
      `).join('');

      lucide.createIcons();
    }

    function renderGameCardHtml(game) {
      return `
        <div class="game-card bg-white rounded-2xl border border-slate-200 overflow-hidden flex flex-col justify-between shadow-sm">
          <div>
            <!-- Cover Banner -->
            <div class="h-36 bg-gradient-to-br ${game.gradient || 'from-blue-600 to-green-600'} p-4 flex flex-col justify-between text-white relative">
              <div class="flex items-center justify-between gap-2">
                <span class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-black/25 backdrop-blur">${escapeHtml(game.jenisPermainan || game.category)}</span>
                <span class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-amber-300 text-slate-950">${escapeHtml(game.jenjang)}</span>
              </div>
              <div class="flex items-end justify-between">
                <span class="text-4xl drop-shadow">${game.emoji || '🎮'}</span>
                <span class="text-xs font-semibold bg-white/20 px-2.5 py-0.5 rounded-full">▶ ${(game.plays || 0).toLocaleString('id-ID')} main</span>
              </div>
            </div>

            <!-- Card Body -->
            <div class="p-4 space-y-2">
              <div class="flex flex-wrap items-center gap-1.5 text-xs font-bold">
                <span class="px-2 py-0.5 rounded-md bg-blue-50 text-blue-700">${escapeHtml(game.mapel)}</span>
                <span class="px-2 py-0.5 rounded-md bg-green-50 text-green-700">${escapeHtml(game.kelas)}${game.fase ? ' • ' + escapeHtml(game.fase) : ''}</span>
              </div>
              <h3 class="font-display font-extrabold text-lg text-slate-900 leading-snug">${escapeHtml(game.title)}</h3>
              <p class="text-xs sm:text-sm text-slate-600 line-clamp-2">${escapeHtml(game.desc)}</p>
            </div>
          </div>

          <!-- Footer with Teacher & MAIN Button -->
          <div class="px-4 py-3 bg-slate-50 border-t border-slate-100 flex items-center justify-between gap-2">
            <div class="min-w-0">
              <p class="text-xs font-bold text-slate-800 truncate">${escapeHtml(game.author)}</p>
              <p class="text-[11px] text-slate-500 truncate">${escapeHtml(game.school)}</p>
            </div>
            <button onclick="launchGameById('${game.id}')" class="px-4 py-2 rounded-xl bg-gradient-to-r from-blue-700 to-blue-600 hover:from-blue-800 hover:to-blue-700 text-white font-extrabold text-xs sm:text-sm shadow-sm transition active:scale-95 flex items-center gap-1.5 shrink-0">
              <i data-lucide="play" class="w-4 h-4 fill-current text-amber-300"></i>
              <span>MAIN</span>
            </button>
          </div>
        </div>
      `;
    }

    function renderWorkHighlightCardHtml(work) {
      return `
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm flex flex-col justify-between">
          <div class="space-y-2.5">
            <div class="flex items-center justify-between">
              <span class="text-2xl">${work.emoji || '📘'}</span>
              <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-blue-100 text-blue-800">${escapeHtml(work.category)}</span>
            </div>
            <h3 class="font-display font-bold text-lg text-slate-900">${escapeHtml(work.title)}</h3>
            <p class="text-xs sm:text-sm text-slate-600 line-clamp-2">${escapeHtml(work.desc)}</p>
          </div>
          <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
            <div class="text-xs min-w-0">
              <p class="font-bold text-slate-800 truncate">${escapeHtml(work.author)}</p>
              <p class="text-slate-500 truncate">${escapeHtml(work.school)}</p>
            </div>
            <button onclick="launchGameById('${work.id}')" class="px-3.5 py-2 rounded-xl bg-green-600 hover:bg-green-700 text-white font-bold text-xs shrink-0">
              Buka & Main
            </button>
          </div>
        </div>
      `;
    }

    // =========================================================
    // 4. JELAJAH GAME & MULTI-FILTER (JENJANG, SD KELAS/FASE, MAPEL)
    // =========================================================
    function initFilterControls() {
      // Jenjang pills
      document.getElementById('jenjangFilterGroup').innerHTML = JENJANG_LIST.map(j => {
        const active = state.activeFilters.jenjang === j;
        return `<button type="button" onclick="setFilterJenjang('${j}')" class="px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition ${active ? 'bg-blue-700 text-white shadow-sm' : 'bg-slate-100 text-slate-700 hover:bg-slate-200'}">${j}</button>`;
      }).join('');

      // Kelas SD pills
      document.getElementById('kelasSdGroup').innerHTML = KELAS_SD_LIST.map(k => {
        const active = state.activeFilters.kelasSd === k;
        return `<button type="button" onclick="setFilterKelasSd('${k}')" class="px-2.5 py-1 rounded-lg text-xs font-bold transition ${active ? 'bg-green-600 text-white' : 'bg-white text-slate-700 border border-blue-200 hover:bg-blue-100'}">${k}</button>`;
      }).join('');

      // Fase SD pills
      document.getElementById('faseSdGroup').innerHTML = FASE_SD_LIST.map(f => {
        const active = state.activeFilters.faseSd === f;
        return `<button type="button" onclick="setFilterFaseSd('${f}')" class="px-2.5 py-1 rounded-lg text-xs font-bold transition ${active ? 'bg-amber-400 text-slate-950' : 'bg-white text-slate-700 border border-blue-200 hover:bg-blue-100'}">${f}</button>`;
      }).join('');

      // Mapel horizontal pills
      document.getElementById('mapelFilterGroup').innerHTML = MAPEL_LIST.map(m => {
        const active = state.activeFilters.mapel === m;
        return `<button type="button" onclick="setFilterMapel('${m}')" class="px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition ${active ? 'bg-green-700 text-white' : 'bg-slate-100 text-slate-700 hover:bg-slate-200'}">${m}</button>`;
      }).join('');

      // Show SD filter box whenever Jenjang is 'Semua Jenjang' or 'SD/MI'
      const showSd = state.activeFilters.jenjang === 'Semua Jenjang' || state.activeFilters.jenjang === 'SD/MI';
      document.getElementById('sdSpecificFilters').classList.toggle('hidden', !showSd);
    }

    function setFilterJenjang(val) {
      state.activeFilters.jenjang = val;
      if (val !== 'SD/MI' && val !== 'Semua Jenjang') {
        state.activeFilters.kelasSd = 'Semua Kelas';
        state.activeFilters.faseSd = 'Semua Fase';
      }
      initFilterControls();
      renderFilteredGames();
      lucide.createIcons();
    }

    function setFilterKelasSd(val) {
      state.activeFilters.kelasSd = val;
      if (val !== 'Semua Kelas') {
        state.activeFilters.jenjang = 'SD/MI';
      }
      initFilterControls();
      renderFilteredGames();
      lucide.createIcons();
    }

    function setFilterFaseSd(val) {
      state.activeFilters.faseSd = val;
      if (val !== 'Semua Fase') {
        state.activeFilters.jenjang = 'SD/MI';
      }
      initFilterControls();
      renderFilteredGames();
      lucide.createIcons();
    }

    function setFilterMapel(val) {
      state.activeFilters.mapel = val;
      initFilterControls();
      renderFilteredGames();
    }

    function resetGameFilters() {
      state.activeFilters = {
        jenjang: 'Semua Jenjang',
        kelasSd: 'Semua Kelas',
        faseSd: 'Semua Fase',
        mapel: 'Semua Mata Pelajaran',
        jenis: 'ALL',
        sort: 'newest',
        search: ''
      };
      document.getElementById('filterSearch').value = '';
      document.getElementById('filterJenis').value = 'ALL';
      document.getElementById('filterSort').value = 'newest';
      initFilterControls();
      renderFilteredGames();
      lucide.createIcons();
      showToast('Filter dikembalikan ke semula.', 'info');
    }

    function renderFilteredGames() {
      initFilterControls();
      const search = (document.getElementById('filterSearch')?.value ?? state.activeFilters.search).toLowerCase().trim();
      const jenis = document.getElementById('filterJenis')?.value ?? state.activeFilters.jenis;
      const sort = document.getElementById('filterSort')?.value ?? state.activeFilters.sort;
      state.activeFilters.search = search;
      state.activeFilters.jenis = jenis;
      state.activeFilters.sort = sort;

      let list = state.works.filter(w => w.status === 'approved');

      if (state.activeFilters.jenjang !== 'Semua Jenjang') {
        list = list.filter(w => w.jenjang === state.activeFilters.jenjang);
      }
      if (state.activeFilters.kelasSd !== 'Semua Kelas') {
        list = list.filter(w => (w.kelas || '').toLowerCase().includes(state.activeFilters.kelasSd.toLowerCase()));
      }
      if (state.activeFilters.faseSd !== 'Semua Fase') {
        list = list.filter(w => (w.fase || '').toLowerCase().includes(state.activeFilters.faseSd.toLowerCase()));
      }
      if (state.activeFilters.mapel !== 'Semua Mata Pelajaran') {
        list = list.filter(w => w.mapel === state.activeFilters.mapel);
      }
      if (jenis !== 'ALL') {
        list = list.filter(w => (w.jenisPermainan || '') === jenis);
      }
      if (search) {
        list = list.filter(w =>
          w.title.toLowerCase().includes(search) ||
          w.desc.toLowerCase().includes(search) ||
          w.mapel.toLowerCase().includes(search) ||
          w.author.toLowerCase().includes(search) ||
          w.school.toLowerCase().includes(search)
        );
      }

      if (sort === 'popular') list.sort((a, b) => (b.plays || 0) - (a.plays || 0));
      else if (sort === 'title') list.sort((a, b) => a.title.localeCompare(b.title, 'id'));
      else list.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));

      document.getElementById('gameResultCount').textContent = `Menampilkan ${list.length} media / game edukasi`;

      const grid = document.getElementById('jelajahGamesGrid');
      if (list.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full bg-white rounded-2xl border border-dashed border-slate-300 p-10 text-center space-y-3">
            <p class="font-display font-bold text-lg text-slate-800">Belum ada media yang cocok dengan filter ini</p>
            <p class="text-sm text-slate-500">Coba ubah kata kunci pencarian atau reset filter untuk melihat semua game.</p>
            <button onclick="resetGameFilters()" class="px-4 py-2 rounded-xl bg-blue-700 text-white font-bold text-sm">Reset Filter</button>
          </div>
        `;
      } else {
        grid.innerHTML = list.map(item => renderGameCardHtml(item)).join('');
      }
      lucide.createIcons();
    }

    // =========================================================
    // 5. FITUR BUAT GAME & CSV IMPORT
    // =========================================================
    function renderBuilderView() {
      const mapelSelect = document.getElementById('builderMapel');
      mapelSelect.innerHTML = MAPEL_LIST.filter(m => m !== 'Semua Mata Pelajaran')
        .map(m => `<option value="${m}">${m}</option>`).join('');
      toggleBuilderSdFields();
      renderQuestionInputs();
      renderBuilderQuestionsList();
    }

    function toggleBuilderSdFields() {
      const j = document.getElementById('builderJenjang').value;
      document.getElementById('builderSdBox').classList.toggle('hidden', j !== 'SD/MI');
    }

    function renderQuestionInputs() {
      const type = document.getElementById('qTypeSelect').value;
      const box = document.getElementById('qDynamicFields');

      if (type === 'mcq') {
        box.innerHTML = `
          <div class="grid sm:grid-cols-2 gap-2.5">
            <input id="mcqOpt0" type="text" placeholder="Pilihan A" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
            <input id="mcqOpt1" type="text" placeholder="Pilihan B" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
            <input id="mcqOpt2" type="text" placeholder="Pilihan C" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
            <input id="mcqOpt3" type="text" placeholder="Pilihan D" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Jawaban Benar</label>
            <select id="mcqCorrect" class="px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white outline-none">
              <option value="0">Pilihan A</option>
              <option value="1">Pilihan B</option>
              <option value="2">Pilihan C</option>
              <option value="3">Pilihan D</option>
            </select>
          </div>
        `;
      } else if (type === 'tf') {
        box.innerHTML = `
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Kunci Jawaban Benar / Salah</label>
            <select id="tfCorrect" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white outline-none">
              <option value="0">Benar</option>
              <option value="1">Salah</option>
            </select>
          </div>
        `;
      } else if (type === 'image_guess') {
        box.innerHTML = `
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Emoji / Ilustrasi Tebak Gambar</label>
            <input id="imgVisual" type="text" placeholder="Contoh: 🌋🔥 atau 🦋🌸" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
          </div>
          <div class="grid sm:grid-cols-2 gap-2.5">
            <input id="imgOpt0" type="text" placeholder="Opsi 1" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
            <input id="imgOpt1" type="text" placeholder="Opsi 2" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
            <input id="imgOpt2" type="text" placeholder="Opsi 3" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
            <input id="imgOpt3" type="text" placeholder="Opsi 4" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Jawaban Benar</label>
            <select id="imgCorrect" class="px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white outline-none">
              <option value="0">Opsi 1</option>
              <option value="1">Opsi 2</option>
              <option value="2">Opsi 3</option>
              <option value="3">Opsi 4</option>
            </select>
          </div>
        `;
      } else if (type === 'word_order') {
        box.innerHTML = `
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Kata Target Benar (Tanpa Spasi, Huruf Kapital)</label>
            <input id="wordTarget" type="text" placeholder="Contoh: CIAMIS" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm uppercase outline-none" />
          </div>
        `;
      } else if (type === 'match') {
        box.innerHTML = `
          <div class="grid sm:grid-cols-2 gap-2.5">
            <input id="matchLeft" type="text" placeholder="Pasangan Kiri (Contoh: Ibu Kota Jabar)" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
            <input id="matchRight0" type="text" placeholder="Pasangan Benar (Contoh: Bandung)" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
            <input id="matchRight1" type="text" placeholder="Pengecoh 1" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
            <input id="matchRight2" type="text" placeholder="Pengecoh 2" class="px-3 py-2 rounded-xl border border-slate-300 text-sm outline-none" />
          </div>
        `;
      }
    }

    function addQuestionToBuilder() {
      const type = document.getElementById('qTypeSelect').value;
      const prompt = document.getElementById('qPromptInput').value.trim();
      if (!prompt) {
        showToast('Mohon isi teks pertanyaan terlebih dahulu.', 'warning');
        return;
      }

      let qObj = { type, prompt };

      if (type === 'mcq') {
        const opts = [0, 1, 2, 3].map(i => document.getElementById('mcqOpt' + i).value.trim());
        if (opts.some(o => !o)) {
          showToast('Lengkapi semua 4 pilihan jawaban.', 'warning');
          return;
        }
        qObj.options = opts;
        qObj.correctIndex = parseInt(document.getElementById('mcqCorrect').value, 10);
      } else if (type === 'tf') {
        qObj.options = ['Benar', 'Salah'];
        qObj.correctIndex = parseInt(document.getElementById('tfCorrect').value, 10);
      } else if (type === 'image_guess') {
        const visual = document.getElementById('imgVisual').value.trim() || '🧩';
        const opts = [0, 1, 2, 3].map(i => document.getElementById('imgOpt' + i).value.trim());
        if (opts.some(o => !o)) {
          showToast('Lengkapi semua opsi tebak gambar.', 'warning');
          return;
        }
        qObj.visual = visual;
        qObj.options = opts;
        qObj.correctIndex = parseInt(document.getElementById('imgCorrect').value, 10);
      } else if (type === 'word_order') {
        const ans = document.getElementById('wordTarget').value.trim().toUpperCase().replace(/\s+/g, '');
        if (ans.length < 2) {
          showToast('Masukkan kata target minimal 2 huruf.', 'warning');
          return;
        }
        const chars = ans.split('');
        for (let i = chars.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [chars[i], chars[j]] = [chars[j], chars[i]];
        }
        if (chars.join('') === ans) chars.reverse();
        qObj.scrambled = chars;
        qObj.answer = ans;
      } else if (type === 'match') {
        const left = document.getElementById('matchLeft').value.trim();
        const right0 = document.getElementById('matchRight0').value.trim();
        const right1 = document.getElementById('matchRight1').value.trim() || 'Pilihan Lain A';
        const right2 = document.getElementById('matchRight2').value.trim() || 'Pilihan Lain B';
        if (!left || !right0) {
          showToast('Isi pasangan kiri dan pasangan benar.', 'warning');
          return;
        }
        qObj.prompt = `${prompt} — Jodohkan: "${left}"`;
        qObj.options = [right0, right1, right2];
        qObj.correctIndex = 0;
      }

      state.builderQuestions.push(qObj);
      document.getElementById('qPromptInput').value = '';
      renderQuestionInputs();
      renderBuilderQuestionsList();
      showToast('Soal berhasil ditambahkan!', 'success');
    }

    function renderBuilderQuestionsList() {
      document.getElementById('builderQCount').textContent = state.builderQuestions.length;
      const list = document.getElementById('builderQuestionsList');
      if (state.builderQuestions.length === 0) {
        list.innerHTML = `<p class="text-sm text-slate-500 text-center py-6">Belum ada soal. Tambahkan soal di atas atau impor file CSV.</p>`;
        return;
      }
      list.innerHTML = state.builderQuestions.map((q, idx) => `
        <div class="p-3.5 rounded-xl border border-slate-200 bg-slate-50 flex items-start justify-between gap-3">
          <div class="min-w-0">
            <span class="text-[11px] font-bold px-2 py-0.5 rounded bg-blue-100 text-blue-800 uppercase">Soal ${idx + 1} • ${q.type}</span>
            <p class="font-semibold text-sm text-slate-900 mt-1">${escapeHtml(q.prompt)}</p>
            ${q.answer ? `<p class="text-xs text-green-700 font-bold mt-0.5">Jawaban: ${escapeHtml(q.answer)}</p>` : ''}
            ${q.options ? `<p class="text-xs text-green-700 font-bold mt-0.5">Kunci: ${escapeHtml(q.options[q.correctIndex ?? 0])}</p>` : ''}
          </div>
          <button onclick="removeBuilderQuestion(${idx})" class="text-red-600 hover:bg-red-50 p-1.5 rounded-lg shrink-0" title="Hapus Soal">
            <i data-lucide="trash-2" class="w-4 h-4"></i>
          </button>
        </div>
      `).join('');
      lucide.createIcons();
    }

    function removeBuilderQuestion(idx) {
      state.builderQuestions.splice(idx, 1);
      renderBuilderQuestionsList();
    }

    function clearBuilderQuestions() {
      state.builderQuestions = [];
      renderBuilderQuestionsList();
    }

    function handleCsvUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (ev) {
        const lines = ev.target.result.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
        let added = 0;
        lines.forEach((line, i) => {
          const cols = line.split(',').map(c => c.trim());
          if (i === 0 && cols[0].toLowerCase().includes('pertanyaan')) return;
          if (cols.length >= 6) {
            const ansIdx = Math.max(0, Math.min(3, (parseInt(cols[5], 10) || 1) - 1));
            state.builderQuestions.push({
              type: 'mcq',
              prompt: cols[0],
              options: [cols[1], cols[2], cols[3], cols[4]],
              correctIndex: ansIdx
            });
            added++;
          }
        });
        renderBuilderQuestionsList();
        showToast(`${added} soal berhasil diimpor dari CSV!`, 'success');
      };
      reader.readAsText(file);
    }

    function downloadSampleCsv() {
      const sample = [
        'pertanyaan,opsi1,opsi2,opsi3,opsi4,jawaban_benar',
        'Situs bersejarah Kerajaan Galuh berada di kecamatan...,Kawali,Ciamis,Lakbok,Banjarsari,1',
        'Hasil dari 12 + 18 adalah...,25,30,35,40,2'
      ].join('\n');
      const blob = new Blob([sample], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'contoh-soal-mcb-ciamis.csv';
      a.click();
      URL.revokeObjectURL(url);
      showToast('File contoh CSV diunduh.', 'info');
    }

    function buildDraftWorkObject() {
      const title = document.getElementById('builderTitle').value.trim() || 'Game Edukasi Guru Ciamis';
      const jenjang = document.getElementById('builderJenjang').value;
      const mapel = document.getElementById('builderMapel').value;
      const kelas = jenjang === 'SD/MI' ? document.getElementById('builderKelas').value : jenjang;
      const fase = jenjang === 'SD/MI' ? document.getElementById('builderFase').value : '';
      const jenisPermainan = document.getElementById('builderJenis').value;
      const timePerQuestion = parseInt(document.getElementById('builderTime').value, 10) || 25;
      const scorePerQuestion = parseInt(document.getElementById('builderScore').value, 10) || 100;
      const desc = document.getElementById('builderDesc').value.trim() || `Media pembelajaran interaktif ${mapel} untuk ${kelas}.`;

      const qs = state.builderQuestions.length > 0
        ? state.builderQuestions
        : [{ type: 'mcq', prompt: 'Contoh soal siap main: 5 + 5 = ?', options: ['8', '10', '12', '15'], correctIndex: 1 }];

      return {
        id: 'w-' + Date.now(),
        title,
        category: 'Game Edukasi',
        jenisPermainan,
        jenjang,
        kelas,
        fase,
        mapel,
        author: state.currentGuru ? state.currentGuru.name : 'Guru Kontributor MCB',
        school: state.currentGuru ? state.currentGuru.school : 'Sekolah di Kab. Ciamis',
        kecamatan: state.currentGuru ? state.currentGuru.kecamatan : 'Ciamis',
        plays: 1,
        featured: false,
        popular: false,
        status: 'approved',
        createdAt: Date.now(),
        emoji: '🎯',
        gradient: 'from-blue-600 to-green-600',
        desc,
        timePerQuestion,
        scorePerQuestion,
        questions: qs
      };
    }

    function openPreviewCurrentBuilder() {
      const draft = buildDraftWorkObject();
      openGamePlayerWithWork(draft, true);
    }

    function publishBuiltGame() {
      const title = document.getElementById('builderTitle').value.trim();
      if (!title) {
        showToast('Mohon beri judul game sebelum dipublikasikan.', 'warning');
        return;
      }
      if (state.builderQuestions.length === 0) {
        showToast('Tambahkan minimal 1 soal terlebih dahulu.', 'warning');
        return;
      }
      const newWork = buildDraftWorkObject();
      state.works.unshift(newWork);
      showToast(`Game "${newWork.title}" berhasil dipublikasikan ke MCB!`, 'success');
      navigateTo('jelajah');
    }

    // =========================================================
    // 6. PLAYABLE GAME ENGINE MODAL (SUPPORTS MCQ, TF, IMG, WORD)
    // =========================================================
    function launchGameById(id) {
      const work = state.works.find(w => w.id === id);
      if (!work) return;
      work.plays = (work.plays || 0) + 1;
      openGamePlayerWithWork(work, false);
    }

    function openGamePlayerWithWork(work, isPreview) {
      clearInterval(state.playerSession.timerId);
      const questions = (work.questions && work.questions.length > 0)
        ? work.questions
        : [{ type: 'mcq', prompt: work.desc, options: ['Lanjut Belajar', 'Ulangi'], correctIndex: 0 }];

      state.playerSession = {
        work: { ...work, questions },
        qIdx: 0,
        score: 0,
        timerId: null,
        secondsLeft: work.timePerQuestion || 25,
        wordChoice: [],
        isPreview
      };

      document.getElementById('playerGameTitle').textContent = work.title + (isPreview ? ' (Pratinjau)' : '');
      document.getElementById('playerGameMeta').textContent = `${work.mapel} • ${work.kelas} • ${work.author}`;
      document.getElementById('playerScoreDisplay').textContent = '0';
      document.getElementById('gamePlayerModal').classList.remove('hidden');
      renderPlayerQuestion();
      lucide.createIcons();
    }

    function closeGamePlayer() {
      clearInterval(state.playerSession.timerId);
      document.getElementById('gamePlayerModal').classList.add('hidden');
      if (state.currentPage === 'beranda') renderBeranda();
      if (state.currentPage === 'jelajah') renderFilteredGames();
    }

    function renderPlayerQuestion() {
      clearInterval(state.playerSession.timerId);
      const sess = state.playerSession;
      const qs = sess.work.questions;
      const q = qs[sess.qIdx];
      sess.secondsLeft = sess.work.timePerQuestion || 25;
      sess.wordChoice = [];

      document.getElementById('playerProgressText').textContent = `Soal ${sess.qIdx + 1} dari ${qs.length}`;
      document.getElementById('playerSecondsLeft').textContent = sess.secondsLeft;

      sess.timerId = setInterval(() => {
        sess.secondsLeft--;
        const secEl = document.getElementById('playerSecondsLeft');
        if (secEl) secEl.textContent = sess.secondsLeft;
        if (sess.secondsLeft <= 0) {
          clearInterval(sess.timerId);
          advancePlayerQuestion(false, 'Waktu habis!');
        }
      }, 1000);

      const stage = document.getElementById('playerStageBody');
      if (q.type === 'word_order') {
        renderWordOrderStage(stage, q);
      } else {
        stage.innerHTML = `
          ${q.visual ? `<div class="text-5xl text-center py-2 bg-blue-50 rounded-2xl border border-blue-100">${escapeHtml(q.visual)}</div>` : ''}
          <h4 class="font-display font-bold text-lg sm:text-xl text-slate-900 leading-snug">${escapeHtml(q.prompt)}</h4>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            ${(q.options || []).map((opt, idx) => `
              <button onclick="handleOptionAnswer(${idx})" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-blue-600 hover:bg-blue-50 text-left font-bold text-sm sm:text-base text-slate-800 transition active:scale-[0.99]">
                ${escapeHtml(opt)}
              </button>
            `).join('')}
          </div>
          <div id="playerFeedbackBox" class="hidden p-3.5 rounded-xl text-sm font-bold"></div>
        `;
      }
    }

    function renderWordOrderStage(stage, q) {
      const sess = state.playerSession;
      const chosenStr = sess.wordChoice.map(i => q.scrambled[i]).join('');
      stage.innerHTML = `
        <h4 class="font-display font-bold text-lg sm:text-xl text-slate-900">${escapeHtml(q.prompt)}</h4>
        <div class="min-h-[54px] p-3 rounded-2xl bg-blue-50 border-2 border-dashed border-blue-300 flex items-center justify-center font-display font-extrabold text-xl tracking-widest text-blue-900">
          ${chosenStr || 'Ketuk huruf di bawah...'}
        </div>
        <div class="flex flex-wrap justify-center gap-2">
          ${q.scrambled.map((ch, idx) => {
            const used = sess.wordChoice.includes(idx);
            return `<button onclick="toggleWordLetter(${idx})" ${used ? 'disabled' : ''} class="w-11 h-11 rounded-xl font-display font-extrabold text-base border-2 transition ${used ? 'bg-slate-100 text-slate-300 border-slate-200' : 'bg-white hover:bg-amber-50 border-blue-300 text-slate-900 shadow-sm'}">${ch}</button>`;
          }).join('')}
        </div>
        <div class="flex items-center justify-between pt-2">
          <button onclick="resetWordChoice()" class="px-3.5 py-2 rounded-xl bg-slate-100 text-slate-700 font-bold text-xs">Ulangi Huruf</button>
          <button onclick="submitWordAnswer()" class="px-5 py-2.5 rounded-xl bg-green-600 hover:bg-green-700 text-white font-bold text-sm">Periksa Jawaban</button>
        </div>
        <div id="playerFeedbackBox" class="hidden p-3.5 rounded-xl text-sm font-bold"></div>
      `;
    }

    function toggleWordLetter(idx) {
      const sess = state.playerSession;
      if (!sess.wordChoice.includes(idx)) {
        sess.wordChoice.push(idx);
        renderWordOrderStage(document.getElementById('playerStageBody'), sess.work.questions[sess.qIdx]);
      }
    }

    function resetWordChoice() {
      state.playerSession.wordChoice = [];
      renderWordOrderStage(document.getElementById('playerStageBody'), state.playerSession.work.questions[state.playerSession.qIdx]);
    }

    function submitWordAnswer() {
      const sess = state.playerSession;
      const q = sess.work.questions[sess.qIdx];
      const ans = sess.wordChoice.map(i => q.scrambled[i]).join('');
      const isCorrect = ans === q.answer;
      advancePlayerQuestion(isCorrect, isCorrect ? 'Hebat! Susunan kata tepat!' : `Kurang tepat. Jawaban benar: ${q.answer}`);
    }

    function handleOptionAnswer(selectedIdx) {
      const sess = state.playerSession;
      const q = sess.work.questions[sess.qIdx];
      const isCorrect = selectedIdx === (q.correctIndex ?? 0);
      const rightText = q.options ? q.options[q.correctIndex ?? 0] : '';
      advancePlayerQuestion(isCorrect, isCorrect ? 'Tepat sekali! Kerja bagus!' : `Belum tepat. Jawaban benar: ${rightText}`);
    }

    function advancePlayerQuestion(isCorrect, msg) {
      clearInterval(state.playerSession.timerId);
      const sess = state.playerSession;
      if (isCorrect) {
        sess.score += (sess.work.scorePerQuestion || 100);
        document.getElementById('playerScoreDisplay').textContent = sess.score;
      }

      const fb = document.getElementById('playerFeedbackBox');
      if (fb) {
        fb.classList.remove('hidden');
        fb.className = `p-3.5 rounded-xl text-sm font-bold ${isCorrect ? 'bg-green-100 text-green-900 border border-green-300' : 'bg-amber-100 text-amber-950 border border-amber-300'}`;
        fb.textContent = msg;
      }

      setTimeout(() => {
        if (sess.qIdx + 1 < sess.work.questions.length) {
          sess.qIdx++;
          renderPlayerQuestion();
        } else {
          renderGameSummary();
        }
      }, 1100);
    }

    function renderGameSummary() {
      const sess = state.playerSession;
      const maxScore = sess.work.questions.length * (sess.work.scorePerQuestion || 100);
      document.getElementById('playerStageBody').innerHTML = `
        <div class="text-center py-4 space-y-4">
          <div class="text-5xl">🏆</div>
          <h4 class="font-display font-extrabold text-2xl text-slate-900">Permainan Selesai!</h4>
          <p class="text-sm text-slate-600">Kamu telah menyelesaikan <strong>${escapeHtml(sess.work.title)}</strong></p>
          <div class="inline-block bg-blue-50 border-2 border-blue-200 rounded-2xl px-8 py-4">
            <span class="block text-xs font-bold uppercase text-blue-700">Total Skor Kamu</span>
            <span class="font-display font-extrabold text-3xl text-green-700">${sess.score}</span>
            <span class="text-xs text-slate-500"> / ${maxScore}</span>
          </div>
          <div class="flex flex-wrap justify-center gap-3 pt-2">
            <button onclick="openGamePlayerWithWork(state.playerSession.work, state.playerSession.isPreview)" class="px-5 py-2.5 rounded-xl bg-blue-700 hover:bg-blue-800 text-white font-bold text-sm">
              Main Lagi
            </button>
            <button onclick="closeGamePlayer()" class="px-5 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold text-sm">
              Kembali
            </button>
          </div>
        </div>
      `;
    }

    // =========================================================
    // 7. FITUR MABAR YUK (MULTIPLAYER CLASSROOM ROOM)
    // =========================================================
    function renderMabarView() {
      document.getElementById('mabarRoomCodeDisplay').textContent = state.mabar.roomCode;
      const sel = document.getElementById('mabarGameSelect');
      const games = state.works.filter(w => w.status === 'approved' && w.questions && w.questions.length > 0);
      sel.innerHTML = games.map(g => `<option value="${g.id}">${escapeHtml(g.title)} (${escapeHtml(g.kelas)})</option>`).join('');
      if (!state.mabar.activeGameId && games[0]) state.mabar.activeGameId = games[0].id;
      if (state.mabar.activeGameId) sel.value = state.mabar.activeGameId;

      renderMabarLeaderboard();
    }

    function generateNewMabarCode() {
      const code = 'CMS-' + Math.floor(1000 + Math.random() * 9000);
      state.mabar.roomCode = code;
      document.getElementById('mabarRoomCodeDisplay').textContent = code;
      showToast(`Kode room baru dibuat: ${code}`, 'success');
    }

    function setMabarMode(mode) {
      state.mabar.mode = mode;
      document.querySelectorAll('.mabar-mode-btn').forEach(btn => {
        const active = btn.getAttribute('data-mabar-mode') === mode;
        btn.className = active
          ? 'mabar-mode-btn py-2.5 px-2 rounded-xl border-2 border-blue-600 bg-blue-50 text-blue-800 font-bold text-xs sm:text-sm'
          : 'mabar-mode-btn py-2.5 px-2 rounded-xl border border-slate-200 bg-white text-slate-700 font-bold text-xs sm:text-sm';
      });
      const badge = document.getElementById('mabarModeBadge');
      if (badge) badge.textContent = 'Mode: ' + mode;
    }

    function startMabarSession() {
      const gameId = document.getElementById('mabarGameSelect').value;
      state.mabar.activeGameId = gameId;
      state.mabar.questionIndex = 0;
      document.getElementById('mabarLiveStage').classList.remove('hidden');
      renderMabarHostQuestion();
      showToast(`Ronde Mabar Yuk dimulai (Kode: ${state.mabar.roomCode})!`, 'success');
    }

    function renderMabarHostQuestion() {
      const game = state.works.find(w => w.id === state.mabar.activeGameId);
      if (!game || !game.questions || !game.questions.length) return;
      const q = game.questions[state.mabar.questionIndex % game.questions.length];
      document.getElementById('mabarRoundInfo').textContent = `Soal ${(state.mabar.questionIndex % game.questions.length) + 1} / ${game.questions.length}`;
      document.getElementById('mabarModeBadge').textContent = `Mode: ${state.mabar.mode}`;
      document.getElementById('mabarCurrentQuestion').textContent = q.prompt;

      const optsBox = document.getElementById('mabarCurrentOptions');
      const opts = q.options || (q.answer ? [q.answer, 'Opsi Lain A', 'Opsi Lain B', 'Opsi Lain C'] : ['Benar', 'Salah']);
      optsBox.innerHTML = opts.map((o, idx) => `
        <button onclick="awardMabarAnswer(${idx === (q.correctIndex ?? 0)})" class="p-3 rounded-xl bg-slate-800 hover:bg-blue-700 text-left text-xs sm:text-sm font-bold border border-slate-700 transition">
          ${escapeHtml(o)}
        </button>
      `).join('');
    }

    function awardMabarAnswer(isRight) {
      if (!state.mabar.players.length) return;
      const topPlayer = [...state.mabar.players].sort((a, b) => b.score - a.score)[0];
      if (isRight) {
        topPlayer.score += 100;
        showToast(`Jawaban benar! +100 poin untuk ${topPlayer.name}`, 'success');
      } else {
        showToast('Jawaban kurang tepat pada ronde ini.', 'warning');
      }
      renderMabarLeaderboard();
    }

    function nextMabarQuestion() {
      state.mabar.questionIndex++;
      renderMabarHostQuestion();
    }

    function resetMabarScores() {
      state.mabar.players.forEach(p => p.score = 0);
      renderMabarLeaderboard();
      showToast('Skor papan peringkat direset.', 'info');
    }

    function joinMabarRoom() {
      const name = document.getElementById('studentJoinName').value.trim();
      const team = document.getElementById('studentJoinTeam').value;
      if (!name) {
        showToast('Masukkan nama siswa atau nama kelompok.', 'warning');
        return;
      }
      state.mabar.players.push({
        id: 'p-' + Date.now(),
        name,
        team,
        score: 50
      });
      document.getElementById('studentJoinName').value = '';
      renderMabarLeaderboard();
      showToast(`${name} bergabung ke room ${state.mabar.roomCode}!`, 'success');
    }

    function addSimulatedStudent() {
      const sampleNames = ['Bintang Ciamis', 'Kelompok Kujang', 'Alya SDN 3', 'Fajar SMPN 2', 'Tim Harapan Jaya'];
      const pick = sampleNames[Math.floor(Math.random() * sampleNames.length)] + ' #' + Math.floor(10 + Math.random() * 89);
      const teams = ['Tim Biru Ciamis', 'Tim Hijau Galuh', 'Individu'];
      state.mabar.players.push({
        id: 'sim-' + Date.now() + Math.random().toString(36).slice(2, 5),
        name: pick,
        team: teams[Math.floor(Math.random() * teams.length)],
        score: Math.floor(1 + Math.random() * 4) * 100
      });
      renderMabarLeaderboard();
    }

    function renderMabarLeaderboard() {
      const sorted = [...state.mabar.players].sort((a, b) => b.score - a.score);
      document.getElementById('mabarPlayerCount').textContent = `${sorted.length} Peserta`;
      const box = document.getElementById('mabarLeaderboard');
      if (sorted.length === 0) {
        box.innerHTML = `<p class="text-sm text-slate-500 text-center py-6">Belum ada peserta di room ini.</p>`;
        return;
      }
      box.innerHTML = sorted.map((p, idx) => `
        <div class="flex items-center justify-between p-3 rounded-xl border ${idx === 0 ? 'bg-amber-50 border-amber-300' : 'bg-slate-50 border-slate-200'}">
          <div class="flex items-center gap-3 min-w-0">
            <span class="w-7 h-7 rounded-lg font-display font-extrabold text-xs flex items-center justify-center ${idx === 0 ? 'bg-amber-400 text-slate-950' : 'bg-blue-100 text-blue-800'}">#${idx + 1}</span>
            <div class="min-w-0">
              <p class="font-bold text-sm text-slate-900 truncate">${escapeHtml(p.name)}</p>
              <p class="text-[11px] text-slate-500 truncate">${escapeHtml(p.team)}</p>
            </div>
          </div>
          <span class="font-display font-extrabold text-base text-blue-800">${p.score} pts</span>
        </div>
      `).join('');
    }

    // =========================================================
    // 8. GALERI KARYA GURU CIAMIS & WEB BELAJAR
    // =========================================================
    function renderGaleriView() {
      document.getElementById('galeriCategoryPills').innerHTML = GALERI_CATEGORIES.map(cat => {
        const active = state.activeGalleryCategory === cat;
        return `<button onclick="setGalleryCategory('${cat}')" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition ${active ? 'bg-blue-700 text-white shadow-sm' : 'bg-white text-slate-700 border border-slate-200 hover:bg-slate-100'}">${cat}</button>`;
      }).join('');

      let items = state.works.filter(w => w.status === 'approved');
      if (state.activeGalleryCategory !== 'Semua Karya') {
        items = items.filter(w => w.category === state.activeGalleryCategory);
      }

      document.getElementById('galeriWorksGrid').innerHTML = items.map(w => `
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm flex flex-col justify-between hover:border-blue-300 transition">
          <div class="space-y-2.5">
            <div class="flex items-center justify-between gap-2">
              <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-blue-50 text-blue-700">${escapeHtml(w.category)}</span>
              <span class="text-xs font-semibold text-slate-500">${escapeHtml(w.jenjang)} • ${escapeHtml(w.mapel)}</span>
            </div>
            <h3 class="font-display font-bold text-lg text-slate-900">${w.emoji || '📘'} ${escapeHtml(w.title)}</h3>
            <p class="text-xs sm:text-sm text-slate-600">${escapeHtml(w.desc)}</p>
          </div>
          <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
            <div class="text-xs min-w-0">
              <p class="font-bold text-slate-800 truncate">${escapeHtml(w.author)}</p>
              <p class="text-slate-500 truncate">${escapeHtml(w.school)} • Kec. ${escapeHtml(w.kecamatan)}</p>
            </div>
            <button onclick="launchGameById('${w.id}')" class="px-3.5 py-2 rounded-xl bg-green-600 hover:bg-green-700 text-white font-bold text-xs shrink-0">
              Buka
            </button>
          </div>
        </div>
      `).join('');
    }

    function setGalleryCategory(cat) {
      state.activeGalleryCategory = cat;
      renderGaleriView();
    }

    function renderWebBelajarView() {
      document.getElementById('webBelajarGrid').innerHTML = state.webBelajarList.map(item => `
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm flex flex-col justify-between hover:border-blue-300 transition">
          <div class="space-y-2.5">
            <span class="inline-block text-[11px] font-bold px-2.5 py-1 rounded-full text-white ${item.color}">${escapeHtml(item.badge)}</span>
            <h3 class="font-display font-extrabold text-lg text-slate-900">${escapeHtml(item.name)}</h3>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${escapeHtml(item.desc)}</p>
          </div>
          <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="mt-4 inline-flex items-center justify-center gap-1.5 w-full py-2.5 rounded-xl bg-blue-50 hover:bg-blue-100 text-blue-700 font-bold text-xs sm:text-sm transition">
            <span>Kunjungi Platform</span>
            <i data-lucide="external-link" class="w-4 h-4"></i>
          </a>
        </div>
      `).join('');
      lucide.createIcons();
    }

    // =========================================================
    // 9. KOMUNITAS & ULASAN
    // =========================================================
    function renderKomunitasView() {
      const box = document.getElementById('communityReviewsList');
      box.innerHTML = state.reviews.map(r => `
        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm space-y-2">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <p class="font-bold text-sm text-slate-900">${escapeHtml(r.name)}</p>
              <p class="text-xs text-slate-500">${escapeHtml(r.school)}</p>
            </div>
            <div class="flex items-center gap-2">
              <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-blue-50 text-blue-700">${escapeHtml(r.type)}</span>
              <span class="text-xs font-bold text-amber-500">${'★'.repeat(r.rating)}${'☆'.repeat(5 - r.rating)}</span>
            </div>
          </div>
          <p class="text-sm text-slate-700 leading-relaxed">${escapeHtml(r.message)}</p>
          <p class="text-[11px] text-slate-400">${escapeHtml(r.time)}</p>
        </div>
      `).join('');
    }

    function submitCommunityReview(e) {
      e.preventDefault();
      const name = document.getElementById('revName').value.trim();
      const school = document.getElementById('revSchool').value.trim();
      const type = document.getElementById('revType').value;
      const rating = parseInt(document.getElementById('revRating').value, 10) || 5;
      const message = document.getElementById('revMessage').value.trim();

      state.reviews.unshift({
        id: 'r-' + Date.now(),
        name,
        school,
        type,
        rating,
        message,
        time: 'Baru saja'
      });
      e.target.reset();
      renderKomunitasView();
      showToast('Terima kasih! Masukan & ide kamu telah terkirim.', 'success');
    }

    // =========================================================
    // 10. RUANG GURU (AUTH, PROFIL & KELOLA KARYA SENDIRI)
    // =========================================================
    function initGuruAuthDropdowns() {
      const sel = document.getElementById('quickGuruSelect');
      sel.innerHTML = `<option value="">-- Pilih Guru Demo Cepat --</option>` +
        state.guruAccounts.map(g => `<option value="${g.email}">${escapeHtml(g.name)} — ${escapeHtml(g.school)}</option>`).join('');

      const kecSel = document.getElementById('regGuruKecamatan');
      kecSel.innerHTML = state.kecamatanList.map(k => `<option value="${k}">${k}</option>`).join('');

      const workMapel = document.getElementById('workMapelInput');
      workMapel.innerHTML = MAPEL_LIST.filter(m => m !== 'Semua Mata Pelajaran').map(m => `<option value="${m}">${m}</option>`).join('');
    }

    function switchGuruAuthTab(tab) {
      const isLogin = tab === 'login';
      document.getElementById('guruLoginForm').classList.toggle('hidden', !isLogin);
      document.getElementById('guruRegisterForm').classList.toggle('hidden', isLogin);
      document.getElementById('tabLoginGuru').className = isLogin
        ? 'flex-1 py-2 rounded-lg text-sm font-bold bg-white text-blue-700 shadow-sm'
        : 'flex-1 py-2 rounded-lg text-sm font-bold text-slate-600';
      document.getElementById('tabRegisterGuru').className = !isLogin
        ? 'flex-1 py-2 rounded-lg text-sm font-bold bg-white text-green-700 shadow-sm'
        : 'flex-1 py-2 rounded-lg text-sm font-bold text-slate-600';
    }

    function fillQuickGuru() {
      const email = document.getElementById('quickGuruSelect').value;
      if (email) document.getElementById('loginGuruEmail').value = email;
    }

    function handleGuruLogin(e) {
      e.preventDefault();
      const email = document.getElementById('loginGuruEmail').value.trim().toLowerCase();
      let found = state.guruAccounts.find(g => g.email.toLowerCase() === email);
      if (!found) {
        found = {
          id: 'g-' + Date.now(),
          name: email.split('@')[0].replace(/\./g, ' ').replace(/\b\w/g, c => c.toUpperCase()) + ', S.Pd.',
          email,
          school: 'Sekolah di Kab. Ciamis',
          kecamatan: 'Ciamis',
          jenjang: 'SD/MI',
          verified: false
        };
        state.guruAccounts.push(found);
      }
      state.currentGuru = found;
      renderRuangGuruView();
      showToast(`Selamat datang di Ruang Guru, ${found.name}!`, 'success');
    }

    function handleGuruRegister(e) {
      e.preventDefault();
      const newGuru = {
        id: 'g-' + Date.now(),
        name: document.getElementById('regGuruName').value.trim(),
        email: document.getElementById('regGuruEmail').value.trim(),
        school: document.getElementById('regGuruSchool').value.trim(),
        kecamatan: document.getElementById('regGuruKecamatan').value,
        jenjang: document.getElementById('regGuruJenjang').value,
        verified: false
      };
      state.guruAccounts.push(newGuru);
      state.currentGuru = newGuru;
      renderRuangGuruView();
      showToast('Akun guru berhasil didaftarkan!', 'success');
    }

    function handleGuruLogout() {
      state.currentGuru = null;
      renderRuangGuruView();
      showToast('Anda keluar dari Ruang Guru.', 'info');
    }

    function renderRuangGuruView() {
      initGuruAuthDropdowns();
      const authCard = document.getElementById('guruAuthCard');
      const dashView = document.getElementById('guruDashboardView');

      if (!state.currentGuru) {
        authCard.classList.remove('hidden');
        dashView.classList.add('hidden');
        return;
      }

      authCard.classList.add('hidden');
      dashView.classList.remove('hidden');

      const g = state.currentGuru;
      const initials = g.name.split(' ').slice(0, 2).map(p => p[0]).join('').toUpperCase();
      document.getElementById('guruAvatarInitials').textContent = initials || 'GC';
      document.getElementById('guruProfileName').textContent = g.name;
      document.getElementById('guruProfileMeta').textContent = `${g.school} • Kec. ${g.kecamatan} • Jenjang ${g.jenjang} • ${g.email}`;

      const badge = document.getElementById('guruVerifiedBadge');
      badge.textContent = g.verified ? '✓ Kontributor Terverifikasi' : 'Menunggu Verifikasi Admin';
      badge.className = g.verified
        ? 'text-xs font-bold px-2.5 py-0.5 rounded-full bg-green-100 text-green-800'
        : 'text-xs font-bold px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-800';

      const myWorks = state.works.filter(w => w.author === g.name);
      const myPlays = myWorks.reduce((acc, w) => acc + (w.plays || 0), 0);

      document.getElementById('guruStatsRow').innerHTML = `
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <p class="text-xs font-bold text-slate-500 uppercase">Total Karya Saya</p>
          <p class="font-display text-2xl font-extrabold text-blue-700 mt-1">${myWorks.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <p class="text-xs font-bold text-slate-500 uppercase">Total Dimainkan Siswa</p>
          <p class="font-display text-2xl font-extrabold text-green-700 mt-1">${myPlays.toLocaleString('id-ID')}x</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <p class="text-xs font-bold text-slate-500 uppercase">Wilayah Mengajar</p>
          <p class="font-display text-lg font-extrabold text-slate-900 mt-1">Kec. ${escapeHtml(g.kecamatan)}</p>
        </div>
      `;

      const listEl = document.getElementById('guruWorksList');
      if (myWorks.length === 0) {
        listEl.innerHTML = `<p class="text-sm text-slate-500 text-center py-6">Anda belum mengunggah karya. Klik "Tambah Game / Media" atau "Buat Game Interaktif".</p>`;
      } else {
        listEl.innerHTML = myWorks.map(w => `
          <div class="p-4 rounded-2xl border border-slate-200 bg-slate-50 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="min-w-0">
              <div class="flex flex-wrap items-center gap-2">
                <span class="font-display font-bold text-base text-slate-900">${escapeHtml(w.title)}</span>
                <span class="text-[11px] font-bold px-2 py-0.5 rounded-full ${w.status === 'approved' ? 'bg-green-100 text-green-700' : 'bg-amber-100 text-amber-800'}">${w.status === 'approved' ? 'Tayang' : 'Pending'}</span>
              </div>
              <p class="text-xs text-slate-500 mt-0.5">${escapeHtml(w.category)} • ${escapeHtml(w.mapel)} • ${escapeHtml(w.kelas)} • ${(w.plays || 0)}x dimainkan</p>
            </div>
            <div class="flex flex-wrap items-center gap-2 shrink-0">
              <button onclick="copyWorkShareLink('${w.id}')" class="px-3 py-1.5 rounded-xl bg-blue-50 hover:bg-blue-100 text-blue-700 text-xs font-bold flex items-center gap-1">
                <i data-lucide="copy" class="w-3.5 h-3.5"></i> Salin Link
              </button>
              <button onclick="openEditWorkModal('${w.id}')" class="px-3 py-1.5 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-slate-700 text-xs font-bold">Edit</button>
              <button onclick="deleteGuruWork('${w.id}')" class="px-3 py-1.5 rounded-xl bg-red-50 hover:bg-red-100 text-red-700 text-xs font-bold">Hapus</button>
            </div>
          </div>
        `).join('');
      }
      lucide.createIcons();
    }

    function openGuruAddMediaModal() {
      document.getElementById('guruMediaModalTitle').textContent = 'Tambah Karya / Game Baru';
      document.getElementById('guruMediaForm').reset();
      document.getElementById('editWorkId').value = '';
      document.getElementById('guruMediaModal').classList.remove('hidden');
    }

    function openEditWorkModal(id) {
      const w = state.works.find(item => item.id === id);
      if (!w) return;
      document.getElementById('guruMediaModalTitle').textContent = 'Edit Karya';
      document.getElementById('editWorkId').value = w.id;
      document.getElementById('workTitleInput').value = w.title;
      document.getElementById('workCategoryInput').value = w.category;
      document.getElementById('workJenjangInput').value = w.jenjang;
      document.getElementById('workKelasInput').value = w.kelas;
      document.getElementById('workMapelInput').value = w.mapel;
      document.getElementById('workLinkInput').value = w.link || '';
      document.getElementById('workDescInput').value = w.desc;
      document.getElementById('guruMediaModal').classList.remove('hidden');
    }

    function closeGuruMediaModal() {
      document.getElementById('guruMediaModal').classList.add('hidden');
    }

    function saveGuruMedia(e) {
      e.preventDefault();
      const editId = document.getElementById('editWorkId').value;
      const title = document.getElementById('workTitleInput').value.trim();
      const category = document.getElementById('workCategoryInput').value;
      const jenjang = document.getElementById('workJenjangInput').value;
      const kelas = document.getElementById('workKelasInput').value.trim();
      const mapel = document.getElementById('workMapelInput').value;
      const link = document.getElementById('workLinkInput').value.trim();
      const desc = document.getElementById('workDescInput').value.trim();

      if (editId) {
        const target = state.works.find(w => w.id === editId);
        if (target) {
          target.title = title;
          target.category = category;
          target.jenjang = jenjang;
          target.kelas = kelas;
          target.mapel = mapel;
          target.link = link;
          target.desc = desc;
        }
        showToast('Karya berhasil diperbarui!', 'success');
      } else {
        state.works.unshift({
          id: 'w-' + Date.now(),
          title,
          category,
          jenisPermainan: 'Kuis interaktif',
          jenjang,
          kelas,
          fase: '',
          mapel,
          author: state.currentGuru ? state.currentGuru.name : 'Guru Ciamis',
          school: state.currentGuru ? state.currentGuru.school : 'Sekolah Ciamis',
          kecamatan: state.currentGuru ? state.currentGuru.kecamatan : 'Ciamis',
          plays: 0,
          featured: true,
          popular: false,
          status: 'approved',
          createdAt: Date.now(),
          emoji: '📚',
          gradient: 'from-blue-600 to-green-600',
          desc,
          link,
          timePerQuestion: 25,
          scorePerQuestion: 100,
          questions: [
            { type: 'mcq', prompt: `Pertanyaan latihan untuk ${title}:`, options: ['Jawaban A', 'Jawaban B', 'Jawaban C', 'Jawaban D'], correctIndex: 0 }
          ]
        });
        showToast('Karya baru berhasil ditambahkan!', 'success');
      }
      closeGuruMediaModal();
      renderRuangGuruView();
    }

    function deleteGuruWork(id) {
      state.works = state.works.filter(w => w.id !== id);
      renderRuangGuruView();
      showToast('Karya telah dihapus.', 'info');
    }

    function copyWorkShareLink(id) {
      const shareText = `${window.location.origin}${window.location.pathname}?game=${id}`;
      const temp = document.createElement('input');
      temp.value = shareText;
      document.body.appendChild(temp);
      temp.select();
      document.execCommand('copy');
      document.body.removeChild(temp);
      showToast('Tautan game disalin untuk dibagikan ke siswa!', 'success');
    }

    // =========================================================
    // 11. FITUR ADMINISTRATOR MCB
    // =========================================================
    function renderAdminView() {
      const totalPlays = state.works.reduce((sum, w) => sum + (w.plays || 0), 0);
      const pendingCount = state.works.filter(w => w.status === 'pending').length;

      document.getElementById('adminStatsGrid').innerHTML = `
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <p class="text-xs font-bold text-slate-500">Total Karya</p>
          <p class="font-display text-2xl font-extrabold text-blue-700 mt-1">${state.works.length}</p>
          <p class="text-[11px] text-amber-700 font-semibold">${pendingCount} menunggu moderasi</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <p class="text-xs font-bold text-slate-500">Akun Guru</p>
          <p class="font-display text-2xl font-extrabold text-green-700 mt-1">${state.guruAccounts.length}</p>
          <p class="text-[11px] text-slate-500">${state.guruAccounts.filter(g => g.verified).length} terverifikasi</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <p class="text-xs font-bold text-slate-500">Total Permainan</p>
          <p class="font-display text-2xl font-extrabold text-slate-900 mt-1">${totalPlays.toLocaleString('id-ID')}</p>
          <p class="text-[11px] text-slate-500">Sesi aktif siswa & kelas</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <p class="text-xs font-bold text-slate-500">Kecamatan Ciamis</p>
          <p class="font-display text-2xl font-extrabold text-blue-800 mt-1">${state.kecamatanList.length}</p>
          <p class="text-[11px] text-slate-500">${state.participatingSchoolsCount} sekolah</p>
        </div>
      `;

      document.getElementById('adminAnnouncementInput').value = state.announcement;
      document.getElementById('adminKecamatanChips').innerHTML = state.kecamatanList.map(k =>
        `<span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-blue-50 text-blue-800 border border-blue-200">${escapeHtml(k)}</span>`
      ).join('');

      renderAdminWorks();
      renderAdminGurus();
      renderAdminReviews();
    }

    function switchAdminTab(tab) {
      document.querySelectorAll('.admin-panel').forEach(p => p.classList.add('hidden'));
      document.getElementById('adminTab-' + tab).classList.remove('hidden');
      document.querySelectorAll('.admin-tab-btn').forEach(btn => {
        const active = btn.getAttribute('data-admin-tab') === tab;
        btn.className = active
          ? 'admin-tab-btn px-4 py-2 rounded-xl text-sm font-bold bg-blue-700 text-white'
          : 'admin-tab-btn px-4 py-2 rounded-xl text-sm font-bold bg-white text-slate-700 border border-slate-200';
      });
    }

    function renderAdminWorks() {
      document.getElementById('adminWorksList').innerHTML = state.works.map(w => `
        <div class="p-4 rounded-2xl border border-slate-200 flex flex-col md:flex-row md:items-center justify-between gap-3">
          <div>
            <div class="flex items-center gap-2">
              <span class="font-bold text-sm text-slate-900">${escapeHtml(w.title)}</span>
              <span class="text-[11px] font-bold px-2 py-0.5 rounded-full ${w.status === 'approved' ? 'bg-green-100 text-green-800' : 'bg-amber-100 text-amber-800'}">${w.status}</span>
            </div>
            <p class="text-xs text-slate-500">${escapeHtml(w.author)} • ${escapeHtml(w.school)} • ${escapeHtml(w.category)}</p>
          </div>
          <div class="flex flex-wrap gap-2">
            <button onclick="setWorkStatusAdmin('${w.id}', 'approved')" class="px-3 py-1.5 rounded-xl bg-green-600 hover:bg-green-700 text-white text-xs font-bold">Setujui</button>
            <button onclick="setWorkStatusAdmin('${w.id}', 'pending')" class="px-3 py-1.5 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-bold">Pending</button>
            <button onclick="deleteWorkAdmin('${w.id}')" class="px-3 py-1.5 rounded-xl bg-red-50 hover:bg-red-100 text-red-700 text-xs font-bold">Hapus</button>
          </div>
        </div>
      `).join('');
    }

    function setWorkStatusAdmin(id, status) {
      const w = state.works.find(item => item.id === id);
      if (w) {
        w.status = status;
        renderAdminView();
        showToast(`Status karya diubah menjadi ${status}.`, 'success');
      }
    }

    function deleteWorkAdmin(id) {
      state.works = state.works.filter(item => item.id !== id);
      renderAdminView();
      showToast('Karya dihapus oleh Admin.', 'info');
    }

    function renderAdminGurus() {
      document.getElementById('adminGuruList').innerHTML = state.guruAccounts.map(g => `
        <div class="p-4 rounded-2xl border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <p class="font-bold text-sm text-slate-900">${escapeHtml(g.name)}</p>
            <p class="text-xs text-slate-500">${escapeHtml(g.school)} • Kec. ${escapeHtml(g.kecamatan)} • ${escapeHtml(g.jenjang)} • ${escapeHtml(g.email)}</p>
          </div>
          <button onclick="toggleVerifyGuru('${g.id}')" class="px-3.5 py-1.5 rounded-xl text-xs font-bold ${g.verified ? 'bg-green-100 text-green-800' : 'bg-blue-700 text-white'}">
            ${g.verified ? '✓ Terverifikasi' : 'Verifikasi Akun'}
          </button>
        </div>
      `).join('');
    }

    function toggleVerifyGuru(id) {
      const g = state.guruAccounts.find(item => item.id === id);
      if (g) {
        g.verified = !g.verified;
        if (state.currentGuru && state.currentGuru.id === g.id) state.currentGuru.verified = g.verified;
        renderAdminView();
        showToast(`Status verifikasi ${g.name} diperbarui.`, 'success');
      }
    }

    function updateAdminAnnouncement(e) {
      e.preventDefault();
      state.announcement = document.getElementById('adminAnnouncementInput').value.trim();
      showToast('Pengumuman beranda berhasil disimpan!', 'success');
    }

    function addKecamatanAdmin(e) {
      e.preventDefault();
      const val = document.getElementById('newKecamatanInput').value.trim();
      if (!val) return;
      if (!state.kecamatanList.includes(val)) {
        state.kecamatanList.push(val);
        document.getElementById('newKecamatanInput').value = '';
        renderAdminView();
        showToast(`Kecamatan ${val} ditambahkan.`, 'success');
      }
    }

    function renderAdminReviews() {
      document.getElementById('adminReviewsList').innerHTML = state.reviews.map(r => `
        <div class="p-4 rounded-2xl border border-slate-200 flex items-start justify-between gap-3">
          <div>
            <p class="font-bold text-sm text-slate-900">${escapeHtml(r.name)} <span class="text-xs font-normal text-slate-500">(${escapeHtml(r.school)})</span></p>
            <p class="text-xs sm:text-sm text-slate-700 mt-1">${escapeHtml(r.message)}</p>
          </div>
          <button onclick="deleteReviewAdmin('${r.id}')" class="px-3 py-1 rounded-lg bg-red-50 text-red-700 text-xs font-bold shrink-0">Hapus</button>
        </div>
      `).join('');
    }

    function deleteReviewAdmin(id) {
      state.reviews = state.reviews.filter(r => r.id !== id);
      renderAdminView();
      showToast('Ulasan dihapus.', 'info');
    }

    function exportBackupJson() {
      const payload = JSON.stringify({
        exportedAt: new Date().toISOString(),
        portal: 'MCB - Media Ciamis Belajar',
        works: state.works,
        guruAccounts: state.guruAccounts,
        reviews: state.reviews,
        kecamatanList: state.kecamatanList
      }, null, 2);
      const blob = new Blob([payload], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'backup-mcb-ciamis.json';
      a.click();
      URL.revokeObjectURL(url);
      showToast('File backup JSON berhasil diunduh!', 'success');
    }

    // =========================================================
    // 12. HELPER & INITIALIZATION
    // =========================================================
    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    window.addEventListener('DOMContentLoaded', () => {
      initFilterControls();
      renderBeranda();
      lucide.createIcons();
    });
  </script>
</body>
</html>
