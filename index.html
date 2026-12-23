<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="default">
  <meta name="apple-mobile-web-app-title" content="GymLog">
  <title>GymLog - Registro de Entrenamientos</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'SF Pro Display', 'Segoe UI', 'Roboto', 'sans-serif'],
          },
          colors: {
            iosBlue: '#007AFF',
            iosGreen: '#34C759',
            iosRed: '#FF3B30',
            iosOrange: '#FF9500',
            iosBgLight: '#F2F2F7',
            iosCardLight: '#FFFFFF',
            iosBgDark: '#000000',
            iosCardDark: '#1C1C1E',
            iosCardDarkElevated: '#2C2C2E',
          }
        }
      }
    }
  </script>
  <style>
    * {
      -webkit-tap-highlight-color: transparent;
    }
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      overscroll-behavior-y: none;
    }
    .safe-top {
      padding-top: max(env(safe-area-inset-top), 12px);
    }
    .safe-bottom {
      padding-bottom: max(env(safe-area-inset-bottom), 12px);
    }
    input[type="number"]::-webkit-outer-spin-button,
    input[type="number"]::-webkit-inner-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type="number"] {
      -moz-appearance: textfield;
    }
    .ios-glass {
      backdrop-filter: saturate(180%) blur(20px);
      -webkit-backdrop-filter: saturate(180%) blur(20px);
    }
    @keyframes slideUp {
      from { transform: translateY(100%); opacity: 0.5; }
      to { transform: translateY(0); opacity: 1; }
    }
    .animate-slide-up {
      animation: slideUp 0.25s cubic-bezier(0.16, 1, 0.3, 1);
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: scale(0.96); }
      to { opacity: 1; transform: scale(1); }
    }
    .animate-fade-in {
      animation: fadeIn 0.2s ease-out;
    }
  </style>
</head>
<body class="bg-iosBgLight dark:bg-iosBgDark text-gray-900 dark:text-gray-100 antialiased min-h-screen flex flex-col">

  <!-- Barra superior fija estilo iOS -->
  <header class="sticky top-0 z-30 ios-glass bg-white/80 dark:bg-iosCardDark/80 border-b border-gray-200/70 dark:border-gray-800/80 safe-top">
    <div class="max-w-lg mx-auto px-4 h-14 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <div class="w-8 h-8 rounded-xl bg-iosBlue flex items-center justify-center shadow-sm">
          <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6.5 6.5h-2a1 1 0 00-1 1v9a1 1 0 001 1h2m11-11h2a1 1 0 011 1v9a1 1 0 01-1 1h-2M6.5 12h11M6.5 4v16m11-16v16" />
          </svg>
        </div>
        <h1 id="header-title" class="text-xl font-bold tracking-tight">GymLog</h1>
      </div>

      <button id="theme-toggle" onclick="toggleTheme()" aria-label="Cambiar tema"
        class="w-10 h-10 rounded-full flex items-center justify-center bg-gray-100 dark:bg-iosCardDarkElevated text-gray-700 dark:text-yellow-400 active:scale-95 transition">
        <svg id="icon-sun" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
        </svg>
        <svg id="icon-moon" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
        </svg>
      </button>
    </div>
  </header>

  <!-- Contenido principal scrollable -->
  <main id="app-content" class="flex-1 w-full max-w-lg mx-auto px-4 pt-4 pb-28"></main>

  <!-- Barra de navegación inferior fija -->
  <nav class="fixed bottom-0 left-0 right-0 z-30 ios-glass bg-white/85 dark:bg-iosCardDark/85 border-t border-gray-200/70 dark:border-gray-800/80 safe-bottom">
    <div class="max-w-lg mx-auto grid grid-cols-3 h-16">
      <button onclick="switchTab('train')" id="tab-train"
        class="flex flex-col items-center justify-center gap-1 text-iosBlue transition active:scale-95">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
        </svg>
        <span class="text-[11px] font-semibold">Entrenar</span>
      </button>

      <button onclick="switchTab('routines')" id="tab-routines"
        class="flex flex-col items-center justify-center gap-1 text-gray-400 dark:text-gray-500 transition active:scale-95">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01" />
        </svg>
        <span class="text-[11px] font-semibold">Rutinas</span>
      </button>

      <button onclick="switchTab('history')" id="tab-history"
        class="flex flex-col items-center justify-center gap-1 text-gray-400 dark:text-gray-500 transition active:scale-95">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
        </svg>
        <span class="text-[11px] font-semibold">Historial</span>
      </button>
    </div>
  </nav>

  <!-- Contenedor global de Modales -->
  <div id="modal-root"></div>

  <!-- Contenedor de Toast flotante -->
  <div id="toast-container" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none"></div>

  <script>
    // =========================================================================
    // CLAVES DE LOCALSTORAGE Y ESTADO INICIAL
    // =========================================================================
    const STORAGE_KEYS = {
      ROUTINES: 'gymlog_routines_v1',
      HISTORY: 'gymlog_history_v1',
      ACTIVE_WORKOUT: 'gymlog_active_workout_v1',
      THEME: 'gymlog_theme_v1'
    };

    const DEFAULT_ROUTINES = [
      {
        id: 'rutina-a',
        name: 'Rutina A',
        exercises: [
          { id: 'ex-a1', name: 'Prensa de piernas', target: '3 × 10-12', isTimed: false },
          { id: 'ex-a2', name: 'Press de pecho', target: '3 × 8-12', isTimed: false },
          { id: 'ex-a3', name: 'Jalón al pecho', target: '3 × 8-12', isTimed: false },
          { id: 'ex-a4', name: 'Peso muerto rumano', target: '3 × 8-10', isTimed: false },
          { id: 'ex-a5', name: 'Curl femoral sentado', target: '2 × 10-12', isTimed: false },
          { id: 'ex-a6', name: 'Elevaciones laterales', target: '2 × 12-15', isTimed: false },
          { id: 'ex-a7', name: 'Plancha abdominal', target: '3 × 20-40 segundos', isTimed: true }
        ]
      },
      {
        id: 'rutina-b',
        name: 'Rutina B',
        exercises: [
          { id: 'ex-b1', name: 'Hack squat o prensa', target: '3 × 10-12', isTimed: false },
          { id: 'ex-b2', name: 'Press inclinado', target: '3 × 8-12', isTimed: false },
          { id: 'ex-b3', name: 'Remo sentado en polea', target: '3 × 10-12', isTimed: false },
          { id: 'ex-b4', name: 'Hip thrust', target: '3 × 10-12', isTimed: false },
          { id: 'ex-b5', name: 'Press de hombros en máquina', target: '2 × 10-12', isTimed: false },
          { id: 'ex-b6', name: 'Máquina de abdominales', target: '3 × 12-15', isTimed: false },
          { id: 'ex-b7', name: 'Gemelos', target: '2 × 12-15', isTimed: false }
        ]
      }
    ];

    let state = {
      currentTab: 'train',
      routines: [],
      history: [],
      activeWorkout: null,
      timerInterval: null
    };

    let exportState = {
      title: '',
      filename: '',
      records: [],
      includeRest: true
    };

    // =========================================================================
    // PERSISTENCIA Y TEMA
    // =========================================================================
    function loadData() {
      try {
        const savedRoutines = localStorage.getItem(STORAGE_KEYS.ROUTINES);
        state.routines = savedRoutines ? JSON.parse(savedRoutines) : JSON.parse(JSON.stringify(DEFAULT_ROUTINES));

        const savedHistory = localStorage.getItem(STORAGE_KEYS.HISTORY);
        state.history = savedHistory ? JSON.parse(savedHistory) : [];

        const savedActive = localStorage.getItem(STORAGE_KEYS.ACTIVE_WORKOUT);
        state.activeWorkout = savedActive ? JSON.parse(savedActive) : null;
      } catch (e) {
        console.error('Error cargando datos:', e);
        state.routines = JSON.parse(JSON.stringify(DEFAULT_ROUTINES));
        state.history = [];
        state.activeWorkout = null;
      }
    }

    function saveRoutines() {
      localStorage.setItem(STORAGE_KEYS.ROUTINES, JSON.stringify(state.routines));
    }

    function saveHistory() {
      localStorage.setItem(STORAGE_KEYS.HISTORY, JSON.stringify(state.history));
    }

    function saveActiveWorkout() {
      if (state.activeWorkout) {
        localStorage.setItem(STORAGE_KEYS.ACTIVE_WORKOUT, JSON.stringify(state.activeWorkout));
      } else {
        localStorage.removeItem(STORAGE_KEYS.ACTIVE_WORKOUT);
      }
    }

    function initTheme() {
      const savedTheme = localStorage.getItem(STORAGE_KEYS.THEME);
      const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
      const isDark = savedTheme ? savedTheme === 'dark' : prefersDark;
      applyTheme(isDark);
    }

    function applyTheme(isDark) {
      const html = document.documentElement;
      const iconSun = document.getElementById('icon-sun');
      const iconMoon = document.getElementById('icon-moon');
      if (isDark) {
        html.classList.add('dark');
        iconSun.classList.remove('hidden');
        iconMoon.classList.add('hidden');
      } else {
        html.classList.remove('dark');
        iconSun.classList.add('hidden');
        iconMoon.classList.remove('hidden');
      }
    }

    function toggleTheme() {
      const isDark = document.documentElement.classList.contains('dark');
      const nextDark = !isDark;
      applyTheme(nextDark);
      localStorage.setItem(STORAGE_KEYS.THEME, nextDark ? 'dark' : 'light');
    }

    // =========================================================================
    // UTILIDADES GENERALES
    // =========================================================================
    function generateId(prefix = 'id') {
      return `${prefix}-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`;
    }

    function isTimedExercise(name, target = '') {
      const combined = `${name} ${target}`.toLowerCase();
      return combined.includes('plancha') || combined.includes('segundo') || combined.includes('seg');
    }

    function formatDate(isoString) {
      const d = new Date(isoString);
      return d.toLocaleDateString('es-ES', {
        weekday: 'short',
        day: '2-digit',
        month: 'short',
        year: 'numeric'
      });
    }

    function formatDateShort(isoString) {
      const d = new Date(isoString);
      return d.toLocaleDateString('es-ES', {
        day: '2-digit',
        month: '2-digit',
        year: 'numeric'
      });
    }

    function formatTime(isoString) {
      const d = new Date(isoString);
      return d.toLocaleTimeString('es-ES', { hour: '2-digit', minute: '2-digit' });
    }

    function formatElapsed(ms) {
      const totalSeconds = Math.max(0, Math.floor(ms / 1000));
      const hours = Math.floor(totalSeconds / 3600);
      const minutes = Math.floor((totalSeconds % 3600) / 60);
      const seconds = totalSeconds % 60;
      const pad = (n) => String(n).padStart(2, '0');
      if (hours > 0) return `${pad(hours)}:${pad(minutes)}:${pad(seconds)}`;
      return `${pad(minutes)}:${pad(seconds)}`;
    }

    function formatRestSeconds(totalSeconds) {
      if (totalSeconds == null || isNaN(totalSeconds) || totalSeconds < 1) return '';
      const s = Math.round(totalSeconds);
      if (s < 60) return `${s}s`;
      const m = Math.floor(s / 60);
      const rem = s % 60;
      return rem > 0 ? `${m}m ${rem}s` : `${m}m`;
    }

    function formatDurationMinutes(startIso, endIso) {
      const diffMs = Math.max(0, new Date(endIso) - new Date(startIso));
      const totalMin = Math.round(diffMs / 60000);
      if (totalMin < 1) return '< 1 min';
      if (totalMin >= 60) {
        const h = Math.floor(totalMin / 60);
        const m = totalMin % 60;
        return m > 0 ? `${h} h ${m} min` : `${h} h`;
      }
      return `${totalMin} min`;
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const bg = type === 'error' ? 'bg-iosRed' : type === 'info' ? 'bg-gray-800 dark:bg-gray-700' : 'bg-gray-900 dark:bg-iosCardDarkElevated';
      const el = document.createElement('div');
      el.className = `${bg} text-white text-sm font-medium px-4 py-2.5 rounded-full shadow-lg flex items-center gap-2 animate-fade-in whitespace-nowrap`;
      el.textContent = message;
      container.innerHTML = '';
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s ease';
        setTimeout(() => { if (el.parentNode) el.remove(); }, 250);
      }, 2200);
    }

    function copyTextToClipboard(text) {
      const textarea = document.createElement('textarea');
      textarea.value = text;
      textarea.style.position = 'fixed';
      textarea.style.left = '-9999px';
      textarea.style.top = '0';
      document.body.appendChild(textarea);
      textarea.focus();
      textarea.select();
      let success = false;
      try {
        success = document.execCommand('copy');
      } catch (err) {
        success = false;
      }
      document.body.removeChild(textarea);
      return success;
    }

    // =========================================================================
    // NAVEGACIÓN ENTRE PESTAÑAS
    // =========================================================================
    function switchTab(tab) {
      state.currentTab = tab;
      const titles = {
        train: 'Entrenar',
        routines: 'Rutinas',
        history: 'Historial'
      };
      document.getElementById('header-title').textContent = titles[tab];

      ['train', 'routines', 'history'].forEach((t) => {
        const btn = document.getElementById(`tab-${t}`);
        if (t === tab) {
          btn.classList.add('text-iosBlue');
          btn.classList.remove('text-gray-400', 'dark:text-gray-500');
        } else {
          btn.classList.remove('text-iosBlue');
          btn.classList.add('text-gray-400', 'dark:text-gray-500');
        }
      });

      renderCurrentTab();
    }

    function renderCurrentTab() {
      const container = document.getElementById('app-content');
      if (state.currentTab === 'train') {
        renderTrainTab(container);
      } else if (state.currentTab === 'routines') {
        renderRoutinesTab(container);
      } else {
        renderHistoryTab(container);
      }
    }

    // =========================================================================
    // PESTAÑA 1: ENTRENAR
    // =========================================================================
    function renderTrainTab(container) {
      if (!state.activeWorkout) {
        stopLiveTimer();
        const lastWorkout = state.history[0];
        container.innerHTML = `
          <div class="space-y-5 mt-2">
            <div class="bg-iosCardLight dark:bg-iosCardDark rounded-3xl p-6 shadow-sm border border-gray-100 dark:border-gray-800/80 text-center">
              <div class="w-16 h-16 mx-auto mb-4 rounded-2xl bg-iosBlue/10 dark:bg-iosBlue/20 flex items-center justify-center">
                <svg class="w-9 h-9 text-iosBlue" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
                </svg>
              </div>
              <h2 class="text-2xl font-bold tracking-tight mb-1.5">¿Listo para entrenar?</h2>
              <p class="text-sm text-gray-500 dark:text-gray-400 mb-6">
                Elige tu rutina y empezaremos a contar el tiempo automáticamente.
              </p>
              <button onclick="openSelectRoutineModal()"
                class="w-full py-4 px-5 rounded-2xl bg-iosBlue text-white font-semibold text-base shadow-md shadow-iosBlue/25 active:scale-[0.98] transition flex items-center justify-center gap-2">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
                </svg>
                Iniciar entrenamiento
              </button>
            </div>

            <div>
              <h3 class="text-xs font-semibold uppercase tracking-wider text-gray-500 dark:text-gray-400 px-1 mb-2.5">Inicio rápido</h3>
              <div class="grid grid-cols-1 gap-3">
                ${state.routines.map(r => `
                  <button onclick="startWorkout('${r.id}')"
                    class="w-full text-left bg-iosCardLight dark:bg-iosCardDark rounded-2xl p-4 shadow-sm border border-gray-100 dark:border-gray-800/80 flex items-center justify-between active:scale-[0.98] transition">
                    <div>
                      <div class="font-semibold text-base">${escapeHtml(r.name)}</div>
                      <div class="text-xs text-gray-500 dark:text-gray-400 mt-0.5">${r.exercises.length} ejercicios</div>
                    </div>
                    <span class="px-3 py-1.5 rounded-full bg-iosBlue/10 text-iosBlue text-xs font-semibold">
                      Empezar
                    </span>
                  </button>
                `).join('')}
              </div>
            </div>

            ${lastWorkout ? `
              <div>
                <h3 class="text-xs font-semibold uppercase tracking-wider text-gray-500 dark:text-gray-400 px-1 mb-2.5">Último entrenamiento</h3>
                <button onclick="openHistoryDetailModal('${lastWorkout.id}')"
                  class="w-full text-left bg-iosCardLight dark:bg-iosCardDark rounded-2xl p-4 shadow-sm border border-gray-100 dark:border-gray-800/80 flex items-center justify-between active:scale-[0.98] transition">
                  <div>
                    <div class="font-semibold text-sm">${escapeHtml(lastWorkout.routineName)}</div>
                    <div class="text-xs text-gray-500 dark:text-gray-400 mt-0.5">
                      ${formatDate(lastWorkout.startTime)} · ${lastWorkout.duration}
                    </div>
                  </div>
                  <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
                  </svg>
                </button>
              </div>
            ` : ''}
          </div>
        `;
        return;
      }

      const w = state.activeWorkout;
      const hasActiveRest = Boolean(w.lastRestTimestamp && w.lastRestExerciseName);
      container.innerHTML = `
        <div class="space-y-4">
          <div class="bg-iosCardLight dark:bg-iosCardDark rounded-2xl p-4 shadow-sm border border-gray-100 dark:border-gray-800/80 flex items-center justify-between">
            <div>
              <div class="flex items-center gap-2">
                <span class="w-2.5 h-2.5 rounded-full bg-iosGreen animate-pulse"></span>
                <span class="text-xs font-semibold uppercase tracking-wide text-iosGreen">En curso</span>
              </div>
              <h2 class="text-lg font-bold mt-0.5">${escapeHtml(w.routineName)}</h2>
              <p class="text-xs text-gray-500 dark:text-gray-400">Inicio: ${formatTime(w.startTime)} · ${formatDateShort(w.startTime)}</p>
            </div>
            <div class="text-right">
              <div id="live-timer" class="text-2xl font-mono font-bold text-iosBlue tabular-nums">00:00</div>
              <button onclick="confirmCancelWorkout()" class="text-xs text-iosRed font-medium mt-1 active:opacity-60">
                Cancelar
              </button>
            </div>
          </div>

          <div id="rest-pill" class="${hasActiveRest ? 'flex' : 'hidden'} sticky top-[68px] z-20 items-center justify-between px-4 py-2.5 rounded-full bg-iosOrange/15 dark:bg-iosOrange/20 ios-glass border border-iosOrange/30 shadow-sm">
            <div class="flex items-center gap-2 min-w-0">
              <span class="w-2 h-2 rounded-full bg-iosOrange animate-pulse shrink-0"></span>
              <span class="text-xs font-semibold text-iosOrange truncate">
                Descanso · <span id="rest-pill-exercise">${hasActiveRest ? escapeHtml(w.lastRestExerciseName) : ''}</span>
              </span>
            </div>
            <div class="flex items-center gap-2 shrink-0 ml-2">
              <span id="live-rest-timer" class="text-sm font-mono font-bold text-iosOrange tabular-nums">00:00</span>
              <button onclick="clearRestTimer()" aria-label="Ocultar descanso" class="w-5 h-5 rounded-full bg-iosOrange/20 text-iosOrange flex items-center justify-center">
                <svg class="w-3 h-3" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                </svg>
              </button>
            </div>
          </div>

          <div class="space-y-3.5">
            ${w.exercises.map((ex, exIndex) => renderActiveExerciseCard(ex, exIndex)).join('')}
          </div>

          <div class="pt-2 pb-4">
            <button onclick="finishWorkout()"
              class="w-full py-4 px-5 rounded-2xl bg-iosGreen text-white font-bold text-base shadow-lg shadow-iosGreen/25 active:scale-[0.98] transition flex items-center justify-center gap-2">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
              </svg>
              Finalizar entrenamiento
            </button>
          </div>
        </div>
      `;

      startLiveTimer();
    }

    function renderActiveExerciseCard(ex, exIndex) {
      const setsHtml = ex.sets.length === 0
        ? `<p class="text-xs text-gray-400 dark:text-gray-500 py-2 text-center">Sin series registradas todavía</p>`
        : `
          <div class="space-y-2 mb-3">
            <div class="grid ${ex.isTimed ? 'grid-cols-[36px_1fr_36px]' : 'grid-cols-[36px_1fr_1fr_36px]'} gap-2 px-1 text-[11px] font-semibold uppercase text-gray-400 dark:text-gray-500">
              <span class="text-center">#</span>
              <span class="text-center">${ex.isTimed ? 'Segundos' : 'Reps'}</span>
              ${ex.isTimed ? '' : '<span class="text-center">Kg</span>'}
              <span></span>
            </div>
            ${ex.sets.map((set, setIndex) => `
              <div class="space-y-1">
                ${set.restSeconds ? `
                  <div class="flex items-center gap-1.5 pl-10">
                    <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full bg-iosOrange/10 dark:bg-iosOrange/20 text-iosOrange text-[10px] font-semibold">
                      <svg class="w-3 h-3" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                      </svg>
                      Descanso: ${formatRestSeconds(set.restSeconds)}
                    </span>
                  </div>
                ` : ''}
                <div class="grid ${ex.isTimed ? 'grid-cols-[36px_1fr_36px]' : 'grid-cols-[36px_1fr_1fr_36px]'} gap-2 items-center">
                  <div class="w-8 h-8 rounded-full bg-gray-100 dark:bg-iosCardDarkElevated flex items-center justify-center text-xs font-bold text-gray-600 dark:text-gray-300 mx-auto">
                    ${setIndex + 1}
                  </div>
                  <input type="number" inputmode="numeric" placeholder="${ex.isTimed ? '30' : '10'}"
                    value="${set.reps}"
                    oninput="updateSetField(${exIndex}, ${setIndex}, 'reps', this.value)"
                    class="w-full h-11 text-center text-base font-semibold rounded-xl bg-gray-100 dark:bg-iosCardDarkElevated border border-transparent focus:border-iosBlue focus:bg-white dark:focus:bg-black outline-none transition">
                  ${ex.isTimed ? '' : `
                    <input type="number" inputmode="decimal" step="0.5" placeholder="0"
                      value="${set.weight}"
                      oninput="updateSetField(${exIndex}, ${setIndex}, 'weight', this.value)"
                      class="w-full h-11 text-center text-base font-semibold rounded-xl bg-gray-100 dark:bg-iosCardDarkElevated border border-transparent focus:border-iosBlue focus:bg-white dark:focus:bg-black outline-none transition">
                  `}
                  <button onclick="deleteSet(${exIndex}, ${setIndex})" aria-label="Eliminar serie"
                    class="w-9 h-9 rounded-xl flex items-center justify-center text-gray-400 hover:text-iosRed active:bg-iosRed/10 transition mx-auto">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                    </svg>
                  </button>
                </div>
              </div>
            `).join('')}
          </div>
        `;

      return `
        <div class="bg-iosCardLight dark:bg-iosCardDark rounded-2xl p-4 shadow-sm border border-gray-100 dark:border-gray-800/80">
          <div class="flex items-start justify-between mb-3">
            <div>
              <h3 class="font-bold text-base leading-snug">${exIndex + 1}. ${escapeHtml(ex.name)}</h3>
              <span class="inline-block mt-1 px-2 py-0.5 rounded-md bg-gray-100 dark:bg-iosCardDarkElevated text-xs font-medium text-gray-600 dark:text-gray-300">
                Objetivo: ${escapeHtml(ex.target)}
              </span>
            </div>
            <span class="text-xs font-semibold text-iosBlue">${ex.sets.length} ${ex.sets.length === 1 ? 'serie' : 'series'}</span>
          </div>

          ${setsHtml}

          <button onclick="addSet(${exIndex})"
            class="w-full py-3 rounded-xl bg-iosBlue/10 dark:bg-iosBlue/20 text-iosBlue font-semibold text-sm active:scale-[0.98] transition flex items-center justify-center gap-1.5">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
            </svg>
            Añadir serie
          </button>
        </div>
      `;
    }

    function openSelectRoutineModal() {
      if (state.routines.length === 0) {
        showToast('Crea una rutina primero en la pestaña Rutinas', 'info');
        switchTab('routines');
        return;
      }
      openModal(`
        <div class="bg-iosCardLight dark:bg-iosCardDark w-full max-w-md rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl animate-slide-up">
          <div class="w-10 h-1 bg-gray-300 dark:bg-gray-700 rounded-full mx-auto mb-4 sm:hidden"></div>
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-lg font-bold">Elegir rutina</h3>
            <button onclick="closeModal()" class="w-8 h-8 rounded-full bg-gray-100 dark:bg-iosCardDarkElevated flex items-center justify-center text-gray-500">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>
          <div class="space-y-2.5 max-h-[60vh] overflow-y-auto">
            ${state.routines.map(r => `
              <button onclick="startWorkout('${r.id}'); closeModal();"
                class="w-full text-left p-4 rounded-2xl bg-gray-50 dark:bg-iosCardDarkElevated active:scale-[0.98] transition flex items-center justify-between">
                <div>
                  <div class="font-bold text-base">${escapeHtml(r.name)}</div>
                  <div class="text-xs text-gray-500 dark:text-gray-400 mt-0.5">${r.exercises.length} ejercicios</div>
                </div>
                <svg class="w-5 h-5 text-iosBlue" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
                </svg>
              </button>
            `).join('')}
          </div>
        </div>
      `, true);
    }

    function startWorkout(routineId) {
      const routine = state.routines.find(r => r.id === routineId);
      if (!routine) return;

      state.activeWorkout = {
        id: generateId('workout'),
        routineId: routine.id,
        routineName: routine.name,
        startTime: new Date().toISOString(),
        lastRestTimestamp: null,
        lastRestExerciseName: null,
        exercises: routine.exercises.map(ex => ({
          id: ex.id,
          name: ex.name,
          target: ex.target,
          isTimed: typeof ex.isTimed === 'boolean' ? ex.isTimed : isTimedExercise(ex.name, ex.target),
          lastTimestamp: null,
          sets: []
        }))
      };
      saveActiveWorkout();
      switchTab('train');
      showToast(`¡${routine.name} iniciada!`);
    }

    function startLiveTimer() {
      stopLiveTimer();
      const update = () => {
        const el = document.getElementById('live-timer');
        if (el && state.activeWorkout) {
          const elapsed = Date.now() - new Date(state.activeWorkout.startTime).getTime();
          el.textContent = formatElapsed(elapsed);
        }
        const restEl = document.getElementById('live-rest-timer');
        const restPill = document.getElementById('rest-pill');
        if (restEl && restPill && state.activeWorkout && state.activeWorkout.lastRestTimestamp) {
          const restElapsed = Date.now() - state.activeWorkout.lastRestTimestamp;
          restEl.textContent = formatElapsed(restElapsed);
        }
      };
      update();
      state.timerInterval = setInterval(update, 1000);
    }

    function clearRestTimer() {
      if (!state.activeWorkout) return;
      state.activeWorkout.lastRestTimestamp = null;
      state.activeWorkout.lastRestExerciseName = null;
      saveActiveWorkout();
      const pill = document.getElementById('rest-pill');
      if (pill) {
        pill.classList.add('hidden');
        pill.classList.remove('flex');
      }
    }

    function stopLiveTimer() {
      if (state.timerInterval) {
        clearInterval(state.timerInterval);
        state.timerInterval = null;
      }
    }

    function addSet(exIndex) {
      if (!state.activeWorkout) return;
      const now = Date.now();
      const ex = state.activeWorkout.exercises[exIndex];
      const lastSet = ex.sets[ex.sets.length - 1];

      let restSeconds = null;
      if (ex.sets.length > 0 && ex.lastTimestamp) {
        const diffSec = Math.round((now - ex.lastTimestamp) / 1000);
        if (diffSec >= 1) restSeconds = diffSec;
      }

      ex.sets.push({
        reps: lastSet ? lastSet.reps : '',
        weight: lastSet ? lastSet.weight : '',
        restSeconds: restSeconds,
        timestamp: now
      });

      ex.lastTimestamp = now;
      state.activeWorkout.lastRestTimestamp = now;
      state.activeWorkout.lastRestExerciseName = ex.name;

      saveActiveWorkout();
      renderCurrentTab();
    }

    function updateSetField(exIndex, setIndex, field, value) {
      if (!state.activeWorkout) return;
      const ex = state.activeWorkout.exercises[exIndex];
      const set = ex.sets[setIndex];
      set[field] = value;

      const isFilled = ex.isTimed
        ? String(set.reps).trim() !== ''
        : (String(set.reps).trim() !== '' && String(set.weight).trim() !== '');

      if (isFilled && setIndex === ex.sets.length - 1) {
        const now = Date.now();
        ex.lastTimestamp = now;
        state.activeWorkout.lastRestTimestamp = now;
        state.activeWorkout.lastRestExerciseName = ex.name;

        const pill = document.getElementById('rest-pill');
        const pillEx = document.getElementById('rest-pill-exercise');
        if (pill && pillEx) {
          pillEx.textContent = ex.name;
          pill.classList.remove('hidden');
          pill.classList.add('flex');
        }
      }

      saveActiveWorkout();
    }

    function deleteSet(exIndex, setIndex) {
      if (!state.activeWorkout) return;
      state.activeWorkout.exercises[exIndex].sets.splice(setIndex, 1);
      saveActiveWorkout();
      renderCurrentTab();
    }

    function confirmCancelWorkout() {
      openConfirmModal(
        'Cancelar entrenamiento',
        'Se perderán las series registradas en esta sesión actual.',
        'Sí, cancelar',
        () => {
          state.activeWorkout = null;
          saveActiveWorkout();
          stopLiveTimer();
          renderCurrentTab();
          showToast('Entrenamiento cancelado', 'info');
        }
      );
    }

    function finishWorkout() {
      if (!state.activeWorkout) return;
      const endTime = new Date().toISOString();
      const startTime = state.activeWorkout.startTime;
      const duration = formatDurationMinutes(startTime, endTime);

      const cleanedExercises = state.activeWorkout.exercises.map(ex => ({
        name: ex.name,
        target: ex.target,
        isTimed: ex.isTimed,
        sets: ex.sets.filter(s => String(s.reps).trim() !== '' || String(s.weight).trim() !== '')
      }));

      const totalSets = cleanedExercises.reduce((acc, ex) => acc + ex.sets.length, 0);
      if (totalSets === 0) {
        openConfirmModal(
          'Sin series registradas',
          'No has añadido ninguna serie todavía. ¿Quieres finalizar y guardar igualmente?',
          'Guardar igual',
          () => completeWorkoutSave(startTime, endTime, duration, cleanedExercises, totalSets)
        );
        return;
      }

      completeWorkoutSave(startTime, endTime, duration, cleanedExercises, totalSets);
    }

    function completeWorkoutSave(startTime, endTime, duration, cleanedExercises, totalSets) {
      const record = {
        id: generateId('hist'),
        routineName: state.activeWorkout.routineName,
        startTime,
        endTime,
        duration,
        exercises: cleanedExercises
      };

      state.history.unshift(record);
      saveHistory();
      state.activeWorkout = null;
      saveActiveWorkout();
      stopLiveTimer();
      renderCurrentTab();

      openModal(`
        <div class="bg-iosCardLight dark:bg-iosCardDark w-full max-w-sm rounded-3xl p-6 shadow-2xl text-center animate-fade-in">
          <div class="w-16 h-16 mx-auto mb-3 rounded-full bg-iosGreen/15 flex items-center justify-center">
            <svg class="w-9 h-9 text-iosGreen" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
            </svg>
          </div>
          <h3 class="text-xl font-bold mb-1">¡Entrenamiento guardado!</h3>
          <p class="text-sm text-gray-500 dark:text-gray-400 mb-5">${escapeHtml(record.routineName)}</p>
          <div class="grid grid-cols-2 gap-3 mb-6">
            <div class="bg-gray-50 dark:bg-iosCardDarkElevated rounded-2xl p-3">
              <div class="text-xs text-gray-500 dark:text-gray-400">Duración</div>
              <div class="text-lg font-bold mt-0.5">${duration}</div>
            </div>
            <div class="bg-gray-50 dark:bg-iosCardDarkElevated rounded-2xl p-3">
              <div class="text-xs text-gray-500 dark:text-gray-400">Series totales</div>
              <div class="text-lg font-bold mt-0.5">${totalSets}</div>
            </div>
          </div>
          <button onclick="closeModal(); switchTab('history');"
            class="w-full py-3.5 rounded-2xl bg-iosBlue text-white font-semibold text-sm active:scale-[0.98] transition mb-2">
            Ver en el historial
          </button>
          <button onclick="closeModal()"
            class="w-full py-2.5 text-sm font-medium text-gray-500 dark:text-gray-400">
            Cerrar
          </button>
        </div>
      `);
    }

    // =========================================================================
    // PESTAÑA 2: RUTINAS
    // =========================================================================
    function renderRoutinesTab(container) {
      container.innerHTML = `
        <div class="space-y-4">
          <button onclick="openRoutineFormModal()"
            class="w-full py-3.5 px-4 rounded-2xl bg-iosBlue text-white font-semibold text-sm shadow-sm active:scale-[0.98] transition flex items-center justify-center gap-2">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
            </svg>
            Crear nueva rutina
          </button>

          ${state.routines.length === 0 ? `
            <div class="text-center py-12 text-gray-400">
              <p class="text-sm">No tienes rutinas creadas.</p>
            </div>
          ` : `
            <div class="space-y-3.5">
              ${state.routines.map(r => `
                <div class="bg-iosCardLight dark:bg-iosCardDark rounded-2xl p-4 shadow-sm border border-gray-100 dark:border-gray-800/80">
                  <div class="flex items-center justify-between mb-3">
                    <div>
                      <h3 class="text-lg font-bold">${escapeHtml(r.name)}</h3>
                      <p class="text-xs text-gray-500 dark:text-gray-400">${r.exercises.length} ejercicios</p>
                    </div>
                    <div class="flex items-center gap-1">
                      <button onclick="openRoutineFormModal('${r.id}')" aria-label="Editar rutina"
                        class="p-2 rounded-xl text-iosBlue bg-iosBlue/10 active:scale-95 transition">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
                        </svg>
                      </button>
                      <button onclick="confirmDeleteRoutine('${r.id}')" aria-label="Eliminar rutina"
                        class="p-2 rounded-xl text-iosRed bg-iosRed/10 active:scale-95 transition">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                        </svg>
                      </button>
                    </div>
                  </div>
                  <ul class="divide-y divide-gray-100 dark:divide-gray-800/80 text-sm">
                    ${r.exercises.map((ex, i) => `
                      <li class="py-2 flex items-center justify-between gap-2">
                        <span class="font-medium">${i + 1}. ${escapeHtml(ex.name)}</span>
                        <span class="text-xs text-gray-500 dark:text-gray-400 whitespace-nowrap">${escapeHtml(ex.target)}</span>
                      </li>
                    `).join('')}
                  </ul>
                </div>
              `).join('')}
            </div>
          `}
        </div>
      `;
    }

    let draftRoutine = null;

    function openRoutineFormModal(routineId = null) {
      if (routineId) {
        const existing = state.routines.find(r => r.id === routineId);
        if (!existing) return;
        draftRoutine = JSON.parse(JSON.stringify(existing));
      } else {
        draftRoutine = {
          id: null,
          name: '',
          exercises: [
            { id: generateId('ex'), name: '', target: '3 × 10-12', isTimed: false }
          ]
        };
      }
      renderRoutineFormModal();
    }

    function renderRoutineFormModal() {
      const isEdit = Boolean(draftRoutine.id);
      openModal(`
        <div class="bg-iosCardLight dark:bg-iosCardDark w-full max-w-md rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[88vh] flex flex-col animate-slide-up">
          <div class="w-10 h-1 bg-gray-300 dark:bg-gray-700 rounded-full mx-auto mb-3 sm:hidden"></div>
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-lg font-bold">${isEdit ? 'Editar rutina' : 'Nueva rutina'}</h3>
            <button onclick="closeModal()" class="w-8 h-8 rounded-full bg-gray-100 dark:bg-iosCardDarkElevated flex items-center justify-center text-gray-500">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>

          <div class="overflow-y-auto flex-1 space-y-4 pr-1">
            <div>
              <label class="block text-xs font-semibold text-gray-500 dark:text-gray-400 uppercase mb-1.5">Nombre de la rutina</label>
              <input type="text" id="routine-name-input" value="${escapeHtml(draftRoutine.name)}"
                oninput="draftRoutine.name = this.value"
                placeholder="Ej. Rutina C - Fullbody"
                class="w-full h-11 px-3.5 rounded-xl bg-gray-100 dark:bg-iosCardDarkElevated border border-transparent focus:border-iosBlue outline-none text-sm font-medium">
            </div>

            <div>
              <div class="flex items-center justify-between mb-2">
                <label class="block text-xs font-semibold text-gray-500 dark:text-gray-400 uppercase">Ejercicios</label>
                <button onclick="addDraftExercise()" class="text-xs font-semibold text-iosBlue flex items-center gap-1">
                  + Añadir ejercicio
                </button>
              </div>
              <div class="space-y-2.5">
                ${draftRoutine.exercises.map((ex, i) => `
                  <div class="p-3 rounded-xl bg-gray-50 dark:bg-iosCardDarkElevated space-y-2">
                    <div class="flex items-center gap-2">
                      <input type="text" placeholder="Nombre del ejercicio" value="${escapeHtml(ex.name)}"
                        oninput="draftRoutine.exercises[${i}].name = this.value"
                        class="flex-1 h-10 px-3 rounded-lg bg-white dark:bg-iosCardDark border border-gray-200 dark:border-gray-700 outline-none text-sm">
                      <button onclick="removeDraftExercise(${i})" class="p-2 text-iosRed">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                        </svg>
                      </button>
                    </div>
                    <input type="text" placeholder="Objetivo (ej. 3 × 10-12 o 3 × 30 seg)" value="${escapeHtml(ex.target)}"
                      oninput="draftRoutine.exercises[${i}].target = this.value"
                      class="w-full h-9 px-3 rounded-lg bg-white dark:bg-iosCardDark border border-gray-200 dark:border-gray-700 outline-none text-xs">
                  </div>
                `).join('')}
              </div>
            </div>
          </div>

          <div class="pt-4 mt-2 border-t border-gray-100 dark:border-gray-800">
            <button onclick="saveDraftRoutine()"
              class="w-full py-3.5 rounded-2xl bg-iosBlue text-white font-semibold text-sm active:scale-[0.98] transition">
              Guardar rutina
            </button>
          </div>
        </div>
      `, true);
    }

    function addDraftExercise() {
      draftRoutine.exercises.push({ id: generateId('ex'), name: '', target: '3 × 10-12', isTimed: false });
      renderRoutineFormModal();
    }

    function removeDraftExercise(index) {
      draftRoutine.exercises.splice(index, 1);
      renderRoutineFormModal();
    }

    function saveDraftRoutine() {
      const name = draftRoutine.name.trim();
      if (!name) {
        showToast('Escribe un nombre para la rutina', 'error');
        return;
      }
      const validExercises = draftRoutine.exercises
        .filter(ex => ex.name.trim() !== '')
        .map(ex => ({
          id: ex.id || generateId('ex'),
          name: ex.name.trim(),
          target: ex.target.trim() || '3 × 10-12',
          isTimed: isTimedExercise(ex.name, ex.target)
        }));

      if (validExercises.length === 0) {
        showToast('Añade al menos un ejercicio', 'error');
        return;
      }

      if (draftRoutine.id) {
        const idx = state.routines.findIndex(r => r.id === draftRoutine.id);
        if (idx !== -1) {
          state.routines[idx] = { id: draftRoutine.id, name, exercises: validExercises };
        }
        showToast('Rutina actualizada');
      } else {
        state.routines.push({ id: generateId('rutina'), name, exercises: validExercises });
        showToast('Rutina creada');
      }

      saveRoutines();
      closeModal();
      renderCurrentTab();
    }

    function confirmDeleteRoutine(routineId) {
      const r = state.routines.find(item => item.id === routineId);
      if (!r) return;
      openConfirmModal(
        `Eliminar "${r.name}"`,
        'La rutina se borrará de tu lista, pero tu historial guardado seguirá intacto.',
        'Eliminar',
        () => {
          state.routines = state.routines.filter(item => item.id !== routineId);
          saveRoutines();
          renderCurrentTab();
          showToast('Rutina eliminada', 'info');
        }
      );
    }

    // =========================================================================
    // PESTAÑA 3: HISTORIAL Y EXPORTACIÓN
    // =========================================================================
    function formatWorkoutToPlainText(record, includeRest = true) {
      const blocks = [];
      record.exercises.forEach(ex => {
        if (!ex.sets || ex.sets.length === 0) return;
        const formattedSets = ex.sets.map(s => {
          const base = ex.isTimed
            ? `${s.reps || 0}s`
            : `${s.reps !== '' ? s.reps : '0'}x${s.weight !== '' ? s.weight : '0'}`;
          if (includeRest && s.restSeconds) {
            return `${base} (desc: ${formatRestSeconds(s.restSeconds)})`;
          }
          return base;
        });
        blocks.push(`${ex.name}\n${formattedSets.join(', ')}`);
      });
      const header = `${formatDateShort(record.startTime)} - ${record.routineName} (${record.duration})`;
      return `${header}\n${blocks.join('\n')}`;
    }

    function renderHistoryTab(container) {
      container.innerHTML = `
        <div class="space-y-4">
          ${state.history.length > 0 ? `
            <button onclick="openExportAllModal()"
              class="w-full py-3.5 px-4 rounded-2xl bg-iosCardLight dark:bg-iosCardDark text-iosBlue font-semibold text-sm shadow-sm border border-gray-100 dark:border-gray-800/80 active:scale-[0.98] transition flex items-center justify-center gap-2">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
              </svg>
              Exportar historial completo
            </button>
          ` : ''}

          ${state.history.length === 0 ? `
            <div class="bg-iosCardLight dark:bg-iosCardDark rounded-3xl p-8 text-center shadow-sm border border-gray-100 dark:border-gray-800/80 mt-2">
              <div class="w-14 h-14 mx-auto mb-3 rounded-2xl bg-gray-100 dark:bg-iosCardDarkElevated flex items-center justify-center text-gray-400">
                <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
              </div>
              <h3 class="font-bold text-base mb-1">Aún no hay entrenamientos</h3>
              <p class="text-xs text-gray-500 dark:text-gray-400">Cuando finalices una sesión aparecerá guardada aquí.</p>
            </div>
          ` : `
            <div class="space-y-3">
              ${state.history.map(item => {
                const totalSets = item.exercises.reduce((acc, ex) => acc + (ex.sets ? ex.sets.length : 0), 0);
                return `
                  <button onclick="openHistoryDetailModal('${item.id}')"
                    class="w-full text-left bg-iosCardLight dark:bg-iosCardDark rounded-2xl p-4 shadow-sm border border-gray-100 dark:border-gray-800/80 active:scale-[0.98] transition flex items-center justify-between">
                    <div>
                      <div class="font-bold text-base">${escapeHtml(item.routineName)}</div>
                      <div class="text-xs text-gray-500 dark:text-gray-400 mt-0.5 capitalize">
                        ${formatDate(item.startTime)} · ${formatTime(item.startTime)}
                      </div>
                      <div class="flex items-center gap-2 mt-2">
                        <span class="px-2 py-0.5 rounded-md bg-iosBlue/10 text-iosBlue text-[11px] font-semibold">
                          ${item.duration}
                        </span>
                        <span class="px-2 py-0.5 rounded-md bg-gray-100 dark:bg-iosCardDarkElevated text-gray-600 dark:text-gray-300 text-[11px] font-medium">
                          ${totalSets} series
                        </span>
                      </div>
                    </div>
                    <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
                    </svg>
                  </button>
                `;
              }).join('')}
            </div>
          `}
        </div>
      `;
    }

    function openHistoryDetailModal(recordId) {
      const record = state.history.find(h => h.id === recordId);
      if (!record) return;

      openModal(`
        <div class="bg-iosCardLight dark:bg-iosCardDark w-full max-w-md rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[88vh] flex flex-col animate-slide-up">
          <div class="w-10 h-1 bg-gray-300 dark:bg-gray-700 rounded-full mx-auto mb-3 sm:hidden"></div>
          <div class="flex items-start justify-between mb-3">
            <div>
              <h3 class="text-lg font-bold">${escapeHtml(record.routineName)}</h3>
              <p class="text-xs text-gray-500 dark:text-gray-400 capitalize">
                ${formatDate(record.startTime)} · ${formatTime(record.startTime)} - ${formatTime(record.endTime)} (${record.duration})
              </p>
            </div>
            <button onclick="closeModal()" class="w-8 h-8 rounded-full bg-gray-100 dark:bg-iosCardDarkElevated flex items-center justify-center text-gray-500">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>

          <div class="overflow-y-auto flex-1 space-y-3 pr-1 my-2">
            ${record.exercises.map(ex => `
              <div class="p-3 rounded-xl bg-gray-50 dark:bg-iosCardDarkElevated">
                <div class="font-semibold text-sm mb-1.5">${escapeHtml(ex.name)}</div>
                ${!ex.sets || ex.sets.length === 0 ? `
                  <p class="text-xs text-gray-400">Sin series</p>
                ` : `
                  <div class="flex flex-wrap gap-1.5">
                    ${ex.sets.map(s => `
                      <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-white dark:bg-iosCardDark border border-gray-200 dark:border-gray-700 text-xs font-semibold">
                        ${ex.isTimed ? `${s.reps || 0}s` : `${s.reps || 0}×${s.weight || 0} kg`}
                        ${s.restSeconds ? `<span class="text-[10px] font-medium text-iosOrange">(${formatRestSeconds(s.restSeconds)})</span>` : ''}
                      </span>
                    `).join('')}
                  </div>
                `}
              </div>
            `).join('')}
          </div>

          <div class="pt-3 mt-2 border-t border-gray-100 dark:border-gray-800 space-y-2">
            <button onclick="openExportDayModal('${record.id}')"
              class="w-full py-3 rounded-2xl bg-iosBlue text-white font-semibold text-sm active:scale-[0.98] transition">
              Exportar este día
            </button>
            <button onclick="confirmDeleteHistory('${record.id}')"
              class="w-full py-2.5 rounded-xl text-iosRed font-semibold text-xs active:opacity-60">
              Eliminar registro
            </button>
          </div>
        </div>
      `, true);
    }

    function openExportDayModal(recordId) {
      const record = state.history.find(h => h.id === recordId);
      if (!record) return;
      exportState = {
        title: 'Exportar día',
        filename: `entrenamiento-${formatDateShort(record.startTime).replace(/\//g, '-')}.txt`,
        records: [record],
        includeRest: true
      };
      renderExportModal();
    }

    function openExportAllModal() {
      exportState = {
        title: 'Historial completo',
        filename: 'gymlog-historial-completo.txt',
        records: state.history,
        includeRest: true
      };
      renderExportModal();
    }

    function toggleExportRest(checked) {
      exportState.includeRest = checked;
      const textarea = document.getElementById('export-textarea');
      if (textarea) {
        textarea.value = exportState.records.map(r => formatWorkoutToPlainText(r, exportState.includeRest)).join('\n\n');
      }
    }

    function renderExportModal() {
      const text = exportState.records.map(r => formatWorkoutToPlainText(r, exportState.includeRest)).join('\n\n');
      openModal(`
        <div class="bg-iosCardLight dark:bg-iosCardDark w-full max-w-md rounded-3xl p-5 shadow-2xl animate-fade-in">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-lg font-bold">${escapeHtml(exportState.title)}</h3>
            <button onclick="closeModal()" class="w-8 h-8 rounded-full bg-gray-100 dark:bg-iosCardDarkElevated flex items-center justify-center text-gray-500">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>

          <label class="flex items-center justify-between p-3 mb-3 rounded-2xl bg-gray-50 dark:bg-iosCardDarkElevated cursor-pointer select-none">
            <span class="text-sm font-medium">Incluir tiempos de descanso</span>
            <input type="checkbox" ${exportState.includeRest ? 'checked' : ''}
              onchange="toggleExportRest(this.checked)"
              class="w-5 h-5 accent-iosBlue rounded">
          </label>

          <textarea id="export-textarea" readonly
            class="w-full h-56 p-3 rounded-2xl bg-gray-50 dark:bg-iosCardDarkElevated text-xs font-mono leading-relaxed border border-gray-200 dark:border-gray-700 outline-none resize-none">${escapeHtml(text)}</textarea>
          <div class="grid grid-cols-2 gap-2.5 mt-4">
            <button onclick="handleCopyExport()"
              class="py-3 rounded-2xl bg-iosBlue text-white font-semibold text-sm active:scale-[0.98] transition">
              Copiar texto
            </button>
            <button onclick="handleDownloadExport()"
              class="py-3 rounded-2xl bg-gray-100 dark:bg-iosCardDarkElevated text-gray-800 dark:text-gray-200 font-semibold text-sm active:scale-[0.98] transition">
              Descargar .txt
            </button>
          </div>
        </div>
      `);
    }

    function handleCopyExport() {
      const textarea = document.getElementById('export-textarea');
      if (!textarea) return;
      const ok = copyTextToClipboard(textarea.value);
      showToast(ok ? 'Copiado al portapapeles' : 'No se pudo copiar', ok ? 'success' : 'error');
    }

    function handleDownloadExport() {
      const textarea = document.getElementById('export-textarea');
      if (!textarea) return;
      downloadTxtFile(textarea.value, exportState.filename);
    }

    function downloadTxtFile(content, filename) {
      const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('Archivo .txt descargado');
    }

    function confirmDeleteHistory(recordId) {
      openConfirmModal(
        'Eliminar registro',
        'Esta sesión se eliminará permanentemente de tu historial.',
        'Eliminar',
        () => {
          state.history = state.history.filter(h => h.id !== recordId);
          saveHistory();
          closeModal();
          renderCurrentTab();
          showToast('Registro eliminado', 'info');
        }
      );
    }

    // =========================================================================
    // SISTEMA DE MODALES
    // =========================================================================
    function openModal(innerHtml, bottomSheet = false) {
      const root = document.getElementById('modal-root');
      root.innerHTML = `
        <div id="modal-backdrop" onclick="if(event.target === this) closeModal()"
          class="fixed inset-0 z-40 bg-black/50 backdrop-blur-[2px] flex ${bottomSheet ? 'items-end sm:items-center' : 'items-center'} justify-center p-0 sm:p-4">
          ${innerHtml}
        </div>
      `;
    }

    function closeModal() {
      document.getElementById('modal-root').innerHTML = '';
    }

    function openConfirmModal(title, message, confirmLabel, onConfirm) {
      window._pendingConfirmAction = onConfirm;
      openModal(`
        <div class="bg-iosCardLight dark:bg-iosCardDark w-full max-w-xs rounded-3xl p-5 shadow-2xl text-center animate-fade-in">
          <h3 class="text-base font-bold mb-1.5">${escapeHtml(title)}</h3>
          <p class="text-xs text-gray-500 dark:text-gray-400 mb-5">${escapeHtml(message)}</p>
          <div class="space-y-2">
            <button onclick="executeConfirmAction()"
              class="w-full py-3 rounded-2xl bg-iosRed text-white font-semibold text-sm active:scale-[0.98] transition">
              ${escapeHtml(confirmLabel)}
            </button>
            <button onclick="closeModal()"
              class="w-full py-2.5 rounded-2xl bg-gray-100 dark:bg-iosCardDarkElevated font-semibold text-sm active:scale-[0.98] transition">
              Volver
            </button>
          </div>
        </div>
      `);
    }

    function executeConfirmAction() {
      const fn = window._pendingConfirmAction;
      window._pendingConfirmAction = null;
      closeModal();
      if (typeof fn === 'function') fn();
    }

    // =========================================================================
    // INICIALIZACIÓN
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      initTheme();
      loadData();
      renderCurrentTab();
    });
  </script>
</body>
</html>
