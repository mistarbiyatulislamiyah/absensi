<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Absensi Guru - MIS Tarbiyatul Islamiyah</title>
  <meta name="theme-color" content="#2E6F5E" />
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    :root {
      --sage: #2E6F5E;
      --sage-dark: #235649;
      --sage-light: #E8F1EE;
      --bg: #F6F7F5;
    }
    body {
      background-color: var(--bg);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      color: #1F2937;
      -webkit-tap-highlight-color: transparent;
    }
    .print-only { display: none !important; }
    @media print {
      body { background: #fff !important; color: #000 !important; }
      .no-print, #loginScreen, #appShell, .modal-backdrop { display: none !important; }
      .print-only.active-print { display: block !important; }
      @page { size: A4 portrait; margin: 12mm; }
    }
  </style>
</head>
<body class="min-h-screen flex justify-center">

  <!-- ==================== LAYAR LOGIN AWAL ==================== -->
  <div id="loginScreen" class="w-full max-w-md min-h-screen bg-[#F6F7F5] flex flex-col justify-center px-5 py-8">
    <div class="bg-white rounded-3xl shadow-sm border border-gray-100 p-6">
      <div class="flex flex-col items-center text-center mb-6">
        <div class="w-16 h-16 rounded-full bg-[#2E6F5E] text-white flex items-center justify-center font-bold text-2xl tracking-wide shadow-sm mb-3">MI</div>
        <h1 class="text-lg font-bold text-gray-900">MIS Tarbiyatul Islamiyah</h1>
        <p class="text-xs text-gray-500 mt-0.5">Sistem Absensi Guru & Honor • v3.2.3 Final</p>
      </div>

      <!-- Tab Peran -->
      <div class="grid grid-cols-3 gap-1.5 bg-[#F6F7F5] p-1 rounded-xl mb-5">
        <button type="button" onclick="setLoginRole('guru')" id="tabLoginGuru" class="py-2 rounded-lg text-xs font-semibold transition bg-[#2E6F5E] text-white">Guru</button>
        <button type="button" onclick="setLoginRole('kamad')" id="tabLoginKamad" class="py-2 rounded-lg text-xs font-semibold transition text-gray-600">Kamad</button>
        <button type="button" onclick="setLoginRole('admin')" id="tabLoginAdmin" class="py-2 rounded-lg text-xs font-semibold transition text-gray-600">Admin</button>
      </div>

      <div id="loginGuruSelectWrap" class="mb-4">
        <label class="block text-xs font-medium text-gray-700 mb-1.5">Pilih Nama Guru</label>
        <select id="loginGuruSelect" class="w-full rounded-xl border border-gray-200 bg-[#F6F7F5] px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-[#2E6F5E]/30"></select>
      </div>

      <div class="mb-4">
        <label class="block text-xs font-medium text-gray-700 mb-1.5" id="loginPinLabel">PIN Guru</label>
        <div class="relative">
          <input id="loginPinInput" type="password" inputmode="numeric" maxlength="6" placeholder="Masukkan PIN"
            class="w-full rounded-xl border border-gray-200 bg-[#F6F7F5] px-3.5 py-2.5 pr-16 text-sm focus:outline-none focus:ring-2 focus:ring-[#2E6F5E]/30" />
          <button type="button" onclick="togglePinVisibility('loginPinInput', this)" class="absolute right-3 top-1/2 -translate-y-1/2 text-xs font-medium text-[#2E6F5E]">Lihat</button>
        </div>
        <p id="loginPinHint" class="text-[11px] text-gray-400 mt-1.5">Demo: Guru <b>1234</b> • Kamad <b>8888</b> • Admin <b>9999</b></p>
      </div>

      <p id="loginError" class="hidden text-xs text-red-600 bg-red-50 border border-red-100 rounded-lg px-3 py-2 mb-4"></p>

      <button type="button" onclick="prosesLogin()" class="w-full bg-[#2E6F5E] hover:bg-[#235649] text-white font-semibold py-3 rounded-xl text-sm transition shadow-sm">
        Masuk ke Sistem
      </button>
      <p class="text-[11px] text-center text-gray-400 mt-4">Sesi login otomatis aktif selama 12 jam di perangkat ini.</p>
    </div>
  </div>

  <!-- ==================== APLIKASI UTAMA ==================== -->
  <div id="appShell" class="hidden w-full max-w-md min-h-screen bg-[#F6F7F5] relative flex flex-col">

    <!-- Header Sticky -->
    <header class="sticky top-0 z-30 bg-[#2E6F5E] text-white px-4 py-3 flex items-center justify-between shadow-sm">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-full bg-white text-[#2E6F5E] flex items-center justify-center font-bold text-sm shrink-0">MI</div>
        <div class="min-w-0">
          <div class="text-sm font-bold leading-tight truncate">MIS Tarbiyatul Islamiyah</div>
          <div id="headerRoleLabel" class="text-[11px] text-white/80 leading-tight">Mode Guru</div>
        </div>
      </div>
      <div class="flex items-center gap-2 shrink-0">
        <button type="button" onclick="tampilkanNotif()" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center" title="Notifikasi">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"/></svg>
        </button>
        <button type="button" onclick="logout()" class="px-3 py-1.5 rounded-lg bg-white/15 hover:bg-white/25 text-xs font-semibold">Keluar</button>
      </div>
    </header>

    <!-- Bar Status Online / Simulasi Offline -->
    <div class="bg-white border-b border-gray-100 px-4 py-2 flex items-center justify-between text-xs">
      <div class="flex items-center gap-2">
        <span id="statusDot" class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
        <span id="statusText" class="font-medium text-gray-700">Online</span>
      </div>
      <label class="flex items-center gap-2 cursor-pointer select-none text-gray-600">
        <span>Simulasi Offline</span>
        <input id="toggleOffline" type="checkbox" onchange="toggleOfflineMode()" class="sr-only peer">
        <div class="w-9 h-5 bg-gray-200 rounded-full peer peer-checked:bg-[#2E6F5E] relative transition">
          <span id="offlineKnob" class="absolute left-0.5 top-0.5 w-4 h-4 bg-white rounded-full transition-transform"></span>
        </div>
      </label>
    </div>

    <!-- Konten Utama -->
    <main class="flex-1 px-4 pt-4 pb-28 space-y-4">

      <!-- Toast Inline -->
      <div id="toastBox" class="hidden rounded-xl px-3.5 py-2.5 text-xs font-medium shadow-sm"></div>

      <!-- ==================== VIEW: GURU ==================== -->
      <div id="viewGuru" class="space-y-4">
        <!-- Kartu Profil -->
        <section id="secGuruBeranda" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100">
          <div class="flex items-center justify-between gap-3">
            <div class="flex items-center gap-3 min-w-0">
              <div id="guruAvatar" class="w-12 h-12 rounded-full bg-[#E8F1EE] text-[#2E6F5E] flex items-center justify-center font-bold text-base shrink-0">AM</div>
              <div class="min-w-0">
                <div id="guruNama" class="font-bold text-sm text-gray-900 truncate">Ali Musthafa, S.Kom</div>
                <div id="guruInfo" class="text-xs text-gray-500 truncate">G001 • Guru TIK / Operator</div>
              </div>
            </div>
            <button type="button" onclick="logout()" class="px-3 py-1.5 rounded-lg bg-[#E8F1EE] text-[#2E6F5E] text-xs font-semibold shrink-0">Ganti</button>
          </div>
          <div class="flex flex-wrap gap-2 mt-3">
            <span id="badgeModeAktif" class="px-2.5 py-1 rounded-full text-[11px] font-semibold bg-[#E8F1EE] text-[#2E6F5E]">KBM Harian</span>
            <span id="badgePanitiaStatus" class="hidden px-2.5 py-1 rounded-full text-[11px] font-semibold"></span>
          </div>
        </section>

        <!-- Kartu Lokasi & GPS -->
        <section class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100">
          <div class="flex items-center justify-between mb-3">
            <div class="flex items-center gap-2.5">
              <div class="w-9 h-9 rounded-xl bg-[#E8F1EE] text-[#2E6F5E] flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 21s-6-5.686-6-10a6 6 0 1112 0c0 4.314-6 10-6 10z"/><circle cx="12" cy="11" r="2.2"/></svg>
              </div>
              <div>
                <div class="text-xs font-bold text-gray-900">Lokasi & Radius GPS</div>
                <div id="gpsCoordText" class="text-[11px] text-gray-500">-7.0938, 113.6812</div>
              </div>
            </div>
            <span id="gpsBadge" class="px-2.5 py-1 rounded-full text-[11px] font-semibold bg-emerald-50 text-emerald-700">Dalam Radius</span>
          </div>
          <div class="grid grid-cols-2 gap-3 bg-[#F6F7F5] rounded-xl p-3 text-xs mb-3">
            <div><span class="text-gray-500 block">Jarak Anda:</span><b id="gpsJarakText" class="text-gray-900">18 meter</b></div>
            <div><span class="text-gray-500 block">Batas Radius:</span><b id="gpsRadiusText" class="text-gray-900">50 meter</b></div>
          </div>
          <div class="grid grid-cols-3 gap-2">
            <button type="button" onclick="setSimGps(18)" class="py-2 rounded-xl bg-[#E8F1EE] text-[#2E6F5E] text-[11px] font-semibold">Simulasi Dalam</button>
            <button type="button" onclick="setSimGps(120)" class="py-2 rounded-xl bg-amber-50 text-amber-700 text-[11px] font-semibold">Simulasi Luar</button>
            <button type="button" onclick="cekGpsAsli()" class="py-2 rounded-xl bg-gray-100 text-gray-700 text-[11px] font-semibold">GPS Asli</button>
          </div>
        </section>

        <!-- Grid Tombol Aksi 2x3 -->
        <section class="grid grid-cols-2 gap-3">
          <button type="button" onclick="mulaiAbsen('masuk')" class="text-left bg-[#2E6F5E] text-white rounded-2xl p-4 shadow-sm active:scale-[0.98] transition">
            <div class="w-9 h-9 rounded-xl bg-white/15 flex items-center justify-center mb-3">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M11 16l-4-4m0 0l4-4m-4 4h14m-5 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h7a3 3 0 013 3v1"/></svg>
            </div>
            <div class="text-sm font-bold">Absen Masuk</div>
            <div class="text-[11px] text-white/80">GPS & Kamera Selfie</div>
          </button>

          <button type="button" onclick="mulaiAbsen('pulang')" class="text-left bg-white text-gray-900 rounded-2xl p-4 shadow-sm border border-gray-100 active:scale-[0.98] transition">
            <div class="w-9 h-9 rounded-xl bg-[#E8F1EE] text-[#2E6F5E] flex items-center justify-center mb-3">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/></svg>
            </div>
            <div class="text-sm font-bold">Absen Pulang</div>
            <div class="text-[11px] text-gray-500">Selesai Tugas</div>
          </button>

          <button type="button" onclick="bukaModalQr()" class="text-left bg-white text-gray-900 rounded-2xl p-4 shadow-sm border border-gray-100 active:scale-[0.98] transition">
            <div class="w-9 h-9 rounded-xl bg-[#E8F1EE] text-[#2E6F5E] flex items-center justify-center mb-3">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><path d="M14 14h3v3h-3zm4 4h3v3h-3zm0-4h3"/></svg>
            </div>
            <div class="text-sm font-bold">Scan QR Cadangan</div>
            <div class="text-[11px] text-gray-500">Alternatif GPS</div>
          </button>

          <button type="button" onclick="bukaModalIzin()" class="text-left bg-white text-gray-900 rounded-2xl p-4 shadow-sm border border-gray-100 active:scale-[0.98] transition">
            <div class="w-9 h-9 rounded-xl bg-[#E8F1EE] text-[#2E6F5E] flex items-center justify-center mb-3">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
            </div>
            <div class="text-sm font-bold">Ajukan Izin / Dinas</div>
            <div class="text-[11px] text-gray-500">Persetujuan Kamad</div>
          </button>

          <button type="button" onclick="bukaModalJurnal()" class="text-left bg-white text-gray-900 rounded-2xl p-4 shadow-sm border border-gray-100 active:scale-[0.98] transition">
            <div class="w-9 h-9 rounded-xl bg-[#E8F1EE] text-[#2E6F5E] flex items-center justify-center mb-3">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/></svg>
            </div>
            <div class="text-sm font-bold">Jurnal & Pengganti</div>
            <div class="text-[11px] text-gray-500">Catat Pembelajaran</div>
          </button>

          <button type="button" onclick="bukaModalHonorGuru()" class="text-left bg-white text-gray-900 rounded-2xl p-4 shadow-sm border border-gray-100 active:scale-[0.98] transition">
            <div class="w-9 h-9 rounded-xl bg-[#E8F1EE] text-[#2E6F5E] flex items-center justify-center mb-3">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path stroke-linecap="round" d="M12 7v10m-2.5-7.5h4a1.5 1.5 0 010 3h-3a1.5 1.5 0 000 3h4"/></svg>
            </div>
            <div class="text-sm font-bold">Rekap & Honor</div>
            <div class="text-[11px] text-gray-500">Estimasi Otomatis</div>
          </button>
        </section>

        <!-- Banner Sinkronisasi Google Sheets -->
        <section class="bg-[#E8F1EE] border border-[#2E6F5E]/20 rounded-2xl p-3.5 flex items-center justify-between gap-3">
          <div class="min-w-0">
            <div class="text-xs font-bold text-[#2E6F5E]">Sinkronisasi Google Sheets</div>
            <div id="syncStatusText" class="text-[11px] text-[#2E6F5E]/80 truncate">Antrean offline: 0 data</div>
          </div>
          <button type="button" onclick="sinkronisasiSekarang()" class="shrink-0 whitespace-nowrap bg-[#2E6F5E] text-white text-xs font-semibold px-3.5 py-2 rounded-xl">Sinkronkan</button>
        </section>

        <!-- Riwayat Hari Ini -->
        <section id="secGuruRiwayat" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100">
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-sm font-bold text-gray-900">Riwayat Hari Ini</h2>
            <span id="riwayatCount" class="text-[11px] text-gray-500">0 catatan</span>
          </div>
          <div id="listRiwayatGuru" class="space-y-2 text-xs text-gray-500">Belum ada catatan hari ini.</div>
        </section>
      </div>

      <!-- ==================== VIEW: KEPALA MADRASAH (KAMAD) ==================== -->
      <div id="viewKamad" class="hidden space-y-4">
        <section id="secKamadBeranda" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100">
          <div class="text-xs font-semibold text-[#2E6F5E] mb-1">Panel Kepala Madrasah</div>
          <div class="text-base font-bold text-gray-900">K. Muhtaram, S.Th.I, M.Pd.I</div>
          <div class="text-xs text-gray-500">Otoritas Tarif Honor, Persetujuan Izin, Panitia & Laporan</div>
        </section>

        <!-- Tarif Honor Otomatis -->
        <section class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <h2 class="text-sm font-bold text-gray-900">Kebijakan Tarif Honor (Otomatis)</h2>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-[11px] text-gray-600 mb-1">Honor KBM / Hari (Rp.)</label>
              <input id="inputHonorKbm" type="number" class="w-full rounded-xl border border-gray-200 px-3 py-2 text-sm bg-[#F6F7F5]" />
            </div>
            <div>
              <label class="block text-[11px] text-gray-600 mb-1">Honor Event / Panitia (Rp.)</label>
              <input id="inputHonorEvent" type="number" class="w-full rounded-xl border border-gray-200 px-3 py-2 text-sm bg-[#F6F7F5]" />
            </div>
          </div>
          <button type="button" onclick="simpanTarifHonor()" class="w-full bg-[#2E6F5E] text-white text-xs font-semibold py-2.5 rounded-xl">Simpan Tarif Honor</button>
        </section>

        <!-- Mode Kegiatan & Panitia (Kamad) -->
        <section id="kamadModePanel" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3"></section>

        <!-- Persetujuan Izin -->
        <section id="secKamadIzin" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <h2 class="text-sm font-bold text-gray-900">Persetujuan Izin / Dinas</h2>
          <div id="listIzinKamad" class="space-y-2 text-xs text-gray-500">Belum ada pengajuan izin.</div>
        </section>

        <!-- Kelola Akun Guru (Kamad) -->
        <section id="secKamadGuru" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-bold text-gray-900">Kelola Akun Guru</h2>
            <button type="button" onclick="bukaModalGuru()" class="bg-[#2E6F5E] text-white text-xs font-semibold px-3 py-1.5 rounded-lg">+ Tambah</button>
          </div>
          <div id="listGuruKamad" class="space-y-2"></div>
        </section>

        <!-- Laporan & Cetak A4 Terpisah -->
        <section id="secKamadLaporan" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <h2 class="text-sm font-bold text-gray-900">Rekap Honor Otomatis & Cetak A4</h2>
          <div id="ringkasanHonorKamad" class="space-y-2 text-xs"></div>
          <div class="grid grid-cols-3 gap-2 pt-2">
            <button type="button" onclick="cetakLaporan('kbm')" class="bg-[#2E6F5E] text-white text-xs font-semibold py-2.5 rounded-xl">Cetak KBM</button>
            <button type="button" onclick="cetakLaporan('event')" class="bg-amber-600 text-white text-xs font-semibold py-2.5 rounded-xl">Cetak Event</button>
            <button type="button" onclick="cetakLaporan('all')" class="bg-gray-800 text-white text-xs font-semibold py-2.5 rounded-xl">Cetak Semua</button>
          </div>
        </section>
      </div>

      <!-- ==================== VIEW: ADMIN / OPERATOR ==================== -->
      <div id="viewAdmin" class="hidden space-y-4">
        <section id="secAdminBeranda" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100">
          <div class="text-xs font-semibold text-[#2E6F5E] mb-1">Panel Admin / Operator</div>
          <div class="text-base font-bold text-gray-900">Ali Musthafa, S.Kom</div>
          <div class="text-xs text-gray-500">Pengaturan Teknis GPS/QR, Mode Kegiatan, Akun & Log Sistem</div>
        </section>

        <!-- Mode Kegiatan & Panitia (Admin) -->
        <section id="adminModePanel" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3"></section>

        <!-- Pengaturan Teknis GPS & QR -->
        <section id="secAdminGps" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <h2 class="text-sm font-bold text-gray-900">Pengaturan Teknis GPS & Kode QR</h2>
          <div class="grid grid-cols-2 gap-3 text-xs">
            <div><label class="block text-gray-600 mb-1">Latitude Sekolah</label><input id="cfgLat" type="text" class="w-full rounded-xl border border-gray-200 px-3 py-2 bg-[#F6F7F5]" /></div>
            <div><label class="block text-gray-600 mb-1">Longitude Sekolah</label><input id="cfgLng" type="text" class="w-full rounded-xl border border-gray-200 px-3 py-2 bg-[#F6F7F5]" /></div>
            <div><label class="block text-gray-600 mb-1">Batas Radius (m)</label><input id="cfgRadius" type="number" class="w-full rounded-xl border border-gray-200 px-3 py-2 bg-[#F6F7F5]" /></div>
            <div><label class="block text-gray-600 mb-1">Batas Jam Masuk</label><input id="cfgJamMasuk" type="time" class="w-full rounded-xl border border-gray-200 px-3 py-2 bg-[#F6F7F5]" /></div>
          </div>
          <div class="text-xs">
            <label class="block text-gray-600 mb-1">Kode QR Cadangan Sekolah</label>
            <input id="cfgQr" type="text" class="w-full rounded-xl border border-gray-200 px-3 py-2 bg-[#F6F7F5]" />
          </div>
          <div class="text-xs">
            <label class="block text-gray-600 mb-1">URL Web App Google Apps Script (Opsional)</label>
            <input id="cfgGasUrl" type="url" placeholder="https://script.google.com/macros/s/.../exec" class="w-full rounded-xl border border-gray-200 px-3 py-2 bg-[#F6F7F5]" />
          </div>
          <button type="button" onclick="simpanConfigTeknis()" class="w-full bg-[#2E6F5E] text-white text-xs font-semibold py-2.5 rounded-xl">Simpan Pengaturan Teknis</button>
        </section>

        <!-- Kelola Akun Guru (Admin) -->
        <section id="secAdminGuru" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-bold text-gray-900">Kelola Akun Guru</h2>
            <button type="button" onclick="bukaModalGuru()" class="bg-[#2E6F5E] text-white text-xs font-semibold px-3 py-1.5 rounded-lg">+ Tambah</button>
          </div>
          <div id="listGuruAdmin" class="space-y-2"></div>
        </section>

        <!-- Log Teknis Kehadiran -->
        <section id="secAdminLog" class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-2">
          <h2 class="text-sm font-bold text-gray-900">Log Teknis Kehadiran (Read-Only)</h2>
          <div id="listLogAdmin" class="space-y-2 text-xs text-gray-600">Belum ada log.</div>
        </section>
      </div>

      <footer class="text-center text-[11px] text-gray-400 pt-2 pb-4">
        MIS Tarbiyatul Islamiyah • Pragaan Daya, Sumenep
      </footer>
    </main>

    <!-- Bottom Navigation Bar Dinamis -->
    <nav id="bottomNav" class="no-print fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md bg-white border-t border-gray-200 px-2 py-1.5 z-30 flex items-center justify-around shadow-[0_-2px_10px_rgba(0,0,0,0.04)]"></nav>
  </div>

  <!-- ==================== MODALS ==================== -->
  <div id="modalSelfie" class="modal-backdrop hidden fixed inset-0 z-50 bg-black/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl w-full max-w-sm p-5 space-y-3">
      <h3 class="font-bold text-sm text-gray-900" id="selfieTitle">Konfirmasi Absen</h3>
      <div class="bg-[#F6F7F5] rounded-xl h-36 flex flex-col items-center justify-center text-gray-500 text-xs border border-dashed border-gray-300">
        <svg class="w-10 h-10 text-[#2E6F5E] mb-2" fill="none" stroke="currentColor" stroke-width="1.6" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"/><circle cx="12" cy="13" r="3"/></svg>
        Simulasi Kamera Selfie Aktif
      </div>
      <div class="flex gap-2">
        <button type="button" onclick="tutupModal('modalSelfie')" class="flex-1 py-2.5 rounded-xl bg-gray-100 text-gray-700 text-xs font-semibold">Batal</button>
        <button type="button" onclick="konfirmasiAbsen()" class="flex-1 py-2.5 rounded-xl bg-[#2E6F5E] text-white text-xs font-semibold">Kirim Absen</button>
      </div>
    </div>
  </div>

  <div id="modalQr" class="modal-backdrop hidden fixed inset-0 z-50 bg-black/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl w-full max-w-sm p-5 space-y-3">
      <h3 class="font-bold text-sm text-gray-900">Scan QR Cadangan</h3>
      <input id="inputQrKode" type="text" placeholder="Contoh: MISTI-PRAGAAN-2026" class="w-full rounded-xl border border-gray-200 px-3 py-2.5 text-sm bg-[#F6F7F5]" />
      <div class="flex gap-2">
        <button type="button" onclick="tutupModal('modalQr')" class="flex-1 py-2.5 rounded-xl bg-gray-100 text-gray-700 text-xs font-semibold">Tutup</button>
        <button type="button" onclick="verifikasiQr()" class="flex-1 py-2.5 rounded-xl bg-[#2E6F5E] text-white text-xs font-semibold">Verifikasi QR</button>
      </div>
    </div>
  </div>

  <div id="modalIzin" class="modal-backdrop hidden fixed inset-0 z-50 bg-black/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl w-full max-w-sm p-5 space-y-3">
      <h3 class="font-bold text-sm text-gray-900">Ajukan Izin / Dinas Luar</h3>
      <select id="izinJenis" class="w-full rounded-xl border border-gray-200 px-3 py-2.5 text-sm bg-[#F6F7F5]">
        <option value="Sakit">Sakit</option>
        <option value="Izin">Izin Pribadi</option>
        <option value="Dinas Luar">Dinas Luar</option>
      </select>
      <textarea id="izinAlasan" rows="3" placeholder="Tuliskan keterangan singkat..." class="w-full rounded-xl border border-gray-200 px-3 py-2 text-sm bg-[#F6F7F5]"></textarea>
      <div class="flex gap-2">
        <button type="button" onclick="tutupModal('modalIzin')" class="flex-1 py-2.5 rounded-xl bg-gray-100 text-gray-700 text-xs font-semibold">Batal</button>
        <button type="button" onclick="kirimIzin()" class="flex-1 py-2.5 rounded-xl bg-[#2E6F5E] text-white text-xs font-semibold">Ajukan</button>
      </div>
    </div>
  </div>

  <div id="modalJurnal" class="modal-backdrop hidden fixed inset-0 z-50 bg-black/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl w-full max-w-sm p-5 space-y-3">
      <h3 class="font-bold text-sm text-gray-900">Jurnal Mengajar & Guru Pengganti</h3>
      <input id="jurnalKelas" type="text" placeholder="Kelas / Mapel (mis: 5A - Matematika)" class="w-full rounded-xl border border-gray-200 px-3 py-2 text-sm bg-[#F6F7F5]" />
      <textarea id="jurnalMateri" rows="3" placeholder="Materi atau catatan pembelajaran..." class="w-full rounded-xl border border-gray-200 px-3 py-2 text-sm bg-[#F6F7F5]"></textarea>
      <div class="flex gap-2">
        <button type="button" onclick="tutupModal('modalJurnal')" class="flex-1 py-2.5 rounded-xl bg-gray-100 text-gray-700 text-xs font-semibold">Tutup</button>
        <button type="button" onclick="simpanJurnal()" class="flex-1 py-2.5 rounded-xl bg-[#2E6F5E] text-white text-xs font-semibold">Simpan</button>
      </div>
    </div>
  </div>

  <div id="modalHonor" class="modal-backdrop hidden fixed inset-0 z-50 bg-black/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl w-full max-w-sm p-5 space-y-3">
      <h3 class="font-bold text-sm text-gray-900">Estimasi Rekap & Honor Saya</h3>
      <div id="isiModalHonor" class="text-xs space-y-2 bg-[#F6F7F5] p-3.5 rounded-xl"></div>
      <button type="button" onclick="tutupModal('modalHonor')" class="w-full py-2.5 rounded-xl bg-[#2E6F5E] text-white text-xs font-semibold">Tutup</button>
    </div>
  </div>

  <div id="modalGuruForm" class="modal-backdrop hidden fixed inset-0 z-50 bg-black/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl w-full max-w-sm p-5 space-y-3">
      <h3 id="modalGuruTitle" class="font-bold text-sm text-gray-900">Tambah Akun Guru</h3>
      <input id="formGuruIdx" type="hidden" />
      <input id="formGuruId" type="text" placeholder="ID Guru (mis: G005)" class="w-full rounded-xl border border-gray-200 px-3 py-2 text-sm bg-[#F6F7F5]" />
      <input id="formGuruNama" type="text" placeholder="Nama Lengkap" class="w-full rounded-xl border border-gray-200 px-3 py-2 text-sm bg-[#F6F7F5]" />
      <input id="formGuruJabatan" type="text" placeholder="Jabatan / Mapel" class="w-full rounded-xl border border-gray-200 px-3 py-2 text-sm bg-[#F6F7F5]" />
      <input id="formGuruPin" type="text" inputmode="numeric" maxlength="6" placeholder="PIN (default: 1234)" class="w-full rounded-xl border border-gray-200 px-3 py-2 text-sm bg-[#F6F7F5]" />
      <select id="formGuruAktif" class="w-full rounded-xl border border-gray-200 px-3 py-2 text-sm bg-[#F6F7F5]">
        <option value="true">Aktif</option>
        <option value="false">Nonaktif</option>
      </select>
      <div class="flex gap-2">
        <button type="button" onclick="tutupModal('modalGuruForm')" class="flex-1 py-2.5 rounded-xl bg-gray-100 text-gray-700 text-xs font-semibold">Batal</button>
        <button type="button" onclick="simpanGuru()" class="flex-1 py-2.5 rounded-xl bg-[#2E6F5E] text-white text-xs font-semibold">Simpan</button>
      </div>
    </div>
  </div>

  <!-- ==================== PRINT AREA A4 (TERSEMBUNYI DI LAYAR) ==================== -->
  <div id="printArea" class="print-only p-4 text-black"></div>

  <script>
    // ---------- STATE & STORAGE KEYS ----------
    const KEY_SESSION = 'misti_v323_session';
    const KEY_GURUS   = 'misti_v323_gurus';
    const KEY_CFG     = 'misti_v323_cfg';
    const KEY_LOGS    = 'misti_v323_logs';
    const KEY_IZIN    = 'misti_v323_izin';
    const KEY_JURNAL  = 'misti_v323_jurnal';

    const DEFAULT_GURUS = [
      { id: 'G001', nama: 'Ali Musthafa, S.Kom', jabatan: 'Guru TIK / Operator', pin: '1234', aktif: true },
      { id: 'G002', nama: 'Ahmad Fauzi, S.Pd.I', jabatan: 'Wali Kelas VI', pin: '1234', aktif: true },
      { id: 'G003', nama: 'Siti Aminah, S.Pd', jabatan: 'Wali Kelas IV', pin: '1234', aktif: true },
      { id: 'G004', nama: 'Nur Hayati, S.Pd.I', jabatan: 'Guru PAI / SKI', pin: '1234', aktif: true }
    ];

    const DEFAULT_CFG = {
      lat: -7.0938, lng: 113.6812, radius: 50, jamMasuk: '07:00', qr: 'MISTI-PRAGAAN-2026',
      honorKbm: 25000, honorEvent: 50000,
      modeJenis: 'kbm', modeLabel: 'KBM Harian', panitiaIds: ['G001', 'G002'],
      gasUrl: ''
    };

    let state = {
      loginRole: 'guru',
      session: null,
      simOffline: false,
      gpsJarak: 18,
      pendingAbsenJenis: 'masuk',
      activeTab: 'beranda'
    };

    const loadJSON = (k, d) => { try { return JSON.parse(localStorage.getItem(k)) || d; } catch { return d; } };
    const saveJSON = (k, v) => localStorage.setItem(k, JSON.stringify(v));
    const fmtRp = (n) => 'Rp. ' + Number(n || 0).toLocaleString('id-ID');

    let gurus = loadJSON(KEY_GURUS, DEFAULT_GURUS);
    let cfg   = Object.assign({}, DEFAULT_CFG, loadJSON(KEY_CFG, {}));
    let logs  = loadJSON(KEY_LOGS, []);
    let izins = loadJSON(KEY_IZIN, []);
    let jurnals = loadJSON(KEY_JURNAL, []);

    function showToast(msg, type = 'ok') {
      const el = document.getElementById('toastBox');
      el.textContent = msg;
      el.className = 'rounded-xl px-3.5 py-2.5 text-xs font-medium shadow-sm ' +
        (type === 'err' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-emerald-50 text-emerald-800 border border-emerald-200');
      setTimeout(() => el.classList.add('hidden'), 3200);
    }

    function togglePinVisibility(id, btn) {
      const inp = document.getElementById(id);
      if (inp.type === 'password') { inp.type = 'text'; btn.textContent = 'Tutup'; }
      else { inp.type = 'password'; btn.textContent = 'Lihat'; }
    }

    function bukaModal(id) { document.getElementById(id).classList.remove('hidden'); }
    function tutupModal(id) { document.getElementById(id).classList.add('hidden'); }

    // ---------- LOGIN ----------
    function populateLoginGurus() {
      const sel = document.getElementById('loginGuruSelect');
      sel.innerHTML = gurus.filter(g => g.aktif).map(g => `<option value="${g.id}">${g.nama} (${g.id})</option>`).join('');
    }

    function setLoginRole(role) {
      state.loginRole = role;
      ['guru', 'kamad', 'admin'].forEach(r => {
        const b = document.getElementById('tabLogin' + r.charAt(0).toUpperCase() + r.slice(1));
        b.className = r === role
          ? 'py-2 rounded-lg text-xs font-semibold transition bg-[#2E6F5E] text-white'
          : 'py-2 rounded-lg text-xs font-semibold transition text-gray-600';
      });
      document.getElementById('loginGuruSelectWrap').classList.toggle('hidden', role !== 'guru');
      document.getElementById('loginPinLabel').textContent = role === 'guru' ? 'PIN Guru' : (role === 'kamad' ? 'PIN Kepala Madrasah' : 'PIN Admin / Operator');
      document.getElementById('loginError').classList.add('hidden');
    }

    function prosesLogin() {
      const pin = document.getElementById('loginPinInput').value.trim();
      const err = document.getElementById('loginError');
      err.classList.add('hidden');

      let sessionData = null;
      if (state.loginRole === 'kamad') {
        if (pin !== '8888') { err.textContent = 'PIN Kepala Madrasah salah.'; err.classList.remove('hidden'); return; }
        sessionData = { role: 'kamad', id: 'KAMAD', nama: 'K. Muhtaram, S.Th.I, M.Pd.I', exp: Date.now() + 12 * 3600e3 };
      } else if (state.loginRole === 'admin') {
        if (pin !== '9999') { err.textContent = 'PIN Admin / Operator salah.'; err.classList.remove('hidden'); return; }
        sessionData = { role: 'admin', id: 'ADMIN', nama: 'Ali Musthafa, S.Kom', exp: Date.now() + 12 * 3600e3 };
      } else {
        const gid = document.getElementById('loginGuruSelect').value;
        const g = gurus.find(x => x.id === gid);
        if (!g || !g.aktif) { err.textContent = 'Akun guru tidak aktif.'; err.classList.remove('hidden'); return; }
        if (pin !== g.pin) { err.textContent = 'PIN guru salah.'; err.classList.remove('hidden'); return; }
        sessionData = { role: 'guru', id: g.id, nama: g.nama, jabatan: g.jabatan, exp: Date.now() + 12 * 3600e3 };
      }

      saveJSON(KEY_SESSION, sessionData);
      state.session = sessionData;
      state.activeTab = 'beranda';
      document.getElementById('loginPinInput').value = '';
      renderApp();
    }

    function logout() {
      localStorage.removeItem(KEY_SESSION);
      state.session = null;
      document.getElementById('appShell').classList.add('hidden');
      document.getElementById('loginScreen').classList.remove('hidden');
      populateLoginGurus();
    }

    // ---------- BOTTOM NAV (SVG ICONS) ----------
    const NAV_ICONS = {
      home: '<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 10.5L12 3l9 7.5V20a1 1 0 01-1 1h-5.5v-6h-5v6H4a1 1 0 01-1-1v-9.5z"/></svg>',
      clock: '<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path stroke-linecap="round" stroke-linejoin="round" d="M12 7v5l3 2"/></svg>',
      book: '<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 19.5A2.5 2.5 0 016.5 17H20M6.5 2H20v20H6.5A2.5 2.5 0 014 19.5v-15A2.5 2.5 0 016.5 2z"/></svg>',
      doc: '<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>',
      user: '<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path stroke-linecap="round" d="M4 20a8 8 0 0116 0"/></svg>',
      users: '<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17 20v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2m8-10a4 4 0 100-8 4 4 0 000 8zm8 4a3 3 0 013 3v3m-4-11a3 3 0 010 5.8"/></svg>',
      print: '<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 9V2h12v7M6 18H4a2 2 0 01-2-2v-5a2 2 0 012-2h16a2 2 0 012 2v5a2 2 0 01-2 2h-2M6 14h12v8H6z"/></svg>',
      pin: '<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 21s-6-5.686-6-10a6 6 0 1112 0c0 4.314-6 10-6 10z"/><circle cx="12" cy="11" r="2.2"/></svg>',
      log: '<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h10"/></svg>'
    };

    function renderBottomNav() {
      const role = state.session.role;
      let items = [];
      if (role === 'guru') {
        items = [
          { key: 'beranda', label: 'Beranda', icon: 'home', target: 'secGuruBeranda' },
          { key: 'riwayat', label: 'Riwayat', icon: 'clock', target: 'secGuruRiwayat' },
          { key: 'jurnal', label: 'Jurnal', icon: 'book', action: bukaModalJurnal },
          { key: 'izin', label: 'Izin', icon: 'doc', action: bukaModalIzin },
          { key: 'profil', label: 'Profil', icon: 'user', action: bukaModalHonorGuru }
        ];
      } else if (role === 'kamad') {
        items = [
          { key: 'beranda', label: 'Beranda', icon: 'home', target: 'secKamadBeranda' },
          { key: 'izin', label: 'Izin', icon: 'doc', target: 'secKamadIzin' },
          { key: 'guru', label: 'Guru', icon: 'users', target: 'secKamadGuru' },
          { key: 'laporan', label: 'Laporan', icon: 'print', target: 'secKamadLaporan' }
        ];
      } else {
        items = [
          { key: 'beranda', label: 'Beranda', icon: 'home', target: 'secAdminBeranda' },
          { key: 'gps', label: 'GPS & QR', icon: 'pin', target: 'secAdminGps' },
          { key: 'guru', label: 'Guru', icon: 'users', target: 'secAdminGuru' },
          { key: 'log', label: 'Log', icon: 'log', target: 'secAdminLog' }
        ];
      }

      const nav = document.getElementById('bottomNav');
      nav.innerHTML = items.map(it => {
        const active = state.activeTab === it.key;
        const color = active ? 'text-[#2E6F5E]' : 'text-gray-500';
        const dot = active ? '<span class="w-1 h-1 rounded-full bg-[#2E6F5E] mb-0.5"></span>' : '<span class="w-1 h-1 mb-0.5"></span>';
        return `<button type="button" onclick="navClick('${it.key}')" class="flex-1 flex flex-col items-center justify-center gap-0.5 py-1 ${color}">
          ${dot}${NAV_ICONS[it.icon]}
          <span class="text-[10px] font-semibold">${it.label}</span>
        </button>`;
      }).join('');
      window.__navItems = items;
    }

    function navClick(key) {
      const it = (window.__navItems || []).find(x => x.key === key);
      if (!it) return;
      state.activeTab = key;
      renderBottomNav();
      if (it.action) { it.action(); return; }
      if (it.target) {
        const el = document.getElementById(it.target);
        if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    // ---------- RENDER APP ----------
    function renderApp() {
      if (!state.session) return logout();
      document.getElementById('loginScreen').classList.add('hidden');
      document.getElementById('appShell').classList.remove('hidden');

      const role = state.session.role;
      document.getElementById('headerRoleLabel').textContent = role === 'guru' ? 'Mode Guru' : (role === 'kamad' ? 'Mode Kepala Madrasah' : 'Mode Admin / Operator');
      document.getElementById('viewGuru').classList.toggle('hidden', role !== 'guru');
      document.getElementById('viewKamad').classList.toggle('hidden', role !== 'kamad');
      document.getElementById('viewAdmin').classList.toggle('hidden', role !== 'admin');

      if (role === 'guru') renderGuru();
      if (role === 'kamad') renderKamad();
      if (role === 'admin') renderAdmin();
      renderBottomNav();
      updateSyncUI();
    }

    function renderGuru() {
      const s = state.session;
      const inisial = s.nama.split(' ').slice(0, 2).map(w => w[0]).join('').toUpperCase();
      document.getElementById('guruAvatar').textContent = inisial;
      document.getElementById('guruNama').textContent = s.nama;
      document.getElementById('guruInfo').textContent = `${s.id} • ${s.jabatan || 'Guru'}`;
      document.getElementById('badgeModeAktif').textContent = cfg.modeLabel;

      const bp = document.getElementById('badgePanitiaStatus');
      if (cfg.modeJenis === 'kbm') {
        bp.classList.add('hidden');
      } else {
        const ok = (cfg.panitiaIds || []).includes(s.id);
        bp.classList.remove('hidden');
        bp.textContent = ok ? 'Panitia Terdaftar' : 'Bukan Panitia Event';
        bp.className = 'px-2.5 py-1 rounded-full text-[11px] font-semibold ' + (ok ? 'bg-emerald-50 text-emerald-700' : 'bg-red-50 text-red-600');
      }

      updateGpsUI();
      const myLogs = logs.filter(l => l.guruId === s.id);
      document.getElementById('riwayatCount').textContent = myLogs.length + ' catatan';
      document.getElementById('listRiwayatGuru').innerHTML = myLogs.length
        ? myLogs.slice().reverse().map(l => `
          <div class="flex items-center justify-between bg-[#F6F7F5] rounded-xl px-3 py-2">
            <div><b class="text-gray-800">${l.jenis.toUpperCase()}</b> • ${l.modeLabel}<div class="text-[11px] text-gray-500">${l.waktu} • ${l.metode}</div></div>
            <span class="text-[10px] font-semibold px-2 py-0.5 rounded-full ${l.synced ? 'bg-emerald-50 text-emerald-700' : 'bg-amber-50 text-amber-700'}">${l.synced ? 'Terkirim' : 'Antrean'}</span>
          </div>`).join('')
        : 'Belum ada catatan hari ini.';
    }

    function updateGpsUI() {
      document.getElementById('gpsCoordText').textContent = `${cfg.lat}, ${cfg.lng}`;
      document.getElementById('gpsJarakText').textContent = `${state.gpsJarak} meter`;
      document.getElementById('gpsRadiusText').textContent = `${cfg.radius} meter`;
      const inside = state.gpsJarak <= cfg.radius;
      const badge = document.getElementById('gpsBadge');
      badge.textContent = inside ? 'Dalam Radius' : 'Luar Radius';
      badge.className = 'px-2.5 py-1 rounded-full text-[11px] font-semibold ' + (inside ? 'bg-emerald-50 text-emerald-700' : 'bg-red-50 text-red-600');
    }

    function setSimGps(m) { state.gpsJarak = m; updateGpsUI(); }
    function cekGpsAsli() {
      if (!navigator.geolocation) return showToast('GPS tidak didukung browser ini.', 'err');
      navigator.geolocation.getCurrentPosition(pos => {
        const R = 6371e3, dLat = (pos.coords.latitude - cfg.lat) * Math.PI / 180, dLon = (pos.coords.longitude - cfg.lng) * Math.PI / 180;
        const a = Math.sin(dLat/2)**2 + Math.cos(cfg.lat*Math.PI/180)*Math.cos(pos.coords.latitude*Math.PI/180)*Math.sin(dLon/2)**2;
        state.gpsJarak = Math.round(R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a)));
        updateGpsUI();
        showToast('Lokasi GPS asli diperbarui.');
      }, () => showToast('Gagal mengambil GPS asli. Gunakan simulasi.', 'err'));
    }

    function bolehAbsenEvent() {
      if (cfg.modeJenis === 'kbm') return true;
      return (cfg.panitiaIds || []).includes(state.session.id);
    }

    function mulaiAbsen(jenis) {
      if (!bolehAbsenEvent()) return showToast('Anda tidak terdaftar sebagai panitia pada kegiatan ' + cfg.modeLabel, 'err');
      if (state.gpsJarak > cfg.radius) return showToast('Di luar radius sekolah! Gunakan Scan QR Cadangan.', 'err');
      state.pendingAbsenJenis = jenis;
      document.getElementById('selfieTitle').textContent = jenis === 'masuk' ? 'Konfirmasi Absen Masuk' : 'Konfirmasi Absen Pulang';
      bukaModal('modalSelfie');
    }

    function konfirmasiAbsen(metode = 'GPS + Selfie') {
      tutupModal('modalSelfie');
      const rec = {
        id: 'L' + Date.now(),
        guruId: state.session.id,
        guruNama: state.session.nama,
        jenis: state.pendingAbsenJenis,
        modeJenis: cfg.modeJenis,
        modeLabel: cfg.modeLabel,
        jarak: state.gpsJarak,
        metode,
        waktu: new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' }) + ' WIB',
        tanggal: new Date().toLocaleDateString('id-ID'),
        synced: !state.simOffline
      };
      logs.push(rec);
      saveJSON(KEY_LOGS, logs);
      showToast(state.simOffline ? 'Disimpan ke antrean offline.' : 'Absen ' + rec.jenis + ' berhasil dicatat.');
      renderGuru();
      updateSyncUI();
    }

    function bukaModalQr() { bukaModal('modalQr'); }
    function verifikasiQr() {
      if (!bolehAbsenEvent()) return showToast('Anda tidak terdaftar sebagai panitia pada ' + cfg.modeLabel, 'err');
      const kode = document.getElementById('inputQrKode').value.trim();
      if (kode !== cfg.qr) return showToast('Kode QR tidak sesuai.', 'err');
      tutupModal('modalQr');
      state.pendingAbsenJenis = 'masuk';
      konfirmasiAbsen('Scan QR Cadangan');
    }

    function bukaModalIzin() { bukaModal('modalIzin'); }
    function kirimIzin() {
      const alasan = document.getElementById('izinAlasan').value.trim();
      if (!alasan) return showToast('Isi keterangan izin terlebih dahulu.', 'err');
      izins.push({
        id: 'I' + Date.now(), guruId: state.session.id, guruNama: state.session.nama,
        jenis: document.getElementById('izinJenis').value, alasan,
        tanggal: new Date().toLocaleDateString('id-ID'), status: 'Menunggu'
      });
      saveJSON(KEY_IZIN, izins);
      document.getElementById('izinAlasan').value = '';
      tutupModal('modalIzin');
      showToast('Pengajuan izin dikirim ke Kepala Madrasah.');
    }

    function bukaModalJurnal() { bukaModal('modalJurnal'); }
    function simpanJurnal() {
      const kelas = document.getElementById('jurnalKelas').value.trim();
      const materi = document.getElementById('jurnalMateri').value.trim();
      if (!kelas || !materi) return showToast('Lengkapi kelas dan materi.', 'err');
      jurnals.push({ guruId: state.session.id, guruNama: state.session.nama, kelas, materi, tanggal: new Date().toLocaleDateString('id-ID') });
      saveJSON(KEY_JURNAL, jurnals);
      document.getElementById('jurnalKelas').value = '';
      document.getElementById('jurnalMateri').value = '';
      tutupModal('modalJurnal');
      showToast('Jurnal pembelajaran disimpan.');
    }

    function hitungHonorGuru(gid) {
      const hadirKbm = logs.filter(l => l.guruId === gid && l.jenis === 'masuk' && l.modeJenis === 'kbm').length;
      const hadirEvt = logs.filter(l => l.guruId === gid && l.jenis === 'masuk' && l.modeJenis !== 'kbm').length;
      const totalKbm = hadirKbm * Number(cfg.honorKbm);
      const totalEvt = hadirEvt * Number(cfg.honorEvent);
      return { hadirKbm, hadirEvt, totalKbm, totalEvt, grand: totalKbm + totalEvt };
    }

    function bukaModalHonorGuru() {
      const h = hitungHonorGuru(state.session.id);
      document.getElementById('isiModalHonor').innerHTML = `
        <div class="flex justify-between"><span>Hadir KBM (${h.hadirKbm} × ${fmtRp(cfg.honorKbm)})</span><b>${fmtRp(h.totalKbm)}</b></div>
        <div class="flex justify-between"><span>Hadir Event (${h.hadirEvt} × ${fmtRp(cfg.honorEvent)})</span><b>${fmtRp(h.totalEvt)}</b></div>
        <hr class="border-gray-200"/>
        <div class="flex justify-between text-[#2E6F5E] text-sm font-bold"><span>Total Estimasi</span><span>${fmtRp(h.grand)}</span></div>
      `;
      bukaModal('modalHonor');
    }

    function toggleOfflineMode() {
      state.simOffline = document.getElementById('toggleOffline').checked;
      document.getElementById('offlineKnob').style.transform = state.simOffline ? 'translateX(16px)' : 'translateX(0)';
      document.getElementById('statusDot').className = 'w-2.5 h-2.5 rounded-full ' + (state.simOffline ? 'bg-amber-500' : 'bg-emerald-500');
      document.getElementById('statusText').textContent = state.simOffline ? 'Offline (Simulasi)' : 'Online';
    }

    function updateSyncUI() {
      const q = logs.filter(l => !l.synced).length;
      document.getElementById('syncStatusText').textContent = `Antrean offline: ${q} data`;
    }

    function sinkronisasiSekarang() {
      if (state.simOffline) return showToast('Masih mode offline. Matikan simulasi offline dulu.', 'err');
      logs.forEach(l => l.synced = true);
      saveJSON(KEY_LOGS, logs);
      updateSyncUI();
      if (state.session.role === 'guru') renderGuru();
      showToast('Semua data tersinkronisasi.');
    }

    function tampilkanNotif() {
      showToast(`Mode aktif: ${cfg.modeLabel} • Honor KBM: ${fmtRp(cfg.honorKbm)}`);
    }

    // ---------- SHARED MODE & PANITIA RENDERER ----------
    function renderModePanel(containerId) {
      const el = document.getElementById(containerId);
      const isEvent = cfg.modeJenis !== 'kbm';
      el.innerHTML = `
        <h2 class="text-sm font-bold text-gray-900">Mode Kegiatan Aktif</h2>
        <div class="flex flex-col gap-2 text-xs">
          <select id="${containerId}_sel" class="w-full rounded-xl border border-gray-200 px-3 py-2 bg-[#F6F7F5]">
            <option value="kbm" ${cfg.modeJenis==='kbm'?'selected':''}>KBM Harian</option>
            <option value="event" ${cfg.modeJenis==='event' && cfg.modeLabel==='Panitia Ujian / ASAS'?'selected':''}>Panitia Ujian / ASAS</option>
            <option value="custom" ${cfg.modeJenis==='event' && cfg.modeLabel!=='Panitia Ujian / ASAS'?'selected':''}>Event Kustom</option>
          </select>
          <input id="${containerId}_custom" type="text" value="${cfg.modeJenis!=='kbm'?cfg.modeLabel:''}" placeholder="Nama event kustom (mis: Rapat Wali)" class="w-full rounded-xl border border-gray-200 px-3 py-2 bg-[#F6F7F5]" />
          <button type="button" onclick="terapkanMode('${containerId}')" class="w-full bg-[#2E6F5E] text-white font-semibold py-2 rounded-xl">Terapkan Mode Kegiatan</button>
        </div>
        ${isEvent ? `
          <div class="pt-2 border-t border-gray-100 space-y-2">
            <div class="text-xs font-bold text-gray-800">Panitia / Guru yang Boleh Absen</div>
            <div class="flex gap-2">
              <button type="button" onclick="pilihSemuaPanitia(true)" class="text-[11px] px-2.5 py-1 rounded-lg bg-[#E8F1EE] text-[#2E6F5E] font-semibold">Pilih Semua</button>
              <button type="button" onclick="pilihSemuaPanitia(false)" class="text-[11px] px-2.5 py-1 rounded-lg bg-gray-100 text-gray-700 font-semibold">Kosongkan</button>
            </div>
            <div class="space-y-1.5 max-h-40 overflow-y-auto">
              ${gurus.map(g => `
                <label class="flex items-center gap-2 text-xs bg-[#F6F7F5] px-2.5 py-1.5 rounded-lg cursor-pointer">
                  <input type="checkbox" value="${g.id}" class="chkPanitia" ${(cfg.panitiaIds||[]).includes(g.id)?'checked':''} />
                  <span>${g.nama} (${g.id})</span>
                </label>`).join('')}
            </div>
            <button type="button" onclick="simpanPanitia()" class="w-full bg-gray-800 text-white text-xs font-semibold py-2 rounded-xl">Simpan Daftar Panitia</button>
          </div>` : ''}
      `;
    }

    function terapkanMode(cid) {
      const sel = document.getElementById(cid + '_sel').value;
      const custom = document.getElementById(cid + '_custom').value.trim();
      if (sel === 'kbm') { cfg.modeJenis = 'kbm'; cfg.modeLabel = 'KBM Harian'; }
      else if (sel === 'event') { cfg.modeJenis = 'event'; cfg.modeLabel = custom || 'Panitia Ujian / ASAS'; }
      else { cfg.modeJenis = 'event'; cfg.modeLabel = custom || 'Event Khusus'; }
      saveJSON(KEY_CFG, cfg);
      showToast('Mode diubah ke: ' + cfg.modeLabel);
      renderApp();
    }

    function pilihSemuaPanitia(checked) {
      document.querySelectorAll('.chkPanitia').forEach(c => c.checked = checked);
    }

    function simpanPanitia() {
      const ids = Array.from(document.querySelectorAll('.chkPanitia:checked')).map(c => c.value);
      cfg.panitiaIds = ids;
      saveJSON(KEY_CFG, cfg);
      showToast(`${ids.length} guru disimpan sebagai panitia.`);
    }

    // ---------- KAMAD ----------
    function renderKamad() {
      document.getElementById('inputHonorKbm').value = cfg.honorKbm;
      document.getElementById('inputHonorEvent').value = cfg.honorEvent;
      document.getElementById('adminModePanel').innerHTML = '';
      renderModePanel('kamadModePanel');

      document.getElementById('listIzinKamad').innerHTML = izins.length
        ? izins.map((iz, i) => `
          <div class="bg-[#F6F7F5] rounded-xl p-3 space-y-1.5">
            <div class="flex justify-between font-bold text-gray-800"><span>${iz.guruNama}</span><span class="text-[10px] px-2 py-0.5 rounded-full bg-white">${iz.status}</span></div>
            <div class="text-gray-600">${iz.jenis} • ${iz.tanggal} — ${iz.alasan}</div>
            ${iz.status === 'Menunggu' ? `<div class="flex gap-2 pt-1">
              <button type="button" onclick="ubahStatusIzin(${i},'Disetujui')" class="flex-1 bg-[#2E6F5E] text-white py-1.5 rounded-lg font-semibold">Setujui</button>
              <button type="button" onclick="ubahStatusIzin(${i},'Ditolak')" class="flex-1 bg-red-600 text-white py-1.5 rounded-lg font-semibold">Tolak</button>
            </div>` : ''}
          </div>`).join('')
        : 'Belum ada pengajuan izin.';

      renderGuruList('listGuruKamad');

      let grandAll = 0;
      document.getElementById('ringkasanHonorKamad').innerHTML = gurus.map(g => {
        const h = hitungHonorGuru(g.id);
        grandAll += h.grand;
        return `<div class="flex justify-between bg-[#F6F7F5] rounded-xl px-3 py-2">
          <div><b class="text-gray-800">${g.nama}</b><div class="text-[10px] text-gray-500">KBM: ${h.hadirKbm} • Event: ${h.hadirEvt}</div></div>
          <b class="text-[#2E6F5E]">${fmtRp(h.grand)}</b>
        </div>`;
      }).join('') + `<div class="flex justify-between pt-2 border-t font-bold text-sm"><span>Grand Total</span><span class="text-[#2E6F5E]">${fmtRp(grandAll)}</span></div>`;
    }

    function simpanTarifHonor() {
      cfg.honorKbm = Number(document.getElementById('inputHonorKbm').value) || 0;
      cfg.honorEvent = Number(document.getElementById('inputHonorEvent').value) || 0;
      saveJSON(KEY_CFG, cfg);
      showToast('Tarif honor berhasil diperbarui.');
      renderKamad();
    }

    function ubahStatusIzin(idx, status) {
      izins[idx].status = status;
      saveJSON(KEY_IZIN, izins);
      showToast('Status izin: ' + status);
      renderKamad();
    }

    // ---------- ADMIN ----------
    function renderAdmin() {
      document.getElementById('kamadModePanel').innerHTML = '';
      renderModePanel('adminModePanel');
      document.getElementById('cfgLat').value = cfg.lat;
      document.getElementById('cfgLng').value = cfg.lng;
      document.getElementById('cfgRadius').value = cfg.radius;
      document.getElementById('cfgJamMasuk').value = cfg.jamMasuk;
      document.getElementById('cfgQr').value = cfg.qr;
      document.getElementById('cfgGasUrl').value = cfg.gasUrl || '';
      renderGuruList('listGuruAdmin');

      document.getElementById('listLogAdmin').innerHTML = logs.length
        ? logs.slice().reverse().map(l => `
          <div class="bg-[#F6F7F5] rounded-xl px-3 py-2 flex justify-between">
            <div><b>${l.guruNama}</b> (${l.jenis})<div class="text-[10px] text-gray-500">${l.modeLabel} • ${l.metode} • ${l.jarak}m</div></div>
            <div class="text-right text-[10px] text-gray-500">${l.waktu}<br/>${l.synced?'Synced':'Antrean'}</div>
          </div>`).join('')
        : 'Belum ada log teknis.';
    }

    function simpanConfigTeknis() {
      cfg.lat = parseFloat(document.getElementById('cfgLat').value) || cfg.lat;
      cfg.lng = parseFloat(document.getElementById('cfgLng').value) || cfg.lng;
      cfg.radius = parseInt(document.getElementById('cfgRadius').value, 10) || cfg.radius;
      cfg.jamMasuk = document.getElementById('cfgJamMasuk').value || cfg.jamMasuk;
      cfg.qr = document.getElementById('cfgQr').value.trim() || cfg.qr;
      cfg.gasUrl = document.getElementById('cfgGasUrl').value.trim();
      saveJSON(KEY_CFG, cfg);
      showToast('Pengaturan teknis GPS & QR disimpan.');
    }

    // ---------- CRUD GURU ----------
    function renderGuruList(cid) {
      document.getElementById(cid).innerHTML = gurus.map((g, i) => `
        <div class="bg-[#F6F7F5] rounded-xl px-3 py-2 flex items-center justify-between gap-2 text-xs">
          <div class="min-w-0">
            <div class="font-bold text-gray-800 truncate">${g.nama} <span class="text-[10px] ${g.aktif?'text-emerald-600':'text-red-500'}">(${g.aktif?'Aktif':'Nonaktif'})</span></div>
            <div class="text-[10px] text-gray-500">${g.id} • ${g.jabatan} • PIN: ${g.pin}</div>
          </div>
          <div class="flex gap-1.5 shrink-0">
            <button type="button" onclick="bukaModalGuru(${i})" class="px-2 py-1 rounded-lg bg-white border text-gray-700 font-semibold">Edit</button>
            <button type="button" onclick="hapusGuru(${i})" class="px-2 py-1 rounded-lg bg-red-50 text-red-600 font-semibold">Hapus</button>
          </div>
        </div>`).join('');
    }

    function bukaModalGuru(idx = -1) {
      document.getElementById('formGuruIdx').value = idx;
      if (idx >= 0) {
        const g = gurus[idx];
        document.getElementById('modalGuruTitle').textContent = 'Edit Akun Guru';
        document.getElementById('formGuruId').value = g.id;
        document.getElementById('formGuruNama').value = g.nama;
        document.getElementById('formGuruJabatan').value = g.jabatan;
        document.getElementById('formGuruPin').value = g.pin;
        document.getElementById('formGuruAktif').value = String(g.aktif);
      } else {
        document.getElementById('modalGuruTitle').textContent = 'Tambah Akun Guru';
        document.getElementById('formGuruId').value = 'G00' + (gurus.length + 1);
        document.getElementById('formGuruNama').value = '';
        document.getElementById('formGuruJabatan').value = '';
        document.getElementById('formGuruPin').value = '1234';
        document.getElementById('formGuruAktif').value = 'true';
      }
      bukaModal('modalGuruForm');
    }

    function simpanGuru() {
      const idx = parseInt(document.getElementById('formGuruIdx').value, 10);
      const data = {
        id: document.getElementById('formGuruId').value.trim(),
        nama: document.getElementById('formGuruNama').value.trim(),
        jabatan: document.getElementById('formGuruJabatan').value.trim() || 'Guru',
        pin: document.getElementById('formGuruPin').value.trim() || '1234',
        aktif: document.getElementById('formGuruAktif').value === 'true'
      };
      if (!data.id || !data.nama) return showToast('ID dan Nama wajib diisi.', 'err');
      if (idx >= 0) gurus[idx] = data; else gurus.push(data);
      saveJSON(KEY_GURUS, gurus);
      tutupModal('modalGuruForm');
      showToast('Data akun guru disimpan.');
      renderApp();
    }

    function hapusGuru(idx) {
      if (gurus.length <= 1) return showToast('Minimal harus ada 1 akun guru.', 'err');
      gurus.splice(idx, 1);
      saveJSON(KEY_GURUS, gurus);
      showToast('Akun guru dihapus.');
      renderApp();
    }

    // ---------- CETAK A4 TERPISAH ----------
    function cetakLaporan(scope) {
      const judul = scope === 'kbm'
        ? 'LAPORAN REKAPITULASI KEHADIRAN & HONOR KBM'
        : (scope === 'event' ? `LAPORAN KEHADIRAN & HONOR ${cfg.modeLabel.toUpperCase()}` : 'LAPORAN GABUNGAN KEHADIRAN & HONOR GURU');

      let total = 0;
      const rows = gurus.map((g, i) => {
        const h = hitungHonorGuru(g.id);
        let sub = 0, detail = '';
        if (scope === 'kbm') { sub = h.totalKbm; detail = `<td>${h.hadirKbm}</td><td>${fmtRp(cfg.honorKbm)}</td>`; }
        else if (scope === 'event') { sub = h.totalEvt; detail = `<td>${h.hadirEvt}</td><td>${fmtRp(cfg.honorEvent)}</td>`; }
        else { sub = h.grand; detail = `<td>${h.hadirKbm}</td><td>${h.hadirEvt}</td>`; }
        total += sub;
        return `<tr><td style="border:1px solid #333;padding:6px;text-align:center;">${i+1}</td><td style="border:1px solid #333;padding:6px;">${g.nama}</td><td style="border:1px solid #333;padding:6px;text-align:center;">${detail.replace(/<td>/g,'').replace(/<\/td>/g,' / ').slice(0,-3)}</td><td style="border:1px solid #333;padding:6px;text-align:right;">${fmtRp(sub)}</td></tr>`;
      }).join('');

      const area = document.getElementById('printArea');
      area.innerHTML = `
        <div style="text-align:center;border-bottom:2px solid #000;padding-bottom:8px;margin-bottom:14px;">
          <div style="font-size:12px;">KEMENTERIAN AGAMA KABUPATEN SUMENEP</div>
          <div style="font-size:18px;font-weight:bold;">MIS TARBIYATUL ISLAMIYAH</div>
          <div style="font-size:11px;">Pragaan Daya, Pragaan, Sumenep, Jawa Timur</div>
        </div>
        <div style="text-align:center;font-weight:bold;font-size:13px;margin-bottom:10px;">${judul}</div>
        <table style="width:100%;border-collapse:collapse;font-size:11px;">
          <thead>
            <tr style="background:#f3f4f6;">
              <th style="border:1px solid #333;padding:6px;">No</th>
              <th style="border:1px solid #333;padding:6px;text-align:left;">Nama Guru</th>
              <th style="border:1px solid #333;padding:6px;">${scope==='all'?'KBM / Event':'Jml / Tarif'}</th>
              <th style="border:1px solid #333;padding:6px;text-align:right;">Total Honor</th>
            </tr>
          </thead>
          <tbody>${rows}</tbody>
          <tfoot>
            <tr>
              <th colspan="3" style="border:1px solid #333;padding:6px;text-align:right;">GRAND TOTAL</th>
              <th style="border:1px solid #333;padding:6px;text-align:right;">${fmtRp(total)}</th>
            </tr>
          </tfoot>
        </table>
        <div style="display:flex;justify-content:space-between;margin-top:36px;font-size:11px;">
          <div style="text-align:center;">Admin / Operator,<br/><br/><br/><b><u>Ali Musthafa, S.Kom</u></b></div>
          <div style="text-align:center;">Kepala Madrasah,<br/><br/><br/><b><u>K. Muhtaram, S.Th.I, M.Pd.I</u></b></div>
        </div>
      `;
      area.classList.add('active-print');
      window.print();
      setTimeout(() => area.classList.remove('active-print'), 500);
    }

    // ---------- INIT ----------
    (function init() {
      populateLoginGurus();
      const saved = loadJSON(KEY_SESSION, null);
      if (saved && saved.exp > Date.now()) {
        state.session = saved;
        renderApp();
      }
    })();
  </script>
</body>
</html>
