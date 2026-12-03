# sisteminformasisman8semarang
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sistem Informasi SMAN 8 Semarang</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            navy: {
              50: '#f0f4f9',
              100: '#dbe4f0',
              200: '#bccce2',
              300: '#8fa9ce',
              400: '#5c7fb4',
              500: '#3b5f99',
              600: '#2b497d',
              700: '#233b66',
              800: '#1e3256',
              900: '#14223d',
              950: '#0c1527',
            },
            gold: {
              50: '#fefce8',
              100: '#fef9c3',
              200: '#fef08a',
              300: '#fde047',
              400: '#facc15',
              500: '#eab308',
              600: '#ca8a04',
              700: '#a16207',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Gaya cetak khusus untuk Surat Online */
    @media print {
      body * {
        visibility: hidden;
      }
      #print-area, #print-area * {
        visibility: visible;
      }
      #print-area {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
        padding: 20px;
        background: white !important;
        color: black !important;
        box-shadow: none !important;
      }
      .no-print {
        display: none !important;
      }
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased min-h-screen flex flex-col">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed top-4 right-4 z-[100] flex flex-col gap-2 max-w-sm w-full pointer-events-none"></div>

  <!-- Custom Confirmation / Input Modal -->
  <div id="custom-modal-backdrop" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-[90] hidden items-center justify-center p-4">
    <div id="custom-modal-box" class="bg-white rounded-2xl shadow-2xl max-w-lg w-full overflow-hidden border border-slate-200 transform transition-all">
      <div class="px-6 py-4 bg-navy-900 text-white flex items-center justify-between">
        <h3 id="custom-modal-title" class="font-bold text-lg">Konfirmasi</h3>
        <button onclick="closeCustomModal()" class="text-slate-300 hover:text-white p-1 rounded-lg">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>
      <div id="custom-modal-body" class="p-6 max-h-[75vh] overflow-y-auto"></div>
      <div id="custom-modal-footer" class="px-6 py-4 bg-slate-50 border-t border-slate-200 flex justify-end gap-3"></div>
    </div>
  </div>

  <!-- Print Preview Modal -->
  <div id="print-modal" class="fixed inset-0 bg-slate-900/70 backdrop-blur-sm z-[95] hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-2xl max-w-3xl w-full overflow-hidden flex flex-col max-h-[90vh]">
      <div class="px-6 py-4 bg-navy-900 text-white flex items-center justify-between no-print">
        <div class="flex items-center gap-2">
          <i class="fa-solid fa-print text-gold-400"></i>
          <h3 class="font-bold text-lg">Pratinjau & Cetak Dokumen Surat</h3>
        </div>
        <div class="flex items-center gap-2">
          <button onclick="window.print()" class="bg-gold-500 hover:bg-gold-400 text-navy-950 font-semibold px-4 py-2 rounded-xl text-sm flex items-center gap-2 transition">
            <i class="fa-solid fa-print"></i> Cetak / Simpan PDF
          </button>
          <button onclick="closePrintModal()" class="bg-navy-800 hover:bg-navy-700 text-white px-3 py-2 rounded-xl text-sm transition">
            Tutup
          </button>
        </div>
      </div>
      <div class="p-6 overflow-y-auto bg-slate-100 flex-1">
        <div id="print-area" class="bg-white p-8 md:p-12 shadow-md rounded-lg mx-auto max-w-[210mm] min-h-[260mm] text-slate-900">
          <!-- Konten surat dirender di sini -->
        </div>
      </div>
    </div>
  </div>

  <!-- Top Navigation Header -->
  <header class="bg-navy-900 text-white shadow-lg sticky top-0 z-40 border-b border-navy-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 md:h-20">
        <!-- Brand / Logo -->
        <div class="flex items-center gap-3 cursor-pointer" onclick="navigate('home')">
          <div class="w-10 h-10 md:w-12 md:h-12 rounded-xl bg-gradient-to-br from-gold-400 to-gold-600 text-navy-950 flex items-center justify-center font-extrabold text-lg md:text-xl shadow-md shrink-0">
            <i class="fa-solid fa-graduation-cap"></i>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <span id="header-school-name" class="font-bold text-base md:text-lg tracking-tight text-white">SMAN 8 SEMARANG</span>
              <span class="hidden sm:inline-block text-[10px] uppercase tracking-wider bg-gold-500/20 text-gold-300 border border-gold-400/30 px-2 py-0.5 rounded-full font-semibold">Portal Terpadu</span>
            </div>
            <p class="text-xs text-navy-200 hidden sm:block">Sistem Informasi Akademik, Pelaporan & Layanan Surat</p>
          </div>
        </div>

        <!-- Desktop Navigation Menu -->
        <nav class="hidden lg:flex items-center gap-1" id="desktop-nav">
          <button onclick="navigate('home')" data-nav="home" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-medium transition flex items-center gap-2">
            <i class="fa-solid fa-school"></i> Informasi Sekolah
          </button>
          <button onclick="navigate('resoltatif')" data-nav="resoltatif" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-medium transition flex items-center gap-2">
            <i class="fa-solid fa-route"></i> Resoltatif Line
          </button>
          <button onclick="navigate('surat')" data-nav="surat" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-medium transition flex items-center gap-2">
            <i class="fa-solid fa-file-signature"></i> Pembuatan Surat
          </button>
          <button id="nav-admin-btn" onclick="navigate('admin')" data-nav="admin" class="nav-btn hidden px-3.5 py-2 rounded-xl text-sm font-medium transition flex items-center gap-2 bg-gold-500/15 text-gold-300 border border-gold-400/30">
            <i class="fa-solid fa-shield-halved"></i> Panel Admin
          </button>
        </nav>

        <!-- Auth / User Status Area -->
        <div class="flex items-center gap-2 md:gap-3">
          <div id="auth-buttons-area" class="flex items-center gap-2">
            <!-- Diisi dinamis oleh JS -->
          </div>
          <!-- Mobile Menu Button -->
          <button onclick="toggleMobileMenu()" class="lg:hidden p-2.5 rounded-xl bg-navy-800 hover:bg-navy-700 text-white">
            <i class="fa-solid fa-bars text-lg"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div id="mobile-menu" class="hidden lg:hidden bg-navy-950 border-t border-navy-800 px-4 pt-3 pb-5 space-y-2">
      <button onclick="navigate('home'); toggleMobileMenu()" data-nav="home" class="mobile-nav-btn w-full text-left px-4 py-3 rounded-xl text-sm font-medium flex items-center gap-3 text-navy-100 hover:bg-navy-800">
        <i class="fa-solid fa-school w-5 text-gold-400"></i> Informasi Sekolah
      </button>
      <button onclick="navigate('resoltatif'); toggleMobileMenu()" data-nav="resoltatif" class="mobile-nav-btn w-full text-left px-4 py-3 rounded-xl text-sm font-medium flex items-center gap-3 text-navy-100 hover:bg-navy-800">
        <i class="fa-solid fa-route w-5 text-gold-400"></i> Resoltatif Line (Pelaporan)
      </button>
      <button onclick="navigate('surat'); toggleMobileMenu()" data-nav="surat" class="mobile-nav-btn w-full text-left px-4 py-3 rounded-xl text-sm font-medium flex items-center gap-3 text-navy-100 hover:bg-navy-800">
        <i class="fa-solid fa-file-signature w-5 text-gold-400"></i> Pembuatan Surat Online
      </button>
      <button id="mobile-nav-admin-btn" onclick="navigate('admin'); toggleMobileMenu()" data-nav="admin" class="mobile-nav-btn hidden w-full text-left px-4 py-3 rounded-xl text-sm font-semibold flex items-center gap-3 bg-gold-500/20 text-gold-300 border border-gold-500/30">
        <i class="fa-solid fa-shield-halved w-5 text-gold-400"></i> Dashboard Kontrol Admin
      </button>
    </div>
  </header>

  <!-- Main Content Container -->
  <main id="app-content" class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 md:py-8">
    <!-- Konten dinamis akan dirender oleh JavaScript -->
  </main>

  <!-- Footer -->
  <footer class="bg-navy-950 text-navy-300 border-t border-navy-900 mt-12 no-print">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <div class="flex flex-col md:flex-row items-center justify-between gap-4">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-lg bg-navy-800 text-gold-400 flex items-center justify-center font-bold">
            <i class="fa-solid fa-graduation-cap"></i>
          </div>
          <div>
            <p id="footer-school-name" class="text-white font-semibold text-sm">SMAN 8 Semarang</p>
            <p id="footer-school-address" class="text-xs text-navy-400">Sistem Informasi Terpadu Sekolah</p>
          </div>
        </div>
        <div class="text-xs text-navy-400 text-center md:text-right">
          <p>&copy; <span id="current-year"></span> Sistem Informasi SMAN 8 Semarang. Seluruh hak cipta dilindungi.</p>
          <p class="mt-1">Data tersimpan secara lokal di browser Anda (Gunakan fitur Backup JSON di Panel Admin secara berkala).</p>
        </div>
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT APPLICATION LOGIC                                          -->
  <!-- ===================================================================== -->
  <script>
    // =========================================================================
    // 1. STATE MANAGEMENT & PERSISTENCE (ZERO HARDCODED DUMMY DATA)
    // =========================================================================
    const STORAGE_KEY = 'sman8_semarang_si_v1';

    // Struktur database awal bersih tanpa data dummy
    const defaultDatabase = {
      adminAccount: null, // { username, password, fullName, recoveryKey, createdAt }
      users: [],          // [{ id, fullName, identityNumber, username, password, role, classOrUnit, createdAt }]
      schoolProfile: {
        name: 'SMAN 8 SEMARANG',
        tagline: 'Sistem Informasi Terpadu, Layanan Pelaporan & Administrasi Digital',
        address: '',
        phone: '',
        email: '',
        website: '',
        principalName: '',
        principalNip: '',
        vision: '',
        mission: '',
        letterheadHeader1: 'PEMERINTAH PROVINSI JAWA TENGAH',
        letterheadHeader2: 'DINAS PENDIDIKAN DAN KEBUDAYAAN',
        letterheadHeader3: 'SMA NEGERI 8 SEMARANG',
        letterheadSub: 'Alamat Sekolah belum diatur oleh Admin'
      },
      schoolInfos: [],    // [{ id, title, category, content, date, link, author, updatedAt }]
      reports: [],        // [{ id, ticketCode, userId, reporterName, reporterRole, reporterIdentity, title, category, description, currentStage, history: [{ stage, note, updatedBy, timestamp }], createdAt }]
      letterTemplates: [],// [{ id, title, codePrefix, description, autoApprove, bodyTemplate, createdAt }]
      letterRequests: []  // [{ id, requestNumber, templateId, templateTitle, userId, userName, userIdentity, userRole, formData, renderedContent, status, adminNote, createdAt, updatedAt }]
    };

    let db = loadDatabase();
    let currentSession = loadSession(); // { role: 'admin' | 'user', userId: string } | null
    let currentRoute = 'home';
    let activeResoltatifStage = 'ALL'; // 'ALL' | 'Adim' | 'Acces' | 'Desain' | 'Implemen' | 'Reflektif'
    let activeAdminTab = 'overview'; // 'overview' | 'resoltatif' | 'surat_templates' | 'surat_requests' | 'school_info' | 'users' | 'settings'

    const RESOLTATIF_STAGES = [
      {
        key: 'Adim',
        label: '1. Adim',
        fullTitle: 'Administrasi & Pencatatan Awal',
        desc: 'Penerimaan, registrasi tiket, dan kelengkapan administrasi awal laporan.',
        icon: 'fa-folder-plus',
        color: 'blue'
      },
      {
        key: 'Acces',
        label: '2. Acces',
        fullTitle: 'Aksesibilitas, Verifikasi & Penyaluran',
        desc: 'Validasi kebenaran laporan, aksesibilitas pihak terkait, dan disposisi unit.',
        icon: 'fa-key',
        color: 'indigo'
      },
      {
        key: 'Desain',
        label: '3. Desain',
        fullTitle: 'Perancangan Solusi & Rencana Aksi',
        desc: 'Penyusunan strategi penyelesaian masalah dan penetapan langkah tindak lanjut.',
        icon: 'fa-compass-drafting',
        color: 'amber'
      },
      {
        key: 'Implemen',
        label: '4. Implemen',
        fullTitle: 'Implementasi Tindakan & Pemantauan',
        desc: 'Eksekusi solusi di lapangan serta pemantauan progres penyelesaian.',
        icon: 'fa-gears',
        color: 'emerald'
      },
      {
        key: 'Reflektif',
        label: '5. Reflektif',
        fullTitle: 'Evaluasi, Umpan Balik & Refleksi',
        desc: 'Penilaian efektivitas hasil, dokumentasi pembelajaran, dan penutupan kasus.',
        icon: 'fa-lightbulb',
        color: 'purple'
      }
    ];

    function loadDatabase() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return JSON.parse(JSON.stringify(defaultDatabase));
        const parsed = JSON.parse(raw);
        return {
          ...JSON.parse(JSON.stringify(defaultDatabase)),
          ...parsed,
          schoolProfile: {
            ...defaultDatabase.schoolProfile,
            ...(parsed.schoolProfile || {})
          }
        };
      } catch (e) {
        console.error('Gagal memuat database:', e);
        return JSON.parse(JSON.stringify(defaultDatabase));
      }
    }

    function saveDatabase() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(db));
        syncBrandUI();
      } catch (e) {
        showToast('Gagal menyimpan data ke penyimpanan lokal browser.', 'error');
      }
    }

    function loadSession() {
      try {
        const raw = sessionStorage.getItem(STORAGE_KEY + '_session');
        return raw ? JSON.parse(raw) : null;
      } catch (e) {
        return null;
      }
    }

    function saveSession(session) {
      currentSession = session;
      if (session) {
        sessionStorage.setItem(STORAGE_KEY + '_session', JSON.stringify(session));
      } else {
        sessionStorage.removeItem(STORAGE_KEY + '_session');
      }
      renderAuthHeader();
    }

    // =========================================================================
    // 2. UTILITY FUNCTIONS (SECURITY, ESCAPING, TOAST, MODAL)
    // =========================================================================
    function escapeHTML(str) {
      if (str === null || str === undefined) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function generateId(prefix = 'ID') {
      return `${prefix}-${Date.now().toString(36).toUpperCase()}-${Math.random().toString(36).substring(2, 6).toUpperCase()}`;
    }

    function formatDate(isoString) {
      if (!isoString) return '-';
      try {
        const d = new Date(isoString);
        return d.toLocaleDateString('id-ID', {
          day: '2-digit',
          month: 'short',
          year: 'numeric',
          hour: '2-digit',
          minute: '2-digit'
        });
      } catch {
        return isoString;
      }
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      const id = 'toast-' + Date.now();
      const styles = {
        success: 'bg-emerald-600 text-white border-emerald-700',
        error: 'bg-rose-600 text-white border-rose-700',
        warning: 'bg-amber-500 text-navy-950 border-amber-600',
        info: 'bg-navy-800 text-white border-navy-700'
      };
      const icons = {
        success: 'fa-circle-check',
        error: 'fa-circle-exclamation',
        warning: 'fa-triangle-exclamation',
        info: 'fa-circle-info'
      };

      const el = document.createElement('div');
      el.id = id;
      el.className = `pointer-events-auto flex items-start gap-3 px-4 py-3 rounded-xl shadow-lg border ${styles[type] || styles.info} transition-all duration-300 transform translate-y-0 opacity-100`;
      el.innerHTML = `
        <i class="fa-solid ${icons[type] || icons.info} mt-0.5 text-base"></i>
        <div class="text-sm font-medium flex-1">${escapeHTML(message)}</div>
        <button onclick="document.getElementById('${id}')?.remove()" class="opacity-75 hover:opacity-100">
          <i class="fa-solid fa-xmark"></i>
        </button>
      `;
      container.appendChild(el);
      setTimeout(() => {
        el.classList.add('opacity-0', 'translate-y-2');
        setTimeout(() => el.remove(), 300);
      }, 4000);
    }

    function openCustomModal({ title, bodyHTML, footerHTML, maxWidth = 'max-w-lg' }) {
      const backdrop = document.getElementById('custom-modal-backdrop');
      const box = document.getElementById('custom-modal-box');
      box.className = `bg-white rounded-2xl shadow-2xl ${maxWidth} w-full overflow-hidden border border-slate-200 transform transition-all`;
      document.getElementById('custom-modal-title').textContent = title;
      document.getElementById('custom-modal-body').innerHTML = bodyHTML;
      document.getElementById('custom-modal-footer').innerHTML = footerHTML || '';
      backdrop.classList.remove('hidden');
      backdrop.classList.add('flex');
    }

    function closeCustomModal() {
      const backdrop = document.getElementById('custom-modal-backdrop');
      backdrop.classList.add('hidden');
      backdrop.classList.remove('flex');
    }

    function confirmAction({ title, message, confirmText = 'Ya, Lanjutkan', confirmClass = 'bg-rose-600 hover:bg-rose-700 text-white', onConfirm }) {
      openCustomModal({
        title,
        bodyHTML: `<p class="text-slate-600 text-sm leading-relaxed">${escapeHTML(message)}</p>`,
        footerHTML: `
          <button onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 hover:bg-slate-100 text-sm font-medium transition">Batal</button>
          <button id="modal-confirm-btn" class="px-4 py-2 rounded-xl text-sm font-semibold transition ${confirmClass}">${escapeHTML(confirmText)}</button>
        `
      });
      document.getElementById('modal-confirm-btn').onclick = () => {
        closeCustomModal();
        onConfirm();
      };
    }

    function closePrintModal() {
      const modal = document.getElementById('print-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function toggleMobileMenu() {
      const menu = document.getElementById('mobile-menu');
      menu.classList.toggle('hidden');
    }

    function syncBrandUI() {
      const name = db.schoolProfile.name || 'SMAN 8 SEMARANG';
      const addr = db.schoolProfile.address || 'Sistem Informasi Terpadu Sekolah';
      document.getElementById('header-school-name').textContent = name;
      document.getElementById('footer-school-name').textContent = name;
      document.getElementById('footer-school-address').textContent = addr;
    }

    // =========================================================================
    // 3. NAVIGATION & HEADER AUTH RENDERING
    // =========================================================================
    function navigate(route) {
      currentRoute = route;
      updateActiveNavStyles();
      renderCurrentRoute();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function updateActiveNavStyles() {
      document.querySelectorAll('.nav-btn').forEach(btn => {
        const isMatch = btn.getAttribute('data-nav') === currentRoute;
        if (btn.id === 'nav-admin-btn') {
          btn.className = isMatch
            ? 'nav-btn px-3.5 py-2 rounded-xl text-sm font-bold transition flex items-center gap-2 bg-gold-500 text-navy-950 shadow-sm'
            : 'nav-btn px-3.5 py-2 rounded-xl text-sm font-semibold transition flex items-center gap-2 bg-gold-500/15 text-gold-300 border border-gold-400/30 hover:bg-gold-500/25';
        } else {
          btn.className = isMatch
            ? 'nav-btn px-3.5 py-2 rounded-xl text-sm font-semibold transition flex items-center gap-2 bg-navy-700 text-white shadow-sm'
            : 'nav-btn px-3.5 py-2 rounded-xl text-sm font-medium transition flex items-center gap-2 text-navy-200 hover:bg-navy-800 hover:text-white';
        }
      });

      const isAdmin = currentSession && currentSession.role === 'admin';
      const adminDesktopBtn = document.getElementById('nav-admin-btn');
      const adminMobileBtn = document.getElementById('mobile-nav-admin-btn');
      if (isAdmin) {
        adminDesktopBtn.classList.remove('hidden');
        adminMobileBtn.classList.remove('hidden');
      } else {
        adminDesktopBtn.classList.add('hidden');
        adminMobileBtn.classList.add('hidden');
      }
    }

    function renderAuthHeader() {
      const area = document.getElementById('auth-buttons-area');
      if (!currentSession) {
        area.innerHTML = `
          <button onclick="openAuthModal('login_user')" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-navy-800 hover:bg-navy-700 text-white border border-navy-700 transition flex items-center gap-1.5">
            <i class="fa-solid fa-right-to-bracket text-gold-400"></i>
            <span>Masuk</span>
          </button>
          <button onclick="openAuthModal('register_user')" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-gold-500 hover:bg-gold-400 text-navy-950 transition flex items-center gap-1.5 shadow-sm">
            <i class="fa-solid fa-user-plus"></i>
            <span class="hidden sm:inline">Daftar Akun</span>
            <span class="sm:hidden">Daftar</span>
          </button>
        `;
      } else if (currentSession.role === 'admin') {
        const adminName = db.adminAccount ? db.adminAccount.fullName : 'Administrator';
        area.innerHTML = `
          <div class="hidden sm:flex items-center gap-2 bg-navy-800/90 border border-gold-400/30 px-3 py-1.5 rounded-xl">
            <span class="w-2 h-2 rounded-full bg-gold-400 animate-pulse"></span>
            <span class="text-xs font-semibold text-gold-300">Admin: ${escapeHTML(adminName)}</span>
          </div>
          <button onclick="logout()" class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-rose-600/90 hover:bg-rose-600 text-white transition flex items-center gap-1.5">
            <i class="fa-solid fa-power-off"></i>
            <span class="hidden md:inline">Keluar</span>
          </button>
        `;
      } else if (currentSession.role === 'user') {
        const user = db.users.find(u => u.id === currentSession.userId);
        if (!user) {
          saveSession(null);
          return;
        }
        area.innerHTML = `
          <div class="hidden sm:flex items-center gap-2 bg-navy-800 border border-navy-700 px-3 py-1.5 rounded-xl">
            <i class="fa-solid fa-circle-user text-gold-400"></i>
            <div class="text-left leading-tight">
              <p class="text-xs font-semibold text-white truncate max-w-[120px]">${escapeHTML(user.fullName)}</p>
              <p class="text-[10px] text-navy-300">${escapeHTML(user.role)}</p>
            </div>
          </div>
          <button onclick="logout()" class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-navy-800 hover:bg-rose-600 text-white border border-navy-700 transition flex items-center gap-1.5">
            <i class="fa-solid fa-right-from-bracket"></i>
            <span class="hidden md:inline">Keluar</span>
          </button>
        `;
      }
      updateActiveNavStyles();
    }

    function logout() {
      saveSession(null);
      showToast('Anda telah keluar dari sistem.', 'info');
      if (currentRoute === 'admin') {
        navigate('home');
      } else {
        renderCurrentRoute();
      }
    }

    // =========================================================================
    // 4. AUTHENTICATION MODAL (SETUP ADMIN, LOGIN USER, REGISTER, LOGIN ADMIN, RECOVERY)
    // =========================================================================
    function openAuthModal(tab = 'login_user') {
      // Jika akun admin belum pernah dibuat sama sekali, tawarkan tab setup admin
      const hasAdmin = Boolean(db.adminAccount);

      const renderModalContent = (activeTab) => {
        let tabsHTML = `
          <div class="grid grid-cols-3 gap-1.5 p-1 bg-slate-100 rounded-xl mb-5 text-xs font-semibold">
            <button type="button" onclick="switchAuthTab('login_user')" class="py-2 px-2 rounded-lg transition ${activeTab === 'login_user' ? 'bg-navy-900 text-white shadow' : 'text-slate-600 hover:text-navy-900'}">
              Login Pengguna
            </button>
            <button type="button" onclick="switchAuthTab('register_user')" class="py-2 px-2 rounded-lg transition ${activeTab === 'register_user' ? 'bg-navy-900 text-white shadow' : 'text-slate-600 hover:text-navy-900'}">
              Buat Akun Baru
            </button>
            <button type="button" onclick="switchAuthTab('login_admin')" class="py-2 px-2 rounded-lg transition ${activeTab === 'login_admin' || activeTab === 'setup_admin' || activeTab === 'recover_admin' ? 'bg-gold-500 text-navy-950 shadow' : 'text-slate-600 hover:text-navy-900'}">
              ${hasAdmin ? 'Login Admin' : 'Setup Admin'}
            </button>
          </div>
        `;

        let formHTML = '';

        if (activeTab === 'login_user') {
          formHTML = `
            <form onsubmit="handleUserLogin(event)" class="space-y-4">
              <div class="bg-navy-50 border border-navy-100 rounded-xl p-3 text-xs text-navy-800 flex items-start gap-2.5">
                <i class="fa-solid fa-circle-info text-navy-600 mt-0.5"></i>
                <div>Masuk menggunakan akun <strong>Siswa, Guru, atau Staf</strong> yang telah Anda daftarkan untuk membuat laporan Resoltatif Line dan mengajukan surat online.</div>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Username atau NIS/NIP</label>
                <input type="text" id="login-user-ident" required placeholder="Masukkan username atau NIS/NIP" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 focus:border-navy-600 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Kata Sandi (Password)</label>
                <input type="password" id="login-user-pass" required placeholder="••••••••" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 focus:border-navy-600 text-sm" />
              </div>
              <button type="submit" class="w-full py-3 rounded-xl bg-navy-900 hover:bg-navy-800 text-white font-bold text-sm shadow-md transition">
                Masuk sebagai Pengguna
              </button>
              <p class="text-center text-xs text-slate-500">
                Belum punya akun? <button type="button" onclick="switchAuthTab('register_user')" class="text-navy-700 font-bold hover:underline">Daftar Akun Pengguna</button>
              </p>
            </form>
          `;
        } else if (activeTab === 'register_user') {
          formHTML = `
            <form onsubmit="handleUserRegister(event)" class="space-y-3.5">
              <div class="bg-amber-50 border border-amber-200 rounded-xl p-3 text-xs text-amber-900 flex items-start gap-2.5">
                <i class="fa-solid fa-user-check text-amber-600 mt-0.5"></i>
                <div>Pengguna wajib membuat akun terlebih dahulu sebelum mengakses layanan pelaporan maupun pembuatan surat online.</div>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Lengkap *</label>
                  <input type="text" id="reg-fullname" required placeholder="Nama sesuai identitas" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Peran / Status *</label>
                  <select id="reg-role" required class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm bg-white">
                    <option value="Siswa">Siswa</option>
                    <option value="Guru">Guru</option>
                    <option value="Staf / Tendik">Staf / Tendik</option>
                    <option value="Orang Tua / Wali">Orang Tua / Wali</option>
                  </select>
                </div>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">NIS / NIP / Nomor ID *</label>
                  <input type="text" id="reg-identity" required placeholder="Contoh: 2026001" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Kelas / Unit Kerja *</label>
                  <input type="text" id="reg-class" required placeholder="Contoh: XI MIPA 1 / TU" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
                </div>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Username / Email Login *</label>
                <input type="text" id="reg-username" required placeholder="Buat username unik untuk login" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Password *</label>
                  <input type="password" id="reg-password" required minlength="4" placeholder="Minimal 4 karakter" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Ulangi Password *</label>
                  <input type="password" id="reg-password-confirm" required minlength="4" placeholder="Ketik ulang password" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
                </div>
              </div>
              <button type="submit" class="w-full py-3 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-950 font-bold text-sm shadow-md transition">
                Daftarkan Akun & Masuk
              </button>
            </form>
          `;
        } else if (activeTab === 'login_admin') {
          if (!hasAdmin) {
            return renderModalContent('setup_admin');
          }
          formHTML = `
            <form onsubmit="handleAdminLogin(event)" class="space-y-4">
              <div class="bg-navy-900 text-white rounded-xl p-3.5 text-xs flex items-start gap-2.5">
                <i class="fa-solid fa-shield-halved text-gold-400 text-base mt-0.5"></i>
                <div><strong>Akses Administrator Utama:</strong> Mengelola seluruh tahapan Resoltatif Line, format & pengajuan surat, informasi sekolah, serta akun pengguna.</div>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Username Admin</label>
                <input type="text" id="login-admin-user" required placeholder="Masukkan username admin" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Password Admin</label>
                <input type="password" id="login-admin-pass" required placeholder="••••••••" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
              </div>
              <button type="submit" class="w-full py-3 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-bold text-sm shadow-md transition">
                Masuk ke Panel Kontrol Admin
              </button>
              <div class="text-center pt-1">
                <button type="button" onclick="switchAuthTab('recover_admin')" class="text-xs text-rose-600 hover:text-rose-700 font-semibold hover:underline">
                  <i class="fa-solid fa-key mr-1"></i> Lupa Password Admin? Reset dengan Master Recovery Key
                </button>
              </div>
            </form>
          `;
        } else if (activeTab === 'setup_admin') {
          formHTML = `
            <form onsubmit="handleAdminSetup(event)" class="space-y-3.5">
              <div class="bg-gold-50 border border-gold-300 rounded-xl p-3.5 text-xs text-navy-900">
                <p class="font-bold text-sm mb-1"><i class="fa-solid fa-wand-magic-sparkles text-gold-600 mr-1"></i> Konfigurasi Awal Akun Admin</p>
                <p>Sistem masih bersih (belum ada akun Admin). Silakan buat akun Administrator Utama dan simpan <strong>Master Recovery Key</strong> untuk pemulihan jika lupa password.</p>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Lengkap Administrator *</label>
                <input type="text" id="setup-admin-name" required placeholder="Contoh: Admin Tata Usaha SMAN 8" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Username Admin *</label>
                <input type="text" id="setup-admin-user" required placeholder="Buat username admin" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Password Admin *</label>
                <input type="password" id="setup-admin-pass" required minlength="4" placeholder="Buat password admin yang kuat" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Master Recovery Key (Kode Pemulihan Lupa Password) *</label>
                <input type="text" id="setup-admin-key" required minlength="4" placeholder="Contoh: SMAN8-RECOVERY-2026" class="w-full px-3 py-2 rounded-xl border border-amber-400 bg-amber-50/40 focus:ring-2 focus:ring-navy-600 text-sm font-mono" />
                <p class="text-[11px] text-slate-500 mt-1">Catat kode ini baik-baik. Dibutuhkan jika suatu saat Anda lupa password admin.</p>
              </div>
              <button type="submit" class="w-full py-3 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-bold text-sm shadow-md transition">
                Simpan Akun Admin & Masuk Dashboard
              </button>
            </form>
          `;
        } else if (activeTab === 'recover_admin') {
          formHTML = `
            <form onsubmit="handleAdminRecovery(event)" class="space-y-3.5">
              <div class="bg-rose-50 border border-rose-200 rounded-xl p-3 text-xs text-rose-900">
                <p class="font-bold mb-1"><i class="fa-solid fa-unlock-keyhole mr-1"></i> Pemulihan / Reset Password Admin</p>
                <p>Masukkan <strong>Master Recovery Key</strong> yang Anda tetapkan saat pengaturan awal akun admin untuk mengatur ulang username dan password baru.</p>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Master Recovery Key *</label>
                <input type="text" id="rec-admin-key" required placeholder="Masukkan Master Recovery Key" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm font-mono" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Username Admin Baru *</label>
                <input type="text" id="rec-admin-user" required value="${db.adminAccount ? escapeHTML(db.adminAccount.username) : ''}" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Password Admin Baru *</label>
                <input type="password" id="rec-admin-pass" required minlength="4" placeholder="Masukkan password baru" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-navy-600 text-sm" />
              </div>
              <div class="flex gap-2 pt-1">
                <button type="button" onclick="switchAuthTab('login_admin')" class="w-1/3 py-2.5 rounded-xl border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-100">
                  Kembali
                </button>
                <button type="submit" class="w-2/3 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm shadow transition">
                  Reset Password Admin
                </button>
              </div>
            </form>
          `;
        }

        openCustomModal({
          title: 'Portal Autentikasi SMAN 8 Semarang',
          bodyHTML: tabsHTML + formHTML,
          footerHTML: `<button onclick="closeCustomModal()" class="text-xs text-slate-500 hover:text-slate-700 font-medium">Tutup Jendela</button>`
        });
      };

      window.switchAuthTab = renderModalContent;
      renderModalContent(tab);
    }

    function handleUserRegister(e) {
      e.preventDefault();
      const fullName = document.getElementById('reg-fullname').value.trim();
      const role = document.getElementById('reg-role').value;
      const identityNumber = document.getElementById('reg-identity').value.trim();
      const classOrUnit = document.getElementById('reg-class').value.trim();
      const username = document.getElementById('reg-username').value.trim();
      const password = document.getElementById('reg-password').value;
      const confirm = document.getElementById('reg-password-confirm').value;

      if (password !== confirm) {
        showToast('Konfirmasi password tidak cocok.', 'error');
        return;
      }

      const exists = db.users.some(
        u => u.username.toLowerCase() === username.toLowerCase() || u.identityNumber.toLowerCase() === identityNumber.toLowerCase()
      );
      if (exists) {
        showToast('Username atau NIS/NIP sudah terdaftar. Silakan gunakan yang lain atau login.', 'error');
        return;
      }

      const newUser = {
        id: generateId('USR'),
        fullName,
        identityNumber,
        username,
        password,
        role,
        classOrUnit,
        createdAt: new Date().toISOString()
      };

      db.users.push(newUser);
      saveDatabase();
      saveSession({ role: 'user', userId: newUser.id });
      closeCustomModal();
      showToast(`Selamat datang, ${fullName}! Akun berhasil dibuat.`, 'success');
      renderCurrentRoute();
    }

    function handleUserLogin(e) {
      e.preventDefault();
      const ident = document.getElementById('login-user-ident').value.trim().toLowerCase();
      const pass = document.getElementById('login-user-pass').value;

      const user = db.users.find(
        u => (u.username.toLowerCase() === ident || u.identityNumber.toLowerCase() === ident) && u.password === pass
      );

      if (!user) {
        showToast('Username/NIS/NIP atau Password salah. Pastikan Anda sudah membuat akun.', 'error');
        return;
      }

      saveSession({ role: 'user', userId: user.id });
      closeCustomModal();
      showToast(`Berhasil masuk sebagai ${user.fullName} (${user.role}).`, 'success');
      renderCurrentRoute();
    }

    function handleAdminSetup(e) {
      e.preventDefault();
      const fullName = document.getElementById('setup-admin-name').value.trim();
      const username = document.getElementById('setup-admin-user').value.trim();
      const password = document.getElementById('setup-admin-pass').value;
      const recoveryKey = document.getElementById('setup-admin-key').value.trim();

      db.adminAccount = {
        fullName,
        username,
        password,
        recoveryKey,
        createdAt: new Date().toISOString()
      };
      saveDatabase();
      saveSession({ role: 'admin', userId: 'ADMIN_MASTER' });
      closeCustomModal();
      showToast('Akun Administrator Utama berhasil dibuat!', 'success');
      navigate('admin');
    }

    function handleAdminLogin(e) {
      e.preventDefault();
      if (!db.adminAccount) {
        switchAuthTab('setup_admin');
        return;
      }
      const user = document.getElementById('login-admin-user').value.trim();
      const pass = document.getElementById('login-admin-pass').value;

      if (user === db.adminAccount.username && pass === db.adminAccount.password) {
        saveSession({ role: 'admin', userId: 'ADMIN_MASTER' });
        closeCustomModal();
        showToast('Login Admin berhasil. Selamat datang di Pusat Kontrol.', 'success');
        navigate('admin');
      } else {
        showToast('Username atau Password Admin tidak sesuai.', 'error');
      }
    }

    function handleAdminRecovery(e) {
      e.preventDefault();
      if (!db.adminAccount) return;
      const key = document.getElementById('rec-admin-key').value.trim();
      const newUser = document.getElementById('rec-admin-user').value.trim();
      const newPass = document.getElementById('rec-admin-pass').value;

      if (key !== db.adminAccount.recoveryKey) {
        showToast('Master Recovery Key tidak valid!', 'error');
        return;
      }

      db.adminAccount.username = newUser;
      db.adminAccount.password = newPass;
      saveDatabase();
      saveSession({ role: 'admin', userId: 'ADMIN_MASTER' });
      closeCustomModal();
      showToast('Password & Username Admin berhasil direset!', 'success');
      navigate('admin');
    }

    // =========================================================================
    // 5. ROUTE DISPATCHER
    // =========================================================================
    function renderCurrentRoute() {
      const container = document.getElementById('app-content');

      // Banner jika Admin belum dikonfigurasi sama sekali
      let setupBanner = '';
      if (!db.adminAccount) {
        setupBanner = `
          <div class="mb-6 bg-gradient-to-r from-navy-900 via-navy-800 to-navy-900 border border-gold-400/50 rounded-2xl p-5 text-white shadow-lg flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
            <div class="flex items-start gap-3.5">
              <div class="w-11 h-11 rounded-xl bg-gold-500 text-navy-950 flex items-center justify-center text-xl shrink-0">
                <i class="fa-solid fa-sliders"></i>
              </div>
              <div>
                <h2 class="font-bold text-base md:text-lg text-gold-300">Sistem Siap Dikonfigurasi (Instalasi Bersih)</h2>
                <p class="text-xs md:text-sm text-navy-100 mt-0.5">Belum ada akun Administrator yang terdaftar. Silakan lakukan pengaturan awal Akun Admin untuk mengelola profil sekolah, format surat, dan layanan Resoltatif Line.</p>
              </div>
            </div>
            <button onclick="openAuthModal('setup_admin')" class="px-5 py-2.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-950 font-bold text-sm shadow transition shrink-0">
              <i class="fa-solid fa-user-shield mr-1.5"></i> Setup Akun Admin Sekarang
            </button>
          </div>
        `;
      }

      if (currentRoute === 'home') {
        container.innerHTML = setupBanner + renderHomePage();
      } else if (currentRoute === 'resoltatif') {
        container.innerHTML = setupBanner + renderResoltatifPage();
      } else if (currentRoute === 'surat') {
        container.innerHTML = setupBanner + renderSuratPage();
      } else if (currentRoute === 'admin') {
        if (!currentSession || currentSession.role !== 'admin') {
          container.innerHTML = `
            <div class="bg-white rounded-2xl border border-slate-200 p-10 text-center max-w-lg mx-auto my-8 shadow-sm">
              <div class="w-16 h-16 rounded-2xl bg-rose-100 text-rose-600 flex items-center justify-center text-2xl mx-auto mb-4">
                <i class="fa-solid fa-lock"></i>
              </div>
              <h2 class="text-xl font-bold text-slate-800">Akses Terbatas Khusus Administrator</h2>
              <p class="text-sm text-slate-500 mt-2 mb-6">Silakan masuk menggunakan akun Administrator untuk mengakses panel pengelolaan sistem.</p>
              <button onclick="openAuthModal('login_admin')" class="px-6 py-3 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-bold text-sm transition">
                Login Administrator
              </button>
            </div>
          `;
          return;
        }
        container.innerHTML = renderAdminDashboard();
      }
    }

    // =========================================================================
    // 6. MENU 3: INFORMASI SEKOLAH (HOME PAGE)
    // =========================================================================
    function renderHomePage() {
      const p = db.schoolProfile;
      const isAdmin = currentSession && currentSession.role === 'admin';
      const sortedInfos = [...db.schoolInfos].sort((a, b) => new Date(b.updatedAt || b.date) - new Date(a.updatedAt || a.date));

      return `
        <!-- Hero Section -->
        <section class="bg-gradient-to-br from-navy-900 via-navy-800 to-navy-950 rounded-3xl p-6 sm:p-10 text-white shadow-xl relative overflow-hidden mb-8">
          <div class="relative z-10 max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-gold-500/20 border border-gold-400/30 text-gold-300 text-xs font-semibold mb-4">
              <i class="fa-solid fa-school"></i>
              <span>Portal Resmi Informasi & Layanan Digital</span>
            </div>
            <h1 class="text-2xl sm:text-4xl font-extrabold tracking-tight text-white leading-tight">
              ${escapeHTML(p.name || 'SMAN 8 SEMARANG')}
            </h1>
            <p class="mt-3 text-sm sm:text-base text-navy-100 leading-relaxed">
              ${escapeHTML(p.tagline || 'Sistem Informasi Terpadu, Layanan Pelaporan Resoltatif Line, dan Pembuatan Surat Online.')}
            </p>
            <div class="mt-6 flex flex-wrap gap-3">
              <button onclick="navigate('resoltatif')" class="px-5 py-3 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-950 font-bold text-sm shadow-md transition flex items-center gap-2">
                <i class="fa-solid fa-route"></i> Layanan Resoltatif Line
              </button>
              <button onclick="navigate('surat')" class="px-5 py-3 rounded-xl bg-white/10 hover:bg-white/20 text-white border border-white/20 font-semibold text-sm transition flex items-center gap-2">
                <i class="fa-solid fa-file-signature"></i> Buat Surat Online
              </button>
              ${isAdmin ? `
                <button onclick="openSchoolProfileModal()" class="px-4 py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-navy-950 font-bold text-sm transition flex items-center gap-2">
                  <i class="fa-solid fa-pen-to-square"></i> Edit Profil Sekolah
                </button>
              ` : ''}
            </div>
          </div>
          <!-- Decorative Icon -->
          <div class="hidden lg:flex absolute right-8 bottom-4 text-white/5 text-[180px] pointer-events-none">
            <i class="fa-solid fa-building-columns"></i>
          </div>
        </section>

        <!-- Quick Stats / Layanan Overview -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
          <div onclick="navigate('home')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:shadow-md transition flex items-center gap-4">
            <div class="w-12 h-12 rounded-xl bg-navy-100 text-navy-800 flex items-center justify-center text-xl shrink-0">
              <i class="fa-solid fa-bullhorn"></i>
            </div>
            <div>
              <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Informasi & Agenda</p>
              <p class="text-2xl font-extrabold text-navy-900">${db.schoolInfos.length} <span class="text-xs font-medium text-slate-500">Publikasi</span></p>
            </div>
          </div>
          <div onclick="navigate('resoltatif')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:shadow-md transition flex items-center gap-4">
            <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center text-xl shrink-0">
              <i class="fa-solid fa-list-check"></i>
            </div>
            <div>
              <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Resoltatif Line</p>
              <p class="text-2xl font-extrabold text-navy-900">${db.reports.length} <span class="text-xs font-medium text-slate-500">Laporan Masuk</span></p>
            </div>
          </div>
          <div onclick="navigate('surat')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:shadow-md transition flex items-center gap-4">
            <div class="w-12 h-12 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center text-xl shrink-0">
              <i class="fa-solid fa-file-circle-check"></i>
            </div>
            <div>
              <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Layanan Surat Online</p>
              <p class="text-2xl font-extrabold text-navy-900">${db.letterTemplates.length} <span class="text-xs font-medium text-slate-500">Format Tersedia</span></p>
            </div>
          </div>
        </div>

        <!-- Main Grid: Informasi & Pengumuman Sekolah + Identitas & Visi Misi -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <!-- Kolom Kiri (2/3): Pengumuman, Agenda & Informasi Sekolah -->
          <div class="lg:col-span-2 space-y-5">
            <div class="flex flex-wrap items-center justify-between gap-3 bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
              <div>
                <h2 class="text-lg font-bold text-navy-900 flex items-center gap-2">
                  <i class="fa-solid fa-newspaper text-gold-500"></i> Pengumuman, Agenda & Informasi Sekolah
                </h2>
                <p class="text-xs text-slate-500 mt-0.5">Informasi resmi terbaru untuk warga SMAN 8 Semarang</p>
              </div>
              ${isAdmin ? `
                <button onclick="openSchoolInfoFormModal()" class="px-4 py-2 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-semibold text-xs sm:text-sm flex items-center gap-2 shadow transition">
                  <i class="fa-solid fa-plus"></i> Tambah Informasi
                </button>
              ` : ''}
            </div>

            ${sortedInfos.length === 0 ? `
              <div class="bg-white rounded-2xl border border-dashed border-slate-300 p-10 text-center">
                <div class="w-14 h-14 rounded-2xl bg-slate-100 text-slate-400 flex items-center justify-center text-2xl mx-auto mb-3">
                  <i class="fa-regular fa-folder-open"></i>
                </div>
                <h3 class="font-bold text-slate-700">Belum Ada Informasi Sekolah yang Dipublikasikan</h3>
                <p class="text-xs sm:text-sm text-slate-500 mt-1 max-w-md mx-auto">
                  Saat ini belum ada pengumuman atau agenda kegiatan yang ditambahkan oleh Administrator.
                </p>
                ${isAdmin ? `
                  <button onclick="openSchoolInfoFormModal()" class="mt-4 px-4 py-2 rounded-xl bg-navy-900 text-white text-xs font-semibold hover:bg-navy-800 transition">
                    + Buat Pengumuman / Informasi Pertama
                  </button>
                ` : ''}
              </div>
            ` : `
              <div class="space-y-4">
                ${sortedInfos.map(info => `
                  <article class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm hover:shadow-md transition">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                      <div class="flex items-center gap-2">
                        <span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-navy-50 text-navy-800 border border-navy-200">
                          ${escapeHTML(info.category)}
                        </span>
                        <span class="text-xs text-slate-400">
                          <i class="fa-regular fa-calendar mr-1"></i>${escapeHTML(info.date || formatDate(info.updatedAt))}
                        </span>
                      </div>
                      ${isAdmin ? `
                        <div class="flex items-center gap-1.5">
                          <button onclick="openSchoolInfoFormModal('${info.id}')" class="px-2.5 py-1 rounded-lg bg-amber-50 hover:bg-amber-100 text-amber-700 border border-amber-200 text-xs font-semibold transition">
                            <i class="fa-solid fa-pen"></i> Edit
                          </button>
                          <button onclick="deleteSchoolInfo('${info.id}')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs font-semibold transition">
                            <i class="fa-solid fa-trash"></i>
                          </button>
                        </div>
                      ` : ''}
                    </div>
                    <h3 class="text-lg font-bold text-navy-900 mb-2">${escapeHTML(info.title)}</h3>
                    <div class="text-sm text-slate-600 whitespace-pre-line leading-relaxed">${escapeHTML(info.content)}</div>
                    ${info.link ? `
                      <div class="mt-4 pt-3 border-t border-slate-100">
                        <a href="${escapeHTML(info.link)}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-semibold text-navy-700 hover:text-navy-900 bg-navy-50 px-3 py-1.5 rounded-lg">
                          <i class="fa-solid fa-arrow-up-right-from-square"></i> Buka Tautan / Lampiran
                        </a>
                      </div>
                    ` : ''}
                  </article>
                `).join('')}
              </div>
            `}
          </div>

          <!-- Kolom Kanan (1/3): Profil & Identitas Sekolah -->
          <div class="space-y-5">
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
              <div class="flex items-center justify-between mb-4">
                <h3 class="font-bold text-navy-900 flex items-center gap-2">
                  <i class="fa-solid fa-id-card text-gold-500"></i> Identitas Sekolah
                </h3>
                ${isAdmin ? `
                  <button onclick="openSchoolProfileModal()" class="text-xs font-semibold text-navy-700 hover:underline">
                    <i class="fa-solid fa-pen"></i> Ubah
                  </button>
                ` : ''}
              </div>
              <dl class="space-y-3 text-sm">
                <div class="bg-slate-50 p-3 rounded-xl">
                  <dt class="text-[11px] font-semibold uppercase text-slate-400">Nama Satuan Pendidikan</dt>
                  <dd class="font-bold text-slate-800 mt-0.5">${escapeHTML(p.name || '-')}</dd>
                </div>
                <div class="bg-slate-50 p-3 rounded-xl">
                  <dt class="text-[11px] font-semibold uppercase text-slate-400">Kepala Sekolah</dt>
                  <dd class="font-semibold text-slate-800 mt-0.5">${escapeHTML(p.principalName || 'Belum diisi oleh Admin')}</dd>
                  ${p.principalNip ? `<dd class="text-xs text-slate-500">NIP. ${escapeHTML(p.principalNip)}</dd>` : ''}
                </div>
                <div class="bg-slate-50 p-3 rounded-xl">
                  <dt class="text-[11px] font-semibold uppercase text-slate-400">Alamat Sekolah</dt>
                  <dd class="text-slate-700 mt-0.5 text-xs leading-relaxed">${escapeHTML(p.address || 'Belum diisi oleh Admin')}</dd>
                </div>
                <div class="grid grid-cols-2 gap-2">
                  <div class="bg-slate-50 p-3 rounded-xl">
                    <dt class="text-[11px] font-semibold uppercase text-slate-400">Telepon</dt>
                    <dd class="text-slate-700 mt-0.5 text-xs font-medium">${escapeHTML(p.phone || '-')}</dd>
                  </div>
                  <div class="bg-slate-50 p-3 rounded-xl">
                    <dt class="text-[11px] font-semibold uppercase text-slate-400">Email</dt>
                    <dd class="text-slate-700 mt-0.5 text-xs font-medium truncate">${escapeHTML(p.email || '-')}</dd>
                  </div>
                </div>
              </dl>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
              <h3 class="font-bold text-navy-900 flex items-center gap-2 mb-3">
                <i class="fa-solid fa-bullseye text-gold-500"></i> Visi & Misi Sekolah
              </h3>
              <div class="space-y-4 text-xs sm:text-sm">
                <div>
                  <span class="inline-block px-2.5 py-0.5 rounded-md bg-gold-100 text-gold-700 font-bold text-xs mb-1.5">VISI</span>
                  <p class="text-slate-600 leading-relaxed whitespace-pre-line">${escapeHTML(p.vision || 'Visi sekolah belum diatur oleh Admin.')}</p>
                </div>
                <div class="pt-3 border-t border-slate-100">
                  <span class="inline-block px-2.5 py-0.5 rounded-md bg-navy-100 text-navy-800 font-bold text-xs mb-1.5">MISI</span>
                  <p class="text-slate-600 leading-relaxed whitespace-pre-line">${escapeHTML(p.mission || 'Misi sekolah belum diatur oleh Admin.')}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      `;
    }

    // =========================================================================
    // 7. MENU 1: RESOLTATIF LINE (ADIM -> ACCES -> DESAIN -> IMPLEMEN -> REFLEKTIF)
    // =========================================================================
    function renderResoltatifPage() {
      const isAdmin = currentSession && currentSession.role === 'admin';
      const isUser = currentSession && currentSession.role === 'user';

      // Filter laporan: Admin melihat semua, User melihat miliknya (atau semua jika ingin transparansi, di sini tampilkan milik user + opsi lihat ringkasan)
      let visibleReports = db.reports;
      if (isUser) {
        visibleReports = db.reports.filter(r => r.userId === currentSession.userId);
      } else if (!isAdmin) {
        visibleReports = [];
      }

      const filteredReports = activeResoltatifStage === 'ALL'
        ? visibleReports
        : visibleReports.filter(r => r.currentStage === activeResoltatifStage);

      const sortedReports = [...filteredReports].sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));

      return `
        <!-- Header Resoltatif Line -->
        <div class="bg-white rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm mb-6">
          <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div>
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-navy-50 text-navy-800 text-xs font-bold mb-2">
                <i class="fa-solid fa-route text-gold-500"></i> Alur Penyelesaian Terstruktur 5 Tahap
              </div>
              <h1 class="text-2xl sm:text-3xl font-extrabold text-navy-900">Resoltatif Line (Pelaporan Sekolah)</h1>
              <p class="text-xs sm:text-sm text-slate-500 mt-1">
                Sistem pelaporan aspirasi, sarana prasarana, akademik, maupun pengaduan warga SMAN 8 Semarang melalui 5 tahapan terukur.
              </p>
            </div>
            <div>
              ${isUser ? `
                <button onclick="openCreateReportModal()" class="px-5 py-3 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-bold text-sm shadow-md transition flex items-center gap-2">
                  <i class="fa-solid fa-plus"></i> Buat Laporan Baru
                </button>
              ` : isAdmin ? `
                <span class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-gold-100 text-navy-900 text-xs font-bold border border-gold-300">
                  <i class="fa-solid fa-shield-halved text-gold-600"></i> Mode Kontrol Penuh Admin
                </span>
              ` : `
                <button onclick="openAuthModal('login_user')" class="px-5 py-3 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-950 font-bold text-sm shadow transition flex items-center gap-2">
                  <i class="fa-solid fa-right-to-bracket"></i> Masuk / Buat Akun untuk Melapor
                </button>
              `}
            </div>
          </div>

          <!-- Visual Pipeline 5 Tahap: Adim -> Acces -> Desain -> Implemen -> Reflektif -->
          <div class="mt-7 pt-6 border-t border-slate-100">
            <div class="flex items-center justify-between mb-3">
              <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Tahapan Alur Resoltatif Line (Klik untuk Filter)</span>
              ${activeResoltatifStage !== 'ALL' ? `
                <button onclick="setResoltatifFilter('ALL')" class="text-xs font-semibold text-navy-700 hover:underline">
                  Tampilkan Semua Tahap (${visibleReports.length})
                </button>
              ` : ''}
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
              ${RESOLTATIF_STAGES.map(st => {
                const count = visibleReports.filter(r => r.currentStage === st.key).length;
                const isSelected = activeResoltatifStage === st.key;
                return `
                  <div onclick="setResoltatifFilter('${st.key}')" class="cursor-pointer rounded-2xl p-4 border transition relative ${isSelected ? 'bg-navy-900 text-white border-navy-900 shadow-md' : 'bg-slate-50 hover:bg-white text-slate-800 border-slate-200'}">
                    <div class="flex items-center justify-between mb-2">
                      <div class="w-9 h-9 rounded-xl flex items-center justify-center text-sm ${isSelected ? 'bg-gold-500 text-navy-950' : 'bg-navy-100 text-navy-800'}">
                        <i class="fa-solid ${st.icon}"></i>
                      </div>
                      <span class="text-lg font-extrabold ${isSelected ? 'text-gold-400' : 'text-navy-900'}">${count}</span>
                    </div>
                    <h3 class="font-bold text-sm">${escapeHTML(st.label)}</h3>
                    <p class="text-[11px] mt-1 leading-snug ${isSelected ? 'text-navy-200' : 'text-slate-500'}">${escapeHTML(st.desc)}</p>
                  </div>
                `;
              }).join('')}
            </div>
          </div>
        </div>

        <!-- Konten Daftar Laporan -->
        ${!currentSession ? `
          <div class="bg-white rounded-2xl border border-slate-200 p-10 text-center shadow-sm">
            <div class="w-16 h-16 rounded-2xl bg-navy-50 text-navy-700 flex items-center justify-center text-2xl mx-auto mb-4">
              <i class="fa-solid fa-user-lock"></i>
            </div>
            <h2 class="text-lg font-bold text-navy-900">Autentikasi Diperlukan</h2>
            <p class="text-sm text-slate-500 max-w-md mx-auto mt-1 mb-6">
              Untuk menjaga keamanan dan validitas pelaporan, pengguna diwajibkan membuat akun dan login terlebih dahulu sebelum mengirim atau memantau laporan Resoltatif Line.
            </p>
            <div class="flex flex-wrap justify-center gap-3">
              <button onclick="openAuthModal('register_user')" class="px-5 py-2.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-950 font-bold text-sm transition">
                Buat Akun Pengguna
              </button>
              <button onclick="openAuthModal('login_user')" class="px-5 py-2.5 rounded-xl bg-navy-900 hover:bg-navy-800 text-white font-semibold text-sm transition">
                Login Pengguna
              </button>
            </div>
          </div>
        ` : sortedReports.length === 0 ? `
          <div class="bg-white rounded-2xl border border-dashed border-slate-300 p-10 text-center">
            <div class="w-14 h-14 rounded-2xl bg-slate-100 text-slate-400 flex items-center justify-center text-2xl mx-auto mb-3">
              <i class="fa-solid fa-inbox"></i>
            </div>
            <h3 class="font-bold text-slate-700">Belum Ada Data Laporan ${activeResoltatifStage !== 'ALL' ? `pada Tahap ${activeResoltatifStage}` : ''}</h3>
            <p class="text-xs sm:text-sm text-slate-500 mt-1">
              ${isUser ? 'Klik tombol "Buat Laporan Baru" di atas untuk mengirimkan laporan pertama Anda.' : 'Belum ada laporan yang masuk dari pengguna.'}
            </p>
          </div>
        ` : `
          <div class="space-y-4">
            ${sortedReports.map(rep => renderReportCard(rep, isAdmin)).join('')}
          </div>
        `}
      `;
    }

    function setResoltatifFilter(stage) {
      activeResoltatifStage = stage;
      renderCurrentRoute();
    }

    function renderReportCard(rep, isAdmin) {
      const stageIndex = RESOLTATIF_STAGES.findIndex(s => s.key === rep.currentStage);
      return `
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm hover:shadow-md transition">
          <div class="flex flex-wrap items-start justify-between gap-3 mb-3">
            <div>
              <div class="flex flex-wrap items-center gap-2 mb-1.5">
                <span class="font-mono text-xs font-bold px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-700 border border-slate-200">${escapeHTML(rep.ticketCode)}</span>
                <span class="text-xs font-semibold px-2.5 py-0.5 rounded-md bg-navy-50 text-navy-800">${escapeHTML(rep.category)}</span>
                <span class="text-xs text-slate-400"><i class="fa-regular fa-clock mr-1"></i>${formatDate(rep.createdAt)}</span>
              </div>
              <h3 class="text-lg font-bold text-navy-900">${escapeHTML(rep.title)}</h3>
              <p class="text-xs text-slate-500 mt-0.5">
                Pelapor: <strong class="text-slate-700">${escapeHTML(rep.reporterName)}</strong> (${escapeHTML(rep.reporterRole)} - ${escapeHTML(rep.reporterIdentity)})
              </p>
            </div>
            <div class="flex items-center gap-2">
              <span class="px-3 py-1.5 rounded-xl text-xs font-extrabold bg-gold-100 text-navy-950 border border-gold-300">
                Tahap: ${escapeHTML(rep.currentStage)}
              </span>
              ${isAdmin ? `
                <button onclick="openProcessReportModal('${rep.id}')" class="px-3.5 py-1.5 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 text-xs font-bold transition flex items-center gap-1.5">
                  <i class="fa-solid fa-sliders"></i> Kelola / Proses
                </button>
                <button onclick="deleteReport('${rep.id}')" class="px-2.5 py-1.5 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-600 border border-rose-200 text-xs font-semibold transition">
                  <i class="fa-solid fa-trash"></i>
                </button>
              ` : ''}
            </div>
          </div>

          <p class="text-sm text-slate-600 bg-slate-50 p-3.5 rounded-xl border border-slate-100 whitespace-pre-line mb-4">${escapeHTML(rep.description)}</p>

          <!-- Progress Bar 5 Tahap -->
          <div class="mb-4">
            <div class="grid grid-cols-5 gap-1.5">
              ${RESOLTATIF_STAGES.map((st, idx) => {
                const passed = idx <= stageIndex;
                const isCurrent = idx === stageIndex;
                return `
                  <div class="text-center">
                    <div class="h-2 rounded-full mb-1 ${passed ? (isCurrent ? 'bg-gold-500' : 'bg-navy-800') : 'bg-slate-200'}"></div>
                    <span class="text-[10px] sm:text-xs font-bold ${isCurrent ? 'text-navy-900 underline decoration-gold-500 decoration-2' : (passed ? 'text-navy-700' : 'text-slate-400')}">${st.key}</span>
                  </div>
                `;
              }).join('')}
            </div>
          </div>

          <!-- Riwayat Tindak Lanjut -->
          <details class="group">
            <summary class="cursor-pointer text-xs font-semibold text-navy-700 hover:text-navy-900 flex items-center gap-1.5 select-none">
              <i class="fa-solid fa-clock-rotate-left"></i> Lihat Log Riwayat Tahapan (${rep.history ? rep.history.length : 0} catatan)
            </summary>
            <div class="mt-3 pl-3 border-l-2 border-navy-200 space-y-2.5">
              ${(rep.history || []).map(h => `
                <div class="text-xs bg-slate-50 p-2.5 rounded-lg">
                  <div class="flex items-center justify-between font-bold text-navy-900">
                    <span>Tahap: ${escapeHTML(h.stage)}</span>
                    <span class="text-[11px] font-normal text-slate-400">${formatDate(h.timestamp)}</span>
                  </div>
                  <p class="text-slate-600 mt-1">${escapeHTML(h.note)}</p>
                  <p class="text-[10px] text-slate-400 mt-0.5">Oleh: ${escapeHTML(h.updatedBy)}</p>
                </div>
              `).join('')}
            </div>
          </details>
        </div>
      `;
    }

    function openCreateReportModal() {
      if (!currentSession || currentSession.role !== 'user') {
        openAuthModal('login_user');
        return;
      }
      openCustomModal({
        title: 'Buat Laporan Baru (Resoltatif Line)',
        bodyHTML: `
          <form id="create-report-form" onsubmit="handleCreateReport(event)" class="space-y-4">
            <div class="bg-blue-50 border border-blue-200 rounded-xl p-3 text-xs text-blue-900">
              Laporan Anda akan otomatis masuk ke tahap <strong>1. Adim (Administrasi & Pencatatan Awal)</strong> dan diproses berurutan hingga tahap <strong>5. Reflektif</strong>.
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Kategori Laporan *</label>
              <select id="rep-category" required class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
                <option value="Sarana & Prasarana">Sarana & Prasarana Sekolah</option>
                <option value="Akademik & Pembelajaran">Akademik & Pembelajaran</option>
                <option value="Kesiswaan & Ekstrakurikuler">Kesiswaan & Ekstrakurikuler</option>
                <option value="Layanan Administrasi">Layanan Administrasi</option>
                <option value="Aspirasi & Saran">Aspirasi & Saran Pengembangan</option>
                <option value="Lainnya">Lainnya</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Judul / Subjek Laporan *</label>
              <input type="text" id="rep-title" required placeholder="Ringkasan singkat permasalahan atau aspirasi" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Uraian Detail Laporan *</label>
              <textarea id="rep-desc" required rows="4" placeholder="Jelaskan kronologi, lokasi, atau detail usulan secara jelas..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"></textarea>
            </div>
            <div class="flex justify-end gap-2 pt-2">
              <button type="button" onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-sm font-medium">Batal</button>
              <button type="submit" class="px-5 py-2 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-bold text-sm">Kirim Laporan</button>
            </div>
          </form>
        `,
        footerHTML: ''
      });
    }

    function handleCreateReport(e) {
      e.preventDefault();
      const user = db.users.find(u => u.id === currentSession.userId);
      if (!user) return;

      const category = document.getElementById('rep-category').value;
      const title = document.getElementById('rep-title').value.trim();
      const description = document.getElementById('rep-desc').value.trim();
      const now = new Date().toISOString();

      const newReport = {
        id: generateId('REP'),
        ticketCode: 'RL-' + Math.floor(100000 + Math.random() * 900000),
        userId: user.id,
        reporterName: user.fullName,
        reporterRole: `${user.role} (${user.classOrUnit})`,
        reporterIdentity: user.identityNumber,
        title,
        category,
        description,
        currentStage: 'Adim',
        history: [
          {
            stage: 'Adim',
            note: 'Laporan diterima sistem dan masuk tahap Administrasi & Pencatatan Awal.',
            updatedBy: user.fullName,
            timestamp: now
          }
        ],
        createdAt: now
      };

      db.reports.push(newReport);
      saveDatabase();
      closeCustomModal();
      showToast(`Laporan berhasil dikirim dengan kode tiket ${newReport.ticketCode}.`, 'success');
      renderCurrentRoute();
    }

    function openProcessReportModal(reportId) {
      const rep = db.reports.find(r => r.id === reportId);
      if (!rep) return;

      openCustomModal({
        title: `Kelola Laporan (${rep.ticketCode})`,
        maxWidth: 'max-w-xl',
        bodyHTML: `
          <form onsubmit="handleAdminUpdateReport(event, '${rep.id}')" class="space-y-4">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Judul Laporan (Dapat Diedit Admin)</label>
              <input type="text" id="edit-rep-title" required value="${escapeHTML(rep.title)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Isi Laporan (Dapat Diedit Admin)</label>
              <textarea id="edit-rep-desc" required rows="3" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm">${escapeHTML(rep.description)}</textarea>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Pindahkan Tahap Resoltatif Line *</label>
              <select id="edit-rep-stage" class="w-full px-3 py-2.5 rounded-xl border border-navy-300 bg-navy-50/40 font-semibold text-sm text-navy-900">
                ${RESOLTATIF_STAGES.map(st => `
                  <option value="${st.key}" ${rep.currentStage === st.key ? 'selected' : ''}>${st.label} — ${st.fullTitle}</option>
                `).join('')}
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Catatan Tindak Lanjut / Evaluasi Admin *</label>
              <textarea id="edit-rep-note" required rows="3" placeholder="Tuliskan hasil verifikasi, rancangan solusi, progres implementasi, atau catatan reflektif..." class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm"></textarea>
            </div>
            <div class="flex justify-end gap-2 pt-2">
              <button type="button" onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-sm">Batal</button>
              <button type="submit" class="px-5 py-2 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-bold text-sm">Simpan Perubahan & Tahap</button>
            </div>
          </form>
        `,
        footerHTML: ''
      });
    }

    function handleAdminUpdateReport(e, reportId) {
      e.preventDefault();
      const rep = db.reports.find(r => r.id === reportId);
      if (!rep) return;

      const newTitle = document.getElementById('edit-rep-title').value.trim();
      const newDesc = document.getElementById('edit-rep-desc').value.trim();
      const newStage = document.getElementById('edit-rep-stage').value;
      const note = document.getElementById('edit-rep-note').value.trim();

      rep.title = newTitle;
      rep.description = newDesc;
      rep.currentStage = newStage;
      rep.history.push({
        stage: newStage,
        note,
        updatedBy: db.adminAccount ? db.adminAccount.fullName : 'Administrator',
        timestamp: new Date().toISOString()
      });

      saveDatabase();
      closeCustomModal();
      showToast(`Laporan ${rep.ticketCode} diperbarui ke tahap ${newStage}.`, 'success');
      renderCurrentRoute();
    }

    function deleteReport(reportId) {
      confirmAction({
        title: 'Hapus Laporan',
        message: 'Apakah Anda yakin ingin menghapus laporan ini secara permanen?',
        confirmText: 'Hapus Laporan',
        onConfirm: () => {
          db.reports = db.reports.filter(r => r.id !== reportId);
          saveDatabase();
          showToast('Laporan telah dihapus.', 'info');
          renderCurrentRoute();
        }
      });
    }

    // =========================================================================
    // 8. MENU 2: PEMBUATAN SURAT ONLINE
    // =========================================================================
    function extractTemplateVariables(templateText) {
      const regex = /\{\{\s*([a-zA-Z0-9_]+)\s*\}\}/g;
      const vars = new Set();
      let match;
      while ((match = regex.exec(templateText)) !== null) {
        vars.add(match[1]);
      }
      return Array.from(vars);
    }

    function renderSuratPage() {
      const isAdmin = currentSession && currentSession.role === 'admin';
      const isUser = currentSession && currentSession.role === 'user';

      const myRequests = isUser
        ? db.letterRequests.filter(req => req.userId === currentSession.userId).sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))
        : isAdmin
        ? [...db.letterRequests].sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))
        : [];

      return `
        <!-- Header Surat Online -->
        <div class="bg-white rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm mb-6">
          <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div>
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-gold-100 text-navy-900 text-xs font-bold mb-2">
                <i class="fa-solid fa-file-signature text-gold-600"></i> Administrasi Persuratan Digital
              </div>
              <h1 class="text-2xl sm:text-3xl font-extrabold text-navy-900">Pembuatan Surat Online</h1>
              <p class="text-xs sm:text-sm text-slate-500 mt-1">
                Pilih format surat resmi yang disediakan sekolah, isi data secara otomatis, tinjau hasil surat, dan cetak dokumen resmi.
              </p>
            </div>
            ${isAdmin ? `
              <div class="flex flex-wrap gap-2">
                <button onclick="openLetterTemplateModal()" class="px-4 py-2.5 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-bold text-xs sm:text-sm shadow transition flex items-center gap-2">
                  <i class="fa-solid fa-plus"></i> Tambah Format Surat
                </button>
                <button onclick="openLetterheadModal()" class="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-xs sm:text-sm transition flex items-center gap-2">
                  <i class="fa-solid fa-heading"></i> Edit Kop Surat
                </button>
              </div>
            ` : ''}
          </div>
        </div>

        <!-- Daftar Format Surat Tersedia -->
        <div class="mb-8">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-lg font-bold text-navy-900 flex items-center gap-2">
              <i class="fa-solid fa-layer-group text-gold-500"></i> Format / Template Surat Tersedia (${db.letterTemplates.length})
            </h2>
          </div>

          ${db.letterTemplates.length === 0 ? `
            <div class="bg-white rounded-2xl border border-dashed border-slate-300 p-10 text-center">
              <div class="w-14 h-14 rounded-2xl bg-slate-100 text-slate-400 flex items-center justify-center text-2xl mx-auto mb-3">
                <i class="fa-regular fa-file-lines"></i>
              </div>
              <h3 class="font-bold text-slate-700">Belum Ada Format Surat yang Disediakan Admin</h3>
              <p class="text-xs sm:text-sm text-slate-500 mt-1 max-w-md mx-auto">
                Administrator belum menambahkan template/format surat online. Setelah Admin menambahkan format surat, pengguna dapat langsung mengisi dan mengajukan surat di sini.
              </p>
              ${isAdmin ? `
                <button onclick="openLetterTemplateModal()" class="mt-4 px-5 py-2.5 rounded-xl bg-navy-900 text-gold-400 text-xs font-bold hover:bg-navy-800 transition">
                  + Buat Format Surat Pertama
                </button>
              ` : ''}
            </div>
          ` : `
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
              ${db.letterTemplates.map(tpl => {
                const vars = extractTemplateVariables(tpl.bodyTemplate);
                return `
                  <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm hover:shadow-md transition flex flex-col justify-between">
                    <div>
                      <div class="flex items-start justify-between gap-2 mb-3">
                        <span class="px-2.5 py-1 rounded-lg text-[11px] font-bold bg-navy-50 text-navy-800 border border-navy-100">
                          Kode: ${escapeHTML(tpl.codePrefix || 'SRT')}
                        </span>
                        <span class="px-2 py-0.5 rounded-md text-[10px] font-semibold ${tpl.autoApprove ? 'bg-emerald-50 text-emerald-700 border border-emerald-200' : 'bg-amber-50 text-amber-700 border border-amber-200'}">
                          ${tpl.autoApprove ? 'Langsung Cetak' : 'Perlu Verifikasi Admin'}
                        </span>
                      </div>
                      <h3 class="font-bold text-base text-navy-900 mb-1.5">${escapeHTML(tpl.title)}</h3>
                      <p class="text-xs text-slate-500 leading-relaxed mb-3">${escapeHTML(tpl.description || 'Format surat resmi SMAN 8 Semarang.')}</p>
                      <div class="flex flex-wrap gap-1 mb-4">
                        ${vars.map(v => `<span class="text-[10px] font-mono bg-slate-100 text-slate-600 px-2 py-0.5 rounded">${escapeHTML(v)}</span>`).join('')}
                      </div>
                    </div>
                    <div class="pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                      ${isUser ? `
                        <button onclick="openFillLetterModal('${tpl.id}')" class="w-full py-2.5 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-bold text-xs transition flex items-center justify-center gap-1.5">
                          <i class="fa-solid fa-pen-nib"></i> Buat Surat Ini
                        </button>
                      ` : isAdmin ? `
                        <button onclick="openLetterTemplateModal('${tpl.id}')" class="flex-1 py-2 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 font-semibold text-xs transition">
                          <i class="fa-solid fa-pen"></i> Edit Format
                        </button>
                        <button onclick="deleteLetterTemplate('${tpl.id}')" class="px-3 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs transition">
                          <i class="fa-solid fa-trash"></i>
                        </button>
                      ` : `
                        <button onclick="openAuthModal('login_user')" class="w-full py-2.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-950 font-bold text-xs transition">
                          Masuk / Daftar untuk Membuat Surat
                        </button>
                      `}
                    </div>
                  </div>
                `;
              }).join('')}
            </div>
          `}
        </div>

        <!-- Riwayat Pengajuan Surat -->
        ${currentSession ? `
          <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm">
            <h2 class="text-lg font-bold text-navy-900 flex items-center gap-2 mb-4">
              <i class="fa-solid fa-clock-rotate-left text-gold-500"></i>
              ${isAdmin ? 'Semua Pengajuan Surat Pengguna' : 'Riwayat Surat Saya'} (${myRequests.length})
            </h2>
            ${myRequests.length === 0 ? `
              <p class="text-sm text-slate-500 text-center py-6">Belum ada riwayat pengajuan surat.</p>
            ` : `
              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-sm">
                  <thead>
                    <tr class="border-b border-slate-200 text-xs uppercase text-slate-500 bg-slate-50">
                      <th class="py-3 px-4 rounded-tl-xl">Nomor Surat</th>
                      <th class="py-3 px-4">Jenis Surat</th>
                      ${isAdmin ? '<th class="py-3 px-4">Pemohon</th>' : ''}
                      <th class="py-3 px-4">Tanggal</th>
                      <th class="py-3 px-4">Status</th>
                      <th class="py-3 px-4 text-right rounded-tr-xl">Aksi</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    ${myRequests.map(req => {
                      const statusBadge = req.status === 'Disetujui'
                        ? 'bg-emerald-100 text-emerald-800 border-emerald-200'
                        : req.status === 'Ditolak'
                        ? 'bg-rose-100 text-rose-800 border-rose-200'
                        : 'bg-amber-100 text-amber-800 border-amber-200';
                      return `
                        <tr class="hover:bg-slate-50/80">
                          <td class="py-3 px-4 font-mono text-xs font-bold text-slate-700">${escapeHTML(req.requestNumber)}</td>
                          <td class="py-3 px-4 font-semibold text-navy-900">${escapeHTML(req.templateTitle)}</td>
                          ${isAdmin ? `<td class="py-3 px-4 text-xs text-slate-600">${escapeHTML(req.userName)}<br><span class="text-slate-400">${escapeHTML(req.userIdentity)}</span></td>` : ''}
                          <td class="py-3 px-4 text-xs text-slate-500">${formatDate(req.createdAt)}</td>
                          <td class="py-3 px-4">
                            <span class="px-2.5 py-1 rounded-lg text-xs font-bold border ${statusBadge}">${escapeHTML(req.status)}</span>
                            ${req.adminNote ? `<p class="text-[11px] text-slate-500 mt-1">Catatan: ${escapeHTML(req.adminNote)}</p>` : ''}
                          </td>
                          <td class="py-3 px-4 text-right">
                            <div class="inline-flex items-center gap-1.5">
                              ${(req.status === 'Disetujui' || isAdmin) ? `
                                <button onclick="previewAndPrintLetter('${req.id}')" class="px-3 py-1.5 rounded-lg bg-navy-900 hover:bg-navy-800 text-gold-400 text-xs font-bold transition">
                                  <i class="fa-solid fa-print mr-1"></i> Cetak
                                </button>
                              ` : ''}
                              ${isAdmin ? `
                                <button onclick="openReviewLetterModal('${req.id}')" class="px-3 py-1.5 rounded-lg bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 text-xs font-semibold transition">
                                  Tinjau / Edit
                                </button>
                                <button onclick="deleteLetterRequest('${req.id}')" class="px-2.5 py-1.5 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs">
                                  <i class="fa-solid fa-trash"></i>
                                </button>
                              ` : ''}
                            </div>
                          </td>
                        </tr>
                      `;
                    }).join('')}
                  </tbody>
                </table>
              </div>
            `}
          </div>
        ` : ''}
      `;
    }

    function openFillLetterModal(templateId) {
      const tpl = db.letterTemplates.find(t => t.id === templateId);
      const user = db.users.find(u => u.id === currentSession?.userId);
      if (!tpl || !user) return;

      const vars = extractTemplateVariables(tpl.bodyTemplate);
      // Pemetaan nilai default cerdas dari profil user yang sedang login
      const defaultMap = {
        nama: user.fullName,
        nama_lengkap: user.fullName,
        nis: user.identityNumber,
        nip: user.identityNumber,
        identitas: user.identityNumber,
        kelas: user.classOrUnit,
        unit: user.classOrUnit,
        peran: user.role,
        tanggal: new Date().toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' })
      };

      openCustomModal({
        title: `Formulir: ${tpl.title}`,
        maxWidth: 'max-w-2xl',
        bodyHTML: `
          <form onsubmit="handleSubmitLetterRequest(event, '${tpl.id}')" class="space-y-4">
            <div class="bg-navy-50 border border-navy-100 rounded-xl p-3 text-xs text-navy-800">
              Lengkapi data variabel di bawah ini. Sistem akan menyusun surat resmi menggunakan Kop Surat SMAN 8 Semarang.
            </div>
            ${vars.length === 0 ? `
              <p class="text-xs text-slate-500">Template surat ini tidak memiliki variabel khusus. Klik ajukan untuk memproses surat.</p>
            ` : `
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                ${vars.map(v => {
                  const label = v.replace(/_/g, ' ').replace(/\b\w/g, l => l.toUpperCase());
                  const prefill = defaultMap[v.toLowerCase()] || '';
                  return `
                    <div>
                      <label class="block text-xs font-semibold text-slate-700 mb-1">${escapeHTML(label)} *</label>
                      <input type="text" data-var-name="${escapeHTML(v)}" required value="${escapeHTML(prefill)}" placeholder="Isi ${escapeHTML(label)}" class="letter-var-input w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-navy-600" />
                    </div>
                  `;
                }).join('')}
              </div>
            `}
            <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
              <button type="button" onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-sm font-medium">Batal</button>
              <button type="submit" class="px-5 py-2.5 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-bold text-sm shadow">
                ${tpl.autoApprove ? 'Buat & Terbitkan Surat' : 'Ajukan Permohonan Surat'}
              </button>
            </div>
          </form>
        `,
        footerHTML: ''
      });
    }

    function handleSubmitLetterRequest(e, templateId) {
      e.preventDefault();
      const tpl = db.letterTemplates.find(t => t.id === templateId);
      const user = db.users.find(u => u.id === currentSession?.userId);
      if (!tpl || !user) return;

      const formData = {};
      let rendered = tpl.bodyTemplate;
      document.querySelectorAll('.letter-var-input').forEach(inp => {
        const key = inp.getAttribute('data-var-name');
        const val = inp.value.trim();
        formData[key] = val;
        const pattern = new RegExp(`\\{\\{\\s*${key}\\s*\\}\\}`, 'g');
        rendered = rendered.replace(pattern, val);
      });

      const seq = String(db.letterRequests.length + 1).padStart(3, '0');
      const year = new Date().getFullYear();
      const requestNumber = `${seq}/${tpl.codePrefix || 'SMAN8'}/${year}`;

      const newReq = {
        id: generateId('REQ'),
        requestNumber,
        templateId: tpl.id,
        templateTitle: tpl.title,
        userId: user.id,
        userName: user.fullName,
        userIdentity: user.identityNumber,
        userRole: user.role,
        formData,
        renderedContent: rendered,
        status: tpl.autoApprove ? 'Disetujui' : 'Menunggu Verifikasi',
        adminNote: tpl.autoApprove ? 'Diterbitkan otomatis oleh sistem.' : '',
        createdAt: new Date().toISOString(),
        updatedAt: new Date().toISOString()
      };

      db.letterRequests.push(newReq);
      saveDatabase();
      closeCustomModal();
      showToast(
        tpl.autoApprove
          ? `Surat ${requestNumber} berhasil diterbitkan dan siap dicetak!`
          : `Pengajuan surat ${requestNumber} berhasil dikirim untuk diverifikasi Admin.`,
        'success'
      );
      renderCurrentRoute();
      if (tpl.autoApprove) {
        previewAndPrintLetter(newReq.id);
      }
    }

    function previewAndPrintLetter(requestId) {
      const req = db.letterRequests.find(r => r.id === requestId);
      if (!req) return;
      const p = db.schoolProfile;

      const printArea = document.getElementById('print-area');
      printArea.innerHTML = `
        <!-- Kop Surat Resmi -->
        <div class="border-b-4 border-double border-black pb-4 mb-6 text-center">
          <p class="text-sm font-bold uppercase tracking-wide">${escapeHTML(p.letterheadHeader1 || 'PEMERINTAH PROVINSI JAWA TENGAH')}</p>
          <p class="text-sm font-bold uppercase tracking-wide">${escapeHTML(p.letterheadHeader2 || 'DINAS PENDIDIKAN DAN KEBUDAYAAN')}</p>
          <h1 class="text-xl font-extrabold uppercase tracking-wider mt-0.5">${escapeHTML(p.letterheadHeader3 || p.name || 'SMA NEGERI 8 SEMARANG')}</h1>
          <p class="text-xs mt-1">${escapeHTML(p.letterheadSub || p.address || '')}</p>
        </div>

        <!-- Judul & Nomor Surat -->
        <div class="text-center mb-6">
          <h2 class="text-base font-bold uppercase underline">${escapeHTML(req.templateTitle)}</h2>
          <p class="text-xs mt-1">Nomor: ${escapeHTML(req.requestNumber)}</p>
        </div>

        <!-- Isi Surat -->
        <div class="text-sm leading-relaxed whitespace-pre-line text-justify mb-10">${escapeHTML(req.renderedContent)}</div>

        <!-- Tanda Tangan Kepala Sekolah -->
        <div class="flex justify-end mt-12">
          <div class="w-64 text-left text-sm">
            <p>Semarang, ${new Date(req.updatedAt || req.createdAt).toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' })}</p>
            <p class="mb-16">Kepala Sekolah,</p>
            <p class="font-bold underline">${escapeHTML(p.principalName || '........................................')}</p>
            ${p.principalNip ? `<p class="text-xs">NIP. ${escapeHTML(p.principalNip)}</p>` : ''}
          </div>
        </div>
      `;

      const modal = document.getElementById('print-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    // =========================================================================
    // 9. ADMIN FULL CONTROL MODALS & DASHBOARD
    // =========================================================================
    function renderAdminDashboard() {
      const tabs = [
        { id: 'overview', label: 'Ringkasan', icon: 'fa-chart-pie' },
        { id: 'resoltatif', label: `Resoltatif Line (${db.reports.length})`, icon: 'fa-route' },
        { id: 'surat_templates', label: `Format Surat (${db.letterTemplates.length})`, icon: 'fa-file-code' },
        { id: 'surat_requests', label: `Pengajuan Surat (${db.letterRequests.length})`, icon: 'fa-envelope-open-text' },
        { id: 'school_info', label: `Info & Profil Sekolah`, icon: 'fa-school' },
        { id: 'users', label: `Akun Pengguna (${db.users.length})`, icon: 'fa-users-gear' },
        { id: 'settings', label: 'Akun Admin & Backup', icon: 'fa-shield-halved' }
      ];

      let contentHTML = '';

      if (activeAdminTab === 'overview') {
        contentHTML = `
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-6">
            <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
              <p class="text-xs font-semibold text-slate-400 uppercase">Total Pengguna Terdaftar</p>
              <p class="text-3xl font-extrabold text-navy-900 mt-1">${db.users.length}</p>
              <button onclick="setAdminTab('users')" class="text-xs text-navy-700 font-semibold mt-2 hover:underline">Kelola Pengguna &rarr;</button>
            </div>
            <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
              <p class="text-xs font-semibold text-slate-400 uppercase">Laporan Resoltatif Line</p>
              <p class="text-3xl font-extrabold text-amber-600 mt-1">${db.reports.length}</p>
              <button onclick="setAdminTab('resoltatif')" class="text-xs text-navy-700 font-semibold mt-2 hover:underline">Proses 5 Tahap &rarr;</button>
            </div>
            <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
              <p class="text-xs font-semibold text-slate-400 uppercase">Format & Pengajuan Surat</p>
              <p class="text-3xl font-extrabold text-emerald-600 mt-1">${db.letterTemplates.length} <span class="text-sm font-normal text-slate-400">/ ${db.letterRequests.length}</span></p>
              <button onclick="setAdminTab('surat_templates')" class="text-xs text-navy-700 font-semibold mt-2 hover:underline">Atur Surat &rarr;</button>
            </div>
            <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
              <p class="text-xs font-semibold text-slate-400 uppercase">Informasi Sekolah</p>
              <p class="text-3xl font-extrabold text-blue-600 mt-1">${db.schoolInfos.length}</p>
              <button onclick="setAdminTab('school_info')" class="text-xs text-navy-700 font-semibold mt-2 hover:underline">Edit Konten &rarr;</button>
            </div>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">
            <h3 class="font-bold text-navy-900 text-base mb-3">Aksi Cepat Administrator</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
              <button onclick="openSchoolProfileModal()" class="p-4 rounded-xl border border-slate-200 hover:border-navy-600 hover:bg-navy-50/40 text-left transition">
                <i class="fa-solid fa-building-columns text-navy-800 text-lg mb-2"></i>
                <p class="font-bold text-sm text-navy-900">Edit Identitas & Visi Misi</p>
                <p class="text-xs text-slate-500 mt-0.5">Ubah profil & kop surat resmi sekolah</p>
              </button>
              <button onclick="openSchoolInfoFormModal()" class="p-4 rounded-xl border border-slate-200 hover:border-navy-600 hover:bg-navy-50/40 text-left transition">
                <i class="fa-solid fa-bullhorn text-gold-600 text-lg mb-2"></i>
                <p class="font-bold text-sm text-navy-900">Publikasi Info Sekolah</p>
                <p class="text-xs text-slate-500 mt-0.5">Tambah berita, pengumuman, atau agenda</p>
              </button>
              <button onclick="openLetterTemplateModal()" class="p-4 rounded-xl border border-slate-200 hover:border-navy-600 hover:bg-navy-50/40 text-left transition">
                <i class="fa-solid fa-file-circle-plus text-emerald-600 text-lg mb-2"></i>
                <p class="font-bold text-sm text-navy-900">Tambah Format Surat</p>
                <p class="text-xs text-slate-500 mt-0.5">Buat template surat variabel dinamis</p>
              </button>
              <button onclick="setAdminTab('settings')" class="p-4 rounded-xl border border-slate-200 hover:border-navy-600 hover:bg-navy-50/40 text-left transition">
                <i class="fa-solid fa-database text-indigo-600 text-lg mb-2"></i>
                <p class="font-bold text-sm text-navy-900">Backup / Restore Data</p>
                <p class="text-xs text-slate-500 mt-0.5">Ekspor atau impor database JSON</p>
              </button>
            </div>
          </div>
        `;
      } else if (activeAdminTab === 'resoltatif') {
        contentHTML = `
          <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">
            <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
              <div>
                <h3 class="font-bold text-lg text-navy-900">Manajemen Laporan Resoltatif Line</h3>
                <p class="text-xs text-slate-500">Proses laporan melalui 5 tahap: Adim &rarr; Acces &rarr; Desain &rarr; Implemen &rarr; Reflektif</p>
              </div>
            </div>
            ${db.reports.length === 0 ? `<p class="text-sm text-slate-500 py-8 text-center">Belum ada laporan masuk.</p>` : `
              <div class="space-y-3">
                ${[...db.reports].reverse().map(rep => renderReportCard(rep, true)).join('')}
              </div>
            `}
          </div>
        `;
      } else if (activeAdminTab === 'surat_templates') {
        contentHTML = `
          <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">
            <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
              <div>
                <h3 class="font-bold text-lg text-navy-900">Manajemen Format / Template Surat Online</h3>
                <p class="text-xs text-slate-500">Gunakan sintaks <code class="bg-slate-100 px-1.5 py-0.5 rounded font-mono text-navy-800">{{nama_variabel}}</code> di dalam isi surat untuk membuat kolom isian otomatis bagi pengguna.</p>
              </div>
              <div class="flex gap-2">
                <button onclick="openLetterheadModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 hover:bg-slate-50 text-xs font-bold">
                  <i class="fa-solid fa-heading mr-1"></i> Edit Kop Surat
                </button>
                <button onclick="openLetterTemplateModal()" class="px-4 py-2 rounded-xl bg-navy-900 text-gold-400 hover:bg-navy-800 text-xs font-bold">
                  <i class="fa-solid fa-plus mr-1"></i> Tambah Format Surat
                </button>
              </div>
            </div>
            ${db.letterTemplates.length === 0 ? `
              <div class="text-center py-10 border border-dashed border-slate-300 rounded-xl">
                <p class="text-sm text-slate-500 mb-3">Belum ada format surat. Silakan buat format surat pertama Anda.</p>
                <button onclick="openLetterTemplateModal()" class="px-4 py-2 rounded-xl bg-navy-900 text-white text-xs font-bold">+ Tambah Format Surat</button>
              </div>
            ` : `
              <div class="space-y-3">
                ${db.letterTemplates.map(tpl => `
                  <div class="p-4 rounded-xl border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                      <div class="flex items-center gap-2">
                        <span class="font-mono text-xs font-bold bg-navy-50 text-navy-800 px-2 py-0.5 rounded">${escapeHTML(tpl.codePrefix)}</span>
                        <h4 class="font-bold text-navy-900">${escapeHTML(tpl.title)}</h4>
                      </div>
                      <p class="text-xs text-slate-500 mt-1">${escapeHTML(tpl.description)}</p>
                      <p class="text-[11px] text-slate-400 mt-1">Variabel: ${extractTemplateVariables(tpl.bodyTemplate).map(v => `{{${v}}}`).join(', ') || 'Tidak ada'}</p>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                      <button onclick="openLetterTemplateModal('${tpl.id}')" class="px-3 py-1.5 rounded-lg bg-amber-50 text-amber-800 border border-amber-200 text-xs font-bold hover:bg-amber-100">
                        <i class="fa-solid fa-pen mr-1"></i> Edit
                      </button>
                      <button onclick="deleteLetterTemplate('${tpl.id}')" class="px-3 py-1.5 rounded-lg bg-rose-50 text-rose-700 border border-rose-200 text-xs font-bold hover:bg-rose-100">
                        <i class="fa-solid fa-trash"></i>
                      </button>
                    </div>
                  </div>
                `).join('')}
              </div>
            `}
          </div>
        `;
      } else if (activeAdminTab === 'surat_requests') {
        contentHTML = `
          <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">
            <h3 class="font-bold text-lg text-navy-900 mb-4">Daftar Pengajuan Surat Pengguna (${db.letterRequests.length})</h3>
            ${db.letterRequests.length === 0 ? `<p class="text-sm text-slate-500 py-8 text-center">Belum ada pengajuan surat dari pengguna.</p>` : `
              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-sm">
                  <thead>
                    <tr class="border-b border-slate-200 text-xs uppercase text-slate-500 bg-slate-50">
                      <th class="py-3 px-3">No. Surat</th>
                      <th class="py-3 px-3">Jenis Surat</th>
                      <th class="py-3 px-3">Pemohon</th>
                      <th class="py-3 px-3">Status</th>
                      <th class="py-3 px-3 text-right">Aksi</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    ${[...db.letterRequests].reverse().map(req => `
                      <tr>
                        <td class="py-3 px-3 font-mono text-xs font-bold">${escapeHTML(req.requestNumber)}</td>
                        <td class="py-3 px-3 font-semibold">${escapeHTML(req.templateTitle)}</td>
                        <td class="py-3 px-3 text-xs">${escapeHTML(req.userName)} (${escapeHTML(req.userIdentity)})</td>
                        <td class="py-3 px-3 text-xs font-bold">${escapeHTML(req.status)}</td>
                        <td class="py-3 px-3 text-right space-x-1">
                          <button onclick="openReviewLetterModal('${req.id}')" class="px-3 py-1.5 rounded-lg bg-amber-100 text-amber-900 text-xs font-bold">Edit / Setujui</button>
                          <button onclick="previewAndPrintLetter('${req.id}')" class="px-3 py-1.5 rounded-lg bg-navy-900 text-gold-400 text-xs font-bold">Cetak</button>
                          <button onclick="deleteLetterRequest('${req.id}')" class="px-2.5 py-1.5 rounded-lg bg-rose-100 text-rose-700 text-xs"><i class="fa-solid fa-trash"></i></button>
                        </td>
                      </tr>
                    `).join('')}
                  </tbody>
                </table>
              </div>
            `}
          </div>
        `;
      } else if (activeAdminTab === 'school_info') {
        contentHTML = `
          <div class="space-y-6">
            <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-wrap items-center justify-between gap-4">
              <div>
                <h3 class="font-bold text-lg text-navy-900">Profil, Identitas, Visi & Misi Sekolah</h3>
                <p class="text-xs text-slate-500">Atur nama sekolah, alamat, kontak, kepala sekolah, visi, misi, dan kop surat.</p>
              </div>
              <button onclick="openSchoolProfileModal()" class="px-4 py-2.5 rounded-xl bg-navy-900 text-gold-400 text-xs font-bold">
                <i class="fa-solid fa-pen-to-square mr-1"></i> Edit Profil & Identitas Sekolah
              </button>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">
              <div class="flex flex-wrap items-center justify-between gap-4 mb-4">
                <div>
                  <h3 class="font-bold text-lg text-navy-900">Konten Pengumuman & Agenda Sekolah (${db.schoolInfos.length})</h3>
                  <p class="text-xs text-slate-500">Tambah, edit, atau hapus berita dan pengumuman yang tampil di halaman utama.</p>
                </div>
                <button onclick="openSchoolInfoFormModal()" class="px-4 py-2.5 rounded-xl bg-gold-500 text-navy-950 text-xs font-bold">
                  <i class="fa-solid fa-plus mr-1"></i> Tambah Informasi Baru
                </button>
              </div>
              ${db.schoolInfos.length === 0 ? `<p class="text-sm text-slate-500 py-6 text-center">Belum ada informasi sekolah yang ditambahkan.</p>` : `
                <div class="space-y-3">
                  ${db.schoolInfos.map(info => `
                    <div class="p-4 rounded-xl border border-slate-200 flex items-center justify-between gap-3">
                      <div>
                        <span class="text-[11px] font-bold bg-navy-50 text-navy-800 px-2 py-0.5 rounded">${escapeHTML(info.category)}</span>
                        <h4 class="font-bold text-navy-900 mt-1">${escapeHTML(info.title)}</h4>
                        <p class="text-xs text-slate-500 line-clamp-1">${escapeHTML(info.content)}</p>
                      </div>
                      <div class="flex gap-2 shrink-0">
                        <button onclick="openSchoolInfoFormModal('${info.id}')" class="px-3 py-1.5 rounded-lg bg-amber-50 text-amber-800 border border-amber-200 text-xs font-bold">Edit</button>
                        <button onclick="deleteSchoolInfo('${info.id}')" class="px-3 py-1.5 rounded-lg bg-rose-50 text-rose-700 border border-rose-200 text-xs font-bold">Hapus</button>
                      </div>
                    </div>
                  `).join('')}
                </div>
              `}
            </div>
          </div>
        `;
      } else if (activeAdminTab === 'users') {
        contentHTML = `
          <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">
            <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
              <div>
                <h3 class="font-bold text-lg text-navy-900">Manajemen Akun Pengguna (${db.users.length})</h3>
                <p class="text-xs text-slate-500">Admin dapat mengedit profil, peran, mereset password, atau menghapus akun pengguna.</p>
              </div>
              <button onclick="openAdminAddUserModal()" class="px-4 py-2 rounded-xl bg-navy-900 text-gold-400 text-xs font-bold">
                <i class="fa-solid fa-user-plus mr-1"></i> Tambah Pengguna Manual
              </button>
            </div>
            ${db.users.length === 0 ? `<p class="text-sm text-slate-500 py-8 text-center">Belum ada pengguna yang mendaftarkan akun.</p>` : `
              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-sm">
                  <thead>
                    <tr class="border-b border-slate-200 text-xs uppercase text-slate-500 bg-slate-50">
                      <th class="py-3 px-3">Nama Lengkap</th>
                      <th class="py-3 px-3">NIS / NIP</th>
                      <th class="py-3 px-3">Peran & Kelas/Unit</th>
                      <th class="py-3 px-3">Username</th>
                      <th class="py-3 px-3 text-right">Aksi Admin</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    ${db.users.map(u => `
                      <tr>
                        <td class="py-3 px-3 font-bold text-navy-900">${escapeHTML(u.fullName)}</td>
                        <td class="py-3 px-3 font-mono text-xs">${escapeHTML(u.identityNumber)}</td>
                        <td class="py-3 px-3 text-xs">${escapeHTML(u.role)} — ${escapeHTML(u.classOrUnit)}</td>
                        <td class="py-3 px-3 text-xs font-semibold text-slate-600">${escapeHTML(u.username)}</td>
                        <td class="py-3 px-3 text-right space-x-1">
                          <button onclick="openEditUserModal('${u.id}')" class="px-3 py-1.5 rounded-lg bg-amber-50 text-amber-800 border border-amber-200 text-xs font-bold">Edit / Reset Pass</button>
                          <button onclick="deleteUserAccount('${u.id}')" class="px-2.5 py-1.5 rounded-lg bg-rose-50 text-rose-700 border border-rose-200 text-xs"><i class="fa-solid fa-trash"></i></button>
                        </td>
                      </tr>
                    `).join('')}
                  </tbody>
                </table>
              </div>
            `}
          </div>
        `;
      } else if (activeAdminTab === 'settings') {
        const adm = db.adminAccount;
        contentHTML = `
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <!-- Pengaturan Akun Admin -->
            <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">
              <h3 class="font-bold text-lg text-navy-900 mb-1">Pengaturan Kredensial Administrator</h3>
              <p class="text-xs text-slate-500 mb-4">Ubah nama, username, password, maupun Master Recovery Key akun admin.</p>
              <form onsubmit="handleUpdateAdminCredentials(event)" class="space-y-3.5">
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Lengkap Admin</label>
                  <input type="text" id="adm-set-name" required value="${escapeHTML(adm?.fullName || '')}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Username Admin</label>
                  <input type="text" id="adm-set-user" required value="${escapeHTML(adm?.username || '')}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Password Admin</label>
                  <input type="text" id="adm-set-pass" required value="${escapeHTML(adm?.password || '')}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-mono" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Master Recovery Key (Untuk Lupa Password)</label>
                  <input type="text" id="adm-set-key" required value="${escapeHTML(adm?.recoveryKey || '')}" class="w-full px-3 py-2 rounded-xl border border-amber-400 bg-amber-50/40 text-sm font-mono" />
                </div>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-navy-900 hover:bg-navy-800 text-gold-400 font-bold text-sm transition">
                  Simpan Pengaturan Akun Admin
                </button>
              </form>
            </div>

            <!-- Backup, Restore & Reset Sistem -->
            <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col justify-between space-y-6">
              <div>
                <h3 class="font-bold text-lg text-navy-900 mb-1">Backup & Pemulihan Database (JSON)</h3>
                <p class="text-xs text-slate-500 mb-4">Ekspor seluruh data aplikasi ke file JSON agar aman, atau pulihkan dari file backup sebelumnya.</p>
                <div class="space-y-3">
                  <button onclick="exportDatabaseJSON()" class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm flex items-center justify-center gap-2 transition">
                    <i class="fa-solid fa-download"></i> Unduh Backup Database (.json)
                  </button>
                  <div class="border border-dashed border-slate-300 rounded-xl p-4">
                    <label class="block text-xs font-semibold text-slate-700 mb-2">Impor / Restore dari File JSON:</label>
                    <input type="file" accept=".json" onchange="importDatabaseJSON(event)" class="text-xs text-slate-600 file:mr-3 file:py-2 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-navy-50 file:text-navy-800 hover:file:bg-navy-100" />
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-rose-100">
                <h4 class="text-xs font-bold uppercase text-rose-600 mb-1">Zona Berbahaya</h4>
                <p class="text-xs text-slate-500 mb-3">Mengosongkan seluruh data dan mengembalikan aplikasi ke kondisi awal yang bersih.</p>
                <button onclick="factoryResetDatabase()" class="px-4 py-2 rounded-xl bg-rose-50 hover:bg-rose-600 text-rose-700 hover:text-white border border-rose-200 text-xs font-bold transition">
                  <i class="fa-solid fa-triangle-exclamation mr-1"></i> Reset Total Aplikasi ke Awal (Bersih)
                </button>
              </div>
            </div>
          </div>
        `;
      }

      return `
        <div class="bg-navy-900 text-white rounded-3xl p-6 sm:p-8 shadow-lg mb-6">
          <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-gold-400">Administrator Control Center</span>
              <h1 class="text-2xl sm:text-3xl font-extrabold mt-1">Dashboard Kendali Penuh SMAN 8 Semarang</h1>
              <p class="text-xs sm:text-sm text-navy-200 mt-1">Kelola dan edit seluruh aspek sistem: Resoltatif Line, Format Surat, Pengajuan Surat, Informasi Sekolah, serta Akun Pengguna.</p>
            </div>
          </div>
          <!-- Admin Sub-navigation Tabs -->
          <div class="flex flex-wrap gap-2 mt-6 pt-5 border-t border-navy-800">
            ${tabs.map(t => `
              <button onclick="setAdminTab('${t.id}')" class="px-3.5 py-2 rounded-xl text-xs font-bold transition flex items-center gap-2 ${activeAdminTab === t.id ? 'bg-gold-500 text-navy-950 shadow' : 'bg-navy-800 text-navy-200 hover:bg-navy-700 hover:text-white'}">
                <i class="fa-solid ${t.icon}"></i> ${t.label}
              </button>
            `).join('')}
          </div>
        </div>
        ${contentHTML}
      `;
    }

    function setAdminTab(tab) {
      activeAdminTab = tab;
      renderCurrentRoute();
    }

    // =========================================================================
    // 10. ADMIN CRUD HANDLERS (SCHOOL PROFILE, INFO, LETTER TEMPLATES, USERS)
    // =========================================================================
    function openSchoolProfileModal() {
      const p = db.schoolProfile;
      openCustomModal({
        title: 'Edit Profil, Identitas & Visi Misi Sekolah',
        maxWidth: 'max-w-2xl',
        bodyHTML: `
          <form onsubmit="handleSaveSchoolProfile(event)" class="space-y-3.5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Sekolah *</label>
                <input type="text" id="sp-name" required value="${escapeHTML(p.name)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Tagline / Slogan</label>
                <input type="text" id="sp-tagline" value="${escapeHTML(p.tagline)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Kepala Sekolah</label>
                <input type="text" id="sp-principal" value="${escapeHTML(p.principalName)}" placeholder="Nama lengkap & gelar" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">NIP Kepala Sekolah</label>
                <input type="text" id="sp-nip" value="${escapeHTML(p.principalNip)}" placeholder="NIP" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Alamat Lengkap Sekolah</label>
              <input type="text" id="sp-address" value="${escapeHTML(p.address)}" placeholder="Jl. Raya Tugurejo, Semarang..." class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Nomor Telepon</label>
                <input type="text" id="sp-phone" value="${escapeHTML(p.phone)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Email Resmi</label>
                <input type="email" id="sp-email" value="${escapeHTML(p.email)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Visi Sekolah</label>
              <textarea id="sp-vision" rows="2" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm">${escapeHTML(p.vision)}</textarea>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Misi Sekolah</label>
              <textarea id="sp-mission" rows="3" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm">${escapeHTML(p.mission)}</textarea>
            </div>
            <div class="flex justify-end gap-2 pt-2">
              <button type="button" onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-sm">Batal</button>
              <button type="submit" class="px-5 py-2 rounded-xl bg-navy-900 text-gold-400 font-bold text-sm">Simpan Profil Sekolah</button>
            </div>
          </form>
        `,
        footerHTML: ''
      });
    }

    function handleSaveSchoolProfile(e) {
      e.preventDefault();
      db.schoolProfile.name = document.getElementById('sp-name').value.trim();
      db.schoolProfile.tagline = document.getElementById('sp-tagline').value.trim();
      db.schoolProfile.principalName = document.getElementById('sp-principal').value.trim();
      db.schoolProfile.principalNip = document.getElementById('sp-nip').value.trim();
      db.schoolProfile.address = document.getElementById('sp-address').value.trim();
      db.schoolProfile.phone = document.getElementById('sp-phone').value.trim();
      db.schoolProfile.email = document.getElementById('sp-email').value.trim();
      db.schoolProfile.vision = document.getElementById('sp-vision').value.trim();
      db.schoolProfile.mission = document.getElementById('sp-mission').value.trim();
      if (db.schoolProfile.address) {
        db.schoolProfile.letterheadSub = `${db.schoolProfile.address} ${db.schoolProfile.phone ? '| Telp. ' + db.schoolProfile.phone : ''}`;
      }
      saveDatabase();
      closeCustomModal();
      showToast('Profil dan identitas sekolah berhasil diperbarui.', 'success');
      renderCurrentRoute();
    }

    function openLetterheadModal() {
      const p = db.schoolProfile;
      openCustomModal({
        title: 'Edit Kop Surat Resmi Sekolah',
        bodyHTML: `
          <form onsubmit="handleSaveLetterhead(event)" class="space-y-3.5">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Baris 1 (Instansi Pemda)</label>
              <input type="text" id="lh-1" value="${escapeHTML(p.letterheadHeader1)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Baris 2 (Dinas)</label>
              <input type="text" id="lh-2" value="${escapeHTML(p.letterheadHeader2)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Baris 3 (Nama Sekolah)</label>
              <input type="text" id="lh-3" value="${escapeHTML(p.letterheadHeader3)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-bold" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Baris 4 (Alamat, Telepon, Laman)</label>
              <input type="text" id="lh-sub" value="${escapeHTML(p.letterheadSub)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div class="flex justify-end gap-2 pt-2">
              <button type="button" onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-sm">Batal</button>
              <button type="submit" class="px-5 py-2 rounded-xl bg-navy-900 text-gold-400 font-bold text-sm">Simpan Kop Surat</button>
            </div>
          </form>
        `,
        footerHTML: ''
      });
    }

    function handleSaveLetterhead(e) {
      e.preventDefault();
      db.schoolProfile.letterheadHeader1 = document.getElementById('lh-1').value.trim();
      db.schoolProfile.letterheadHeader2 = document.getElementById('lh-2').value.trim();
      db.schoolProfile.letterheadHeader3 = document.getElementById('lh-3').value.trim();
      db.schoolProfile.letterheadSub = document.getElementById('lh-sub').value.trim();
      saveDatabase();
      closeCustomModal();
      showToast('Kop surat resmi berhasil diperbarui.', 'success');
    }

    function openSchoolInfoFormModal(infoId = null) {
      const existing = infoId ? db.schoolInfos.find(i => i.id === infoId) : null;
      const today = new Date().toISOString().split('T')[0];
      openCustomModal({
        title: existing ? 'Edit Informasi Sekolah' : 'Tambah Informasi / Pengumuman Sekolah',
        maxWidth: 'max-w-xl',
        bodyHTML: `
          <form onsubmit="handleSaveSchoolInfo(event, '${infoId || ''}')" class="space-y-3.5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Kategori *</label>
                <select id="si-category" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white">
                  ${['Pengumuman Resmi', 'Agenda Kegiatan', 'Informasi Akademik', 'Prestasi & Berita', 'Beasiswa & PPDB'].map(c => `
                    <option value="${c}" ${existing?.category === c ? 'selected' : ''}>${c}</option>
                  `).join('')}
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Tanggal *</label>
                <input type="date" id="si-date" required value="${escapeHTML(existing?.date || today)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Judul Informasi *</label>
              <input type="text" id="si-title" required value="${escapeHTML(existing?.title || '')}" placeholder="Judul pengumuman atau berita sekolah" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Isi Informasi / Pengumuman *</label>
              <textarea id="si-content" required rows="5" placeholder="Tulis rincian informasi sekolah di sini..." class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm">${escapeHTML(existing?.content || '')}</textarea>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Tautan / URL Lampiran (Opsional)</label>
              <input type="url" id="si-link" value="${escapeHTML(existing?.link || '')}" placeholder="https://..." class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div class="flex justify-end gap-2 pt-2">
              <button type="button" onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-sm">Batal</button>
              <button type="submit" class="px-5 py-2 rounded-xl bg-navy-900 text-gold-400 font-bold text-sm">Simpan & Publikasikan</button>
            </div>
          </form>
        `,
        footerHTML: ''
      });
    }

    function handleSaveSchoolInfo(e, infoId) {
      e.preventDefault();
      const category = document.getElementById('si-category').value;
      const date = document.getElementById('si-date').value;
      const title = document.getElementById('si-title').value.trim();
      const content = document.getElementById('si-content').value.trim();
      const link = document.getElementById('si-link').value.trim();

      if (infoId) {
        const idx = db.schoolInfos.findIndex(i => i.id === infoId);
        if (idx !== -1) {
          db.schoolInfos[idx] = {
            ...db.schoolInfos[idx],
            category,
            date,
            title,
            content,
            link,
            updatedAt: new Date().toISOString()
          };
        }
        showToast('Informasi sekolah berhasil diperbarui.', 'success');
      } else {
        db.schoolInfos.push({
          id: generateId('INF'),
          category,
          date,
          title,
          content,
          link,
          author: db.adminAccount?.fullName || 'Admin',
          updatedAt: new Date().toISOString()
        });
        showToast('Informasi sekolah berhasil dipublikasikan.', 'success');
      }

      saveDatabase();
      closeCustomModal();
      renderCurrentRoute();
    }

    function deleteSchoolInfo(infoId) {
      confirmAction({
        title: 'Hapus Informasi Sekolah',
        message: 'Informasi yang dihapus tidak dapat dikembalikan. Lanjutkan?',
        confirmText: 'Hapus',
        onConfirm: () => {
          db.schoolInfos = db.schoolInfos.filter(i => i.id !== infoId);
          saveDatabase();
          showToast('Informasi sekolah dihapus.', 'info');
          renderCurrentRoute();
        }
      });
    }

    // CRUD Format Surat oleh Admin
    function openLetterTemplateModal(tplId = null) {
      const existing = tplId ? db.letterTemplates.find(t => t.id === tplId) : null;
      openCustomModal({
        title: existing ? 'Edit Format / Template Surat' : 'Tambah Format / Template Surat Baru',
        maxWidth: 'max-w-2xl',
        bodyHTML: `
          <form onsubmit="handleSaveLetterTemplate(event, '${tplId || ''}')" class="space-y-3.5">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div class="sm:col-span-2">
                <label class="block text-xs font-semibold text-slate-700 mb-1">Nama / Judul Surat *</label>
                <input type="text" id="lt-title" required value="${escapeHTML(existing?.title || '')}" placeholder="Contoh: Surat Keterangan Siswa Aktif" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Kode Nomor Surat *</label>
                <input type="text" id="lt-prefix" required value="${escapeHTML(existing?.codePrefix || '421.3/SMAN8')}" placeholder="421.3/SMAN8" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-mono" />
              </div>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Deskripsi Singkat Layanan Surat</label>
              <input type="text" id="lt-desc" value="${escapeHTML(existing?.description || '')}" placeholder="Keterangan kegunaan surat ini bagi siswa/guru" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <div class="flex items-center justify-between mb-1">
                <label class="block text-xs font-semibold text-slate-700">Isi Template Surat (Gunakan variabel {{nama}}, {{nis}}, {{kelas}}, {{keperluan}}, dll.) *</label>
              </div>
              <textarea id="lt-body" required rows="7" placeholder="Yang bertanda tangan di bawah ini Kepala SMA Negeri 8 Semarang menerangkan bahwa:\n\nNama : {{nama}}\nNIS/NIP : {{nis}}\nKelas/Unit : {{kelas}}\n\nAdalah benar warga aktif SMAN 8 Semarang. Surat ini dibuat untuk keperluan {{keperluan}}." class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm font-mono">${escapeHTML(existing?.bodyTemplate || '')}</textarea>
              <p class="text-[11px] text-slate-500 mt-1">Setiap kata di dalam tanda kurung kurawal ganda <code class="bg-slate-100 px-1 rounded">{{variabel}}</code> otomatis menjadi kolom input bagi pengguna.</p>
            </div>
            <div class="flex items-center gap-2 bg-slate-50 p-3 rounded-xl border border-slate-200">
              <input type="checkbox" id="lt-auto" ${existing?.autoApprove ? 'checked' : ''} class="w-4 h-4 rounded text-navy-900" />
              <label for="lt-auto" class="text-xs font-medium text-slate-700">Terbitkan & izinkan cetak langsung tanpa menunggu persetujuan manual Admin</label>
            </div>
            <div class="flex justify-end gap-2 pt-2">
              <button type="button" onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-sm">Batal</button>
              <button type="submit" class="px-5 py-2 rounded-xl bg-navy-900 text-gold-400 font-bold text-sm">Simpan Format Surat</button>
            </div>
          </form>
        `,
        footerHTML: ''
      });
    }

    function handleSaveLetterTemplate(e, tplId) {
      e.preventDefault();
      const title = document.getElementById('lt-title').value.trim();
      const codePrefix = document.getElementById('lt-prefix').value.trim();
      const description = document.getElementById('lt-desc').value.trim();
      const bodyTemplate = document.getElementById('lt-body').value;
      const autoApprove = document.getElementById('lt-auto').checked;

      if (tplId) {
        const idx = db.letterTemplates.findIndex(t => t.id === tplId);
        if (idx !== -1) {
          db.letterTemplates[idx] = {
            ...db.letterTemplates[idx],
            title,
            codePrefix,
            description,
            bodyTemplate,
            autoApprove
          };
        }
        showToast('Format surat berhasil diperbarui.', 'success');
      } else {
        db.letterTemplates.push({
          id: generateId('TPL'),
          title,
          codePrefix,
          description,
          bodyTemplate,
          autoApprove,
          createdAt: new Date().toISOString()
        });
        showToast('Format surat baru berhasil ditambahkan.', 'success');
      }

      saveDatabase();
      closeCustomModal();
      renderCurrentRoute();
    }

    function deleteLetterTemplate(tplId) {
      confirmAction({
        title: 'Hapus Format Surat',
        message: 'Format surat ini akan dihapus dari daftar layanan. Lanjutkan?',
        confirmText: 'Hapus Format',
        onConfirm: () => {
          db.letterTemplates = db.letterTemplates.filter(t => t.id !== tplId);
          saveDatabase();
          showToast('Format surat dihapus.', 'info');
          renderCurrentRoute();
        }
      });
    }

    function openReviewLetterModal(reqId) {
      const req = db.letterRequests.find(r => r.id === reqId);
      if (!req) return;

      openCustomModal({
        title: `Tinjau & Edit Surat (${req.requestNumber})`,
        maxWidth: 'max-w-2xl',
        bodyHTML: `
          <form onsubmit="handleAdminReviewLetter(event, '${req.id}')" class="space-y-3.5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Nomor Surat (Dapat Diedit Admin)</label>
                <input type="text" id="rev-req-num" required value="${escapeHTML(req.requestNumber)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-mono" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Status Persetujuan</label>
                <select id="rev-req-status" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white font-semibold">
                  <option value="Menunggu Verifikasi" ${req.status === 'Menunggu Verifikasi' ? 'selected' : ''}>Menunggu Verifikasi</option>
                  <option value="Disetujui" ${req.status === 'Disetujui' ? 'selected' : ''}>Disetujui (Siap Cetak)</option>
                  <option value="Ditolak" ${req.status === 'Ditolak' ? 'selected' : ''}>Ditolak</option>
                </select>
              </div>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Isi Redaksi Surat (Admin Dapat Mengedit Langsung)</label>
              <textarea id="rev-req-content" required rows="7" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm">${escapeHTML(req.renderedContent)}</textarea>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Catatan Admin untuk Pemohon (Opsional)</label>
              <input type="text" id="rev-req-note" value="${escapeHTML(req.adminNote || '')}" placeholder="Contoh: Silakan diambil cap basah di TU" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div class="flex justify-end gap-2 pt-2">
              <button type="button" onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-sm">Batal</button>
              <button type="submit" class="px-5 py-2 rounded-xl bg-navy-900 text-gold-400 font-bold text-sm">Simpan Perubahan Surat</button>
            </div>
          </form>
        `,
        footerHTML: ''
      });
    }

    function handleAdminReviewLetter(e, reqId) {
      e.preventDefault();
      const req = db.letterRequests.find(r => r.id === reqId);
      if (!req) return;

      req.requestNumber = document.getElementById('rev-req-num').value.trim();
      req.status = document.getElementById('rev-req-status').value;
      req.renderedContent = document.getElementById('rev-req-content').value;
      req.adminNote = document.getElementById('rev-req-note').value.trim();
      req.updatedAt = new Date().toISOString();

      saveDatabase();
      closeCustomModal();
      showToast('Data pengajuan surat berhasil diperbarui.', 'success');
      renderCurrentRoute();
    }

    function deleteLetterRequest(reqId) {
      confirmAction({
        title: 'Hapus Pengajuan Surat',
        message: 'Hapus arsip pengajuan surat ini secara permanen?',
        confirmText: 'Hapus',
        onConfirm: () => {
          db.letterRequests = db.letterRequests.filter(r => r.id !== reqId);
          saveDatabase();
          showToast('Arsip pengajuan surat dihapus.', 'info');
          renderCurrentRoute();
        }
      });
    }

    // Manajemen Pengguna oleh Admin
    function openAdminAddUserModal() {
      openCustomModal({
        title: 'Tambah Akun Pengguna Baru (Admin)',
        bodyHTML: `
          <form onsubmit="handleAdminSaveUser(event, '')" class="space-y-3">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Lengkap *</label>
              <input type="text" id="au-name" required class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Peran *</label>
                <select id="au-role" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white">
                  <option value="Siswa">Siswa</option>
                  <option value="Guru">Guru</option>
                  <option value="Staf / Tendik">Staf / Tendik</option>
                  <option value="Orang Tua / Wali">Orang Tua / Wali</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">NIS / NIP *</label>
                <input type="text" id="au-ident" required class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Kelas / Unit *</label>
                <input type="text" id="au-class" required class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Username *</label>
                <input type="text" id="au-user" required class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Password *</label>
              <input type="text" id="au-pass" required class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-mono" />
            </div>
            <div class="flex justify-end gap-2 pt-2">
              <button type="button" onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-sm">Batal</button>
              <button type="submit" class="px-5 py-2 rounded-xl bg-navy-900 text-gold-400 font-bold text-sm">Simpan Pengguna</button>
            </div>
          </form>
        `,
        footerHTML: ''
      });
    }

    function openEditUserModal(userId) {
      const u = db.users.find(x => x.id === userId);
      if (!u) return;
      openCustomModal({
        title: `Edit Akun Pengguna: ${u.fullName}`,
        bodyHTML: `
          <form onsubmit="handleAdminSaveUser(event, '${u.id}')" class="space-y-3">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Lengkap *</label>
              <input type="text" id="au-name" required value="${escapeHTML(u.fullName)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Peran *</label>
                <select id="au-role" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white">
                  ${['Siswa', 'Guru', 'Staf / Tendik', 'Orang Tua / Wali'].map(r => `<option value="${r}" ${u.role === r ? 'selected' : ''}>${r}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">NIS / NIP *</label>
                <input type="text" id="au-ident" required value="${escapeHTML(u.identityNumber)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Kelas / Unit *</label>
                <input type="text" id="au-class" required value="${escapeHTML(u.classOrUnit)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Username *</label>
                <input type="text" id="au-user" required value="${escapeHTML(u.username)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Password Pengguna (Reset / Ubah) *</label>
              <input type="text" id="au-pass" required value="${escapeHTML(u.password)}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-mono" />
            </div>
            <div class="flex justify-end gap-2 pt-2">
              <button type="button" onclick="closeCustomModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-sm">Batal</button>
              <button type="submit" class="px-5 py-2 rounded-xl bg-navy-900 text-gold-400 font-bold text-sm">Simpan Perubahan</button>
            </div>
          </form>
        `,
        footerHTML: ''
      });
    }

    function handleAdminSaveUser(e, userId) {
      e.preventDefault();
      const fullName = document.getElementById('au-name').value.trim();
      const role = document.getElementById('au-role').value;
      const identityNumber = document.getElementById('au-ident').value.trim();
      const classOrUnit = document.getElementById('au-class').value.trim();
      const username = document.getElementById('au-user').value.trim();
      const password = document.getElementById('au-pass').value;

      if (userId) {
        const idx = db.users.findIndex(u => u.id === userId);
        if (idx !== -1) {
          db.users[idx] = { ...db.users[idx], fullName, role, identityNumber, classOrUnit, username, password };
        }
        showToast('Data akun pengguna diperbarui.', 'success');
      } else {
        db.users.push({
          id: generateId('USR'),
          fullName,
          role,
          identityNumber,
          classOrUnit,
          username,
          password,
          createdAt: new Date().toISOString()
        });
        showToast('Akun pengguna baru berhasil ditambahkan.', 'success');
      }

      saveDatabase();
      closeCustomModal();
      renderCurrentRoute();
    }

    function deleteUserAccount(userId) {
      confirmAction({
        title: 'Hapus Akun Pengguna',
        message: 'Pengguna ini tidak akan bisa login lagi setelah akunnya dihapus. Lanjutkan?',
        confirmText: 'Hapus Akun',
        onConfirm: () => {
          db.users = db.users.filter(u => u.id !== userId);
          saveDatabase();
          showToast('Akun pengguna dihapus.', 'info');
          renderCurrentRoute();
        }
      });
    }

    // Pengaturan Admin & Backup JSON
    function handleUpdateAdminCredentials(e) {
      e.preventDefault();
      db.adminAccount = {
        ...db.adminAccount,
        fullName: document.getElementById('adm-set-name').value.trim(),
        username: document.getElementById('adm-set-user').value.trim(),
        password: document.getElementById('adm-set-pass').value,
        recoveryKey: document.getElementById('adm-set-key').value.trim()
      };
      saveDatabase();
      renderAuthHeader();
      showToast('Kredensial & Master Recovery Key Admin berhasil disimpan.', 'success');
    }

    function exportDatabaseJSON() {
      const dataStr = 'data:text/json;charset=utf-8,' + encodeURIComponent(JSON.stringify(db, null, 2));
      const dlAnchor = document.createElement('a');
      dlAnchor.setAttribute('href', dataStr);
      dlAnchor.setAttribute('download', `backup_sman8_semarang_${new Date().toISOString().slice(0, 10)}.json`);
      document.body.appendChild(dlAnchor);
      dlAnchor.click();
      dlAnchor.remove();
      showToast('File backup database berhasil diunduh.', 'success');
    }

    function importDatabaseJSON(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (e) {
        try {
          const imported = JSON.parse(e.target.result);
          if (!imported || typeof imported !== 'object' || !imported.schoolProfile) {
            throw new Error('Format JSON tidak valid.');
          }
          db = {
            ...JSON.parse(JSON.stringify(defaultDatabase)),
            ...imported
          };
          saveDatabase();
          showToast('Database berhasil dipulihkan dari file backup!', 'success');
          renderCurrentRoute();
        } catch (err) {
          showToast('Gagal memulihkan file JSON: ' + err.message, 'error');
        }
      };
      reader.readAsText(file);
    }

    function factoryResetDatabase() {
      confirmAction({
        title: 'Reset Total Aplikasi',
        message: 'PERINGATAN: Seluruh data (akun admin, pengguna, laporan Resoltatif Line, format surat, dan informasi sekolah) akan dihapus permanen hingga bersih. Lanjutkan?',
        confirmText: 'Ya, Kosongkan Semua Data',
        onConfirm: () => {
          localStorage.removeItem(STORAGE_KEY);
          sessionStorage.removeItem(STORAGE_KEY + '_session');
          db = JSON.parse(JSON.stringify(defaultDatabase));
          currentSession = null;
          syncBrandUI();
          renderAuthHeader();
          showToast('Aplikasi telah direset ke kondisi awal yang bersih.', 'info');
          navigate('home');
        }
      });
    }

    // =========================================================================
    // 11. INITIALIZATION ON WINDOW LOAD
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      document.getElementById('current-year').textContent = new Date().getFullYear();
      syncBrandUI();
      renderAuthHeader();
      navigate('home');
    });
  </script>
</body>
</html>
