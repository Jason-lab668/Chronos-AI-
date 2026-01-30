<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- PRIMARY SEO / Google Search Optimization -->
    <title>Chronos AI | Global Historical Research Portal</title>
    <meta name="title" content="Chronos AI | Global Historical Research Portal">
    <meta name="description" content="Chronos AI: An open-access global research infrastructure for historical inquiry, cross-timeline synthesis, and archaeological data analysis. Curated by Jason Valentine Daniel.">
    <meta name="keywords" content="Chronos AI, Chronos, Historical Research, Archaeology AI, World History Database, Jason Valentine Daniel, Harappan Civilization, Digital Humanities, Global History Portal">
    <meta name="author" content="Jason Valentine Daniel">
    <meta name="robots" content="index, follow">
    
    <!-- Canonical Link -->
    <link rel="canonical" href="https://chronos-ai.research/">

    <!-- Social Media Meta Tags (Open Graph / Facebook / LinkedIn) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://chronos-ai.research/">
    <meta property="og:title" content="Chronos AI | Global Historical Research Portal">
    <meta property="og:description" content="Access the global archive of human history. Synthesize data across timelines with AI-driven historical analysis.">
    <meta property="og:image" content="https://chronos-ai.research/assets/og-preview.jpg"> <!-- Replace with actual hosted image -->

    <!-- Twitter Meta Tags -->
    <meta property="twitter:card" content="summary_large_image">
    <meta property="twitter:url" content="https://chronos-ai.research/">
    <meta property="twitter:title" content="Chronos AI | Global Historical Research Portal">
    <meta property="twitter:description" content="Discover the secrets of the past with our global AI-driven historical archive.">
    <meta property="twitter:image" content="https://chronos-ai.research/assets/og-preview.jpg">

    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400&family=Inter:wght@300;400;500;600;700&display=swap');

        :root {
            --brand-dark: #0a0a0b;
            --brand-gold: #c5a059;
            --brand-paper: #f9f8f4;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--brand-paper);
            color: #1a1a1a;
            overflow: hidden;
        }
        
        .serif-display { font-family: 'Cinzel', serif; }
        .serif-text { font-family: 'Cormorant Garamond', serif; }

        .nav-active {
            color: var(--brand-gold);
            border-bottom: 2px solid var(--brand-gold);
        }

        .chat-bubble-ai {
            background: white;
            border: 1px solid #e5e7eb;
            box-shadow: 0 4px 20px -5px rgba(0,0,0,0.05);
            border-radius: 0 20px 20px 20px;
        }

        .mode-btn-active {
            background: #fcfaf5;
            border-left: 4px solid var(--brand-gold);
            color: var(--brand-gold) !important;
        }

        /* Responsive adjustments */
        @media (max-width: 768px) {
            .mobile-hide { display: none; }
            body { overflow-y: auto; }
        }

        .custom-scrollbar::-webkit-scrollbar { width: 4px; }
        .custom-scrollbar::-webkit-scrollbar-track { background: transparent; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: #d1d5db; border-radius: 10px; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .fade-in { animation: fadeIn 0.4s ease-out forwards; }
    </style>
</head>
<body class="flex flex-col h-screen">

    <!-- Header -->
    <header class="bg-[#0a0a0b] text-white h-20 flex items-center justify-between px-4 md:px-8 z-50 border-b border-white/5 shadow-2xl shrink-0">
        <div class="flex items-center gap-3 md:gap-5">
            <div class="p-2 bg-gradient-to-br from-[#c5a059] to-[#8a6d3b] rounded-lg shadow-lg">
                <i data-lucide="globe" class="w-6 h-6 text-black"></i>
            </div>
            <div>
                <h1 class="serif-display text-lg md:text-xl font-bold tracking-widest text-[#c5a059]">CHRONOS <span class="text-white font-light">AI</span></h1>
                <p class="text-[8px] font-black tracking-[0.2em] text-white/40 uppercase">Global Research Portal | Curator: Jason Valentine Daniel</p>
            </div>
        </div>

        <!-- Main Navigation -->
        <nav class="hidden lg:flex gap-8">
            <button onclick="switchTab('archives')" id="tab-archives" class="nav-active text-[10px] font-bold uppercase tracking-widest transition-all pb-1">Archive</button>
            <button onclick="switchTab('analysis')" id="tab-analysis" class="text-white/50 hover:text-white text-[10px] font-bold uppercase tracking-widest transition-all pb-1">Comparison</button>
            <button onclick="switchTab('timeline')" id="tab-timeline" class="text-white/50 hover:text-white text-[10px] font-bold uppercase tracking-widest transition-all pb-1">Timeline Mapper</button>
            <button onclick="switchTab('demographics')" id="tab-demographics" class="text-white/50 hover:text-white text-[10px] font-bold uppercase tracking-widest transition-all pb-1">Societies</button>
            <button onclick="switchTab('about')" id="tab-about" class="text-white/50 hover:text-white text-[10px] font-bold uppercase tracking-widest transition-all pb-1">About</button>
        </nav>

        <div class="flex items-center gap-4">
            <button onclick="toggleMobileMenu()" class="lg:hidden text-[#c5a059] mr-2">
                <i data-lucide="menu" class="w-6 h-6"></i>
            </button>
            <div class="hidden md:flex items-center gap-4">
                <span class="text-[9px] font-black text-white/30 tracking-tighter">GLOBAL PUBLIC ACCESS</span>
                <div class="w-8 h-8 rounded-full bg-stone-800 border border-stone-700 flex items-center justify-center text-stone-400 font-bold text-xs uppercase"><i data-lucide="user" class="w-4 h-4"></i></div>
            </div>
        </div>
    </header>

    <!-- Mobile Dropdown -->
    <div id="mobile-menu" class="hidden bg-[#0a0a0b] border-b border-white/10 px-6 py-4 space-y-4 lg:hidden">
        <button onclick="switchTab('archives'); toggleMobileMenu()" class="block text-white text-xs font-bold uppercase">Archive</button>
        <button onclick="switchTab('analysis'); toggleMobileMenu()" class="block text-white text-xs font-bold uppercase">Comparison Engine</button>
        <button onclick="switchTab('timeline'); toggleMobileMenu()" class="block text-white text-xs font-bold uppercase">Timeline Mapper</button>
        <button onclick="switchTab('demographics'); toggleMobileMenu()" class="block text-white text-xs font-bold uppercase">Social Structures</button>
        <button onclick="switchTab('about'); toggleMobileMenu()" class="block text-white text-xs font-bold uppercase">Curator Info</button>
    </div>

    <div class="flex flex-grow overflow-hidden relative">
        
        <!-- Sidebar -->
        <aside class="mobile-hide w-72 bg-white border-r border-stone-200 flex flex-col p-6 overflow-y-auto custom-scrollbar shrink-0">
            <h3 class="text-[10px] font-black text-stone-400 uppercase tracking-widest mb-6">Research Methodology</h3>
            <div class="space-y-1 mb-10">
                <button onclick="setMode('logic', this)" class="mode-btn-active w-full flex items-center gap-3 p-3 rounded-xl text-[11px] font-bold text-stone-500 hover:bg-stone-50 transition uppercase tracking-tighter">
                    <i data-lucide="brain-circuit" class="w-4 h-4"></i> Logical Inference
                </button>
                <button onclick="setMode('source', this)" class="w-full flex items-center gap-3 p-3 rounded-xl text-[11px] font-bold text-stone-500 hover:bg-stone-50 transition uppercase tracking-tighter">
                    <i data-lucide="scroll" class="w-4 h-4"></i> Primary Source Audit
                </button>
                <button onclick="setMode('artifact', this)" class="w-full flex items-center gap-3 p-3 rounded-xl text-[11px] font-bold text-stone-500 hover:bg-stone-50 transition uppercase tracking-tighter">
                    <i data-lucide="gem" class="w-4 h-4"></i> Artifact Synthesis
                </button>
                <button onclick="setMode('geo', this)" class="w-full flex items-center gap-3 p-3 rounded-xl text-[11px] font-bold text-stone-500 hover:bg-stone-50 transition uppercase tracking-tighter">
                    <i data-lucide="map" class="w-4 h-4"></i> Geopolitical Shifts
                </button>
            </div>

            <h3 class="text-[10px] font-black text-stone-400 uppercase tracking-widest mb-4">World Archives</h3>
            <div class="space-y-3">
                <div class="p-3 bg-stone-50 rounded-xl border border-stone-100 cursor-pointer hover:border-[#c5a059]/30 transition group">
                    <p class="text-[10px] font-bold text-stone-800">Indus Valley (IVC)</p>
                    <p class="text-[9px] text-stone-400 group-hover:text-[#c5a059]">3500 - 1300 BCE</p>
                </div>
                <div class="p-3 bg-stone-50 rounded-xl border border-stone-100 cursor-pointer hover:border-[#c5a059]/30 transition group">
                    <p class="text-[10px] font-bold text-stone-800">Mesopotamian Delta</p>
                    <p class="text-[9px] text-stone-400 group-hover:text-[#c5a059]">4000 - 539 BCE</p>
                </div>
            </div>

            <div class="mt-auto pt-6">
                <div class="p-4 bg-[#c5a059]/10 rounded-2xl border border-[#c5a059]/20">
                    <p class="text-[9px] font-bold text-[#c5a059] uppercase tracking-tighter mb-1">Global Database</p>
                    <p class="text-[10px] text-stone-600 leading-tight italic">Public research infrastructure for the advancement of historical knowledge.</p>
                </div>
            </div>
        </aside>

        <!-- Main Workspace -->
        <main class="flex-grow flex flex-col bg-[#f9f8f4] relative overflow-hidden">
            
            <!-- Tab: Archives (Chat) -->
            <section id="view-archives" class="tab-view flex flex-col h-full fade-in">
                <div id="chat-scroller" class="flex-grow overflow-y-auto p-4 md:p-12 space-y-8 custom-scrollbar">
                    <div class="max-w-3xl mx-auto">
                        <div class="text-center mb-10 mt-4">
                            <h2 class="serif-text text-4xl md:text-5xl font-bold text-stone-800 mb-2 italic">Global Research Terminal</h2>
                            <p class="text-stone-400 text-[10px] md:text-xs uppercase tracking-[0.3em] font-bold">Query the global collective memory</p>
                        </div>
                        <div id="chat-render" class="space-y-8 pb-32">
                            <!-- Welcome -->
                            <div class="flex gap-4 fade-in">
                                <div class="bg-stone-900 text-[#c5a059] p-2 rounded-lg h-9 w-9 flex items-center justify-center flex-shrink-0"><i data-lucide="info" class="w-5 h-5"></i></div>
                                <div class="chat-bubble-ai p-6 md:p-8 max-w-[95%] flex-grow">
                                    <h3 class="serif-display text-lg mb-2">Portal Initialized.</h3>
                                    <p class="serif-text text-stone-700 leading-relaxed">This portal is open to researchers across the globe. You may request deep-dive analyses on any historical era, figure, or architectural marvel. How shall we begin our investigation today?</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <!-- Input Bar -->
                <div class="absolute bottom-6 left-0 right-0 px-4 md:px-8">
                    <div class="max-w-2xl mx-auto bg-white rounded-2xl shadow-2xl border border-stone-200 p-2 flex items-center gap-2">
                        <input id="query-input" type="text" placeholder="Search the records..." class="flex-grow bg-transparent px-4 py-3 text-sm focus:outline-none">
                        <button onclick="submitQuery()" class="bg-[#0a0a0b] text-[#c5a059] p-3 rounded-xl hover:bg-black transition-all">
                            <i data-lucide="search" class="w-5 h-5"></i>
                        </button>
                    </div>
                </div>
            </section>

            <!-- Tab: Comparison Engine -->
            <section id="view-analysis" class="tab-view hidden h-full flex flex-col p-4 md:p-12 fade-in overflow-y-auto custom-scrollbar">
                <div class="max-w-4xl mx-auto w-full">
                    <div class="text-center mb-12">
                        <i data-lucide="git-pull-request" class="w-12 h-12 text-[#c5a059] mx-auto mb-4"></i>
                        <h2 class="serif-display text-3xl font-bold">Cross-Timeline Synthesis</h2>
                        <p class="text-stone-500 text-sm">Compare geopolitical structures and cultural evolution side-by-side.</p>
                    </div>

                    <div class="grid md:grid-cols-2 gap-8 mb-12">
                        <div class="space-y-4">
                            <label class="text-[10px] font-black uppercase tracking-widest text-stone-400">Primary Focus</label>
                            <input type="text" placeholder="e.g. Han Dynasty" class="w-full p-4 bg-white rounded-2xl border border-stone-200 shadow-sm focus:border-[#c5a059] focus:outline-none transition">
                        </div>
                        <div class="space-y-4">
                            <label class="text-[10px] font-black uppercase tracking-widest text-stone-400">Comparative Subject</label>
                            <input type="text" placeholder="e.g. Roman Empire" class="w-full p-4 bg-white rounded-2xl border border-stone-200 shadow-sm focus:border-[#c5a059] focus:outline-none transition">
                        </div>
                    </div>

                    <div class="bg-white p-8 rounded-[2rem] border border-stone-200 shadow-xl">
                        <h3 class="serif-display text-xl mb-6">Select Audit Parameters</h3>
                        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                            <button class="p-3 bg-stone-50 rounded-xl text-[10px] font-bold border border-stone-100 hover:border-[#c5a059] transition uppercase">Economic Base</button>
                            <button class="p-3 bg-stone-50 rounded-xl text-[10px] font-bold border border-stone-100 hover:border-[#c5a059] transition uppercase">Military Doctrine</button>
                            <button class="p-3 bg-stone-50 rounded-xl text-[10px] font-bold border border-stone-100 hover:border-[#c5a059] transition uppercase">Bureaucracy</button>
                            <button class="p-3 bg-stone-50 rounded-xl text-[10px] font-bold border border-stone-100 hover:border-[#c5a059] transition uppercase">Religion/Cosmology</button>
                        </div>
                        <button class="w-full mt-8 py-4 bg-[#0a0a0b] text-[#c5a059] rounded-2xl font-bold uppercase tracking-[0.2em] shadow-lg hover:scale-[1.01] transition">Initialize Comparative Synthesis</button>
                    </div>
                </div>
            </section>

            <!-- Tab: Timeline Mapper -->
            <section id="view-timeline" class="tab-view hidden h-full flex flex-col p-4 md:p-12 fade-in overflow-y-auto custom-scrollbar">
                <div class="max-w-3xl mx-auto w-full">
                    <div class="flex items-center justify-between mb-12">
                        <h2 class="serif-display text-3xl font-bold">Chronological Flow</h2>
                        <div class="flex gap-2">
                            <button class="px-4 py-2 bg-stone-200 rounded-lg text-[10px] font-bold">BCE</button>
                            <button class="px-4 py-2 bg-stone-900 text-white rounded-lg text-[10px] font-bold">CE</button>
                        </div>
                    </div>

                    <div class="relative border-l-4 border-stone-200 pl-10 space-y-16 py-4">
                        <div class="relative group">
                            <div class="absolute -left-[50px] top-0 w-8 h-8 rounded-full bg-white border-4 border-[#c5a059] shadow-lg flex items-center justify-center">
                                <div class="w-2 h-2 rounded-full bg-[#c5a059]"></div>
                            </div>
                            <div class="bg-white p-6 rounded-2xl border border-stone-100 shadow-sm">
                                <span class="text-[10px] font-black text-[#c5a059] uppercase tracking-widest">3500 BCE - 3100 BCE</span>
                                <h3 class="serif-text text-2xl font-bold mt-1">Uruk Expansion</h3>
                                <p class="text-sm text-stone-500 mt-2 leading-relaxed">The emergence of the world's first cities in Southern Mesopotamia. Invention of the cylinder seal and early administrative writing.</p>
                            </div>
                        </div>

                        <div class="relative group">
                            <div class="absolute -left-[50px] top-0 w-8 h-8 rounded-full bg-white border-4 border-stone-300 shadow-lg flex items-center justify-center">
                                <div class="w-2 h-2 rounded-full bg-stone-300"></div>
                            </div>
                            <div class="bg-stone-50/50 p-6 rounded-2xl border border-dashed border-stone-200">
                                <span class="text-[10px] font-black text-stone-400 uppercase tracking-widest">Awaiting Definition</span>
                                <h3 class="serif-text text-2xl font-bold mt-1 text-stone-400 italic">Select Period to Map</h3>
                                <p class="text-xs text-stone-400 mt-2">Use the search terminal to inject new chronological nodes.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Tab: Societies (Demographics) -->
            <section id="view-demographics" class="tab-view hidden h-full flex flex-col p-4 md:p-12 fade-in overflow-y-auto custom-scrollbar">
                <div class="max-w-5xl mx-auto w-full">
                    <h2 class="serif-display text-3xl font-bold mb-10 text-center">Social Structure Analysis</h2>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                        <!-- Card 1 -->
                        <div class="bg-white p-8 rounded-[2rem] border border-stone-200 shadow-xl">
                            <h3 class="text-[10px] font-black text-stone-400 uppercase tracking-widest mb-6">Urbanization Density</h3>
                            <div class="space-y-6">
                                <div class="space-y-2">
                                    <div class="flex justify-between text-[10px] font-bold"><span>Metropolis Centers</span><span>62%</span></div>
                                    <div class="w-full h-2 bg-stone-100 rounded-full overflow-hidden">
                                        <div class="h-full bg-[#c5a059]" style="width: 62%"></div>
                                    </div>
                                </div>
                                <div class="space-y-2">
            
