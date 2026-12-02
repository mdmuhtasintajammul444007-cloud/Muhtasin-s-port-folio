M U H T A S I N ' S PORTFOLIO
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Muhtasin Tajammul | TE.DR4X4ON — Business Strategist & Esports Athlete</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;900&family=Orbitron:wght@500;700;900&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        :root {
            --bg-primary: #07070b;
            --bg-secondary: #0f1018;
            --accent-gold: #f5b942;
            --accent-gold-dim: rgba(245, 185, 66, 0.15);
            --accent-neon: #a855f7;
            --accent-neon-dim: rgba(168, 85, 247, 0.18);
            --accent-crimson: #ef4444;
            --glass-bg: rgba(18, 20, 32, 0.65);
            --glass-border: rgba(255, 255, 255, 0.08);
        }

        body {
            background-color: var(--bg-primary);
            color: #f1f5f9;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
        }

        .font-royal { font-family: 'Cinzel', serif; }
        .font-cyber { font-family: 'Orbitron', sans-serif; }

        /* Multi-Layer Atmospheric Background */
        .bg-layer-grid {
            background-size: 55px 55px;
            background-image: 
                linear-gradient(to right, rgba(245, 185, 66, 0.04) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(168, 85, 247, 0.04) 1px, transparent 1px);
        }

        .aura-orb-gold {
            background: radial-gradient(circle, rgba(245, 185, 66, 0.18) 0%, rgba(245, 185, 66, 0) 70%);
        }

        .aura-orb-purple {
            background: radial-gradient(circle, rgba(168, 85, 247, 0.22) 0%, rgba(168, 85, 247, 0) 70%);
        }

        /* Multi-layered Glassmorphism */
        .layer-card {
            background: linear-gradient(145deg, rgba(22, 25, 40, 0.85), rgba(11, 13, 22, 0.92));
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid rgba(255, 255, 255, 0.09);
            box-shadow: 
                0 20px 50px rgba(0, 0, 0, 0.6),
                inset 0 1px 0 rgba(255, 255, 255, 0.12);
            transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.35s ease, box-shadow 0.35s ease;
        }

        .layer-card:hover {
            transform: translateY(-6px);
            border-color: rgba(245, 185, 66, 0.45);
            box-shadow: 
                0 25px 60px rgba(0, 0, 0, 0.75),
                0 0 25px rgba(245, 185, 66, 0.15),
                inset 0 1px 0 rgba(245, 185, 66, 0.3);
        }

        .layer-card-cyber:hover {
            border-color: rgba(168, 85, 247, 0.55);
            box-shadow: 
                0 25px 60px rgba(0, 0, 0, 0.75),
                0 0 28px rgba(168, 85, 247, 0.25),
                inset 0 1px 0 rgba(168, 85, 247, 0.35);
        }

        /* Text Gradients */
        .text-gradient-gold {
            background: linear-gradient(135deg, #fff3c4 0%, #f5b942 50%, #d97706 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .text-gradient-cyber {
            background: linear-gradient(135deg, #f3e8ff 0%, #c084fc 50%, #7e22ce 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* Throne Showcase Frame */
        .throne-frame {
            position: relative;
            border-radius: 1.5rem;
            padding: 3px;
            background: linear-gradient(135deg, #f5b942, #a855f7, #ef4444, #f5b942);
            background-size: 300% 300%;
            animation: borderFlow 6s ease infinite;
            box-shadow: 0 25px 70px rgba(168, 85, 247, 0.35), 0 0 35px rgba(245, 185, 66, 0.2);
        }

        @keyframes borderFlow {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* Floating HUD Animations */
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
        .animate-float-slow { animation: floatSlow 5s ease-in-out infinite; }
        .animate-float-delayed { animation: floatSlow 6s ease-in-out 2s infinite; }

        /* Theme Mode Overrides */
        body.mode-business .dynamic-accent-text { color: #f5b942; }
        body.mode-business .dynamic-accent-bg { background-color: rgba(245, 185, 66, 0.15); border-color: rgba(245, 185, 66, 0.4); }
        
        body.mode-esports .dynamic-accent-text { color: #c084fc; }
        body.mode-esports .dynamic-accent-bg { background-color: rgba(168, 85, 247, 0.18); border-color: rgba(168, 85, 247, 0.5); }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #07070b; }
        ::-webkit-scrollbar-thumb { background: linear-gradient(180deg, #f5b942, #a855f7); border-radius: 4px; }
    </style>
</head>
<body class="mode-business relative selection:bg-amber-500/30 selection:text-amber-200">

    <!-- LAYER 1: Ambient Parallax Background Orbs & Grid -->
    <div class="fixed inset-0 bg-layer-grid pointer-events-none z-0"></div>
    <div id="orb-1" class="fixed -top-40 -left-40 w-[550px] h-[550px] aura-orb-gold rounded-full blur-3xl pointer-events-none z-0 transition-transform duration-700"></div>
    <div id="orb-2" class="fixed top-1/3 -right-40 w-[600px] h-[600px] aura-orb-purple rounded-full blur-3xl pointer-events-none z-0 transition-transform duration-700"></div>
    <div id="orb-3" class="fixed -bottom-40 left-1/4 w-[500px] h-[500px] aura-orb-gold rounded-full blur-3xl pointer-events-none z-0 opacity-70"></div>

    <!-- LAYER 2: Floating Glass Navigation Bar -->
    <header class="fixed top-4 inset-x-0 z-50 px-4">
        <nav class="max-w-6xl mx-auto layer-card rounded-2xl px-5 py-3 flex items-center justify-between">
            <a href="#home" class="flex items-center gap-3 group">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-amber-400 via-amber-600 to-purple-700 p-[2px]">
                    <div class="w-full h-full bg-[#090a10] rounded-[10px] flex items-center justify-center font-royal font-black text-amber-400 text-lg">
                        MT
                    </div>
                </div>
                <div>
                    <span class="font-royal font-bold text-white tracking-wider text-sm sm:text-base block leading-none">MUHTASIN</span>
                    <span class="font-cyber text-[10px] text-purple-400 tracking-widest">TE.DR4X4ON</span>
                </div>
            </a>

            <!-- Desktop Links -->
            <div class="hidden md:flex items-center gap-7 text-xs font-semibold uppercase tracking-widest text-slate-300">
                <a href="#about" class="hover:text-amber-400 transition">Identity</a>
                <a href="#dossier" class="hover:text-amber-400 transition">Academic Dossier</a>
                <a href="#esports" class="hover:text-purple-400 transition">Esports Arena</a>
                <a href="#synergy" class="hover:text-amber-400 transition">Strategy Matrix</a>
                <a href="#connect" class="hover:text-purple-400 transition">Connect</a>
            </div>

            <!-- Interactive Aura Switcher -->
            <div class="flex items-center gap-2 bg-black/50 p-1 rounded-xl border border-white/10">
                <button id="btn-mode-biz" onclick="setMode('business')" class="px-3 py-1.5 rounded-lg text-xs font-bold transition flex items-center gap-1.5 bg-amber-500/20 text-amber-300 border border-amber-500/40">
                    <i class="fa-solid fa-crown text-[10px]"></i> <span class="hidden sm:inline">Executive</span>
                </button>
                <button id="btn-mode-esp" onclick="setMode('esports')" class="px-3 py-1.5 rounded-lg text-xs font-bold transition flex items-center gap-1.5 text-slate-400 hover:text-purple-300">
                    <i class="fa-solid fa-gamepad text-[10px]"></i> <span class="hidden sm:inline">Esports</span>
                </button>
            </div>
        </nav>
    </header>

    <!-- LAYER 3: Main Content Container -->
    <main class="relative z-10 pt-28 pb-20 space-y-28">

        <!-- HERO SECTION: Multi-Layered Throne Showcase -->
        <section id="home" class="max-w-6xl mx-auto px-4 sm:px-6 pt-4">
            <div class="grid lg:grid-cols-12 gap-10 items-center">
                
                <!-- Left Column: Layered Typography & Identity -->
                <div class="lg:col-span-6 space-y-6">
                    <div class="inline-flex items-center gap-2.5 px-4 py-2 rounded-full layer-card text-xs font-semibold tracking-wider uppercase">
                        <span class="w-2 h-2 rounded-full bg-amber-400 animate-ping"></span>
                        <span class="text-amber-300">Business Studies Scholar</span>
                        <span class="text-slate-600">|</span>
                        <span class="text-purple-400 font-cyber">Pro Esports Athlete</span>
                    </div>

                    <div class="space-y-2">
                        <p class="font-cyber text-xs sm:text-sm tracking-[0.28em] text-slate-400 uppercase">Welcome to the Command Center of</p>
                        <h1 class="font-royal text-4xl sm:text-6xl font-black tracking-tight leading-[1.08]">
                            <span class="text-white block">MUHTASIN</span>
                            <span class="text-gradient-gold block">TAJAMMUL</span>
                        </h1>
                    </div>

                    <p class="text-slate-300 text-base sm:text-lg leading-relaxed max-w-xl">
                        A disciplined <strong class="text-amber-300 font-semibold">Class XI Business Studies</strong> student at 
                        <strong class="text-white font-semibold">Rajshahi Cantonment Public School and College</strong> (Form: <span class="text-amber-400">Shimul</span>, Roll: <span class="text-amber-400">430</span>), 
                        combining sharp commercial strategy with high-octane competitive dominance in the esports arena as <span class="font-cyber text-purple-400 font-bold">TE.DR4X4ON</span>.
                    </p>

                    <!-- Dual Action Buttons -->
                    <div class="flex flex-wrap items-center gap-4 pt-2">
                        <a href="https://www.facebook.com/share/1CRvvdQtvv/" target="_blank" rel="noopener noreferrer" 
                           class="px-6 py-3.5 rounded-xl bg-gradient-to-r from-amber-500 to-amber-600 hover:from-amber-400 hover:to-amber-500 text-slate-950 font-bold text-sm tracking-wide shadow-lg shadow-amber-500/25 transition transform hover:-translate-y-0.5 flex items-center gap-2.5">
                            <i class="fa-brands fa-facebook text-lg"></i>
                            <span>Connect on Facebook</span>
                        </a>
                        <a href="#dossier" 
                           class="px-6 py-3.5 rounded-xl layer-card hover:border-purple-400/50 text-white font-semibold text-sm tracking-wide transition flex items-center gap-2.5">
                            <span>Explore Dossier</span>
                            <i class="fa-solid fa-arrow-down text-purple-400"></i>
                        </a>
                    </div>

                    <!-- Mini Live Telemetry Strip -->
                    <div class="grid grid-cols-3 gap-3 pt-4 max-w-lg">
                        <div class="layer-card rounded-xl p-3.5">
                            <p class="text-[10px] uppercase tracking-widest text-slate-400">Roll No.</p>
                            <p class="font-royal text-xl font-bold text-amber-400 mt-0.5">#430</p>
                        </div>
                        <div class="layer-card rounded-xl p-3.5">
                            <p class="text-[10px] uppercase tracking-widest text-slate-400">Form / House</p>
                            <p class="font-royal text-xl font-bold text-white mt-0.5">Shimul</p>
                        </div>
                        <div class="layer-card rounded-xl p-3.5">
                            <p class="text-[10px] uppercase tracking-widest text-slate-400">Class</p>
                            <p class="font-royal text-xl font-bold text-purple-400 mt-0.5">XI (HSC)</p>
                        </div>
                    </div>
                </div>

                <!-- Right Column: 3D Multi-Layered Throne Image Showcase -->
                <div class="lg:col-span-6 relative">
                    <!-- Decorative Backplate Layer -->
                    <div class="absolute -inset-4 bg-gradient-to-tr from-amber-500/20 via-purple-600/20 to-red-500/20 rounded-3xl blur-2xl"></div>
                    
                    <div id="tilt-card" class="relative transition-transform duration-200 ease-out">
                        <div class="throne-frame">
                            <div class="relative rounded-[1.35rem] overflow-hidden bg-[#0a0b12]">
                                <!-- User's Uploaded Image -->
                                <img src="1000004641.png" 
                                     onerror="this.src='https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=1200&q=80'"
                                     alt="Muhtasin Tajammul - TE.DR4X4ON Free Fire Throne" 
                                     class="w-full h-[360px] sm:h-[430px] object-cover object-center transform hover:scale-105 transition duration-700">
                                
                                <!-- Gradient Overlay for Readability -->
                                <div class="absolute inset-0 bg-gradient-to-t from-[#07070b] via-transparent to-black/30"></div>

                                <!-- Top HUD Badge -->
                                <div class="absolute top-4 right-4 px-3 py-1.5 rounded-lg bg-black/70 backdrop-blur-md border border-amber-400/40 flex items-center gap-2">
                                    <i class="fa-solid fa-fire text-amber-400 text-xs"></i>
                                    <span class="font-cyber text-[11px] font-bold text-white tracking-wider">THRONE EDITION</span>
                                </div>

                                <!-- Bottom Interactive UID Bar -->
                                <div class="absolute bottom-4 inset-x-4 layer-card rounded-xl p-3.5 flex items-center justify-between gap-3">
                                    <div>
                                        <p class="font-cyber text-xs sm:text-sm font-bold text-white tracking-wider">IGN: <span class="text-amber-400">TE.DR4X4ON</span></p>
                                        <p class="font-cyber text-[11px] text-purple-300">UID: 1894160356</p>
                                    </div>
                                    <button onclick="copyUID()" id="copy-btn" class="px-3.5 py-2 rounded-lg bg-purple-600/30 hover:bg-purple-600/50 border border-purple-400/40 text-purple-200 text-xs font-cyber font-semibold transition flex items-center gap-2">
                                        <i class="fa-regular fa-copy"></i>
                                        <span id="copy-text">Copy UID</span>
                                    </button>
                                </div>
                            </div>
                        </div>

                        <!-- Floating Layer Badge 1 (Top Left) -->
                        <div class="hidden sm:flex absolute -top-5 -left-5 layer-card rounded-2xl px-4 py-3 items-center gap-3 animate-float-slow">
                            <div class="w-9 h-9 rounded-lg bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-amber-400">
                                <i class="fa-solid fa-chart-line"></i>
                            </div>
                            <div>
                                <p class="text-[10px] uppercase tracking-wider text-slate-400">Stream</p>
                                <p class="text-xs font-bold text-white">Business Studies</p>
                            </div>
                        </div>

                        <!-- Floating Layer Badge 2 (Bottom Right) -->
                        <div class="hidden sm:flex absolute -bottom-5 -right-4 layer-card layer-card-cyber rounded-2xl px-4 py-3 items-center gap-3 animate-float-delayed">
                            <div class="w-9 h-9 rounded-lg bg-purple-500/20 border border-purple-400/40 flex items-center justify-center text-purple-400">
                                <i class="fa-solid fa-crosshairs"></i>
                            </div>
                            <div>
                                <p class="text-[10px] uppercase tracking-wider text-slate-400">Division</p>
                                <p class="text-xs font-cyber font-bold text-purple-300">Competitive BR / CS</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ABOUT & DUAL PERSONA SECTION -->
        <section id="about" class="max-w-6xl mx-auto px-4 sm:px-6">
            <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
                <span class="font-cyber text-xs tracking-[0.3em] text-amber-400 uppercase">Two Worlds • One Mind</span>
                <h2 class="font-royal text-3xl sm:text-4xl font-bold text-white">The Dual-Layer Architecture</h2>
                <p class="text-slate-400 text-sm sm:text-base">Balancing the structured discipline of commerce and management with split-second tactical execution in competitive esports.</p>
            </div>

            <div class="grid md:grid-cols-2 gap-8">
                <!-- Card 1: Business Studies -->
                <div class="layer-card rounded-3xl p-7 sm:p-9 relative overflow-hidden group">
                    <div class="absolute top-0 right-0 w-36 h-36 bg-amber-500/10 rounded-full blur-2xl group-hover:bg-amber-500/20 transition"></div>
                    <div class="w-12 h-12 rounded-2xl bg-amber-500/15 border border-amber-400/30 flex items-center justify-center text-amber-400 text-xl mb-6">
                        <i class="fa-solid fa-briefcase"></i>
                    </div>
                    <h3 class="font-royal text-2xl font-bold text-white mb-3">Business Studies Strategist</h3>
                    <p class="text-slate-300 text-sm sm:text-base leading-relaxed mb-6">
                        Pursuing Higher Secondary education in Business Studies at one of Bangladesh's premier cantonment institutions. Focused on financial literacy, organizational leadership, market dynamics, and entrepreneurial innovation.
                    </p>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1 rounded-full text-xs font-medium bg-amber-500/10 text-amber-300 border border-amber-500/25">Accounting</span>
                        <span class="px-3 py-1 rounded-full text-xs font-medium bg-amber-500/10 text-amber-300 border border-amber-500/25">Management</span>
                        <span class="px-3 py-1 rounded-full text-xs font-medium bg-amber-500/10 text-amber-300 border border-amber-500/25">Finance & Banking</span>
                        <span class="px-3 py-1 rounded-full text-xs font-medium bg-amber-500/10 text-amber-300 border border-amber-500/25">Marketing</span>
                    </div>
                </div>

                <!-- Card 2: Esports Athlete -->
                <div class="layer-card layer-card-cyber rounded-3xl p-7 sm:p-9 relative overflow-hidden group">
                    <div class="absolute top-0 right-0 w-36 h-36 bg-purple-500/15 rounded-full blur-2xl group-hover:bg-purple-500/25 transition"></div>
                    <div class="w-12 h-12 rounded-2xl bg-purple-500/15 border border-purple-400/30 flex items-center justify-center text-purple-400 text-xl mb-6">
                        <i class="fa-solid fa-headset"></i>
                    </div>
                    <h3 class="font-cyber text-xl sm:text-2xl font-bold text-white mb-3">Esports Athlete • <span class="text-purple-400">TE.DR4X4ON</span></h3>
                    <p class="text-slate-300 text-sm sm:text-base leading-relaxed mb-6">
                        Known in-game as <strong class="text-purple-300">TE.DR4X4ON</strong>, bringing calm decision-making under high-pressure endgame zones. Specializing in squad synergy, resource economy management, map rotation, and clutch execution.
                    </p>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1 rounded-full text-xs font-cyber bg-purple-500/15 text-purple-300 border border-purple-500/30">IGL & Strategy</span>
                        <span class="px-3 py-1 rounded-full text-xs font-cyber bg-purple-500/15 text-purple-300 border border-purple-500/30">Zone Rotation</span>
                        <span class="px-3 py-1 rounded-full text-xs font-cyber bg-purple-500/15 text-purple-300 border border-purple-500/30">Clutch Reflexes</span>
                        <span class="px-3 py-1 rounded-full text-xs font-cyber bg-purple-500/15 text-purple-300 border border-purple-500/30">Squad Synergy</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- ACADEMIC DOSSIER: Bento Grid & Digital Student Pass -->
        <section id="dossier" class="max-w-6xl mx-auto px-4 sm:px-6">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-4">
                <div>
                    <span class="font-cyber text-xs tracking-[0.3em] text-amber-400 uppercase">Official Credentials</span>
                    <h2 class="font-royal text-3xl sm:text-4xl font-bold text-white mt-1">Academic Dossier</h2>
                </div>
                <p class="text-slate-400 text-sm max-w-md">Verified student profile and academic focus areas at Rajshahi Cantonment Public School and College.</p>
            </div>

            <div class="grid lg:grid-cols-12 gap-6">
                <!-- Digital Student ID Pass (5 cols) -->
                <div class="lg:col-span-5 layer-card rounded-3xl p-6 sm:p-8 border-t-2 border-t-amber-400 flex flex-col justify-between relative overflow-hidden">
                    <div class="absolute -right-10 -bottom-10 text-amber-400/5 text-[140px] pointer-events-none">
                        <i class="fa-solid fa-graduation-cap"></i>
                    </div>

                    <div>
                        <div class="flex items-center justify-between border-b border-white/10 pb-4 mb-6">
                            <div>
                                <p class="text-[10px] font-cyber tracking-widest text-amber-400 uppercase">Student Identity Pass</p>
                                <h3 class="font-royal font-bold text-white text-base mt-0.5">RCPSC • RAJSHAHI</h3>
                            </div>
                            <span class="px-2.5 py-1 rounded bg-emerald-500/15 text-emerald-400 border border-emerald-500/30 text-[10px] font-bold uppercase tracking-wider">Active</span>
                        </div>

                        <div class="space-y-4 text-sm">
                            <div class="flex justify-between py-1.5 border-b border-white/5">
                                <span class="text-slate-400">Full Name</span>
                                <span class="font-bold text-white">Muhtasin Tajammul</span>
                            </div>
                            <div class="flex justify-between py-1.5 border-b border-white/5">
                                <span class="text-slate-400">Institution</span>
                                <span class="font-semibold text-amber-300 text-right max-w-[210px]">Rajshahi Cantonment Public School & College</span>
                            </div>
                            <div class="flex justify-between py-1.5 border-b border-white/5">
                                <span class="text-slate-400">Class</span>
                                <span class="font-bold text-white">XI (Higher Secondary)</span>
                            </div>
                            <div class="flex justify-between py-1.5 border-b border-white/5">
                                <span class="text-slate-400">Department</span>
                                <span class="font-bold text-amber-400">Business Studies</span>
                            </div>
                            <div class="flex justify-between py-1.5 border-b border-white/5">
                                <span class="text-slate-400">Form</span>
                                <span class="font-bold text-white">Shimul</span>
                            </div>
                            <div class="flex justify-between py-1.5">
                                <span class="text-slate-400">Class Roll</span>
                                <span class="font-cyber font-bold text-purple-400">430</span>
                            </div>
                        </div>
                    </div>

                    <div class="mt-8 pt-4 border-t border-white/10 flex items-center justify-between text-xs text-slate-400">
                        <span>Discipline • Unity • Excellence</span>
                        <span class="font-cyber text-amber-400/80">ID // 430-SHM</span>
                    </div>
                </div>

                <!-- Business Competencies & Core Pillars (7 cols) -->
                <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
                    <div class="layer-card rounded-3xl p-6 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <span class="text-amber-400 text-xl"><i class="fa-solid fa-coins"></i></span>
                                <span class="font-cyber text-xs text-slate-500">01</span>
                            </div>
                            <h4 class="font-royal font-bold text-lg text-white mb-2">Financial & Cost Analysis</h4>
                            <p class="text-slate-400 text-sm leading-relaxed">Understanding balance sheets, capital budgeting, and resource allocation—skills that directly translate into in-game economy management.</p>
                        </div>
                        <div class="mt-5">
                            <div class="flex justify-between text-xs mb-1.5">
                                <span class="text-slate-400">Analytical Proficiency</span>
                                <span class="text-amber-400 font-bold">94%</span>
                            </div>
                            <div class="w-full h-1.5 bg-white/10 rounded-full overflow-hidden">
                                <div class="h-full bg-gradient-to-r from-amber-500 to-yellow-300 w-[94%]"></div>
                            </div>
                        </div>
                    </div>

                    <div class="layer-card rounded-3xl p-6 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <span class="text-amber-400 text-xl"><i class="fa-solid fa-chess-king"></i></span>
                                <span class="font-cyber text-xs text-slate-500">02</span>
                            </div>
                            <h4 class="font-royal font-bold text-lg text-white mb-2">Leadership & Management</h4>
                            <p class="text-slate-400 text-sm leading-relaxed">Applying modern principles of organizational behavior, team coordination, and crisis resolution inside and outside the classroom.</p>
                        </div>
                        <div class="mt-5">
                            <div class="flex justify-between text-xs mb-1.5">
                                <span class="text-slate-400">Team Coordination</span>
                                <span class="text-amber-400 font-bold">96%</span>
                            </div>
                            <div class="w-full h-1.5 bg-white/10 rounded-full overflow-hidden">
                                <div class="h-full bg-gradient-to-r from-amber-500 to-yellow-300 w-[96%]"></div>
                            </div>
                        </div>
                    </div>

                    <div class="layer-card rounded-3xl p-6 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <span class="text-purple-400 text-xl"><i class="fa-solid fa-bullhorn"></i></span>
                                <span class="font-cyber text-xs text-slate-500">03</span>
                            </div>
                            <h4 class="font-royal font-bold text-lg text-white mb-2">Digital Brand & Esports</h4>
                            <p class="text-slate-400 text-sm leading-relaxed">Exploring the intersection of business marketing and the booming global esports ecosystem, sponsorships, and community building.</p>
                        </div>
                        <div class="mt-5">
                            <div class="flex justify-between text-xs mb-1.5">
                                <span class="text-slate-400">Market Vision</span>
                                <span class="text-purple-400 font-bold">91%</span>
                            </div>
                            <div class="w-full h-1.5 bg-white/10 rounded-full overflow-hidden">
                                <div class="h-full bg-gradient-to-r from-purple-500 to-pink-400 w-[91%]"></div>
                            </div>
                        </div>
                    </div>

                    <div class="layer-card rounded-3xl p-6 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <span class="text-purple-400 text-xl"><i class="fa-solid fa-bolt"></i></span>
                                <span class="font-cyber text-xs text-slate-500">04</span>
                            </div>
                            <h4 class="font-royal font-bold text-lg text-white mb-2">Rapid Risk Assessment</h4>
                            <p class="text-slate-400 text-sm leading-relaxed">Evaluating risk-versus-reward ratios in milliseconds—whether solving a business case study or making a final-circle push.</p>
                        </div>
                        <div class="mt-5">
                            <div class="flex justify-between text-xs mb-1.5">
                                <span class="text-slate-400">Decision Speed</span>
                                <span class="text-purple-400 font-bold">95%</span>
                            </div>
                            <div class="w-full h-1.5 bg-white/10 rounded-full overflow-hidden">
                                <div class="h-full bg-gradient-to-r from-purple-500 to-pink-400 w-[95%]"></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ESPORTS ARENA & SYNERGY MATRIX -->
        <section id="esports" class="max-w-6xl mx-auto px-4 sm:px-6">
            <div class="layer-card layer-card-cyber rounded-[2rem] p-7 sm:p-12 relative overflow-hidden">
                <div class="absolute -top-24 -right-24 w-80 h-80 bg-purple-600/20 rounded-full blur-3xl pointer-events-none"></div>
                <div class="absolute -bottom-24 -left-24 w-80 h-80 bg-amber-500/15 rounded-full blur-3xl pointer-events-none"></div>

                <div class="grid lg:grid-cols-12 gap-10 items-center relative z-10">
                    <div class="lg:col-span-5 space-y-5">
                        <span class="inline-block px-3 py-1 rounded-md bg-purple-500/20 border border-purple-400/40 font-cyber text-xs text-purple-300 tracking-widest">
                            FREE FIRE COMPETITIVE PROFILE
                        </span>
                        <h2 class="font-cyber text-3xl sm:text-4xl font-black text-white leading-tight">
                            THE REIGN OF <span class="text-gradient-cyber block">TE.DR4X4ON</span>
                        </h2>
                        <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
                            Every match is a miniature business operation: manage limited loot economy, secure high-value map territory, outmaneuver rival squads, and execute cleanly when stakes are highest.
                        </p>

                        <!-- Interactive Synergy Tabs -->
                        <div id="synergy" class="pt-2 space-y-3">
                            <p class="text-xs uppercase tracking-widest text-amber-400 font-bold">Interactive Business × Esports Matrix</p>
                            <div class="flex flex-wrap gap-2">
                                <button onclick="showSynergy('economy')" id="tab-economy" class="synergy-tab px-3.5 py-2 rounded-lg text-xs font-bold bg-amber-500/20 text-amber-300 border border-amber-400/40 transition">
                                    Resource Economy
                                </button>
                                <button onclick="showSynergy('leadership')" id="tab-leadership" class="synergy-tab px-3.5 py-2 rounded-lg text-xs font-bold bg-white/5 text-slate-400 border border-white/10 hover:text-white transition">
                                    Squad Leadership
                                </button>
                                <button onclick="showSynergy('risk')" id="tab-risk" class="synergy-tab px-3.5 py-2 rounded-lg text-xs font-bold bg-white/5 text-slate-400 border border-white/10 hover:text-white transition">
                                    Risk & Positioning
                                </button>
                            </div>
                            <div id="synergy-box" class="p-4 rounded-xl bg-black/50 border border-white/10 text-sm text-slate-300 leading-relaxed">
                                <strong class="text-amber-400">Capital Allocation → Clash Squad Economy:</strong> Just like budgeting capital in Business Studies, every credit spent on utility, armor, and weapons is calculated for maximum return on investment across rounds.
                            </div>
                        </div>
                    </div>

                    <!-- Esports Combat Stats & Loadout Grid -->
                    <div class="lg:col-span-7 grid sm:grid-cols-2 gap-4">
                        <div class="p-5 rounded-2xl bg-black/45 border border-purple-500/25 hover:border-purple-400/60 transition">
                            <p class="font-cyber text-[11px] text-purple-400 uppercase tracking-wider">Player Tag</p>
                            <p class="font-cyber text-xl font-bold text-white mt-1">TE.DR4X4ON</p>
                            <p class="text-xs text-slate-400 mt-1">UID: 1894160356</p>
                        </div>

                        <div class="p-5 rounded-2xl bg-black/45 border border-amber-500/25 hover:border-amber-400/60 transition">
                            <p class="font-cyber text-[11px] text-amber-400 uppercase tracking-wider">Primary Role</p>
                            <p class="font-cyber text-xl font-bold text-white mt-1">Tactical Rusher / IGL</p>
                            <p class="text-xs text-slate-400 mt-1">Mid-to-Close Range Dominance</p>
                        </div>

                        <div class="p-5 rounded-2xl bg-black/45 border border-purple-500/25 hover:border-purple-400/60 transition">
                            <p class="font-cyber text-[11px] text-purple-400 uppercase tracking-wider">Signature Aesthetic</p>
                            <p class="font-cyber text-xl font-bold text-white mt-1">Sovereign Throne</p>
                            <p class="text-xs text-slate-400 mt-1">Gold Arsenal & Phantom Aura</p>
                        </div>

                        <div class="p-5 rounded-2xl bg-black/45 border border-amber-500/25 hover:border-amber-400/60 transition">
                            <p class="font-cyber text-[11px] text-amber-400 uppercase tracking-wider">Home Base</p>
                            <p class="font-cyber text-xl font-bold text-white mt-1">Rajshahi, BD</p>
                            <p class="text-xs text-slate-400 mt-1">Bangladesh Server (BD)</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- CONNECT & SOCIAL HUB -->
        <section id="connect" class="max-w-4xl mx-auto px-4 sm:px-6 text-center">
            <div class="layer-card rounded-[2rem] p-8 sm:p-14 relative overflow-hidden">
                <div class="inline-flex items-center justify-center w-16 h-16 rounded-2xl bg-gradient-to-br from-amber-400 to-purple-600 p-[2px] mb-6">
                    <div class="w-full h-full bg-[#0b0d16] rounded-[14px] flex items-center justify-center text-2xl text-amber-400">
                        <i class="fa-solid fa-paper-plane"></i>
                    </div>
                </div>

                <h2 class="font-royal text-3xl sm:text-4xl font-bold text-white mb-3">Initiate Direct Contact</h2>
                <p class="text-slate-300 text-sm sm:text-base max-w-xl mx-auto mb-8">
                    Whether you want to collaborate on a business project, connect as a fellow RCPSC student, or challenge <span class="font-cyber text-purple-400">TE.DR4X4ON</span> in custom rooms, reach out directly.
                </p>

                <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                    <a href="https://www.facebook.com/share/1CRvvdQtvv/" target="_blank" rel="noopener noreferrer"
                       class="w-full sm:w-auto px-8 py-4 rounded-xl bg-[#1877F2] hover:bg-[#166fe5] text-white font-bold text-sm tracking-wide shadow-lg shadow-blue-600/30 transition transform hover:-translate-y-0.5 flex items-center justify-center gap-3">
                        <i class="fa-brands fa-facebook-f text-lg"></i>
                        <span>Official Facebook Profile</span>
                        <i class="fa-solid fa-arrow-up-right-from-square text-xs opacity-80"></i>
                    </a>

                    <button onclick="copyUID()"
                            class="w-full sm:w-auto px-8 py-4 rounded-xl layer-card hover:border-amber-400/50 text-amber-300 font-cyber font-bold text-xs sm:text-sm tracking-wider transition flex items-center justify-center gap-3">
                        <i class="fa-solid fa-gamepad"></i>
                        <span>UID: 1894160356</span>
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="relative z-10 border-t border-white/10 bg-[#050508]/90 backdrop-blur-md py-8 px-4">
        <div class="max-w-6xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-400">
            <div class="flex items-center gap-2">
                <span class="font-royal font-bold text-white">MUHTASIN TAJAMMUL</span>
                <span>•</span>
                <span>Class XI (Shimul) • Roll 430</span>
            </div>
            <p class="text-center sm:text-right">
                Rajshahi Cantonment Public School and College | <span class="font-cyber text-purple-400">TE.DR4X4ON</span>
            </p>
        </div>
    </footer>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-6 right-6 z-50 translate-y-20 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="layer-card border-amber-400/50 rounded-xl px-4 py-3 flex items-center gap-3 shadow-2xl">
            <i class="fa-solid fa-circle-check text-emerald-400"></i>
            <span class="text-xs font-semibold text-white">Free Fire UID <span class="font-cyber text-amber-400">1894160356</span> copied!</span>
        </div>
    </div>

    <script>
        // 1. Copy Free Fire UID with Toast Feedback
        function copyUID() {
            const uid = "1894160356";
            navigator.clipboard.writeText(uid).then(() => {
                const copyText = document.getElementById('copy-text');
                if (copyText) copyText.innerText = "Copied!";
                
                const toast = document.getElementById('toast');
                toast.classList.remove('translate-y-20', 'opacity-0');
                
                setTimeout(() => {
                    if (copyText) copyText.innerText = "Copy UID";
                    toast.classList.add('translate-y-20', 'opacity-0');
                }, 2500);
            });
        }

        // 2. Dual Identity Aura Switcher (Executive Gold vs. Esports Neon)
        function setMode(mode) {
            const body = document.body;
            const btnBiz = document.getElementById('btn-mode-biz');
            const btnEsp = document.getElementById('btn-mode-esp');
            const orb1 = document.getElementById('orb-1');
            const orb2 = document.getElementById('orb-2');

            if (mode === 'business') {
                body.classList.remove('mode-esports');
                body.classList.add('mode-business');
                btnBiz.className = "px-3 py-1.5 rounded-lg text-xs font-bold transition flex items-center gap-1.5 bg-amber-500/20 text-amber-300 border border-amber-500/40";
                btnEsp.className = "px-3 py-1.5 rounded-lg text-xs font-bold transition flex items-center gap-1.5 text-slate-400 hover:text-purple-300";
                orb1.style.transform = "scale(1.15)";
                orb2.style.transform = "scale(0.9)";
            } else {
                body.classList.remove('mode-business');
                body.classList.add('mode-esports');
                btnEsp.className = "px-3 py-1.5 rounded-lg text-xs font-bold transition flex items-center gap-1.5 bg-purple-500/25 text-purple-300 border border-purple-500/50";
                btnBiz.className = "px-3 py-1.5 rounded-lg text-xs font-bold transition flex items-center gap-1.5 text-slate-400 hover:text-amber-300";
                orb1.style.transform = "scale(0.9)";
                orb2.style.transform = "scale(1.2)";
            }
        }

        // 3. Interactive Business x Esports Synergy Tabs
        const synergyData = {
            economy: '<strong class="text-amber-400">Capital Allocation → Clash Squad Economy:</strong> Just like budgeting capital in Business Studies, every credit spent on utility, armor, and weapons is calculated for maximum return on investment across rounds.',
            leadership: '<strong class="text-purple-400">Organizational Management → Squad IGL:</strong> Coordinating four teammates during chaotic end-zones requires clear communication, role delegation, and calm morale management.',
            risk: '<strong class="text-amber-400">Market Strategy → Safe-Zone Rotation:</strong> Reading opponent movements and securing high-ground compound control mirrors competitive market positioning before rivals react.'
        };

        function showSynergy(key) {
            document.getElementById('synergy-box').innerHTML = synergyData[key];
            document.querySelectorAll('.synergy-tab').forEach(btn => {
                btn.className = "synergy-tab px-3.5 py-2 rounded-lg text-xs font-bold bg-white/5 text-slate-400 border border-white/10 hover:text-white transition";
            });
            const activeBtn = document.getElementById('tab-' + key);
            activeBtn.className = "synergy-tab px-3.5 py-2 rounded-lg text-xs font-bold bg-amber-500/20 text-amber-300 border border-amber-400/40 transition";
        }

        // 4. Subtle 3D Tilt Effect on Throne Showcase Card
        const tiltCard = document.getElementById('tilt-card');
        if (tiltCard) {
            tiltCard.addEventListener('mousemove', (e) => {
                const rect = tiltCard.getBoundingClientRect();
                const x = (e.clientX - rect.left) / rect.width - 0.5;
                const y = (e.clientY - rect.top) / rect.height - 0.5;
                tiltCard.style.transform = `perspective(1000px) rotateY(${x * 8}deg) rotateX(${-y * 8}deg)`;
            });
            tiltCard.addEventListener('mouseleave', () => {
                tiltCard.style.transform = 'perspective(1000px) rotateY(0deg) rotateX(0deg)';
            });
        }
    </script>
</body>
</html>
