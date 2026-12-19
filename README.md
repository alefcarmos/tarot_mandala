# tarot_mandala
Mandala Astrológica
<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mandala Astrológica • Tarot & Baralho Cigano</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Cinzel (Místico/Títulos) & Inter (Leitura/Formulários) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <!-- SheetJS (xlsx) para importação e exportação real de planilhas Excel -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
  <!-- html2canvas para exportar a Roda da Mandala como imagem PNG -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            serif: ['Cinzel', 'serif'],
          },
          colors: {
            midnight: {
              950: '#070913',
              900: '#0d1124',
              850: '#131832',
              800: '#192040',
              700: '#242e59',
            },
            gold: {
              300: '#f5df99',
              400: '#ecc96b',
              500: '#d4af37',
              600: '#aa8822',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Customizações sutis de scrollbar e efeitos místicos */
    body {
      background-color: #070913;
      background-image: 
        radial-gradient(circle at 15% 15%, rgba(212, 175, 55, 0.06) 0%, transparent 40%),
        radial-gradient(circle at 85% 80%, rgba(99, 102, 241, 0.08) 0%, transparent 45%);
      color: #f1f5f9;
      min-height: 100vh;
    }

    ::-webkit-scrollbar {
      width: 7px;
      height: 7px;
    }
    ::-webkit-scrollbar-track {
      background: #0d1124;
    }
    ::-webkit-scrollbar-thumb {
      background: #242e59;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #d4af37;
    }

    /* Animação suave para dropdowns de autocomplete */
    .dropdown-enter {
      animation: fadeScale 0.14s ease-out forwards;
    }
    @keyframes fadeScale {
      from { opacity: 0; transform: translateY(-4px) scale(0.98); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    /* Efeito de brilho dourado */
    .gold-glow {
      box-shadow: 0 0 25px -5px rgba(212, 175, 55, 0.25);
    }

    @media print {
      .no-print { display: none !important; }
      body { background: #0d1124 !important; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
    }
  </style>
</head>
<body class="antialiased selection:bg-gold-500/30 selection:text-gold-300">

  <!-- Toast / Notificação Flutuante (Substitui alert/confirm) -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- Modal de Confirmação / Leituras Salvas -->
  <div id="modal-backdrop" class="fixed inset-0 bg-black/75 backdrop-blur-sm z-40 hidden items-center justify-center p-4">
    <div id="modal-content" class="bg-midnight-900 border border-gold-500/30 rounded-2xl max-w-2xl w-full p-6 shadow-2xl gold-glow max-h-[85vh] flex flex-col">
      <!-- Conteúdo injetado dinamicamente via JS -->
    </div>
  </div>

  <!-- Cabeçalho Principal -->
  <header class="border-b border-white/10 bg-midnight-950/80 backdrop-blur-md sticky top-0 z-30 no-print">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-4">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-gold-400/20 to-indigo-500/20 border border-gold-400/40 flex items-center justify-center text-gold-400 shadow-inner">
          <i data-lucide="sparkles" class="w-5 h-5"></i>
        </div>
        <div>
          <h1 class="font-serif text-lg sm:text-xl font-bold tracking-wide text-gold-300">
            Mandala Astrológica
          </h1>
          <p class="text-xs text-slate-400">Tarot & Baralho Cigano • Sistema de Tiragens</p>
        </div>
      </div>

      <!-- Barra de Ações Rápidas -->
      <div class="flex flex-wrap items-center gap-2">
        <!-- Indicador de Auto-Save em Tempo Real -->
        <div id="autosave-status" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-midnight-900/90 border border-emerald-500/30 text-[11px] sm:text-xs text-emerald-300 transition">
          <span id="autosave-dot" class="w-2 h-2 rounded-full bg-emerald-400"></span>
          <span id="autosave-text">Salvo automaticamente</span>
        </div>

        <button onclick="createNewReading()" class="px-3 py-2 rounded-xl bg-midnight-800 hover:bg-midnight-700 border border-white/10 text-xs sm:text-sm font-medium text-slate-200 flex items-center gap-1.5 transition cursor-pointer" title="Iniciar uma nova mandala em branco">
          <i data-lucide="file-plus-2" class="w-4 h-4 text-gold-400"></i>
          <span>Nova</span>
        </button>

        <button onclick="openSavedModal()" class="px-3 py-2 rounded-xl bg-midnight-800 hover:bg-midnight-700 border border-white/10 text-xs sm:text-sm font-medium text-slate-200 flex items-center gap-1.5 transition cursor-pointer">
          <i data-lucide="folder-open" class="w-4 h-4 text-indigo-400"></i>
          <span>Salvas (<span id="saved-count">0</span>)</span>
        </button>

        <button onclick="saveCurrentReading(true)" class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-gold-500 to-amber-500 hover:from-gold-400 hover:to-amber-400 text-midnight-950 font-semibold text-xs sm:text-sm flex items-center gap-1.5 shadow-lg shadow-gold-500/20 transition cursor-pointer">
          <i data-lucide="save" class="w-4 h-4"></i>
          <span>Salvar Tiragem</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Container Principal -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 py-6 space-y-6">

    <!-- Seção 1: Dados do Consulente e Exportação -->
    <section class="bg-midnight-900/90 border border-white/10 rounded-2xl p-4 sm:p-6 shadow-xl">
      <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-end">
        <!-- Nome do Consulente -->
        <div class="md:col-span-5">
          <label for="consulente-nome" class="block text-xs font-semibold uppercase tracking-wider text-gold-400/90 mb-1.5">
            Nome do Consulente
          </label>
          <div class="relative">
            <i data-lucide="user" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
            <input type="text" id="consulente-nome" placeholder="Ex: Mayura, Fefito, Nicolly..."
              oninput="updateMeta('consulente', this.value)"
              class="w-full pl-10 pr-4 py-2.5 bg-midnight-950 border border-white/15 rounded-xl text-sm text-white placeholder-slate-500 focus:outline-none focus:border-gold-400 transition" />
          </div>
        </div>

        <!-- Data da Tiragem -->
        <div class="md:col-span-3">
          <label for="tiragem-data" class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">
            Data da Tiragem
          </label>
          <input type="date" id="tiragem-data"
            onchange="updateMeta('data', this.value)"
            class="w-full px-3.5 py-2.5 bg-midnight-950 border border-white/15 rounded-xl text-sm text-white focus:outline-none focus:border-gold-400 transition" />
        </div>

        <!-- Hora da Tiragem -->
        <div class="md:col-span-2">
          <label for="tiragem-hora" class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">
            Hora
          </label>
          <input type="time" id="tiragem-hora"
            onchange="updateMeta('hora', this.value)"
            class="w-full px-3.5 py-2.5 bg-midnight-950 border border-white/15 rounded-xl text-sm text-white focus:outline-none focus:border-gold-400 transition" />
        </div>

        <!-- Menu de Exportação e Importação -->
        <div class="md:col-span-2 flex gap-2">
          <div class="relative w-full" id="export-menu-wrapper">
            <button onclick="toggleExportMenu()" class="w-full px-3.5 py-2.5 rounded-xl bg-indigo-600/20 hover:bg-indigo-600/30 border border-indigo-400/30 text-indigo-200 text-sm font-medium flex items-center justify-center gap-2 transition cursor-pointer">
              <i data-lucide="share-2" class="w-4 h-4"></i>
              <span>Exportar</span>
              <i data-lucide="chevron-down" class="w-3.5 h-3.5"></i>
            </button>

            <!-- Dropdown Exportar / Importar -->
            <div id="export-dropdown" class="hidden absolute right-0 mt-2 w-60 bg-midnight-850 border border-white/15 rounded-xl shadow-2xl py-1.5 z-30 dropdown-enter">
              <button onclick="downloadMandalaImage(); toggleExportMenu()" class="w-full px-4 py-2.5 text-left text-xs sm:text-sm text-gold-300 hover:bg-white/5 flex items-center gap-2.5 cursor-pointer">
                <i data-lucide="image-down" class="w-4 h-4 text-gold-400"></i>
                <div>
                  <div class="font-medium">Baixar Imagem (.png)</div>
                  <div class="text-[11px] text-slate-400">Roda da Mandala completa</div>
                </div>
              </button>
              <button onclick="copyReadingText(); toggleExportMenu()" class="w-full px-4 py-2.5 text-left text-xs sm:text-sm text-slate-200 hover:bg-white/5 flex items-center gap-2.5 cursor-pointer">
                <i data-lucide="copy" class="w-4 h-4 text-emerald-400"></i>
                <div>
                  <div class="font-medium">Copiar Texto (WhatsApp)</div>
                  <div class="text-[11px] text-slate-400">Resumo formatado com emojis</div>
                </div>
              </button>
              <button onclick="exportToExcel(); toggleExportMenu()" class="w-full px-4 py-2.5 text-left text-xs sm:text-sm text-slate-200 hover:bg-white/5 flex items-center gap-2.5 cursor-pointer">
                <i data-lucide="file-spreadsheet" class="w-4 h-4 text-green-400"></i>
                <div>
                  <div class="font-medium">Baixar Planilha (.xlsx)</div>
                  <div class="text-[11px] text-slate-400">Layout exato do Excel</div>
                </div>
              </button>
              <button onclick="exportToCSV(); toggleExportMenu()" class="w-full px-4 py-2.5 text-left text-xs sm:text-sm text-slate-200 hover:bg-white/5 flex items-center gap-2.5 cursor-pointer">
                <i data-lucide="file-text" class="w-4 h-4 text-sky-400"></i>
                <div>
                  <div class="font-medium">Baixar CSV (.csv)</div>
                  <div class="text-[11px] text-slate-400">Compatível com qualquer sistema</div>
                </div>
              </button>
              <div class="border-t border-white/10 my-1"></div>
              <label class="w-full px-4 py-2.5 text-left text-xs sm:text-sm text-gold-300 hover:bg-white/5 flex items-center gap-2.5 cursor-pointer">
                <i data-lucide="upload" class="w-4 h-4 text-gold-400"></i>
                <div>
                  <div class="font-medium">Importar Planilha (.xlsx)</div>
                  <div class="text-[11px] text-slate-400">Carregar arquivo existente</div>
                </div>
                <input type="file" id="import-xlsx-input" accept=".xlsx,.xls,.csv" class="hidden" onchange="importFromExcel(event)" />
              </label>
              <div class="border-t border-white/10 my-1"></div>
              <button onclick="exportBackupJSON(); toggleExportMenu()" class="w-full px-4 py-2.5 text-left text-xs sm:text-sm text-slate-200 hover:bg-white/5 flex items-center gap-2.5 cursor-pointer">
                <i data-lucide="database-backup" class="w-4 h-4 text-indigo-400"></i>
                <div>
                  <div class="font-medium">Backup Completo (.json)</div>
                  <div class="text-[11px] text-slate-400">Salvar todas as tiragens</div>
                </div>
              </button>
              <label class="w-full px-4 py-2.5 text-left text-xs sm:text-sm text-slate-200 hover:bg-white/5 flex items-center gap-2.5 cursor-pointer">
                <i data-lucide="rotate-ccw" class="w-4 h-4 text-amber-400"></i>
                <div>
                  <div class="font-medium">Restaurar Backup (.json)</div>
                  <div class="text-[11px] text-slate-400">Recuperar tiragens salvas</div>
                </div>
                <input type="file" id="import-json-input" accept=".json" class="hidden" onchange="importBackupJSON(event)" />
              </label>
            </div>
          </div>
        </div>
      </div>

      <!-- Barra de Status: Progresso, Soma Cigana e Alertas de Repetição -->
      <div class="mt-4 pt-4 border-t border-white/10 flex flex-wrap items-center justify-between gap-3 text-xs">
        <div class="flex flex-wrap items-center gap-3">
          <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-midnight-950 border border-white/10 text-slate-300">
            <span class="w-2 h-2 rounded-full bg-gold-400"></span>
            Preenchimento: <strong id="progress-text" class="text-white">0/13 casas</strong>
          </span>

          <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-midnight-950 border border-white/10 text-slate-300" title="Soma dos números das cartas ciganas das Casas 1 a 12">
            <i data-lucide="sigma" class="w-3.5 h-3.5 text-gold-400"></i>
            Soma Cigana (1–12): <strong id="cigano-sum-badge" class="text-gold-300">0</strong>
          </span>

          <!-- Alerta de Cartas Repetidas -->
          <div id="duplicate-warning" class="hidden items-center gap-1.5 px-3 py-1 rounded-lg bg-amber-500/15 border border-amber-500/40 text-amber-200">
            <i data-lucide="alert-triangle" class="w-3.5 h-3.5 text-amber-400 shrink-0"></i>
            <span id="duplicate-warning-text">Carta repetida detectada</span>
          </div>
        </div>

        <!-- Botão de Exemplos Pré-preenchidos -->
        <div class="flex items-center gap-2">
          <span class="text-slate-500 hidden sm:inline">Exemplos:</span>
          <button onclick="loadExample('mayura')" class="px-2.5 py-1 rounded-lg bg-white/5 hover:bg-white/10 text-slate-300 transition cursor-pointer">
            Mayura
          </button>
          <button onclick="loadExample('fefito')" class="px-2.5 py-1 rounded-lg bg-white/5 hover:bg-white/10 text-slate-300 transition cursor-pointer">
            Fefito
          </button>
        </div>
      </div>
    </section>

    <!-- Seção 2: Controles de Visualização e Filtro por Trígonos -->
    <section class="flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3 no-print">
      <!-- Alternador de Modo (Tabela Rápida vs Roda Astrológica) -->
      <div class="inline-flex p-1 rounded-xl bg-midnight-900 border border-white/10 self-start">
        <button id="btn-view-table" onclick="switchView('table')" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium flex items-center gap-2 bg-gold-500 text-midnight-950 shadow transition cursor-pointer">
          <i data-lucide="table-2" class="w-4 h-4"></i>
          <span>Preenchimento Rápido</span>
        </button>
        <button id="btn-view-wheel" onclick="switchView('wheel')" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium flex items-center gap-2 text-slate-300 hover:text-white transition cursor-pointer">
          <i data-lucide="compass" class="w-4 h-4"></i>
          <span>Roda da Mandala</span>
        </button>
      </div>

      <!-- Filtro de Trígonos (Elementos) -->
      <div id="trigono-filters" class="flex flex-wrap items-center gap-1.5">
        <span class="text-xs text-slate-400 mr-1 flex items-center gap-1">
          <i data-lucide="filter" class="w-3.5 h-3.5"></i> Trígonos:
        </span>
        <button onclick="setTrigonoFilter('TODOS')" data-filter="TODOS" class="trigono-btn px-3 py-1.5 rounded-xl text-xs font-medium bg-white/15 text-white border border-white/20 transition cursor-pointer">
          Todos (13)
        </button>
        <button onclick="setTrigonoFilter('Fogo')" data-filter="Fogo" class="trigono-btn px-3 py-1.5 rounded-xl text-xs font-medium bg-midnight-900 text-orange-300 border border-orange-500/25 hover:border-orange-500/50 transition cursor-pointer">
          🔥 Fogo (1, 5, 9)
        </button>
        <button onclick="setTrigonoFilter('Terra')" data-filter="Terra" class="trigono-btn px-3 py-1.5 rounded-xl text-xs font-medium bg-midnight-900 text-emerald-300 border border-emerald-500/25 hover:border-emerald-500/50 transition cursor-pointer">
          🌿 Terra (2, 6, 10)
        </button>
        <button onclick="setTrigonoFilter('Ar')" data-filter="Ar" class="trigono-btn px-3 py-1.5 rounded-xl text-xs font-medium bg-midnight-900 text-sky-300 border border-sky-500/25 hover:border-sky-500/50 transition cursor-pointer">
          💨 Ar (3, 7, 11)
        </button>
        <button onclick="setTrigonoFilter('Água')" data-filter="Água" class="trigono-btn px-3 py-1.5 rounded-xl text-xs font-medium bg-midnight-900 text-indigo-300 border border-indigo-500/25 hover:border-indigo-500/50 transition cursor-pointer">
          💧 Água (4, 8, 12)
        </button>
      </div>
    </section>

    <!-- Seção 3A: Modo Tabela / Formulário Rápido -->
    <section id="view-table" class="space-y-3">
      <!-- Cabeçalho Desktop da Tabela -->
      <div class="hidden lg:grid lg:grid-cols-12 gap-3 px-4 py-2.5 bg-midnight-900/90 border border-white/10 rounded-xl text-[11px] font-semibold uppercase tracking-wider text-slate-400">
        <div class="col-span-3">Casa • Tema • Trígono</div>
        <div class="col-span-3">Arcano Maior (22)</div>
        <div class="col-span-3">Arcano Menor (56)</div>
        <div class="col-span-2">Le Normand (36)</div>
        <div class="col-span-1 text-center">Nº / Notas</div>
      </div>

      <!-- Lista das 13 Casas (Renderizada via JS) -->
      <div id="houses-list" class="space-y-2.5"></div>
    </section>

    <!-- Seção 3B: Modo Roda da Mandala Astrológica -->
    <section id="view-wheel" class="hidden space-y-6">
      <div id="mandala-export-card" class="bg-midnight-950/95 border border-gold-500/30 rounded-2xl p-4 sm:p-6 shadow-2xl relative overflow-hidden">
        <!-- Cabeçalho da Roda para Print / Apresentação -->
        <div class="flex flex-wrap items-center justify-between gap-4 pb-4 mb-4 border-b border-gold-500/20 relative z-10">
          <div>
            <span class="text-xs uppercase tracking-widest text-gold-400 font-semibold flex items-center gap-1.5">
              <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
              Mapa Astrológico Celestial da Tiragem
            </span>
            <h2 id="wheel-header-title" class="font-serif text-xl sm:text-2xl font-bold text-white mt-0.5">
              Consulente: Não informado
            </h2>
          </div>
          <div class="flex flex-wrap items-center gap-2.5 text-xs text-slate-300">
            <span id="wheel-header-date" class="px-3 py-1.5 rounded-lg bg-midnight-900/90 border border-gold-500/25 text-gold-200 font-medium"></span>
            <button id="btn-download-wheel-img" onclick="downloadMandalaImage()" class="no-print px-3.5 py-1.5 rounded-lg bg-gradient-to-r from-gold-500 to-amber-500 hover:from-gold-400 hover:to-amber-400 text-midnight-950 font-semibold flex items-center gap-1.5 shadow-md shadow-gold-500/20 transition cursor-pointer">
              <i data-lucide="image-down" class="w-3.5 h-3.5"></i>
              <span>Baixar Imagem (PNG)</span>
            </button>
            <button onclick="window.print()" class="no-print px-3.5 py-1.5 rounded-lg bg-gold-500/20 hover:bg-gold-500/30 border border-gold-400/40 text-gold-200 font-medium flex items-center gap-1.5 transition cursor-pointer">
              <i data-lucide="printer" class="w-3.5 h-3.5"></i>
              <span>Imprimir / PDF</span>
            </button>
          </div>
        </div>

        <!-- Container da Roda Circular Celestial -->
        <div class="relative w-full overflow-x-auto pb-2">
          <div id="mandala-wheel-canvas" class="relative mx-auto w-[1120px] h-[1120px] select-none rounded-full">
            <!-- SVG de Alta Precisão: Mapa Astrológico, Anel Zodiacal, Graus, Constelações e Geometria Sagrada -->
            <svg viewBox="0 0 1120 1120" class="absolute inset-0 w-full h-full pointer-events-none">
              <defs>
                <!-- Fundo Cósmico Profundo -->
                <radialGradient id="cosmicBg" cx="50%" cy="50%" r="50%">
                  <stop offset="0%" stop-color="#191e42" />
                  <stop offset="48%" stop-color="#0e132b" />
                  <stop offset="82%" stop-color="#080b1a" />
                  <stop offset="100%" stop-color="#050711" />
                </radialGradient>

                <!-- Brilho Solar/Lunar Central -->
                <radialGradient id="centerGlow" cx="50%" cy="50%" r="50%">
                  <stop offset="0%" stop-color="#f5df99" stop-opacity="0.32" />
                  <stop offset="45%" stop-color="#d4af37" stop-opacity="0.14" />
                  <stop offset="75%" stop-color="#6366f1" stop-opacity="0.06" />
                  <stop offset="100%" stop-color="#0d1124" stop-opacity="0" />
                </radialGradient>

                <!-- Gradiente Dourado Metálico para Anéis -->
                <linearGradient id="goldRing" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#f5df99" stop-opacity="0.75" />
                  <stop offset="50%" stop-color="#d4af37" stop-opacity="0.45" />
                  <stop offset="100%" stop-color="#aa8822" stop-opacity="0.75" />
                </linearGradient>

                <!-- Filtro de Brilho Suave Estelar -->
                <filter id="starGlow" x="-30%" y="-30%" width="160%" height="160%">
                  <feGaussianBlur stdDeviation="1.8" result="blur" />
                  <feMerge>
                    <feMergeNode in="blur" />
                    <feMergeNode in="SourceGraphic" />
                  </feMerge>
                </filter>

                <!-- Máscara Circular do Mapa -->
                <clipPath id="wheelClip">
                  <circle cx="560" cy="560" r="552" />
                </clipPath>
              </defs>

              <!-- Base Circular Cósmica -->
              <g clip-path="url(#wheelClip)">
                <circle cx="560" cy="560" r="552" fill="url(#cosmicBg)" />

                <!-- Nebulosas Sutis em Índigo e Âmbar -->
                <ellipse cx="370" cy="330" rx="250" ry="160" transform="rotate(-25 370 330)" fill="rgba(99, 102, 241, 0.06)" />
                <ellipse cx="760" cy="770" rx="270" ry="170" transform="rotate(-25 760 770)" fill="rgba(212, 175, 55, 0.05)" />

                <!-- Camada de Estrelas e Constelações (Gerada via JS) -->
                <g id="wheel-stars" filter="url(#starGlow)"></g>

                <!-- Anel Zodiacal Externo (Faixa dos 12 Signos) -->
                <circle cx="560" cy="560" r="548" fill="none" stroke="url(#goldRing)" stroke-width="2" />
                <circle cx="560" cy="560" r="535" fill="rgba(13, 17, 36, 0.55)" stroke="rgba(212, 175, 55, 0.35)" stroke-width="1" />
                <circle cx="560" cy="560" r="490" fill="none" stroke="url(#goldRing)" stroke-width="1.5" />

                <!-- Régua de Graus Astrológicos (360° divididos em marcas de 5° e 10°) -->
                <g id="wheel-degree-ticks"></g>

                <!-- Signos do Zodíaco e Glifos nos 12 Setores -->
                <g id="wheel-zodiac-ring"></g>

                <!-- Anéis Intermediários das Casas -->
                <circle cx="560" cy="560" r="395" fill="none" stroke="rgba(212, 175, 55, 0.16)" stroke-width="1" stroke-dasharray="4 6" />
                <circle cx="560" cy="560" r="295" fill="none" stroke="rgba(148, 163, 184, 0.12)" stroke-width="1" />

                <!-- Geometria Sagrada Astrológica (Trígonos dos Elementos e Estrela de 12 Pontas) -->
                <g id="wheel-sacred-geometry" opacity="0.55"></g>

                <!-- Cúspides das 12 Casas Radiando do Centro -->
                <g id="wheel-spokes"></g>

                <!-- Aura Solar/Lunar Central (Casa 0) -->
                <circle cx="560" cy="560" r="195" fill="url(#centerGlow)" />
                <circle cx="560" cy="560" r="142" fill="none" stroke="url(#goldRing)" stroke-width="1.5" stroke-dasharray="3 3" />
              </g>
            </svg>

            <!-- Cards das 12 Casas + Casa 0 Central injetados via JS -->
            <div id="wheel-nodes" class="absolute inset-0"></div>
          </div>
        </div>
        <p class="text-center text-xs text-slate-400 mt-3 flex items-center justify-center gap-1.5">
          <i data-lucide="mouse-pointer-click" class="w-3.5 h-3.5 text-gold-400"></i>
          <span>Clique em qualquer casa na roda para editar suas cartas ou adicionar anotações rapidamente.</span>
        </p>
      </div>
    </section>

  </main>

  <script>
    // =========================================================================
    // 1. BASE DE DADOS FIXA (ESTRUTURA DA PLANILHA & BARALHOS COMPLETOS)
    // =========================================================================

    const HOUSES_CONFIG = [
      { id: 1,  casa: 'Casa 1',  tema: 'Disposição Geral',  trigono: 'Fogo' },
      { id: 2,  casa: 'Casa 2',  tema: 'Finanças',          trigono: 'Terra' },
      { id: 3,  casa: 'Casa 3',  tema: 'Cotidiano',         trigono: 'Ar' },
      { id: 4,  casa: 'Casa 4',  tema: 'O Lar',             trigono: 'Água' },
      { id: 5,  casa: 'Casa 5',  tema: 'Prazeres',          trigono: 'Fogo' },
      { id: 6,  casa: 'Casa 6',  tema: 'Trabalho',          trigono: 'Terra' },
      { id: 7,  casa: 'Casa 7',  tema: 'Amor',              trigono: 'Ar' },
      { id: 8,  casa: 'Casa 8',  tema: 'Tabu',              trigono: 'Água' },
      { id: 9,  casa: 'Casa 9',  tema: 'Espiritualidade',   trigono: 'Fogo' },
      { id: 10, casa: 'Casa 10', tema: 'Reconhecimento',    trigono: 'Terra' },
      { id: 11, casa: 'Casa 11', tema: 'Amizades',          trigono: 'Ar' },
      { id: 12, casa: 'Casa 12', tema: 'Esperanças e Medos',trigono: 'Água' },
      { id: 0,  casa: 'Casa 0',  tema: 'Mensagem Oculta',   trigono: 'Carta Oculta' }
    ];

    const ARCANOS_MAIORES = [
      "O Louco", "O Mago", "A Sacerdotisa", "A Imperatriz", "O Imperador",
      "O Hierofante", "Os Enamorados", "O Carro", "A Força", "O Eremita",
      "A Roda da Fortuna", "A Justiça", "O Enforcado", "A Morte", "A Temperança",
      "O Diabo", "A Torre", "A Estrela", "A Lua", "O Sol", "O Julgamento", "O Mundo"
    ];

    const NAIPES = ["Paus", "Copas", "Espadas", "Ouros"];
    const VALORES_MENORES = [
      "Ás", "2", "3", "4", "5", "6", "7", "8", "9", "10",
      "Valete", "Cavaleiro", "Rainha", "Rei"
    ];
    const ARCANOS_MENORES = [];
    NAIPES.forEach(naipe => {
      VALORES_MENORES.forEach(valor => {
        ARCANOS_MENORES.push(`${valor} de ${naipe}`);
      });
    });

    const LENORMAND_CARDS = [
      { num: 1,  nome: "1 - O Cavaleiro" },
      { num: 2,  nome: "2 - Os Trevos" },
      { num: 3,  nome: "3 - O Navio" },
      { num: 4,  nome: "4 - A Casa" },
      { num: 5,  nome: "5 - A Árvore" },
      { num: 6,  nome: "6 - As Nuvens" },
      { num: 7,  nome: "7 - A Serpente" },
      { num: 8,  nome: "8 - O Caixão" },
      { num: 9,  nome: "9 - O Buquê" },
      { num: 10, nome: "10 - A Foice" },
      { num: 11, nome: "11 - O Chicote" },
      { num: 12, nome: "12 - Os Pássaros" },
      { num: 13, nome: "13 - A Criança" },
      { num: 14, nome: "14 - A Raposa" },
      { num: 15, nome: "15 - O Urso" },
      { num: 16, nome: "16 - As Estrelas" },
      { num: 17, nome: "17 - A Cegonha" },
      { num: 18, nome: "18 - O Cão" },
      { num: 19, nome: "19 - A Torre" },
      { num: 20, nome: "20 - O Jardim" },
      { num: 21, nome: "21 - A Montanha" },
      { num: 22, nome: "22 - Os Caminhos" },
      { num: 23, nome: "23 - Os Ratos" },
      { num: 24, nome: "24 - O Coração" },
      { num: 25, nome: "25 - O Anel" },
      { num: 26, nome: "26 - Os Livros" },
      { num: 27, nome: "27 - A Carta" },
      { num: 28, nome: "28 - O Homem" },
      { num: 29, nome: "29 - A Mulher" },
      { num: 30, nome: "30 - Os Lírios" },
      { num: 31, nome: "31 - O Sol" },
      { num: 32, nome: "32 - A Lua" },
      { num: 33, nome: "33 - A Chave" },
      { num: 34, nome: "34 - Os Peixes" },
      { num: 35, nome: "35 - A Âncora" },
      { num: 36, nome: "36 - A Cruz" }
    ];

    // Estilos visuais por Trígono
    const TRIGONO_STYLES = {
      'Fogo': {
        badge: 'bg-orange-500/15 text-orange-300 border-orange-500/30',
        border: 'border-l-orange-500',
        dot: 'bg-orange-400',
        icon: '🔥'
      },
      'Terra': {
        badge: 'bg-emerald-500/15 text-emerald-300 border-emerald-500/30',
        border: 'border-l-emerald-500',
        dot: 'bg-emerald-400',
        icon: '🌿'
      },
      'Ar': {
        badge: 'bg-sky-500/15 text-sky-300 border-sky-500/30',
        border: 'border-l-sky-500',
        dot: 'bg-sky-400',
        icon: '💨'
      },
      'Água': {
        badge: 'bg-indigo-500/15 text-indigo-300 border-indigo-500/30',
        border: 'border-l-indigo-500',
        dot: 'bg-indigo-400',
        icon: '💧'
      },
      'Carta Oculta': {
        badge: 'bg-gold-500/20 text-gold-300 border-gold-500/40',
        border: 'border-l-gold-400',
        dot: 'bg-gold-400',
        icon: '✨'
      }
    };

    // =========================================================================
    // 2. ESTADO DA APLICAÇÃO
    // =========================================================================

    const STORAGE_KEY = 'mandalas_astrologicas_db_v1';
    const ACTIVE_DRAFT_KEY = 'mandalas_astrologicas_active_v1';

    let currentReading = createBlankReading();
    let currentView = 'table'; // 'table' | 'wheel'
    let activeTrigonoFilter = 'TODOS';
    let expandedNotes = {}; // { [houseId]: boolean }
    let ignoreDuplicates = false;
    let autoSaveTimer = null;

    // =========================================================================
    // 3. FUNÇÕES AUXILIARES DE CRIAÇÃO, CÁLCULO E VALIDAÇÃO
    // =========================================================================

    function createBlankReading() {
      const now = new Date();
      const dateStr = now.toISOString().slice(0, 10);
      const timeStr = now.toTimeString().slice(0, 5);
      return {
        id: 'mandala_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7),
        consulente: '',
        data: dateStr,
        hora: timeStr,
        updatedAt: now.toISOString(),
        casas: HOUSES_CONFIG.map(h => ({
          id: h.id,
          arcanoMaior: '',
          arcanoMenor: '',
          lenormand: '',
          numeroCigano: '',
          notas: ''
        }))
      };
    }

    function extractLenormandNumber(value) {
      if (!value) return '';
      const str = String(value).trim();
      const matchPrefix = str.match(/^(\d{1,2})\s*[-–]/);
      if (matchPrefix) return Number(matchPrefix[1]);

      const norm = str.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '');
      const found = LENORMAND_CARDS.find(c => {
        const cNorm = c.nome.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '');
        return cNorm === norm || cNorm.endsWith(norm);
      });
      return found ? found.num : '';
    }

    function calculateSum1To12() {
      return currentReading.casas
        .filter(c => c.id >= 1 && c.id <= 12)
        .reduce((acc, c) => {
          const n = parseInt(c.numeroCigano, 10);
          return acc + (isNaN(n) ? 0 : n);
        }, 0);
    }

    function isCardDuplicate(field, value) {
      if (ignoreDuplicates) return false;
      const val = (value || '').trim().toLowerCase();
      if (!val) return false;
      const count = currentReading.casas.filter(c => (c[field] || '').trim().toLowerCase() === val).length;
      return count > 1;
    }

    function updateStatusIndicators() {
      const filledCount = currentReading.casas.filter(c =>
        (c.arcanoMaior || '').trim() !== '' ||
        (c.arcanoMenor || '').trim() !== '' ||
        (c.lenormand || '').trim() !== ''
      ).length;

      const progressEl = document.getElementById('progress-text');
      if (progressEl) progressEl.textContent = `${filledCount}/13 casas`;

      const sum = calculateSum1To12();
      const sumEl = document.getElementById('cigano-sum-badge');
      if (sumEl) sumEl.textContent = String(sum);

      const duplicates = [];
      ['arcanoMaior', 'arcanoMenor', 'lenormand'].forEach(field => {
        const seen = new Map();
        currentReading.casas.forEach(c => {
          const raw = (c[field] || '').trim();
          const key = raw.toLowerCase();
          if (!key) return;
          if (seen.has(key)) {
            if (!duplicates.includes(raw)) duplicates.push(raw);
          } else {
            seen.set(key, true);
          }
        });
      });

      const warnBox = document.getElementById('duplicate-warning');
      const warnText = document.getElementById('duplicate-warning-text');
      if (warnBox && warnText) {
        if (duplicates.length > 0 && !ignoreDuplicates) {
          warnBox.classList.remove('hidden');
          warnBox.classList.add('inline-flex');
          warnText.textContent = `Repetida(s): ${duplicates.join(', ')}`;
        } else {
          warnBox.classList.add('hidden');
          warnBox.classList.remove('inline-flex');
        }
      }
    }

    // =========================================================================
    // 4. TOASTS E MODAIS GLOBAIS
    // =========================================================================

    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      if (!container) return;

      const styles = {
        success: 'bg-emerald-950/95 border-emerald-500/50 text-emerald-200',
        warning: 'bg-amber-950/95 border-amber-500/50 text-amber-200',
        error: 'bg-rose-950/95 border-rose-500/50 text-rose-200',
        info: 'bg-midnight-900/95 border-gold-500/40 text-slate-200'
      };

      const toast = document.createElement('div');
      toast.className = `pointer-events-auto px-4 py-2.5 rounded-xl border shadow-xl text-xs sm:text-sm font-medium backdrop-blur-md transition-all duration-300 ${styles[type] || styles.info}`;
      toast.textContent = message;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(6px)';
        setTimeout(() => toast.remove(), 300);
      }, 3200);
    }

    function openModal(htmlContent) {
      const backdrop = document.getElementById('modal-backdrop');
      const content = document.getElementById('modal-content');
      if (!backdrop || !content) return;
      content.innerHTML = htmlContent;
      backdrop.classList.remove('hidden');
      backdrop.classList.add('flex');
      lucide.createIcons({ nodes: [content] });
    }

    function closeModal() {
      const backdrop = document.getElementById('modal-backdrop');
      if (!backdrop) return;
      backdrop.classList.add('hidden');
      backdrop.classList.remove('flex');
    }

    document.getElementById('modal-backdrop')?.addEventListener('click', (e) => {
      if (e.target.id === 'modal-backdrop') closeModal();
    });

    // =========================================================================
    // 5. ATUALIZAÇÃO DE DADOS DA LEITURA & AUTO-SAVE EM TEMPO REAL
    // =========================================================================

    function setAutoSaveIndicator(state, timeStr = '') {
      const box = document.getElementById('autosave-status');
      const dot = document.getElementById('autosave-dot');
      const text = document.getElementById('autosave-text');
      if (!box || !dot || !text) return;

      if (state === 'saving') {
        box.className = 'inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-amber-500/15 border border-amber-400/40 text-[11px] sm:text-xs text-amber-200 transition';
        dot.className = 'w-2 h-2 rounded-full bg-amber-400 animate-pulse';
        text.textContent = 'Salvando...';
      } else {
        box.className = 'inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-midnight-900/90 border border-emerald-500/30 text-[11px] sm:text-xs text-emerald-300 transition';
        dot.className = 'w-2 h-2 rounded-full bg-emerald-400';
        text.textContent = timeStr ? `Salvo às ${timeStr}` : 'Salvo automaticamente';
      }
    }

    function hasAnyContent(reading) {
      if (!reading) return false;
      if ((reading.consulente || '').trim().length > 0) return true;
      return (reading.casas || []).some(c =>
        (c.arcanoMaior || '').trim() !== '' ||
        (c.arcanoMenor || '').trim() !== '' ||
        (c.lenormand || '').trim() !== '' ||
        (c.numeroCigano || '').trim() !== '' ||
        (c.notas || '').trim() !== ''
      );
    }

    function persistActiveAndLibrary(forceLibrary = false) {
      try {
        const now = new Date();
        const timeStr = now.toTimeString().slice(0, 5);
        const copy = JSON.parse(JSON.stringify(currentReading));
        copy.updatedAt = now.toISOString();

        // 1. Sempre salva o rascunho ativo imediatamente
        localStorage.setItem(ACTIVE_DRAFT_KEY, JSON.stringify(copy));

        // 2. Atualiza ou insere automaticamente na lista de "Tiragens Salvas"
        const list = getSavedReadings();
        const idx = list.findIndex(item => item.id === copy.id);
        const hasName = (copy.consulente || '').trim().length > 0;
        const filledCards = copy.casas.filter(c => c.arcanoMaior || c.arcanoMenor || c.lenormand || c.notas).length;

        if (idx >= 0) {
          list[idx] = copy;
          localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
        } else if (forceLibrary || hasName || filledCards > 0) {
          list.unshift(copy);
          localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
        }

        updateSavedCountBadge();
        setAutoSaveIndicator('saved', timeStr);
      } catch (err) {
        console.error('Erro ao salvar automaticamente:', err);
      }
    }

    function triggerAutoSave() {
      setAutoSaveIndicator('saving');
      clearTimeout(autoSaveTimer);
      autoSaveTimer = setTimeout(() => {
        persistActiveAndLibrary(false);
      }, 280);
    }

    function updateMeta(field, value) {
      currentReading[field] = value;
      triggerAutoSave();
      if (currentView === 'wheel') renderWheel();
    }

    function updateHouseField(houseId, field, value) {
      const house = currentReading.casas.find(c => c.id === houseId);
      if (!house) return;

      house[field] = value;
      ignoreDuplicates = false; // reativa verificação ao alterar cartas

      // Se alterou Baralho Cigano, preenche automaticamente o número
      if (field === 'lenormand') {
        const extracted = extractLenormandNumber(value);
        if (extracted !== '') {
          house.numeroCigano = String(extracted);
          const numInput = document.getElementById(`num-cigano-${houseId}`);
          if (numInput) numInput.value = house.numeroCigano;
        } else if (value.trim() === '') {
          house.numeroCigano = '';
          const numInput = document.getElementById(`num-cigano-${houseId}`);
          if (numInput) numInput.value = '';
        }
      }

      triggerAutoSave();
      updateStatusIndicators();
      highlightDuplicateInputs();
    }

    function highlightDuplicateInputs() {
      currentReading.casas.forEach(c => {
        ['arcanoMaior', 'arcanoMenor', 'lenormand'].forEach(field => {
          const el = document.getElementById(`input-${field}-${c.id}`);
          if (!el) return;
          if (isCardDuplicate(field, c[field])) {
            el.classList.add('border-amber-400', 'bg-amber-500/10');
            el.classList.remove('border-white/15');
          } else {
            el.classList.remove('border-amber-400', 'bg-amber-500/10');
            el.classList.add('border-white/15');
          }
        });
      });
    }

    function toggleNotes(houseId) {
      expandedNotes[houseId] = !expandedNotes[houseId];
      const box = document.getElementById(`notes-box-${houseId}`);
      if (box) {
        box.classList.toggle('hidden', !expandedNotes[houseId]);
        if (expandedNotes[houseId]) {
          box.querySelector('textarea')?.focus();
        }
      }
    }

    function applySumToHouse0() {
      const sum = calculateSum1To12();
      const house0 = currentReading.casas.find(c => c.id === 0);
      if (house0) {
        house0.numeroCigano = String(sum);
        const input = document.getElementById('num-cigano-0');
        if (input) input.value = String(sum);
        triggerAutoSave();
        showToast(`Soma das 12 casas (${sum}) aplicada à Casa 0!`, 'success');
      }
    }

    // =========================================================================
    // 6. COMPONENTE DE AUTOCOMPLETE DIGITÁVEL RÁPIDO
    // =========================================================================

    let activeDropdownId = null;

    function getOptionsForField(field) {
      if (field === 'arcanoMaior') return ARCANOS_MAIORES;
      if (field === 'arcanoMenor') return ARCANOS_MENORES;
      if (field === 'lenormand') return LENORMAND_CARDS.map(c => c.nome);
      return [];
    }

    function openAutocomplete(houseId, field) {
      closeAllAutocompletes();
      const dropdown = document.getElementById(`dropdown-${field}-${houseId}`);
      const input = document.getElementById(`input-${field}-${houseId}`);
      if (!dropdown || !input) return;

      activeDropdownId = `dropdown-${field}-${houseId}`;
      filterAutocomplete(houseId, field, input.value);
      dropdown.classList.remove('hidden');
    }

    function filterAutocomplete(houseId, field, query) {
      const dropdown = document.getElementById(`dropdown-${field}-${houseId}`);
      if (!dropdown) return;

      const options = getOptionsForField(field);
      const q = (query || '').toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "");

      const filtered = options.filter(opt => {
        const normOpt = opt.toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "");
        return normOpt.includes(q);
      });

      if (filtered.length === 0) {
        dropdown.innerHTML = `<div class="px-3 py-2 text-xs text-slate-400 italic">Nenhuma carta encontrada. Pressione Enter para manter texto livre.</div>`;
        return;
      }

      dropdown.innerHTML = filtered.map(opt => `
        <button type="button"
          onmousedown="selectAutocompleteOption(${houseId}, '${field}', '${opt.replace(/'/g, "\\'")}')"
          class="w-full text-left px-3 py-2 text-xs text-slate-200 hover:bg-gold-500/20 hover:text-gold-200 transition flex items-center justify-between cursor-pointer">
          <span>${opt}</span>
        </button>
      `).join('');
    }

    function selectAutocompleteOption(houseId, field, value) {
      const input = document.getElementById(`input-${field}-${houseId}`);
      if (input) input.value = value;
      updateHouseField(houseId, field, value);
      closeAllAutocompletes();
    }

    function clearField(houseId, field) {
      const input = document.getElementById(`input-${field}-${houseId}`);
      if (input) input.value = '';
      updateHouseField(houseId, field, '');
      if (field === 'lenormand') {
        const numInput = document.getElementById(`num-cigano-${houseId}`);
        if (numInput) numInput.value = '';
      }
    }

    function closeAllAutocompletes() {
      document.querySelectorAll('.autocomplete-list').forEach(el => el.classList.add('hidden'));
      activeDropdownId = null;
    }

    document.addEventListener('click', (e) => {
      if (!e.target.closest('.autocomplete-wrapper')) {
        closeAllAutocompletes();
      }
      if (!e.target.closest('#export-menu-wrapper')) {
        document.getElementById('export-dropdown')?.classList.add('hidden');
      }
    });

    function toggleExportMenu() {
      document.getElementById('export-dropdown').classList.toggle('hidden');
    }

    // =========================================================================
    // 7. RENDERIZAÇÃO DA TABELA / FORMULÁRIO RÁPIDO
    // =========================================================================

    function renderHousesTable() {
      const container = document.getElementById('houses-list');
      const filteredConfig = HOUSES_CONFIG.filter(h => {
        if (activeTrigonoFilter === 'TODOS') return true;
        return h.trigono === activeTrigonoFilter;
      });

      container.innerHTML = filteredConfig.map(cfg => {
        const data = currentReading.casas.find(c => c.id === cfg.id) || {
          id: cfg.id, arcanoMaior: '', arcanoMenor: '', lenormand: '', numeroCigano: '', notas: ''
        };
        const style = TRIGONO_STYLES[cfg.trigono] || TRIGONO_STYLES['Carta Oculta'];
        const isHouse0 = cfg.id === 0;
        const hasNotes = Boolean(data.notas && data.notas.trim().length > 0);
        const isNotesOpen = Boolean(expandedNotes[cfg.id]);
        const sum1To12 = calculateSum1To12();

        return `
          <div id="house-card-${cfg.id}" class="bg-midnight-900/95 border ${isHouse0 ? 'border-gold-500/40 bg-gradient-to-r from-midnight-900 via-midnight-900 to-gold-500/5' : 'border-white/10'} border-l-4 ${style.border} rounded-2xl p-3.5 sm:p-4 shadow-md transition hover:border-white/20">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-3 items-center">
              
              <!-- Coluna 1: Casa, Tema e Trígono -->
              <div class="lg:col-span-3 flex items-center justify-between lg:justify-start gap-2.5">
                <div class="flex items-center gap-2.5">
                  <span class="w-8 h-8 rounded-xl ${isHouse0 ? 'bg-gold-500 text-midnight-950 font-bold' : 'bg-midnight-950 text-gold-300 font-semibold border border-white/10'} flex items-center justify-center text-xs shrink-0">
                    ${cfg.id}
                  </span>
                  <div>
                    <div class="flex items-center gap-1.5">
                      <span class="font-semibold text-sm text-white">${cfg.tema}</span>
                    </div>
                    <div class="flex items-center gap-1.5 mt-0.5">
                      <span class="text-[11px] text-slate-400">${cfg.casa}</span>
                      <span class="text-slate-600">•</span>
                      <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-medium border ${style.badge}">
                        ${style.icon} ${cfg.trigono}
                      </span>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Coluna 2: Arcano Maior -->
              <div class="lg:col-span-3 autocomplete-wrapper relative">
                <label class="block lg:hidden text-[10px] font-semibold uppercase tracking-wider text-slate-400 mb-1">Arcano Maior</label>
                <div class="relative">
                  <input type="text"
                    id="input-arcanoMaior-${cfg.id}"
                    value="${escapeHtml(data.arcanoMaior)}"
                    placeholder="Arcano Maior..."
                    autocomplete="off"
                    onfocus="openAutocomplete(${cfg.id}, 'arcanoMaior')"
                    oninput="updateHouseField(${cfg.id}, 'arcanoMaior', this.value); filterAutocomplete(${cfg.id}, 'arcanoMaior', this.value)"
                    onkeydown="if(event.key==='Escape') closeAllAutocompletes()"
                    class="w-full pl-3 pr-7 py-2 bg-midnight-950 border ${isCardDuplicate('arcanoMaior', data.arcanoMaior) ? 'border-amber-400 bg-amber-500/10' : 'border-white/15'} rounded-xl text-xs sm:text-sm text-white placeholder-slate-500 focus:outline-none focus:border-gold-400 transition" />
                  ${data.arcanoMaior ? `<button type="button" onclick="clearField(${cfg.id}, 'arcanoMaior')" class="absolute right-2 top-1/2 -translate-y-1/2 text-slate-500 hover:text-slate-300 cursor-pointer"><i data-lucide="x" class="w-3.5 h-3.5"></i></button>` : ''}
                </div>
                <div id="dropdown-arcanoMaior-${cfg.id}" class="autocomplete-list hidden absolute left-0 right-0 mt-1 max-h-52 overflow-y-auto bg-midnight-850 border border-gold-500/30 rounded-xl shadow-2xl z-30 dropdown-enter"></div>
              </div>

              <!-- Coluna 3: Arcano Menor -->
              <div class="lg:col-span-3 autocomplete-wrapper relative">
                <label class="block lg:hidden text-[10px] font-semibold uppercase tracking-wider text-slate-400 mb-1">Arcano Menor</label>
                <div class="relative">
                  <input type="text"
                    id="input-arcanoMenor-${cfg.id}"
                    value="${escapeHtml(data.arcanoMenor)}"
                    placeholder="Arcano Menor..."
                    autocomplete="off"
                    onfocus="openAutocomplete(${cfg.id}, 'arcanoMenor')"
                    oninput="updateHouseField(${cfg.id}, 'arcanoMenor', this.value); filterAutocomplete(${cfg.id}, 'arcanoMenor', this.value)"
                    onkeydown="if(event.key==='Escape') closeAllAutocompletes()"
                    class="w-full pl-3 pr-7 py-2 bg-midnight-950 border ${isCardDuplicate('arcanoMenor', data.arcanoMenor) ? 'border-amber-400 bg-amber-500/10' : 'border-white/15'} rounded-xl text-xs sm:text-sm text-white placeholder-slate-500 focus:outline-none focus:border-gold-400 transition" />
                  ${data.arcanoMenor ? `<button type="button" onclick="clearField(${cfg.id}, 'arcanoMenor')" class="absolute right-2 top-1/2 -translate-y-1/2 text-slate-500 hover:text-slate-300 cursor-pointer"><i data-lucide="x" class="w-3.5 h-3.5"></i></button>` : ''}
                </div>
                <div id="dropdown-arcanoMenor-${cfg.id}" class="autocomplete-list hidden absolute left-0 right-0 mt-1 max-h-52 overflow-y-auto bg-midnight-850 border border-gold-500/30 rounded-xl shadow-2xl z-30 dropdown-enter"></div>
              </div>

              <!-- Coluna 4: Baralho Cigano (Le Normand) -->
              <div class="lg:col-span-2 autocomplete-wrapper relative">
                <label class="block lg:hidden text-[10px] font-semibold uppercase tracking-wider text-slate-400 mb-1">Baralho Cigano (Le Normand)</label>
                <div class="relative">
                  <input type="text"
                    id="input-lenormand-${cfg.id}"
                    value="${escapeHtml(data.lenormand)}"
                    placeholder="Le Normand..."
                    autocomplete="off"
                    onfocus="openAutocomplete(${cfg.id}, 'lenormand')"
                    oninput="updateHouseField(${cfg.id}, 'lenormand', this.value); filterAutocomplete(${cfg.id}, 'lenormand', this.value)"
                    onkeydown="if(event.key==='Escape') closeAllAutocompletes()"
                    class="w-full pl-3 pr-7 py-2 bg-midnight-950 border ${isCardDuplicate('lenormand', data.lenormand) ? 'border-amber-400 bg-amber-500/10' : 'border-white/15'} rounded-xl text-xs sm:text-sm text-white placeholder-slate-500 focus:outline-none focus:border-gold-400 transition" />
                  ${data.lenormand ? `<button type="button" onclick="clearField(${cfg.id}, 'lenormand')" class="absolute right-2 top-1/2 -translate-y-1/2 text-slate-500 hover:text-slate-300 cursor-pointer"><i data-lucide="x" class="w-3.5 h-3.5"></i></button>` : ''}
                </div>
                <div id="dropdown-lenormand-${cfg.id}" class="autocomplete-list hidden absolute left-0 right-0 mt-1 max-h-52 overflow-y-auto bg-midnight-850 border border-gold-500/30 rounded-xl shadow-2xl z-30 dropdown-enter"></div>
              </div>

              <!-- Coluna 5: Número Cigano & Botão de Notas -->
              <div class="lg:col-span-1 flex items-center justify-between lg:justify-end gap-1.5">
                <div class="flex items-center gap-1 flex-1 lg:flex-initial">
                  <label class="lg:hidden text-[10px] font-semibold uppercase tracking-wider text-slate-400 mr-1">Nº:</label>
                  <input type="text"
                    id="num-cigano-${cfg.id}"
                    value="${escapeHtml(data.numeroCigano)}"
                    placeholder="${isHouse0 ? (sum1To12 > 0 ? sum1To12 : 'Soma') : 'Nº'}"
                    oninput="updateHouseField(${cfg.id}, 'numeroCigano', this.value)"
                    title="${isHouse0 ? 'Número Cigano ou Soma das 12 casas' : 'Número da carta cigana (1 a 36)'}"
                    class="w-16 lg:w-14 px-2 py-2 bg-midnight-950 border border-white/15 rounded-xl text-center text-xs font-semibold text-gold-300 placeholder-slate-500 focus:outline-none focus:border-gold-400 transition" />
                  ${isHouse0 ? `
                    <button type="button" onclick="applySumToHouse0()" title="Preencher com a soma das 12 casas (${sum1To12})" class="p-2 rounded-xl bg-gold-500/15 hover:bg-gold-500/25 text-gold-300 border border-gold-500/30 transition cursor-pointer">
                      <i data-lucide="calculator" class="w-3.5 h-3.5"></i>
                    </button>
                  ` : ''}
                </div>

                <button type="button" onclick="toggleNotes(${cfg.id})" title="Adicionar ou ver notas de interpretação"
                  class="p-2 rounded-xl border transition cursor-pointer ${hasNotes ? 'bg-indigo-500/20 border-indigo-400/40 text-indigo-300' : 'bg-midnight-950 border-white/10 text-slate-400 hover:text-white'}">
                  <i data-lucide="message-square-plus" class="w-4 h-4"></i>
                </button>
              </div>
            </div>

            <!-- Área Expansível de Notas / Interpretação -->
            <div id="notes-box-${cfg.id}" class="${isNotesOpen || hasNotes ? '' : 'hidden'} mt-3 pt-3 border-t border-white/10">
              <div class="flex items-start gap-2">
                <i data-lucide="feather" class="w-4 h-4 text-gold-400 mt-2 shrink-0"></i>
                <textarea rows="2"
                  placeholder="Anotações e interpretação para ${cfg.casa} (${cfg.tema})..."
                  oninput="updateHouseField(${cfg.id}, 'notas', this.value)"
                  class="w-full px-3 py-2 bg-midnight-950/90 border border-white/10 rounded-xl text-xs sm:text-sm text-slate-200 placeholder-slate-500 focus:outline-none focus:border-gold-400 transition resize-y">${escapeHtml(data.notas)}</textarea>
              </div>
            </div>
          </div>
        `;
      }).join('');

      lucide.createIcons({ nodes: [container] });
      updateStatusIndicators();
    }

    // =========================================================================
    // 8. RENDERIZAÇÃO DA RODA DA MANDALA ASTROLÓGICA (12 CASAS + CASA 0)
    // =========================================================================

    const ZODIAC_SIGNS = [
      { id: 1,  symbol: '♈', name: 'ÁRIES',       element: 'Fogo',  color: '#fb923c' },
      { id: 2,  symbol: '♉', name: 'TOURO',       element: 'Terra', color: '#34d399' },
      { id: 3,  symbol: '♊', name: 'GÊMEOS',      element: 'Ar',    color: '#38bdf8' },
      { id: 4,  symbol: '♋', name: 'CÂNCER',      element: 'Água',  color: '#818cf8' },
      { id: 5,  symbol: '♌', name: 'LEÃO',        element: 'Fogo',  color: '#fb923c' },
      { id: 6,  symbol: '♍', name: 'VIRGEM',      element: 'Terra', color: '#34d399' },
      { id: 7,  symbol: '♎', name: 'LIBRA',       element: 'Ar',    color: '#38bdf8' },
      { id: 8,  symbol: '♏', name: 'ESCORPIÃO',   element: 'Água',  color: '#818cf8' },
      { id: 9,  symbol: '♐', name: 'SAGITÁRIO',   element: 'Fogo',  color: '#fb923c' },
      { id: 10, symbol: '♑', name: 'CAPRICÓRNIO', element: 'Terra', color: '#34d399' },
      { id: 11, symbol: '♒', name: 'AQUÁRIO',     element: 'Ar',    color: '#38bdf8' },
      { id: 12, symbol: '♓', name: 'PEIXES',      element: 'Água',  color: '#818cf8' }
    ];

    function renderAstrologicalBackdrop(cx, cy) {
      const svgNS = 'http://www.w3.org/2000/svg';
      const starsGroup = document.getElementById('wheel-stars');
      const ticksGroup = document.getElementById('wheel-degree-ticks');
      const zodiacGroup = document.getElementById('wheel-zodiac-ring');
      const sacredGroup = document.getElementById('wheel-sacred-geometry');
      const spokesGroup = document.getElementById('wheel-spokes');

      starsGroup.innerHTML = '';
      ticksGroup.innerHTML = '';
      zodiacGroup.innerHTML = '';
      sacredGroup.innerHTML = '';
      spokesGroup.innerHTML = '';

      // 1. Campo Estelar Determinístico + Constelações Sutis
      const starCoords = [];
      for (let s = 0; s < 125; s++) {
        const angle = (s * 137.508) * (Math.PI / 180);
        const dist = 152 + ((s * 83) % 368);
        const sx = cx + dist * Math.cos(angle);
        const sy = cy + dist * Math.sin(angle);
        const r = (s % 7 === 0) ? 1.8 : (s % 3 === 0 ? 1.2 : 0.75);
        const opacity = (s % 5 === 0) ? 0.85 : 0.4;

        starCoords.push({ x: sx, y: sy });

        const star = document.createElementNS(svgNS, 'circle');
        star.setAttribute('cx', sx.toFixed(1));
        star.setAttribute('cy', sy.toFixed(1));
        star.setAttribute('r', r);
        star.setAttribute('fill', s % 4 === 0 ? '#f5df99' : '#e2e8f0');
        star.setAttribute('opacity', opacity);
        starsGroup.appendChild(star);

        if (s % 19 === 0) {
          const cross = document.createElementNS(svgNS, 'path');
          cross.setAttribute('d', `M ${sx - 4} ${sy} L ${sx + 4} ${sy} M ${sx} ${sy - 4} L ${sx} ${sy + 4}`);
          cross.setAttribute('stroke', '#f5df99');
          cross.setAttribute('stroke-width', '0.6');
          cross.setAttribute('opacity', '0.65');
          starsGroup.appendChild(cross);
        }
      }

      const constellationPairs = [[3, 14], [14, 25], [25, 36], [8, 19], [19, 30], [42, 53], [53, 64], [71, 82], [82, 93]];
      constellationPairs.forEach(([a, b]) => {
        if (starCoords[a] && starCoords[b]) {
          const line = document.createElementNS(svgNS, 'line');
          line.setAttribute('x1', starCoords[a].x.toFixed(1));
          line.setAttribute('y1', starCoords[a].y.toFixed(1));
          line.setAttribute('x2', starCoords[b].x.toFixed(1));
          line.setAttribute('y2', starCoords[b].y.toFixed(1));
          line.setAttribute('stroke', 'rgba(148, 163, 184, 0.16)');
          line.setAttribute('stroke-width', '0.7');
          starsGroup.appendChild(line);
        }
      });

      // 2. Régua de Graus Astrológicos (a cada 5 graus)
      for (let deg = 0; deg < 360; deg += 5) {
        const rad = (deg - 90) * (Math.PI / 180);
        const isMajor = deg % 30 === 0;
        const isTen = deg % 10 === 0;
        const rOuter = 548;
        const rInner = isMajor ? 490 : (isTen ? 539 : 543);

        const tick = document.createElementNS(svgNS, 'line');
        tick.setAttribute('x1', (cx + rInner * Math.cos(rad)).toFixed(1));
        tick.setAttribute('y1', (cy + rInner * Math.sin(rad)).toFixed(1));
        tick.setAttribute('x2', (cx + rOuter * Math.cos(rad)).toFixed(1));
        tick.setAttribute('y2', (cy + rOuter * Math.sin(rad)).toFixed(1));
        tick.setAttribute('stroke', isMajor ? 'rgba(212, 175, 55, 0.55)' : 'rgba(212, 175, 55, 0.22)');
        tick.setAttribute('stroke-width', isMajor ? '1.3' : '0.7');
        ticksGroup.appendChild(tick);
      }

      // 3. Anel Zodiacal com os 12 Signos alinhados às 12 Casas
      for (let i = 0; i < 12; i++) {
        const sign = ZODIAC_SIGNS[i];
        const centerDeg = -90 + i * 30;
        const cuspDeg = centerDeg - 15;
        const cuspRad = cuspDeg * (Math.PI / 180);

        const spoke = document.createElementNS(svgNS, 'line');
        spoke.setAttribute('x1', (cx + 142 * Math.cos(cuspRad)).toFixed(1));
        spoke.setAttribute('y1', (cy + 142 * Math.sin(cuspRad)).toFixed(1));
        spoke.setAttribute('x2', (cx + 490 * Math.cos(cuspRad)).toFixed(1));
        spoke.setAttribute('y2', (cy + 490 * Math.sin(cuspRad)).toFixed(1));
        const isCardinal = (i % 3 === 0);
        spoke.setAttribute('stroke', isCardinal ? 'rgba(212, 175, 55, 0.38)' : 'rgba(255, 255, 255, 0.1)');
        spoke.setAttribute('stroke-width', isCardinal ? '1.3' : '0.9');
        if (!isCardinal) spoke.setAttribute('stroke-dasharray', '4 4');
        spokesGroup.appendChild(spoke);

        const textRad = centerDeg * (Math.PI / 180);
        const tx = cx + 512 * Math.cos(textRad);
        const ty = cy + 512 * Math.sin(textRad);

        let rot = centerDeg + 90;
        if (centerDeg > 15 && centerDeg < 165) {
          rot += 180;
        }

        const label = document.createElementNS(svgNS, 'text');
        label.setAttribute('x', tx.toFixed(1));
        label.setAttribute('y', ty.toFixed(1));
        label.setAttribute('text-anchor', 'middle');
        label.setAttribute('dominant-baseline', 'central');
        label.setAttribute('transform', `rotate(${rot.toFixed(1)} ${tx.toFixed(1)} ${ty.toFixed(1)})`);
        label.setAttribute('fill', sign.color);
        label.setAttribute('font-size', '11.5');
        label.setAttribute('font-weight', '600');
        label.setAttribute('letter-spacing', '1.5');
        label.textContent = `${sign.symbol} ${sign.name}`;
        zodiacGroup.appendChild(label);
      }

      // 4. Geometria Sagrada: 4 Trígonos Elementais
      const elementColors = [
        'rgba(251, 146, 60, 0.22)',
        'rgba(52, 211, 153, 0.20)',
        'rgba(56, 189, 248, 0.20)',
        'rgba(129, 140, 248, 0.22)'
      ];

      for (let t = 0; t < 4; t++) {
        const pts = [0, 4, 8].map(offset => {
          const deg = -90 + (t + offset) * 30;
          const rad = deg * (Math.PI / 180);
          return `${(cx + 295 * Math.cos(rad)).toFixed(1)},${(cy + 295 * Math.sin(rad)).toFixed(1)}`;
        }).join(' ');

        const poly = document.createElementNS(svgNS, 'polygon');
        poly.setAttribute('points', pts);
        poly.setAttribute('fill', 'none');
        poly.setAttribute('stroke', elementColors[t]);
        poly.setAttribute('stroke-width', '1');
        sacredGroup.appendChild(poly);
      }
    }

    function renderWheel() {
      const titleEl = document.getElementById('wheel-header-title');
      const dateEl = document.getElementById('wheel-header-date');
      titleEl.textContent = `Consulente: ${currentReading.consulente || 'Não informado'}`;
      
      const formattedDate = currentReading.data
        ? currentReading.data.split('-').reverse().join('/')
        : '';
      dateEl.textContent = `${formattedDate} ${currentReading.hora ? '• ' + currentReading.hora : ''}`;

      const nodesContainer = document.getElementById('wheel-nodes');
      nodesContainer.innerHTML = '';

      const cx = 560;
      const cy = 560;
      const radius = 384; // Raio ampliado para dar folga generosa entre os 12 quadrados

      // Renderiza o mapa astrológico celestial completo no SVG
      renderAstrologicalBackdrop(cx, cy);

      // Posiciona Casas 1 a 12 ao redor do círculo sem nenhuma sobreposição
      for (let i = 1; i <= 12; i++) {
        const cfg = HOUSES_CONFIG.find(h => h.id === i);
        const data = currentReading.casas.find(c => c.id === i);
        const style = TRIGONO_STYLES[cfg.trigono];
        const sign = ZODIAC_SIGNS[i - 1];

        const angleDeg = -90 + (i - 1) * 30;
        const angleRad = angleDeg * (Math.PI / 180);

        const x = cx + radius * Math.cos(angleRad);
        const y = cy + radius * Math.sin(angleRad);

        const card = document.createElement('div');
        card.onclick = () => openQuickHouseModal(i);
        card.style.left = `${x}px`;
        card.style.top = `${y}px`;
        card.className = `
          wheel-house-card absolute -translate-x-1/2 -translate-y-1/2 w-[166px]
          bg-[#090d1f]/95 hover:bg-midnight-900
          border border-gold-500/35 hover:border-gold-400
          rounded-xl p-2 shadow-[0_8px_24px_rgba(0,0,0,0.85)] cursor-pointer transition group
        `;

        card.innerHTML = `
          <div class="flex items-center justify-between gap-1 border-b border-white/10 pb-1 mb-1">
            <span class="text-[9.5px] font-bold text-gold-300 uppercase tracking-tight leading-tight">
              ${cfg.id}. ${cfg.tema}
            </span>
            <span class="text-[10px] shrink-0" title="${sign.name} • ${cfg.trigono}">${style.icon}</span>
          </div>
          <div class="space-y-0.5 text-[10.5px] leading-snug">
            <div class="wheel-card-line truncate ${data.arcanoMaior ? 'text-white font-semibold' : 'text-slate-500 italic'}">
              <span class="text-gold-400 text-[9px] font-bold uppercase mr-1">M:</span>${data.arcanoMaior || '—'}
            </div>
            <div class="wheel-card-line truncate ${data.arcanoMenor ? 'text-slate-200' : 'text-slate-500 italic'}">
              <span class="text-indigo-300 text-[9px] font-bold uppercase mr-1">m:</span>${data.arcanoMenor || '—'}
            </div>
            <div class="wheel-card-line truncate ${data.lenormand ? 'text-emerald-300 font-medium' : 'text-slate-500 italic'}">
              <span class="text-emerald-400 text-[9px] font-bold uppercase mr-1">C:</span>${data.lenormand || '—'}
            </div>
          </div>
        `;
        nodesContainer.appendChild(card);
      }

      // Posiciona Casa 0 (Mensagem Oculta) no núcleo solar/lunar central
      const cfg0 = HOUSES_CONFIG.find(h => h.id === 0);
      const data0 = currentReading.casas.find(c => c.id === 0);
      const sum1To12 = calculateSum1To12();

      const centerCard = document.createElement('div');
      centerCard.onclick = () => openQuickHouseModal(0);
      centerCard.style.left = `${cx}px`;
      centerCard.style.top = `${cy}px`;
      centerCard.className = `
        wheel-house-card absolute -translate-x-1/2 -translate-y-1/2 w-[256px] h-[256px] rounded-full
        bg-[#0b1026]
        border-2 border-gold-400/80 hover:border-gold-300
        shadow-[0_0_45px_rgba(212,175,55,0.3)] p-5 flex flex-col items-center justify-center text-center
        cursor-pointer transition
      `;

      centerCard.innerHTML = `
        <span class="text-[10px] font-bold uppercase tracking-widest text-gold-400 flex items-center gap-1">
          ✦ Casa 0 • Síntese ✦
        </span>
        <h3 class="font-serif text-sm font-bold text-white mt-0.5 mb-2">${cfg0.tema}</h3>
        <div class="w-full space-y-1 text-xs">
          <div class="wheel-card-line truncate px-2.5 py-0.5 rounded-lg bg-white/5 border border-white/10 text-gold-200 font-medium">
            ${data0.arcanoMaior || 'Arcano Maior: —'}
          </div>
          <div class="wheel-card-line truncate px-2.5 py-0.5 rounded-lg bg-white/5 border border-white/10 text-slate-200">
            ${data0.arcanoMenor || 'Arcano Menor: —'}
          </div>
          <div class="wheel-card-line truncate px-2.5 py-0.5 rounded-lg bg-white/5 border border-white/10 text-emerald-300 font-medium">
            ${data0.lenormand || 'Cigano: —'}
          </div>
        </div>
        <div class="mt-2 text-[11px] text-slate-300">
          Nº / Soma: <strong class="text-gold-300">${data0.numeroCigano || sum1To12 || '—'}</strong>
        </div>
      `;
      nodesContainer.appendChild(centerCard);
    }

    // Modal rápido ao clicar em uma casa dentro da Roda da Mandala
    function openQuickHouseModal(houseId) {
      const cfg = HOUSES_CONFIG.find(h => h.id === houseId);
      const data = currentReading.casas.find(c => c.id === houseId);
      const style = TRIGONO_STYLES[cfg.trigono];

      const maiorOptions = ARCANOS_MAIORES.map(m => `<option value="${m}" ${data.arcanoMaior === m ? 'selected' : ''}>${m}</option>`).join('');
      const menorOptions = ARCANOS_MENORES.map(m => `<option value="${m}" ${data.arcanoMenor === m ? 'selected' : ''}>${m}</option>`).join('');
      const ciganoOptions = LENORMAND_CARDS.map(c => `<option value="${c.nome}" ${data.lenormand === c.nome ? 'selected' : ''}>${c.nome}</option>`).join('');

      openModal(`
        <div class="flex items-center justify-between border-b border-white/10 pb-3 mb-4">
          <div>
            <span class="text-xs font-semibold uppercase tracking-wider text-gold-400">${cfg.casa} • ${style.icon} ${cfg.trigono}</span>
            <h3 class="font-serif text-lg font-bold text-white">${cfg.tema}</h3>
          </div>
          <button onclick="closeModal()" class="p-1.5 rounded-lg bg-white/5 hover:bg-white/10 text-slate-300 cursor-pointer">
            <i data-lucide="x" class="w-4 h-4"></i>
          </button>
        </div>

        <div class="space-y-3 overflow-y-auto pr-1">
          <div>
            <label class="block text-xs text-slate-400 mb-1">Arcano Maior</label>
            <select id="modal-maior" class="w-full px-3 py-2.5 bg-midnight-950 border border-white/15 rounded-xl text-sm text-white focus:border-gold-400 focus:outline-none">
              <option value="">-- Selecione --</option>
              ${maiorOptions}
            </select>
          </div>
          <div>
            <label class="block text-xs text-slate-400 mb-1">Arcano Menor</label>
            <select id="modal-menor" class="w-full px-3 py-2.5 bg-midnight-950 border border-white/15 rounded-xl text-sm text-white focus:border-gold-400 focus:outline-none">
              <option value="">-- Selecione --</option>
              ${menorOptions}
            </select>
          </div>
          <div class="grid grid-cols-3 gap-2">
            <div class="col-span-2">
              <label class="block text-xs text-slate-400 mb-1">Baralho Cigano (Le Normand)</label>
              <select id="modal-cigano" onchange="document.getElementById('modal-num').value = extractLenormandNumber(this.value)" class="w-full px-3 py-2.5 bg-midnight-950 border border-white/15 rounded-xl text-sm text-white focus:border-gold-400 focus:outline-none">
                <option value="">-- Selecione --</option>
                ${ciganoOptions}
              </select>
            </div>
            <div>
              <label class="block text-xs text-slate-400 mb-1">Nº Cigano</label>
              <input type="text" id="modal-num" value="${escapeHtml(data.numeroCigano)}" class="w-full px-3 py-2.5 bg-midnight-950 border border-white/15 rounded-xl text-sm text-center text-gold-300 font-semibold focus:border-gold-400 focus:outline-none" />
            </div>
          </div>
          <div>
            <label class="block text-xs text-slate-400 mb-1">Notas de Interpretação</label>
            <textarea id="modal-notas" rows="3" placeholder="Escreva suas observações..." class="w-full px-3 py-2 bg-midnight-950 border border-white/15 rounded-xl text-sm text-white focus:border-gold-400 focus:outline-none">${escapeHtml(data.notas)}</textarea>
          </div>
        </div>

        <div class="flex justify-end gap-2 mt-5 pt-4 border-t border-white/10">
          <button onclick="closeModal()" class="px-4 py-2 rounded-xl bg-white/5 hover:bg-white/10 text-sm text-slate-300 cursor-pointer">Cancelar</button>
          <button onclick="saveQuickHouseModal(${houseId})" class="px-4 py-2 rounded-xl bg-gold-500 hover:bg-gold-400 text-midnight-950 font-semibold text-sm cursor-pointer">Aplicar</button>
        </div>
      `);
    }

    function saveQuickHouseModal(houseId) {
      updateHouseField(houseId, 'arcanoMaior', document.getElementById('modal-maior').value);
      updateHouseField(houseId, 'arcanoMenor', document.getElementById('modal-menor').value);
      updateHouseField(houseId, 'lenormand', document.getElementById('modal-cigano').value);
      updateHouseField(houseId, 'numeroCigano', document.getElementById('modal-num').value);
      updateHouseField(houseId, 'notas', document.getElementById('modal-notas').value);

      closeModal();
      triggerAutoSave();
      renderHousesTable();
      if (currentView === 'wheel') renderWheel();
      showToast('Casa atualizada!', 'success');
    }

    // =========================================================================
    // 9. ALTERNÂNCIA DE VISUALIZAÇÃO & FILTRO DE TRÍGONOS
    // =========================================================================

    function switchView(view) {
      currentView = view;
      const btnTable = document.getElementById('btn-view-table');
      const btnWheel = document.getElementById('btn-view-wheel');
      const secTable = document.getElementById('view-table');
      const secWheel = document.getElementById('view-wheel');
      const filters = document.getElementById('trigono-filters');

      if (view === 'table') {
        btnTable.className = 'px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium flex items-center gap-2 bg-gold-500 text-midnight-950 shadow transition cursor-pointer';
        btnWheel.className = 'px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium flex items-center gap-2 text-slate-300 hover:text-white transition cursor-pointer';
        secTable.classList.remove('hidden');
        secWheel.classList.add('hidden');
        filters.classList.remove('hidden');
        renderHousesTable();
      } else {
        btnWheel.className = 'px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium flex items-center gap-2 bg-gold-500 text-midnight-950 shadow transition cursor-pointer';
        btnTable.className = 'px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium flex items-center gap-2 text-slate-300 hover:text-white transition cursor-pointer';
        secWheel.classList.remove('hidden');
        secTable.classList.add('hidden');
        filters.classList.add('hidden');
        renderWheel();
      }
    }

    function setTrigonoFilter(trigono) {
      activeTrigonoFilter = trigono;
      document.querySelectorAll('.trigono-btn').forEach(btn => {
        const isSelected = btn.getAttribute('data-filter') === trigono;
        if (isSelected) {
          btn.classList.add('ring-2', 'ring-gold-400', 'bg-white/15');
        } else {
          btn.classList.remove('ring-2', 'ring-gold-400', 'bg-white/15');
        }
      });
      renderHousesTable();
    }

    // =========================================================================
    // 10. PERSISTÊNCIA LOCAL (LOCALSTORAGE) E GERENCIAMENTO DE LEITURAS
    // =========================================================================

    function getSavedReadings() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        const parsed = raw ? JSON.parse(raw) : [];
        return Array.isArray(parsed) ? parsed : [];
      } catch (e) {
        return [];
      }
    }

    function updateSavedCountBadge() {
      const badge = document.getElementById('saved-count');
      if (badge) badge.textContent = String(getSavedReadings().length);
    }

    function saveCurrentReading(manualClick = false) {
      clearTimeout(autoSaveTimer);
      persistActiveAndLibrary(true);
      if (manualClick) {
        showToast(`Tiragem de "${currentReading.consulente || 'Sem nome'}" salva com sucesso!`, 'success');
      }
    }

    function createNewReading() {
      // Salva antes o trabalho atual se houver conteúdo
      if (hasAnyContent(currentReading)) {
        persistActiveAndLibrary(false);
      }
      currentReading = createBlankReading();
      ignoreDuplicates = false;
      localStorage.setItem(ACTIVE_DRAFT_KEY, JSON.stringify(currentReading));
      setAutoSaveIndicator('saved');
      syncFormInputs();
      renderHousesTable();
      if (currentView === 'wheel') renderWheel();
      showToast('Nova mandala em branco criada.', 'info');
    }

    function openSavedModal() {
      const list = getSavedReadings();
      const itemsHtml = list.length === 0
        ? `<div class="text-center py-10 text-slate-400 text-sm">
             Nenhuma leitura salva no navegador ainda.<br/>
             Qualquer alteração que você fizer será salva automaticamente aqui.
           </div>`
        : list.map(item => {
            const filled = item.casas.filter(c => c.arcanoMaior || c.arcanoMenor || c.lenormand).length;
            const dateFmt = item.data ? item.data.split('-').reverse().join('/') : 'Sem data';
            const isCurrent = item.id === currentReading.id;
            return `
              <div class="flex items-center justify-between gap-3 p-3.5 rounded-xl bg-midnight-950 border ${isCurrent ? 'border-gold-400/60 bg-gold-500/5' : 'border-white/10 hover:border-gold-500/40'} transition">
                <div class="min-w-0">
                  <div class="flex items-center gap-2">
                    <span class="font-semibold text-white text-sm truncate">
                      ${escapeHtml(item.consulente || 'Consulente sem nome')}
                    </span>
                    ${isCurrent ? '<span class="px-2 py-0.5 rounded-full bg-gold-500/20 text-gold-300 text-[10px] font-semibold">Em edição</span>' : ''}
                  </div>
                  <div class="text-xs text-slate-400 mt-0.5">
                    📅 ${dateFmt} ${item.hora ? `às ${item.hora}` : ''} • <span class="text-gold-300">${filled}/13 casas</span>
                  </div>
                </div>
                <div class="flex items-center gap-2 shrink-0">
                  <button onclick="loadSavedReading('${item.id}')" class="px-3 py-1.5 rounded-lg bg-gold-500 hover:bg-gold-400 text-midnight-950 font-semibold text-xs cursor-pointer">
                    Abrir
                  </button>
                  <button onclick="deleteSavedReading('${item.id}')" class="p-1.5 rounded-lg bg-rose-500/15 hover:bg-rose-500/30 text-rose-300 cursor-pointer" title="Excluir leitura">
                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                  </button>
                </div>
              </div>
            `;
          }).join('');

      openModal(`
        <div class="flex items-center justify-between border-b border-white/10 pb-3 mb-4">
          <div class="flex items-center gap-2">
            <i data-lucide="folder-open" class="w-5 h-5 text-gold-400"></i>
            <h3 class="font-serif text-lg font-bold text-white">Tiragens Salvas (${list.length})</h3>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="exportBackupJSON()" class="px-2.5 py-1.5 rounded-lg bg-indigo-500/20 hover:bg-indigo-500/30 border border-indigo-400/30 text-indigo-200 text-xs font-medium flex items-center gap-1.5 cursor-pointer" title="Baixar backup de todas as tiragens">
              <i data-lucide="download" class="w-3.5 h-3.5"></i>
              <span>Backup JSON</span>
            </button>
            <button onclick="closeModal()" class="p-1.5 rounded-lg bg-white/5 hover:bg-white/10 text-slate-300 cursor-pointer">
              <i data-lucide="x" class="w-4 h-4"></i>
            </button>
          </div>
        </div>
        <div class="space-y-2.5 overflow-y-auto pr-1 flex-1">
          ${itemsHtml}
        </div>
      `);
    }

    function loadSavedReading(id) {
      const list = getSavedReadings();
      const found = list.find(item => item.id === id);
      if (!found) return;

      currentReading = JSON.parse(JSON.stringify(found));
      ignoreDuplicates = false;
      localStorage.setItem(ACTIVE_DRAFT_KEY, JSON.stringify(currentReading));
      setAutoSaveIndicator('saved');
      syncFormInputs();
      renderHousesTable();
      if (currentView === 'wheel') renderWheel();
      closeModal();
      showToast(`Leitura de "${found.consulente || 'Consulente'}" carregada!`, 'success');
    }

    function deleteSavedReading(id) {
      const list = getSavedReadings().filter(item => item.id !== id);
      localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
      if (currentReading.id === id) {
        localStorage.removeItem(ACTIVE_DRAFT_KEY);
      }
      updateSavedCountBadge();
      openSavedModal();
      showToast('Leitura removida.', 'info');
    }

    function syncFormInputs() {
      document.getElementById('consulente-nome').value = currentReading.consulente || '';
      document.getElementById('tiragem-data').value = currentReading.data || '';
      document.getElementById('tiragem-hora').value = currentReading.hora || '';
    }

    // =========================================================================
    // 11. EXEMPLOS PRÉ-PREENCHIDOS (BASEADOS NA PLANILHA ORIGINAL)
    // =========================================================================

    function loadExample(key) {
      if (key === 'mayura') {
        currentReading = {
          id: 'example_mayura_' + Date.now(),
          consulente: 'Mayura',
          data: '2026-12-19',
          hora: '15:30',
          casas: [
            { id: 1,  arcanoMaior: 'O Sol',             arcanoMenor: 'Ás de Paus',         lenormand: '31 - O Sol',       numeroCigano: '31', notas: 'Vitalidade elevada, clareza de propósitos e entusiasmo para novos começos.' },
            { id: 2,  arcanoMaior: 'A Imperatriz',      arcanoMenor: '9 de Ouros',         lenormand: '34 - Os Peixes',   numeroCigano: '34', notas: 'Prosperidade material, colheita de frutos e autonomia financeira.' },
            { id: 3,  arcanoMaior: 'O Mago',            arcanoMenor: '8 de Paus',          lenormand: '27 - A Carta',     numeroCigano: '27', notas: 'Comunicação ágil, notícias importantes e movimentação no dia a dia.' },
            { id: 4,  arcanoMaior: 'A Temperança',      arcanoMenor: '4 de Paus',          lenormand: '4 - A Casa',       numeroCigano: '4',  notas: 'Harmonia familiar, estabilidade e acolhimento no lar.' },
            { id: 5,  arcanoMaior: 'Os Enamorados',     arcanoMenor: '3 de Copas',         lenormand: '9 - O Buquê',      numeroCigano: '9',  notas: 'Alegrias sociais, criatividade em alta e celebrações.' },
            { id: 6,  arcanoMaior: 'A Justiça',         arcanoMenor: '8 de Ouros',         lenormand: '35 - A Âncora',    numeroCigano: '35', notas: 'Dedicação recompensada, organização e segurança profissional.' },
            { id: 7,  arcanoMaior: 'A Estrela',         arcanoMenor: '2 de Copas',         lenormand: '25 - O Anel',      numeroCigano: '25', notas: 'Alianças sinceras, reciprocidade e conexão afetiva.' },
            { id: 8,  arcanoMaior: 'A Morte',           arcanoMenor: '5 de Copas',         lenormand: '8 - O Caixão',     numeroCigano: '8',  notas: 'Encerramento necessário de velhos padrões emocionais.' },
            { id: 9,  arcanoMaior: 'O Hierofante',      arcanoMenor: 'Ás de Espadas',      lenormand: '16 - As Estrelas', numeroCigano: '16', notas: 'Proteção espiritual, mentoria e expansão de consciência.' },
            { id: 10, arcanoMaior: 'O Carro',           arcanoMenor: '6 de Paus',          lenormand: '33 - A Chave',     numeroCigano: '33', notas: 'Conquista de objetivos, abertura de caminhos e visibilidade.' },
            { id: 11, arcanoMaior: 'O Mundo',           arcanoMenor: '10 de Copas',        lenormand: '20 - O Jardim',    numeroCigano: '20', notas: 'Boas trocas em grupos e amizades alinhadas.' },
            { id: 12, arcanoMaior: 'A Sacerdotisa',     arcanoMenor: '7 de Espadas',       lenormand: '26 - Os Livros',   numeroCigano: '26', notas: 'Intuição aguçada; observar o que ainda não foi revelado.' },
            { id: 0,  arcanoMaior: 'A Roda da Fortuna', arcanoMenor: '10 de Ouros',        lenormand: '17 - A Cegonha',   numeroCigano: '268',notas: 'Ciclo de renovação positiva e consolidação de mudanças.' }
          ]
        };
      } else {
        currentReading = {
          id: 'example_fefito_' + Date.now(),
          consulente: 'Fefito',
          data: '2026-12-19',
          hora: '17:00',
          casas: [
            { id: 1,  arcanoMaior: 'O Louco',           arcanoMenor: 'Cavaleiro de Paus',  lenormand: '1 - O Cavaleiro',  numeroCigano: '1',  notas: 'Impulso para aventurar-se em novos projetos com coragem.' },
            { id: 2,  arcanoMaior: 'O Imperador',       arcanoMenor: 'Rei de Ouros',       lenormand: '15 - O Urso',      numeroCigano: '15', notas: 'Controle financeiro e necessidade de gestão firme dos recursos.' },
            { id: 3,  arcanoMaior: 'A Força',           arcanoMenor: '2 de Paus',          lenormand: '22 - Os Caminhos', numeroCigano: '22', notas: 'Decisões cotidianas exigindo foco e domínio emocional.' },
            { id: 4,  arcanoMaior: 'A Lua',             arcanoMenor: '6 de Copas',         lenormand: '32 - A Lua',       numeroCigano: '32', notas: 'Memórias familiares e sensibilidade aflorada em casa.' },
            { id: 5,  arcanoMaior: 'O Diabo',           arcanoMenor: '7 de Copas',         lenormand: '7 - A Serpente',   numeroCigano: '7',  notas: 'Atenção aos excessos e seduções passageiras.' },
            { id: 6,  arcanoMaior: 'O Eremita',         arcanoMenor: '3 de Ouros',         lenormand: '14 - A Raposa',    numeroCigano: '14', notas: 'Trabalho estratégico, planejamento cuidadoso e discrição.' },
            { id: 7,  arcanoMaior: 'O Julgamento',      arcanoMenor: 'Cavaleiro de Copas', lenormand: '24 - O Coração',   numeroCigano: '24', notas: 'Chamado afetivo importante e renovação nos relacionamentos.' },
            { id: 8,  arcanoMaior: 'A Torre',           arcanoMenor: '9 de Espadas',       lenormand: '10 - A Foice',     numeroCigano: '10', notas: 'Corte rápido de ansiedades e rupturas libertadoras.' },
            { id: 9,  arcanoMaior: 'O Sol',             arcanoMenor: 'Valete de Paus',     lenormand: '30 - Os Lírios',   numeroCigano: '30', notas: 'Paz interior, sabedoria e clareza filosófica.' },
            { id: 10, arcanoMaior: 'A Roda da Fortuna', arcanoMenor: 'Rainha de Paus',     lenormand: '3 - O Navio',      numeroCigano: '3',  notas: 'Mudança de rumo profissional com expansão de horizontes.' },
            { id: 11, arcanoMaior: 'O Enforcado',       arcanoMenor: '5 de Espadas',       lenormand: '6 - As Nuvens',    numeroCigano: '6',  notas: 'Evitar mal-entendidos; pausar antes de reagir no círculo social.' },
            { id: 12, arcanoMaior: 'A Temperança',      arcanoMenor: '4 de Espadas',       lenormand: '36 - A Cruz',      numeroCigano: '36', notas: 'Cura espiritual e superação de provas internas.' },
            { id: 0,  arcanoMaior: 'O Mundo',           arcanoMenor: 'Ás de Copas',        lenormand: '18 - O Cão',       numeroCigano: '294',notas: 'Fidelidade ao próprio propósito trazendo plenitude ao final do ciclo.' }
          ]
        };
      }

      ignoreDuplicates = false;
      persistActiveAndLibrary(true);
      syncFormInputs();
      renderHousesTable();
      if (currentView === 'wheel') renderWheel();
      showToast(`Exemplo "${currentReading.consulente}" carregado e salvo!`, 'success');
    }

    // =========================================================================
    // 12. EXPORTAÇÃO (WHATSAPP / TEXTO, EXCEL .XLSX E .CSV) E IMPORTAÇÃO
    // =========================================================================

    async function downloadMandalaImage() {
      if (typeof html2canvas === 'undefined') {
        showToast('Biblioteca de imagem ainda carregando, tente novamente.', 'warning');
        return;
      }

      const wasInTableView = currentView !== 'wheel';
      if (wasInTableView) {
        switchView('wheel');
      }

      const exportCard = document.getElementById('mandala-export-card');
      const wheelCanvas = document.getElementById('mandala-wheel-canvas');
      if (!exportCard || !wheelCanvas) return;

      showToast('Gerando imagem em alta resolução...', 'info');

      try {
        // Aguarda fontes carregarem completamente para evitar desalinhamento
        if (document.fonts && document.fonts.ready) {
          await document.fonts.ready;
        }
        await new Promise(resolve => setTimeout(resolve, 150));

        // Clona o cartão fora da tela com largura fixa de 1200px para captura perfeita
        // sem cortar bordas e sem deixar os quadrados da roda colados
        const sandbox = document.createElement('div');
        sandbox.style.position = 'fixed';
        sandbox.style.left = '-10000px';
        sandbox.style.top = '0';
        sandbox.style.width = '1200px';
        sandbox.style.backgroundColor = '#070913';
        sandbox.style.padding = '16px';
        sandbox.style.zIndex = '-1';

        const clone = exportCard.cloneNode(true);
        clone.style.width = '1168px';
        clone.style.maxWidth = 'none';
        clone.style.margin = '0 auto';
        clone.style.backgroundColor = '#0a0e1f';

        // Remove botões no-print e o rodapé explicativo no clone
        clone.querySelectorAll('.no-print').forEach(el => el.remove());
        const helperText = clone.querySelector('p');
        if (helperText) helperText.remove();

        // Garante que o container da roda não tenha overflow-x-auto cortando
        const scrollBox = clone.querySelector('.overflow-x-auto');
        if (scrollBox) {
          scrollBox.style.overflow = 'visible';
        }

        // Remove atributos SVG que o html2canvas costuma ignorar ou distorcer
        const svgEl = clone.querySelector('svg');
        if (svgEl) {
          svgEl.setAttribute('width', '1120');
          svgEl.setAttribute('height', '1120');
          svgEl.querySelectorAll('[filter]').forEach(el => el.removeAttribute('filter'));
          svgEl.querySelectorAll('[clip-path]').forEach(el => el.removeAttribute('clip-path'));
          svgEl.querySelectorAll('[fill^="url(#"]').forEach(el => {
            const fillVal = el.getAttribute('fill');
            if (fillVal.includes('cosmicBg')) el.setAttribute('fill', '#0a0f24');
            else if (fillVal.includes('centerGlow')) el.setAttribute('fill', 'rgba(212, 175, 55, 0.14)');
          });
          svgEl.querySelectorAll('[stroke^="url(#"]').forEach(el => {
            el.setAttribute('stroke', 'rgba(212, 175, 55, 0.6)');
          });
          // Corrige alinhamento vertical de textos SVG no html2canvas (dominant-baseline não é bem suportado)
          svgEl.querySelectorAll('text').forEach(txt => {
            txt.removeAttribute('dominant-baseline');
            txt.setAttribute('dy', '0.35em');
            txt.setAttribute('text-anchor', 'middle');
          });
        }

        // Evita cortes verticais de texto causados por truncate + line-height no html2canvas
        clone.querySelectorAll('.wheel-card-line').forEach(line => {
          line.classList.remove('truncate');
          line.style.display = 'block';
          line.style.overflow = 'visible';
          line.style.textOverflow = 'clip';
          line.style.whiteSpace = 'normal';
          line.style.wordBreak = 'break-word';
          line.style.overflowWrap = 'anywhere';
          line.style.lineHeight = '1.35';
          line.style.paddingTop = '2px';
          line.style.paddingBottom = '2px';
        });

        // Substitui -translate-x-1/2 -translate-y-1/2 por margens negativas exatas
        // para que o html2canvas centralize perfeitamente os cartões sem deslocar textos
        clone.querySelectorAll('.wheel-house-card').forEach(card => {
          card.style.transform = 'none';
          if (!card.classList.contains('rounded-full')) {
            const cardW = 168;
            card.style.width = `${cardW}px`;
            card.style.minHeight = '86px';
            card.style.height = 'auto';
            card.style.padding = '8px 10px';
            card.style.marginLeft = `${-cardW / 2}px`;
            card.style.marginTop = '-44px';
            card.style.backgroundColor = '#090d1f';
            const titleRow = card.firstElementChild;
            if (titleRow) {
              titleRow.style.display = 'flex';
              titleRow.style.alignItems = 'center';
              titleRow.style.justifyContent = 'space-between';
              titleRow.style.lineHeight = '1.25';
              titleRow.style.marginBottom = '4px';
              titleRow.style.paddingBottom = '4px';
            }
          } else {
            const circleSize = 276;
            card.style.width = `${circleSize}px`;
            card.style.height = `${circleSize}px`;
            card.style.marginLeft = `${-circleSize / 2}px`;
            card.style.marginTop = `${-circleSize / 2}px`;
            card.style.padding = '16px 26px';
            card.style.boxSizing = 'border-box';
            card.style.overflow = 'hidden';
            card.style.display = 'flex';
            card.style.flexDirection = 'column';
            card.style.alignItems = 'center';
            card.style.justifyContent = 'center';
            card.style.textAlign = 'center';

            const pillsWrapper = card.querySelector('.space-y-1');
            if (pillsWrapper) {
              pillsWrapper.style.width = '100%';
              pillsWrapper.style.maxWidth = '206px';
              pillsWrapper.style.margin = '0 auto';
              pillsWrapper.style.display = 'flex';
              pillsWrapper.style.flexDirection = 'column';
              pillsWrapper.style.gap = '4px';
            }

            card.querySelectorAll('.wheel-card-line').forEach(pill => {
              pill.style.width = '100%';
              pill.style.maxWidth = '206px';
              pill.style.boxSizing = 'border-box';
              pill.style.display = 'block';
              pill.style.textAlign = 'center';
              pill.style.fontSize = '10.5px';
              pill.style.lineHeight = '1.25';
              pill.style.padding = '3px 8px';
              pill.style.margin = '0 auto';
            });
          }
        });

        // Garante alinhamento vertical limpo do cabeçalho e badges na captura
        const headerTitle = clone.querySelector('#wheel-header-title');
        if (headerTitle) {
          headerTitle.style.lineHeight = '1.35';
          headerTitle.style.paddingBottom = '2px';
        }
        const headerDate = clone.querySelector('#wheel-header-date');
        if (headerDate) {
          headerDate.style.display = 'inline-flex';
          headerDate.style.alignItems = 'center';
          headerDate.style.justifyContent = 'center';
          headerDate.style.lineHeight = '1.2';
          headerDate.style.paddingTop = '6px';
          headerDate.style.paddingBottom = '6px';
        }

        sandbox.appendChild(clone);
        document.body.appendChild(sandbox);

        await new Promise(resolve => setTimeout(resolve, 100));

        const canvas = await html2canvas(sandbox, {
          backgroundColor: '#070913',
          scale: 2,
          useCORS: true,
          logging: false,
          width: 1200,
          height: sandbox.offsetHeight,
          windowWidth: 1300
        });

        document.body.removeChild(sandbox);

        const dataUrl = canvas.toDataURL('image/png');
        const link = document.createElement('a');
        const safeName = (currentReading.consulente || 'Mandala').trim().replace(/\s+/g, '_');
        const dateTag = currentReading.data || new Date().toISOString().slice(0, 10);
        link.download = `Mandala_${safeName}_${dateTag}.png`;
        link.href = dataUrl;
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);

        showToast('Imagem da Mandala baixada com sucesso!', 'success');
      } catch (err) {
        console.error('Erro ao gerar imagem da mandala:', err);
        showToast('Não foi possível gerar a imagem. Tente novamente.', 'error');
      } finally {
        if (wasInTableView) {
          switchView('table');
        }
      }
    }

    function copyReadingText() {
      const name = currentReading.consulente || 'Consulente';
      const dateFmt = currentReading.data ? currentReading.data.split('-').reverse().join('/') : '';
      const header = `✨ *MANDALA ASTROLÓGICA* ✨\n👤 *Consulente:* ${name}\n📅 *Data:* ${dateFmt} ${currentReading.hora ? `às ${currentReading.hora}` : ''}\n━━━━━━━━━━━━━━━━━━━━━━\n\n`;

      const lines = HOUSES_CONFIG.map(cfg => {
        const data = currentReading.casas.find(c => c.id === cfg.id);
        const style = TRIGONO_STYLES[cfg.trigono];
        const parts = [];
        if (data.arcanoMaior) parts.push(`🃏 *Maior:* ${data.arcanoMaior}`);
        if (data.arcanoMenor) parts.push(`🎴 *Menor:* ${data.arcanoMenor}`);
        if (data.lenormand)   parts.push(`🔮 *Cigano:* ${data.lenormand}`);
        if (cfg.id === 0 && data.numeroCigano) parts.push(`🔢 *Nº/Soma:* ${data.numeroCigano}`);

        const cardsStr = parts.length > 0 ? parts.join(' | ') : '_Sem cartas preenchidas_';
        const noteStr = data.notas ? `\n   📝 _${data.notas}_` : '';
        return `${style.icon} *${cfg.casa} — ${cfg.tema}* (${cfg.trigono})\n   ${cardsStr}${noteStr}`;
      }).join('\n\n');

      const fullText = header + lines;

      // Usa textarea + document.execCommand('copy') conforme compatibilidade iframe
      const textarea = document.createElement('textarea');
      textarea.value = fullText;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand('copy');
        showToast('Tiragem copiada! Pronta para colar no WhatsApp.', 'success');
      } catch (err) {
        showToast('Não foi possível copiar automaticamente.', 'error');
      }
      document.body.removeChild(textarea);
    }

    function buildSpreadsheetRows() {
      // Cabeçalho idêntico à planilha original
      const rows = [
        ['Consulente:', currentReading.consulente || '', 'Data:', currentReading.data || '', 'Hora:', currentReading.hora || '', ''],
        [],
        ['Casas', 'Tema', 'Arcano Maior', 'Arcano Menor', 'Le Normand', 'Número - Cigano', 'Trígonos', 'Notas']
      ];

      HOUSES_CONFIG.forEach(cfg => {
        const data = currentReading.casas.find(c => c.id === cfg.id);
        rows.push([
          cfg.casa,
          cfg.tema,
          data.arcanoMaior || '',
          data.arcanoMenor || '',
          data.lenormand || '',
          data.numeroCigano !== '' ? (isNaN(Number(data.numeroCigano)) ? data.numeroCigano : Number(data.numeroCigano)) : '',
          cfg.trigono,
          data.notas || ''
        ]);
      });

      return rows;
    }

    function exportToExcel() {
      if (typeof XLSX === 'undefined') {
        showToast('Biblioteca Excel ainda carregando, tente novamente.', 'warning');
        return;
      }
      const rows = buildSpreadsheetRows();
      const ws = XLSX.utils.aoa_to_sheet(rows);
      ws['!cols'] = [
        { wch: 10 }, { wch: 22 }, { wch: 22 }, { wch: 22 }, { wch: 22 }, { wch: 16 }, { wch: 16 }, { wch: 35 }
      ];
      const wb = XLSX.utils.book_new();
      const sheetName = (currentReading.consulente || 'Mandala').replace(/[\\/?*[\]:]/g, '').slice(0, 28) || 'Mandala';
      XLSX.utils.book_append_sheet(wb, ws, sheetName);

      const fileName = `Mandala_${(currentReading.consulente || 'Tiragem').replace(/\s+/g, '_')}_${currentReading.data || 'hoje'}.xlsx`;
      XLSX.writeFile(wb, fileName);
      showToast('Planilha .xlsx exportada com sucesso!', 'success');
    }

    function exportToCSV() {
      const rows = buildSpreadsheetRows();
      const csvContent = rows.map(r => r.map(cell => `"${String(cell ?? '').replace(/"/g, '""')}"`).join(';')).join('\n');
      const blob = new Blob(['\uFEFF' + csvContent], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `Mandala_${(currentReading.consulente || 'Tiragem').replace(/\s+/g, '_')}.csv`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('Arquivo .csv exportado!', 'success');
    }

    function importFromExcel(event) {
      const file = event.target.files?.[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function(e) {
        try {
          const data = new Uint8Array(e.target.result);
          const workbook = XLSX.read(data, { type: 'array' });
          const firstSheetName = workbook.SheetNames[0];
          const worksheet = workbook.Sheets[firstSheetName];
          const jsonRows = XLSX.utils.sheet_to_json(worksheet, { header: 1, defval: '' });

          const newReading = createBlankReading();
          // Tenta usar o nome da aba ou nome do arquivo como consulente
          if (firstSheetName && !firstSheetName.toLowerCase().includes('planilha') && !firstSheetName.toLowerCase().includes('sheet')) {
            newReading.consulente = firstSheetName;
          }

          jsonRows.forEach(row => {
            if (!row || row.length === 0) return;
            const col0 = String(row[0] || '').trim();
            // Verifica se a primeira célula é "Consulente:"
            if (col0.toLowerCase().startsWith('consulente') && row[1]) {
              newReading.consulente = String(row[1]).trim();
            }
            // Procura correspondência com "Casa 1" .. "Casa 12" ou "Casa 0"
            const matchedCfg = HOUSES_CONFIG.find(h => h.casa.toLowerCase() === col0.toLowerCase());
            if (matchedCfg) {
              const targetHouse = newReading.casas.find(c => c.id === matchedCfg.id);
              targetHouse.arcanoMaior = String(row[2] || '').trim();
              targetHouse.arcanoMenor = String(row[3] || '').trim();
              targetHouse.lenormand = String(row[4] || '').trim();
              const rawNum = String(row[5] || '').trim();
              targetHouse.numeroCigano = rawNum || String(extractLenormandNumber(targetHouse.lenormand));
              if (row[7]) targetHouse.notas = String(row[7]).trim();
            }
          });

          currentReading = newReading;
          persistActiveAndLibrary(true);
          syncFormInputs();
          renderHousesTable();
          if (currentView === 'wheel') renderWheel();
          showToast(`Planilha "${file.name}" importada e salva!`, 'success');
        } catch (err) {
          showToast('Erro ao ler a planilha. Verifique o formato do arquivo.', 'error');
        }
        event.target.value = '';
      };
      reader.readAsArrayBuffer(file);
    }

    function exportBackupJSON() {
      // Garante que o estado atual está sincronizado antes do backup
      if (hasAnyContent(currentReading)) {
        persistActiveAndLibrary(true);
      }
      const payload = {
        app: 'Mandala Astrologica Tarot & Baralho Cigano',
        version: 1,
        exportedAt: new Date().toISOString(),
        activeReading: currentReading,
        savedReadings: getSavedReadings()
      };
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      const dateTag = new Date().toISOString().slice(0, 10);
      a.href = url;
      a.download = `Backup_Mandalas_${dateTag}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('Backup completo (.json) baixado com sucesso!', 'success');
    }

    function importBackupJSON(event) {
      const file = event.target.files?.[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function(e) {
        try {
          const parsed = JSON.parse(e.target.result);
          const importedList = Array.isArray(parsed) ? parsed : (parsed.savedReadings || []);

          if (!Array.isArray(importedList) || importedList.length === 0) {
            showToast('O arquivo de backup não contém tiragens válidas.', 'warning');
            return;
          }

          const existing = getSavedReadings();
          const mergedMap = new Map();
          existing.forEach(item => mergedMap.set(item.id, item));
          importedList.forEach(item => {
            if (item && item.id && Array.isArray(item.casas)) {
              mergedMap.set(item.id, item);
            }
          });

          const mergedList = Array.from(mergedMap.values());
          localStorage.setItem(STORAGE_KEY, JSON.stringify(mergedList));

          if (parsed.activeReading && Array.isArray(parsed.activeReading.casas)) {
            currentReading = parsed.activeReading;
          } else {
            currentReading = JSON.parse(JSON.stringify(mergedList[0]));
          }

          localStorage.setItem(ACTIVE_DRAFT_KEY, JSON.stringify(currentReading));
          updateSavedCountBadge();
          syncFormInputs();
          renderHousesTable();
          if (currentView === 'wheel') renderWheel();
          showToast(`${importedList.length} tiragem(ns) restaurada(s) do backup!`, 'success');
        } catch (err) {
          showToast('Arquivo JSON inválido ou corrompido.', 'error');
        }
        event.target.value = '';
      };
      reader.readAsText(file);
    }

    function escapeHtml(str) {
      if (str === null || str === undefined) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // =========================================================================
    // 13. INICIALIZAÇÃO & RESTAURAÇÃO AUTOMÁTICA DA ÚLTIMA TIRAGEM
    // =========================================================================

    function restoreLastSession() {
      try {
        const rawActive = localStorage.getItem(ACTIVE_DRAFT_KEY);
        if (rawActive) {
          const parsedActive = JSON.parse(rawActive);
          if (parsedActive && Array.isArray(parsedActive.casas) && parsedActive.casas.length === 13) {
            currentReading = parsedActive;
            const timeLabel = parsedActive.updatedAt
              ? new Date(parsedActive.updatedAt).toTimeString().slice(0, 5)
              : '';
            setAutoSaveIndicator('saved', timeLabel);
            return;
          }
        }

        // Fallback: carrega a tiragem salva mais recente, se existir
        const savedList = getSavedReadings();
        if (savedList.length > 0 && Array.isArray(savedList[0].casas)) {
          currentReading = JSON.parse(JSON.stringify(savedList[0]));
          localStorage.setItem(ACTIVE_DRAFT_KEY, JSON.stringify(currentReading));
          setAutoSaveIndicator('saved');
          return;
        }
      } catch (err) {
        console.warn('Não foi possível restaurar a última sessão:', err);
      }
      setAutoSaveIndicator('saved');
    }

    // Garante salvamento imediato antes de fechar/atualizar a aba
    window.addEventListener('beforeunload', () => {
      if (hasAnyContent(currentReading)) {
        persistActiveAndLibrary(false);
      }
    });

    window.addEventListener('DOMContentLoaded', () => {
      restoreLastSession();
      syncFormInputs();
      updateSavedCountBadge();
      renderHousesTable();
      lucide.createIcons();
    });
  </script>
</body>
</html>
