# LIGAMATOREALMANUNZ
App para futebol 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Liga Mato Real - Sistema de Times</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;800;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            font-family: 'Montserrat', sans-serif;
        }
        
        :root {
            --team-primary: #1e40af;
            --team-secondary: #3b82f6;
            --team-accent: #60a5fa;
        }

        body {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            min-height: 100vh;
        }

        .glass-panel {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .team-card {
            transition: all 0.3s ease;
            background: linear-gradient(135deg, var(--team-primary) 0%, var(--team-secondary) 100%);
        }

        .team-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        .input-field {
            background: rgba(255, 255, 255, 0.1);
            border: 2px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s ease;
        }

        .input-field:focus {
            border-color: var(--team-accent);
            box-shadow: 0 0 0 3px rgba(96, 165, 250, 0.2);
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--team-primary) 0%, var(--team-secondary) 100%);
            transition: all 0.3s ease;
        }

        .btn-primary:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(59, 130, 246, 0.4);
        }

        .match-card {
            background: linear-gradient(135deg, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0.05) 100%);
            border-left: 4px solid var(--team-accent);
        }

        .finance-card {
            background: linear-gradient(135deg, rgba(34, 197, 94, 0.2) 0%, rgba(34, 197, 94, 0.1) 100%);
            border: 1px solid rgba(34, 197, 94, 0.3);
        }

        .player-tag {
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(5px);
        }

        .vs-badge {
            background: linear-gradient(135deg, #fbbf24 0%, #f59e0b 100%);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        .field-bg {
            background-image: 
                linear-gradient(0deg, transparent 24%, rgba(255,255,255,0.05) 25%, rgba(255,255,255,0.05) 26%, transparent 27%, transparent 74%, rgba(255,255,255,0.05) 75%, rgba(255,255,255,0.05) 76%, transparent 77%, transparent),
                linear-gradient(90deg, transparent 24%, rgba(255,255,255,0.05) 25%, rgba(255,255,255,0.05) 26%, transparent 27%, transparent 74%, rgba(255,255,255,0.05) 75%, rgba(255,255,255,0.05) 76%, transparent 77%, transparent);
            background-size: 50px 50px;
        }

        .slide-in {
            animation: slideIn 0.5s ease-out;
        }

        @keyframes slideIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .color-picker-wrapper {
            position: relative;
            overflow: hidden;
        }

        .color-picker-wrapper input[type="color"] {
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            cursor: pointer;
        }

        .score-input {
            background: rgba(0,0,0,0.3);
            border: 2px solid rgba(255,255,255,0.3);
            color: white;
            font-weight: bold;
            text-align: center;
        }

        .tab-active {
            border-bottom: 3px solid var(--team-accent);
            color: white;
        }

        .hidden-section {
            display: none;
        }

        .show-section {
            display: block;
            animation: fadeIn 0.4s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
    </style>
</head>
<body class="text-white overflow-x-hidden">

    <!-- Header -->
    <header class="fixed top-0 w-full z-50 glass-panel border-b border-white/10">
        <div class="container mx-auto px-4 py-4 flex justify-between items-center">
            <div class="flex items-center gap-3">
                <div class="w-12 h-12 rounded-full bg-gradient-to-br from-green-400 to-blue-600 flex items-center justify-center text-2xl font-bold shadow-lg">
                    <i class="fas fa-futbol"></i>
                </div>
                <div>
                    <h1 class="text-2xl font-black tracking-tighter">LIGA MATO REAL</h1>
                    <p class="text-xs text-gray-400 uppercase tracking-widest">Campeonato Regional</p>
                </div>
            </div>
            <nav class="hidden md:flex gap-6 text-sm font-semibold">
                <button onclick="showSection('home')" class="hover:text-blue-400 transition">Início</button>
                <button onclick="showSection('teams')" class="hover:text-blue-400 transition">Times</button>
                <button onclick="showSection('matches')" class="hover:text-blue-400 transition">Jogos</button>
                <button onclick="showSection('register')" class="btn-primary px-6 py-2 rounded-full text-sm">Cadastrar Time</button>
            </nav>
            <button class="md:hidden text-2xl" onclick="toggleMobileMenu()">
                <i class="fas fa-bars"></i>
            </button>
        </div>
    </header>

    <!-- Mobile Menu -->
    <div id="mobileMenu" class="fixed inset-0 z-40 bg-slate-900/95 hidden flex-col items-center justify-center gap-6 text-xl">
        <button onclick="showSection('home'); toggleMobileMenu()" class="hover:text-blue-400">Início</button>
        <button onclick="showSection('teams'); toggleMobileMenu()" class="hover:text-blue-400">Times</button>
        <button onclick="showSection('matches'); toggleMobileMenu()" class="hover:text-blue-400">Jogos</button>
        <button onclick="showSection('register'); toggleMobileMenu()" class="text-blue-400 font-bold">Cadastrar Time</button>
        <button onclick="toggleMobileMenu()" class="absolute top-6 right-6 text-3xl"><i class="fas fa-times"></i></button>
    </div>

    <!-- Main Content -->
    <main class="container mx-auto px-4 pt-24 pb-12">

        <!-- Home Section -->
        <section id="home" class="show-section">
            <div class="text-center py-20 relative overflow-hidden rounded-3xl mb-12 field-bg">
                <div class="absolute inset-0 bg-gradient-to-t from-slate-900 via-transparent to-transparent"></div>
                <div class="relative z-10">
                    <h2 class="text-5xl md:text-7xl font-black mb-6 bg-clip-text text-transparent bg-gradient-to-r from-green-400 via-blue-500 to-purple-600">
                        CAMPEONATO MATO REAL
                    </h2>
                    <p class="text-xl text-gray-300 mb-8 max-w-2xl mx-auto">
                        O maior campeonato de futebol amador da região. Cadastre seu time, gerencie seus jogadores e conquiste o título!
                    </p>
                    <div class="flex gap-4 justify-center flex-wrap">
                        <button onclick="showSection('register')" class="btn-primary px-8 py-4 rounded-full font-bold text-lg shadow-lg hover:shadow-blue-500/50 transition">
                            <i class="fas fa-plus-circle mr-2"></i>Cadastrar Time
                        </button>
                        <button onclick="showSection('matches')" class="glass-panel px-8 py-4 rounded-full font-bold text-lg hover:bg-white/10 transition border border-white/20">
                            <i class="fas fa-calendar-alt mr-2"></i>Ver Jogos
                        </button>
                    </div>
                </div>
                <div class="absolute -bottom-20 -right-20 w-96 h-96 bg-blue-500/20 rounded-full blur-3xl"></div>
                <div class="absolute -top-20 -left-20 w-96 h-96 bg-green-500/20 rounded-full blur-3xl"></div>
            </div>

            <!-- Stats -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
                <div class="glass-panel rounded-2xl p-6 text-center">
                    <div class="text-4xl font-black text-blue-400 mb-2" id="totalTeams">0</div>
                    <div class="text-gray-400 uppercase text-sm tracking-wider">Times Cadastrados</div>
                </div>
                <div class="glass-panel rounded-2xl p-6 text-center">
                    <div class="text-4xl font-black text-green-400 mb-2" id="totalPlayers">0</div>
                    <div class="text-gray-400 uppercase text-sm tracking-wider">Jogadores</div>
                </div>
                <div class="glass-panel rounded-2xl p-6 text-center">
                    <div class="text-4xl font-black text-purple-400 mb-2" id="totalMatches">0</div>
                    <div class="text-gray-400 uppercase text-sm tracking-wider">Jogos Marcados</div>
                </div>
            </div>
        </section>

        <!-- Registration Section -->
        <section id="register" class="hidden-section">
            <div class="max-w-4xl mx-auto">
                <h2 class="text-4xl font-black mb-8 text-center">
                    <span class="bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-green-400">
                        Cadastro de Time
                    </span>
                </h2>

                <form id="teamForm" class="glass-panel rounded-3xl p-8 space-y-8">
                    <!-- Team Name & Colors -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div class="space-y-2">
                            <label class="text-sm font-bold text-gray-300 uppercase tracking-wider">Nome do Time</label>
                            <input type="text" id="teamName" required class="input-field w-full px-4 py-3 rounded-xl text-white placeholder-gray-500 focus:outline-none" placeholder="Ex: Atlético Mato Real">
                        </div>
                        
                        <div class="space-y-2">
                            <label class="text-sm font-bold text-gray-300 uppercase tracking-wider">Cor Principal do Time</label>
                            <div class="flex gap-3">
                                <div class="color-picker-wrapper w-12 h-12 rounded-full overflow-hidden border-2 border-white/30 cursor-pointer hover:scale-110 transition" style="background: #1e40af;">
                                    <input type="color" id="teamColor" value="#1e40af" onchange="updateColorPreview(this.value)">
                                </div>
                                <input type="text" id="colorHex" value="#1e40af" readonly class="input-field flex-1 px-4 py-3 rounded-xl text-white text-center font-mono">
                            </div>
                        </div>
                    </div>

                    <!-- Logo Upload -->
                    <div class="space-y-2">
                        <label class="text-sm font-bold text-gray-300 uppercase tracking-wider">Logo do Time</label>
                        <div class="border-2 border-dashed border-white/20 rounded-2xl p-8 text-center hover:border-blue-400/50 transition cursor-pointer relative overflow-hidden group" onclick="document.getElementById('logoInput').click()">
                            <input type="file" id="logoInput" accept="image/*" class="hidden" onchange="previewLogo(this)">
                            <div id="logoPreview" class="hidden mb-4">
                                <img id="logoImg" class="mx-auto h-32 w-32 object-contain rounded-full border-4 border-white/20">
                            </div>
                            <div id="logoPlaceholder" class="space-y-2">
                                <i class="fas fa-cloud-upload-alt text-4xl text-gray-400 group-hover:text-blue-400 transition"></i>
                                <p class="text-gray-400">Clique para upload da logo</p>
                                <p class="text-xs text-gray-500">PNG, JPG até 5MB</p>
                            </div>
                        </div>
                    </div>

                    <!-- Players Section -->
                    <div class="space-y-4">
                        <div class="flex justify-between items-center">
                            <label class="text-sm font-bold text-gray-300 uppercase tracking-wider">Jogadores</label>
                            <button type="button" onclick="addPlayerField()" class="text-blue-400 hover:text-blue-300 text-sm font-semibold flex items-center gap-2">
                                <i class="fas fa-plus"></i> Adicionar Jogador
                            </button>
                        </div>
                        <div id="playersContainer" class="space-y-3">
                            <div class="flex gap-3">
                                <input type="text" placeholder="Nome do jogador" class="input-field flex-1 px-4 py-3 rounded-xl text-white placeholder-gray-500 focus:outline-none player-input">
                                <select class="input-field px-4 py-3 rounded-xl text-white focus:outline-none w-32">
                                    <option value="Goleiro">GOL</option>
                                    <option value="Defesa">DEF</option>
                                    <option value="Meio">MEI</option>
                                    <option value="Ataque">ATA</option>
                                </select>
                                <button type="button" onclick="this.parentElement.remove()" class="text-red-400 hover:text-red-300 px-3">
                                    <i class="fas fa-trash"></i>
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Financial Info -->
                    <div class="finance-card rounded-2xl p-6 space-y-4">
                        <h3 class="font-bold text-green-400 flex items-center gap-2">
                            <i class="fas fa-coins"></i> Situação Financeira
                        </h3>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div>
                                <label class="text-xs text-gray-400 uppercase">Orçamento Mensal (R$)</label>
                                <input type="number" id="budget" class="input-field w-full px-4 py-3 rounded-xl text-white focus:outline-none" placeholder="0,00" step="0.01">
                            </div>
                            <div>
                                <label class="text-xs text-gray-400 uppercase">Saldo em Caixa (R$)</label>
                                <input type="number" id="balance" class="input-field w-full px-4 py-3 rounded-xl text-white focus:outline-none" placeholder="0,00" step="0.01">
                            </div>
                        </div>
                        <div>
                            <label class="text-xs text-gray-400 uppercase">Patrocinadores</label>
                            <input type="text" id="sponsors" class="input-field w-full px-4 py-3 rounded-xl text-white focus:outline-none" placeholder="Ex: Bar do Zé, Mercado Central...">
                        </div>
                    </div>

                    <button type="submit" class="w-full btn-primary py-4 rounded-xl font-bold text-lg shadow-lg hover:shadow-blue-500/50 transition flex items-center justify-center gap-2">
                        <i class="fas fa-save"></i> Cadastrar Time
                    </button>
                </form>
            </div>
        </section>

        <!-- Teams Section -->
        <section id="teams" class="hidden-section">
            <h2 class="text-4xl font-black mb-8 text-center">Times Cadastrados</h2>
            <div id="teamsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Teams will be injected here -->
            </div>
            <div id="noTeams" class="text-center py-20 text-gray-400">
                <i class="fas fa-users text-6xl mb-4 opacity-50"></i>
                <p class="text-xl">Nenhum time cadastrado ainda</p>
                <button onclick="showSection('register')" class="mt-4 text-blue-400 hover:underline">Cadastrar primeiro time</button>
            </div>
        </section>

        <!-- Matches Section -->
        <section id="matches" class="hidden-section">
            <div class="flex justify-between items-center mb-8 flex-wrap gap-4">
                <h2 class="text-4xl font-black">Jogos Marcados</h2>
                <button onclick="openMatchModal()" class="btn-primary px-6 py-3 rounded-full font-bold shadow-lg flex items-center gap-2">
                    <i class="fas fa-plus"></i> Marcar Jogo
                </button>
            </div>

            <div id="matchesList" class="space-y-4 max-w-4xl mx-auto">
                <!-- Matches will be injected here -->
            </div>
            <div id="noMatches" class="text-center py-20 text-gray-400 hidden">
                <i class="fas fa-calendar-times text-6xl mb-4 opacity-50"></i>
                <p class="text-xl">Nenhum jogo marcado</p>
            </div>
        </section>

        <!-- Team Detail Modal -->
        <div id="teamModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
            <div class="glass-panel rounded-3xl max-w-2xl w-full max-h-[90vh] overflow-y-auto relative" id="teamModalContent">
                <button onclick="closeTeamModal()" class="absolute top-4 right-4 text-2xl hover:text-red-400 transition z-10">
                    <i class="fas fa-times"></i>
                </button>
                <div id="teamDetailContent">
                    <!-- Content injected via JS -->
                </div>
            </div>
        </div>

        <!-- Match Modal -->
        <div id="matchModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
            <div class="glass-panel rounded-3xl max-w-lg w-full p-6 relative">
                <button onclick="closeMatchModal()" class="absolute top-4 right-4 text-2xl hover:text-red-400 transition">
                    <i class="fas fa-times"></i>
                </button>
                <h3 class="text-2xl font-bold mb-6 text-center">Marcar Novo Jogo</h3>
                <form id="matchForm" class="space-y-4">
                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <label class="text-xs text-gray-400 uppercase block mb-2">Time Mandante</label>
                            <select id="homeTeam" class="input-field w-full px-4 py-3 rounded-xl text-white focus:outline-none" required>
                                <option value="">Selecione...</option>
                            </select>
                        </div>
                        <div>
                            <label class="text-xs text-gray-400 uppercase block mb-2">Time Visitante</label>
                            <select id="awayTeam" class="input-field w-full px-4 py-3 rounded-xl text-white focus:outline-none" required>
                                <option value="">Selecione...</option>
                            </select>
                        </div>
                    </div>
                    <div>
                        <label class="text-xs text-gray-400 uppercase block mb-2">Data e Hora</label>
                        <input type="datetime-local" id="matchDate" required class="input-field w-full px-4 py-3 rounded-xl text-white focus:outline-none [color-scheme:dark]">
                    </div>
                    <div>
                        <label class="text-xs text-gray-400 uppercase block mb-2">Local</label>
                        <input type="text" id="matchLocation" required class="input-field w-full px-4 py-3 rounded-xl text-white focus:outline-none" placeholder="Ex: Campo Municipal">
                    </div>
                    <button type="submit" class="w-full btn-primary py-3 rounded-xl font-bold mt-4">
                        Confirmar Jogo
                    </button>
                </form>
            </div>
        </div>

    </main>

    <script>
        // Data Storage
        let teams = JSON.parse(localStorage.getItem('matoRealTeams')) || [];
        let matches = JSON.parse(localStorage.getItem('matoRealMatches')) || [];

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            updateStats();
            renderTeams();
            renderMatches();
            updateMatchSelects();
            
            // Set default color
            updateColorPreview('#1e40af');
        });

        // Navigation
        function showSection(sectionId) {
            document.querySelectorAll('main > section').forEach(section => {
                section.classList.remove('show-section');
                section.classList.add('hidden-section');
            });
            document.getElementById(sectionId).classList.remove('hidden-section');
            document.getElementById(sectionId).classList.add('show-section');
            
            if (sectionId === 'teams') renderTeams();
            if (sectionId === 'matches') {
                renderMatches();
                updateMatchSelects();
            }
        }

        function toggleMobileMenu() {
            const menu = document.getElementById('mobileMenu');
            menu.classList.toggle('hidden');
            menu.classList.toggle('flex');
        }

        // Color Preview
        function updateColorPreview(color) {
            document.getElementById('colorHex').value = color;
            const wrapper = document.querySelector('.color-picker-wrapper');
            wrapper.style.background = color;
            
            // Update CSS variables for preview
            document.documentElement.style.setProperty('--team-primary', color);
            document.documentElement.style.setProperty('--team-secondary', adjustBrightness(color, 20));
            document.documentElement.style.setProperty('--team-accent', adjustBrightness(color, 40));
        }

        function adjustBrightness(hex, percent) {
            const num = parseInt(hex.replace("#",""), 16);
            const amt = Math.round(2.55 * percent);
            const R = (num >> 16) + amt;
            const G = (num >> 8 & 0x00FF) + amt;
            const B = (num & 0x0000FF) + amt;
            return "#" + (0x1000000 + (R<255?R<1?0:R:255)*0x10000 + (G<255?G<1?0:G:255)*0x100 + (B<255?B<1?0:B:255)).toString(16).slice(1);
        }

        // Logo Preview
        function previewLogo(input) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    document.getElementById('logoImg').src = e.target.result;
                    document.getElementById('logoPreview').classList.remove('hidden');
                    document.getElementById('logoPlaceholder').classList.add('hidden');
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        // Add Player Field
        function addPlayerField() {
            const container = document.getElementById('playersContainer');
            const div = document.createElement('div');
            div.className = 'flex gap-3 slide-in';
            div.innerHTML = `
                <input type="text" placeholder="Nome do jogador" class="input-field flex-1 px-4 py-3 rounded-xl text-white placeholder-gray-500 focus:outline-none player-input">
                <select class="input-field px-4 py-3 rounded-xl text-white focus:outline-none w-32">
                    <option value="Goleiro">GOL</option>
                    <option value="Defesa">DEF</option>
                    <option value="Meio">MEI</option>
                    <option value="Ataque">ATA</option>
                </select>
                <button type="button" onclick="this.parentElement.remove()" class="text-red-400 hover:text-red-300 px-3">
                    <i class="fas fa-trash"></i>
                </button>
            `;
            container.appendChild(div);
        }

        // Form Submission
        document.getElementById('teamForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const players = [];
            document.querySelectorAll('.player-input').forEach((input, index) => {
                if (input.value.trim()) {
                    const position = input.parentElement.querySelector('select').value;
                    players.push({
                        name: input.value.trim(),
                        position: position,
                        number: index + 1
                    });
                }
            });

            const team = {
                id: Date.now(),
                name: document.getElementById('teamName').value,
                color: document.getElementById('teamColor').value,
                logo: document.getElementById('logoImg').src || null,
                players: players,
                finance: {
                    budget: parseFloat(document.getElementById('budget').value) || 0,
                    balance: parseFloat(document.getElementById('balance').value) || 0,
                    sponsors: document.getElementById('sponsors').value
                },
                createdAt: new Date().toLocaleDateString('pt-BR')
            };

            teams.push(team);
            localStorage.setItem('matoRealTeams', JSON.stringify(teams));
            
            // Reset form
            this.reset();
            document.getElementById('logoPreview').classList.add('hidden');
            document.getElementById('logoPlaceholder').classList.remove('hidden');
            document.getElementById('playersContainer').innerHTML = `
                <div class="flex gap-3">
                    <input type="text" placeholder="Nome do jogador" class="input-field flex-1 px-4 py-3 rounded-xl text-white placeholder-gray-500 focus:outline-none player-input">
                    <select class="input-field px-4 py-3 rounded-xl text-white focus:outline-none w-32">
                        <option value="Goleiro">GOL</option>
                        <option value="Defesa">DEF</option>
                        <option value="Meio">MEI</option>
                        <option value="Ataque">ATA</option>
                    </select>
                    <button type="button" onclick="this.parentElement.remove()" class="text-red-400 hover:text-red-300 px-3">
                        <i class="fas fa-trash"></i>
                    </button>
                </div>
            `;
            updateColorPreview('#1e40af');
            
            updateStats();
            showSection('teams');
            
            // Show success animation
            alert('Time cadastrado com sucesso!');
        });

        // Render Teams
        function renderTeams() {
            const grid = document.getElementById('teamsGrid');
            const noTeams = document.getElementById('noTeams');
            
            if (teams.length === 0) {
                grid.innerHTML = '';
                noTeams.classList.remove('hidden');
                return;
            }
            
            noTeams.classList.add('hidden');
            grid.innerHTML = teams.map(team => {
                const secondaryColor = adjustBrightness(team.color, 30);
                return `
                    <div class="team-card rounded-2xl p-6 cursor-pointer relative overflow-hidden group" 
                         style="background: linear-gradient(135deg, ${team.color} 0%, ${secondaryColor} 100%)"
                         onclick="showTeamDetail(${team.id})">
                        <div class="absolute top-0 right-0 w-32 h-32 bg-white/10 rounded-full -mr-16 -mt-16 blur-2xl group-hover:scale-150 transition duration-500"></div>
                        
                        <div class="relative z-10 flex items-center gap-4 mb-4">
                            <div class="w-20 h-20 rounded-full bg-white/20 backdrop-blur-sm flex items-center justify-center border-2 border-white/30 overflow-hidden">
                                ${team.logo ? 
                                    `<img src="${team.logo}" class="w-full h-full object-cover">` : 
                                    `<i class="fas fa-shield-alt text-3xl text-white/80"></i>`
                                }
                            </div>
                            <div>
                                <h3 class="text-xl font-bold text-white leading-tight">${team.name}</h3>
                                <p class="text-white/70 text-sm">${team.players.length} jogadores</p>
                            </div>
                        </div>
                        
                        <div class="relative z-10 flex justify-between items-end">
                            <div class="space-y-1">
                                <div class="flex items-center gap-2 text-white/80 text-sm">
                                    <i class="fas fa-wallet"></i>
                                    <span>Saldo: R$ ${team.finance.balance.toFixed(2)}</span>
                                </div>
                                <div class="flex items-center gap-2 text-white/80 text-sm">
                                    <i class="fas fa-calendar"></i>
                                    <span>Desde: ${team.createdAt}</span>
                                </div>
                            </div>
                            <div class="w-10 h-10 rounded-full bg-white/20 flex items-center justify-center group-hover:bg-white/30 transition">
                                <i class="fas fa-arrow-right text-white"></i>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        // Show Team Detail
        function showTeamDetail(teamId) {
            const team = teams.find(t => t.id === teamId);
            if (!team) return;
            
            const modal = document.getElementById('teamModal');
            const content = document.getElementById('teamDetailContent');
            const secondaryColor = adjustBrightness(team.color, 30);
            
            content.innerHTML = `
                <div class="relative h-48 rounded-t-3xl overflow-hidden" style="background: linear-gradient(135deg, ${team.color} 0%, ${secondaryColor} 100%)">
                    <div class="absolute inset-0 bg-[url('data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjAiIGhlaWdodD0iMjAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGNpcmNsZSBjeD0iMiIgY3k9IjIiIHI9IjIiIGZpbGw9InJnYmEoMjU1LDI1NSwyNTUsMC4xKSIvPjwvc3ZnPg==')] opacity-30"></div>
                    <div class="absolute bottom-0 left-0 w-full h-24 bg-gradient-to-t from-slate-900 to-transparent"></div>
                    <div class="absolute bottom-4 left-6 flex items-end gap-4">
                        <div class="w-24 h-24 rounded-full bg-white/20 backdrop-blur-md border-4 border-white/30 overflow-hidden shadow-2xl">
                            ${team.logo ? 
                                `<img src="${team.logo}" class="w-full h-full object-cover">` : 
                                `<div class="w-full h-full flex items-center justify-center text-white/80 text-3xl"><i class="fas fa-shield-alt"></i></div>`
                            }
                        </div>
                        <div class="mb-2">
                            <h2 class="text-3xl font-black text-white">${team.name}</h2>
                            <p class="text-white/80 text-sm">Fundado em ${team.createdAt}</p>
                        </div>
                    </div>
                </div>
                
                <div class="p-6 space-y-6">
                    <!-- Financial Card -->
                    <div class="finance-card rounded-xl p-4">
                        <h4 class="font-bold text-green-400 mb-3 flex items-center gap-2">
                            <i class="fas fa-chart-line"></i> Finanças
                        </h4>
                        <div class="grid grid-cols-3 gap-4 text-center">
                            <div>
                                <div class="text-2xl font-bold text-white">R$ ${team.finance.budget.toFixed(0)}</div>
                                <div class="text-xs text-gray-400 uppercase">Orçamento</div>
                            </div>
                            <div>
                                <div class="text-2xl font-bold text-green-400">R$ ${team.finance.balance.toFixed(0)}</div>
                                <div class="text-xs text-gray-400 uppercase">Saldo</div>
                            </div>
                            <div>
                                <div class="text-lg font-bold text-white truncate">${team.finance.sponsors || 'Nenhum'}</div>
                                <div class="text-xs text-gray-400 uppercase">Patrocinadores</div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Players List -->
                    <div>
                        <h4 class="font-bold text-white mb-4 flex items-center gap-2">
                            <i class="fas fa-users"></i> Elenco (${team.players.length} jogadores)
                        </h4>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            ${team.players.map(player => `
                                <div class="glass-panel rounded-lg p-3 flex items-center gap-3">
                                    <div class="w-10 h-10 rounded-full flex items-center justify-center font-bold text-sm" style="background: ${team.color}">
                                        ${player.number}
                                    </div>
                                    <div class="flex-1">
                                        <div class="font-semibold text-white">${player.name}</div>
                                        <div class="text-xs text-gray-400">${player.position}</div>
                                    </div>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                    
                    <button onclick="deleteTeam(${team.id})" class="w-full py-3 rounded-xl border border-red-500/50 text-red-400 hover:bg-red-500/10 transition font-semibold">
                        <i class="fas fa-trash-alt mr-2"></i> Excluir Time
                    </button>
                </div>
            `;
            
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeTeamModal() {
            const modal = document.getElementById('teamModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function deleteTeam(teamId) {
            if (confirm('Tem certeza que deseja excluir este time?')) {
                teams = teams.filter(t => t.id !== teamId);
                matches = matches.filter(m => m.homeTeamId !== teamId && m.awayTeamId !== teamId);
                localStorage.setItem('matoRealTeams', JSON.stringify(teams));
                localStorage.setItem('matoRealMatches', JSON.stringify(matches));
                closeTeamModal();
                renderTeams();
                renderMatches();
                updateStats();
                updateMatchSelects();
            }
        }

        // Match Functions
        function openMatchModal() {
            if (teams.length < 2) {
                alert('Cadastre pelo menos 2 times para marcar um jogo!');
                return;
            }
            document.getElementById('matchModal').classList.remove('hidden');
            document.getElementById('matchModal').classList.add('flex');
        }

        function closeMatchModal() {
            document.getElementById('matchModal').classList.add('hidden');
            document.getElementById('matchModal').classList.remove('flex');
        }

        function updateMatchSelects() {
            const homeSelect = document.getElementById('homeTeam');
            const awaySelect = document.getElementById('awayTeam');
            
            const options = teams.map(t => `<option value="${t.id}">${t.name}</option>`).join('');
            
            homeSelect.innerHTML = '<option value="">Selecione...</option>' + options;
            awaySelect.innerHTML = '<option value="">Selecione...</option>' + options;
        }

        document.getElementById('matchForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const homeId = parseInt(document.getElementById('homeTeam').value);
            const awayId = parseInt(document.getElementById('awayTeam').value);
            
            if (homeId === awayId) {
                alert('Selecione times diferentes!');
                return;
            }
            
            const match = {
                id: Date.now(),
                homeTeamId: homeId,
                awayTeamId: awayId,
                date: document.getElementById('matchDate').value,
                location: document.getElementById('matchLocation').value,
                homeScore: null,
                awayScore: null,
                status: 'scheduled'
            };
            
            matches.push(match);
            localStorage.setItem('matoRealMatches', JSON.stringify(matches));
            
            this.reset();
            closeMatchModal();
            renderMatches();
            updateStats();
        });

        function renderMatches() {
            const list = document.getElementById('matchesList');
            const noMatches = document.getElementById('noMatches');
            
            if (matches.length === 0) {
                list.innerHTML = '';
                noMatches.classList.remove('hidden');
                return;
            }
            
            noMatches.classList.add('hidden');
            
            // Sort by date
            const sortedMatches = [...matches].sort((a, b) => new Date(a.date) - new Date(b.date));
            
            list.innerHTML = sortedMatches.map(match => {
                const homeTeam = teams.find(t => t.id === match.homeTeamId);
                const awayTeam = teams.find(t => t.id === match.matchAwayTeamId);
                
                if (!homeTeam || !awayTeam) return '';
                
                const matchDate = new Date(match.date);
                const formattedDate = matchDate.toLocaleDateString('pt-BR', { 
                    day: '2-digit', 
                    month: 'short', 
                    year: 'numeric',
                    hour: '2-digit',
                    minute: '2-digit'
                });
                
                const isPast = new Date() > matchDate;
                const statusColor = match.status === 'finished' ? 'text-green-400' : (isPast ? 'text-yellow-400' : 'text-blue-400');
                const statusText = match.status === 'finished' ? 'Encerrado' : (isPast ? 'Em andamento' : 'Agendado');
                
                return `
                    <div class="match-card rounded-2xl p-6 relative overflow-hidden">
                        <div class="flex justify-between items-start mb-4">
                            <span class="text-xs font-bold uppercase tracking-wider ${statusColor} border border-current px-3 py-1 rounded-full">
                                ${statusText}
                            </span>
                            <div class="flex gap-2">
                                ${match.status !== 'finished' ? `
                                    <button onclick="editScore(${match.id})" class="text-gray-400 hover:text-white transition" title="Editar Placar">
                                        <i class="fas fa-edit"></i>
                                    </button>
                                ` : ''}
                                <button onclick="deleteMatch(${match.id})" class="text-gray-400 hover:text-red-400 transition" title="Excluir">
                                    <i class="fas fa-trash"></i>
                                </button>
                            </div>
                        </div>
                        
                        <div class="flex items-center justify-between gap-4">
                            <div class="flex-1 text-right">
                                <div class="font-bold text-lg mb-1">${homeTeam.name}</div>
                                <div class="w-12 h-12 rounded-full bg-white/10 mx-auto ml-auto mr-0 flex items-center justify-center overflow-hidden">
                                    ${homeTeam.logo ? `<img src="${homeTeam.logo}" class="w-full h-full object-cover">` : '<i class="fas fa-shield-alt text-gray-400"></i>'}
                                </div>
                            </div>
                            
                            <div class="flex flex-col items-center px-4">
                                ${match.status === 'finished' ? `
                                    <div class="flex items-center gap-3 text-3xl font-black">
                                        <span class="text-white">${match.homeScore}</span>
                                        <span class="text-gray-500 text-xl">x</span>
                                        <span class="text-white">${match.awayScore}</span>
                                    </div>
                                ` : `
                                    <div class="vs-badge w-12 h-12 rounded-full flex items-center justify-center text-slate-900 font-black text-sm">
                                        VS
                                    </div>
                                `}
                                <div class="mt-2 text-xs text-gray-400 font-mono">${formattedDate}</div>
                            </div>
                            
                            <div class="flex-1">
                                <div class="font-bold text-lg mb-1">${awayTeam.name}</div>
                                <div class="w-12 h-12 rounded-full bg-white/10 flex items-center justify-center overflow-hidden">
                                    ${awayTeam.logo ? `<img src="${awayTeam.logo}" class="w-full h-full object-cover">` : '<i class="fas fa-shield-alt text-gray-400"></i>'}
                                </div>
                            </div>
                        </div>
                        
                        <div class="mt-4 pt-4 border-t border-white/10 flex items-center justify-center gap-2 text-sm text-gray-400">
                            <i class="fas fa-map-marker-alt"></i>
                            ${match.location}
                        </div>
                    </div>
                `;
            }).join('');
        }

        function editScore(matchId) {
            const match = matches.find(m => m.id === matchId);
            if (!match) return;
            
            const homeScore = prompt('Gols do time mandante:');
            if (homeScore === null) return;
            const awayScore = prompt('Gols do time visitante:');
            if (awayScore === null) return;
            
            match.homeScore = parseInt(homeScore) || 0;
            match.awayScore = parseInt(awayScore) || 0;
            match.status = 'finished';
            
            localStorage.setItem('matoRealMatches', JSON.stringify(matches));
            renderMatches();
        }

        function deleteMatch(matchId) {
            if (confirm('Excluir este jogo?')) {
                matches = matches.filter(m => m.id !== matchId);
                localStorage.setItem('matoRealMatches', JSON.stringify(matches));
                renderMatches();
                updateStats();
            }
        }

        function updateStats() {
            document.getElementById('totalTeams').textContent = teams.length;
            document.getElementById('totalPlayers').textContent = teams.reduce((acc, t) => acc + t.players.length, 0);
            document.getElementById('totalMatches').textContent = matches.length;
        }

        // Close modals on outside click
        window.onclick = function(event) {
            const teamModal = document.getElementById('teamModal');
            const matchModal = document.getElementById('matchModal');
            if (event.target === teamModal) closeTeamModal();
            if (event.target === matchModal) closeMatchModal();
        }
    </script>
</body>
</html>
