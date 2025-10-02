# visual-interaktif_bilangan-berpangkat_sma
Web
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Demo Interaktif - Sifat Bilangan Berpangkat</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            box-sizing: border-box;
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            font-size: 1.1rem;
        }
        .gradient-bg {
            background: linear-gradient(180deg, #004aad, #cb6ce6);
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        .neon-glow {
            box-shadow: 0 0 20px rgba(59, 130, 246, 0.3);
        }
        .fade-in {
            animation: fadeIn 0.6s ease-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .math-display {
            font-family: 'Times New Roman', serif;
            font-weight: bold;
        }
        .input-glow:focus {
            box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.3);
        }
        .result-highlight {
            background: linear-gradient(45deg, #f59e0b, #eab308);
            background-clip: text;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .step-box {
            background: rgba(59, 130, 246, 0.1);
            border-left: 4px solid #3b82f6;
        }
    </style>
</head>
<body class="gradient-bg min-h-screen text-white">
    <div class="container mx-auto px-4 py-8 max-w-7xl">
        <!-- Header -->
        <div class="text-center mb-12">
            <h1 class="text-6xl font-bold mb-4">
                🧮 Visual Interaktif
            </h1>
            <p class="text-2xl text-gray-300 mb-6">
                Sifat-Sifat Bilangan Berpangkat
            </p>
            <div class="w-32 h-1 bg-gradient-to-r from-blue-400 to-purple-500 mx-auto rounded-full"></div>
        </div>

        <!-- Navigation Tabs -->
        <div class="flex flex-wrap justify-center mb-8 glass-card rounded-2xl p-2 max-w-4xl mx-auto">
            <button onclick="showDemo('perkalian')" id="tab-perkalian" class="demo-tab px-8 py-4 rounded-xl font-bold text-lg transition-all duration-300 bg-blue-500 text-white m-1">
                ✖️ Perkalian
            </button>
            <button onclick="showDemo('pembagian')" id="tab-pembagian" class="demo-tab px-8 py-4 rounded-xl font-bold text-lg transition-all duration-300 text-gray-300 hover:bg-white hover:bg-opacity-10 m-1">
                ➗ Pembagian
            </button>
            <button onclick="showDemo('pangkat-pangkat')" id="tab-pangkat-pangkat" class="demo-tab px-8 py-4 rounded-xl font-bold text-lg transition-all duration-300 text-gray-300 hover:bg-white hover:bg-opacity-10 m-1">
                🔢 Pangkat²
            </button>
            <button onclick="showDemo('negatif-nol')" id="tab-negatif-nol" class="demo-tab px-8 py-4 rounded-xl font-bold text-lg transition-all duration-300 text-gray-300 hover:bg-white hover:bg-opacity-10 m-1">
                ⚡ Negatif/Nol
            </button>
            <button onclick="showDemo('pecahan')" id="tab-pecahan" class="demo-tab px-8 py-4 rounded-xl font-bold text-lg transition-all duration-300 text-gray-300 hover:bg-white hover:bg-opacity-10 m-1">
                🔢 Pecahan
            </button>
        </div>

        <!-- Demo 1: Perkalian Pangkat -->
        <div id="demo-perkalian" class="demo-section">
            <div class="glass-card rounded-2xl p-8 neon-glow fade-in">
                <h2 class="text-4xl font-bold mb-6 text-center text-blue-400">
                    Perkalian Pangkat Sama Basis
                </h2>
                <div class="text-center mb-8">
                    <div class="math-display text-4xl text-blue-300 mb-2">
                        a<sup>m</sup> × a<sup>n</sup> = a<sup>m+n</sup>
                    </div>
                </div>
                
                <div class="grid lg:grid-cols-2 gap-8">
                    <!-- Input Section -->
                    <div class="glass-card rounded-xl p-6">
                        <h3 class="text-2xl font-bold mb-6 text-yellow-400">📝 Masukkan Nilai:</h3>
                        <div class="space-y-4">
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Basis (a):</label>
                                <input type="number" id="perkalian-basis" value="2" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Pangkat pertama (m):</label>
                                <input type="number" id="perkalian-m" value="3" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Pangkat kedua (n):</label>
                                <input type="number" id="perkalian-n" value="2" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                        </div>
                    </div>

                    <!-- Result Section -->
                    <div class="glass-card rounded-xl p-6">
                        <h3 class="text-2xl font-bold mb-6 text-green-400">📊 Hasil & Penjelasan:</h3>
                        <div id="perkalian-hasil" class="space-y-4">
                            <!-- Results will be populated by JavaScript -->
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Demo 2: Pembagian Pangkat -->
        <div id="demo-pembagian" class="demo-section hidden">
            <div class="glass-card rounded-2xl p-8 neon-glow fade-in">
                <h2 class="text-4xl font-bold mb-6 text-center text-green-400">
                    Pembagian Pangkat Sama Basis
                </h2>
                <div class="text-center mb-8">
                    <div class="math-display text-4xl text-green-300 mb-2">
                        a<sup>m</sup> ÷ a<sup>n</sup> = a<sup>m-n</sup>
                    </div>
                </div>
                
                <div class="grid lg:grid-cols-2 gap-8">
                    <div class="glass-card rounded-xl p-6">
                        <h3 class="text-2xl font-bold mb-6 text-yellow-400">📝 Masukkan Nilai:</h3>
                        <div class="space-y-4">
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Basis (a):</label>
                                <input type="number" id="pembagian-basis" value="2" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Pangkat pembilang (m):</label>
                                <input type="number" id="pembagian-m" value="5" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Pangkat penyebut (n):</label>
                                <input type="number" id="pembagian-n" value="2" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                        </div>
                    </div>

                    <div class="glass-card rounded-xl p-6">
                        <h3 class="text-2xl font-bold mb-6 text-green-400">📊 Hasil & Penjelasan:</h3>
                        <div id="pembagian-hasil" class="space-y-4">
                            <!-- Results will be populated by JavaScript -->
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Demo 3: Pangkat dari Pangkat -->
        <div id="demo-pangkat-pangkat" class="demo-section hidden">
            <div class="glass-card rounded-2xl p-8 neon-glow fade-in">
                <h2 class="text-4xl font-bold mb-6 text-center text-purple-400">
                    Pangkat dari Pangkat
                </h2>
                <div class="text-center mb-8">
                    <div class="math-display text-4xl text-purple-300 mb-2">
                        (a<sup>m</sup>)<sup>n</sup> = a<sup>m×n</sup>
                    </div>
                </div>
                
                <div class="grid lg:grid-cols-2 gap-8">
                    <div class="glass-card rounded-xl p-6">
                        <h3 class="text-2xl font-bold mb-6 text-yellow-400">📝 Masukkan Nilai:</h3>
                        <div class="space-y-4">
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Basis (a):</label>
                                <input type="number" id="pangkat2-basis" value="2" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Pangkat dalam (m):</label>
                                <input type="number" id="pangkat2-m" value="3" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Pangkat luar (n):</label>
                                <input type="number" id="pangkat2-n" value="2" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                        </div>
                    </div>

                    <div class="glass-card rounded-xl p-6">
                        <h3 class="text-2xl font-bold mb-6 text-green-400">📊 Hasil & Penjelasan:</h3>
                        <div id="pangkat2-hasil" class="space-y-4">
                            <!-- Results will be populated by JavaScript -->
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Demo 4: Pangkat Negatif dan Nol -->
        <div id="demo-negatif-nol" class="demo-section hidden">
            <div class="glass-card rounded-2xl p-8 neon-glow fade-in">
                <h2 class="text-4xl font-bold mb-6 text-center text-orange-400">
                    Pangkat Negatif dan Nol
                </h2>
                <div class="text-center mb-8">
                    <div class="math-display text-3xl text-orange-300 mb-2">
                        a<sup>0</sup> = 1 &nbsp;&nbsp;&nbsp; a<sup>-n</sup> = 1/a<sup>n</sup>
                    </div>
                </div>
                
                <div class="grid lg:grid-cols-2 gap-8">
                    <div class="glass-card rounded-xl p-6">
                        <h3 class="text-2xl font-bold mb-6 text-yellow-400">📝 Masukkan Nilai:</h3>
                        <div class="space-y-4">
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Basis (a):</label>
                                <input type="number" id="negatif-basis" value="3" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Pangkat (n):</label>
                                <input type="number" id="negatif-n" value="-2" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div class="mt-4 p-4 bg-orange-500 bg-opacity-20 rounded-lg">
                                <p class="text-sm">💡 Coba nilai pangkat: 0, -1, -2, -3</p>
                            </div>
                        </div>
                    </div>

                    <div class="glass-card rounded-xl p-6">
                        <h3 class="text-2xl font-bold mb-6 text-green-400">📊 Hasil & Penjelasan:</h3>
                        <div id="negatif-hasil" class="space-y-4">
                            <!-- Results will be populated by JavaScript -->
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Demo 5: Pangkat Pecahan -->
        <div id="demo-pecahan" class="demo-section hidden">
            <div class="glass-card rounded-2xl p-8 neon-glow fade-in">
                <h2 class="text-4xl font-bold mb-6 text-center text-indigo-400">
                    Pangkat Pecahan (Akar)
                </h2>
                <div class="text-center mb-8">
                    <div class="math-display text-4xl text-indigo-300 mb-2">
                        a<sup>m/n</sup> = <sup>n</sup>√(a<sup>m</sup>)
                    </div>
                </div>
                
                <div class="grid lg:grid-cols-2 gap-8">
                    <div class="glass-card rounded-xl p-6">
                        <h3 class="text-2xl font-bold mb-6 text-yellow-400">📝 Masukkan Nilai:</h3>
                        <div class="space-y-4">
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Basis (a):</label>
                                <input type="number" id="pecahan-basis" value="8" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Pembilang (m):</label>
                                <input type="number" id="pecahan-m" value="2" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-lg font-bold mb-3 tracking-wide">Penyebut (n):</label>
                                <input type="number" id="pecahan-n" value="3" min="1" class="w-full px-4 py-3 rounded-lg bg-white bg-opacity-20 text-white text-xl font-bold input-glow focus:outline-none">
                            </div>
                            <div class="mt-4 p-4 bg-indigo-500 bg-opacity-20 rounded-lg">
                                <p class="text-sm">💡 Coba: 9^(1/2), 27^(1/3), 16^(3/4)</p>
                            </div>
                        </div>
                    </div>

                    <div class="glass-card rounded-xl p-6">
                        <h3 class="text-2xl font-bold mb-6 text-green-400">📊 Hasil & Penjelasan:</h3>
                        <div id="pecahan-hasil" class="space-y-4">
                            <!-- Results will be populated by JavaScript -->
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <div class="text-center mt-12 glass-card rounded-xl p-6">
            <p class="text-gray-300">
                💡 <strong>Tips:</strong> Ubah nilai-nilai di atas untuk melihat bagaimana sifat-sifat bilangan berpangkat bekerja!
            </p>
        </div>
    </div>

    <script>
        let currentDemo = 'perkalian';

        // Show specific demo
        function showDemo(demoName) {
            // Hide all demos
            document.querySelectorAll('.demo-section').forEach(section => {
                section.classList.add('hidden');
            });
            
            // Show selected demo
            document.getElementById(`demo-${demoName}`).classList.remove('hidden');
            
            // Update tab styles
            document.querySelectorAll('.demo-tab').forEach(tab => {
                tab.classList.remove('bg-blue-500', 'text-white');
                tab.classList.add('text-gray-300', 'hover:bg-white', 'hover:bg-opacity-10');
            });
            
            document.getElementById(`tab-${demoName}`).classList.remove('text-gray-300', 'hover:bg-white', 'hover:bg-opacity-10');
            document.getElementById(`tab-${demoName}`).classList.add('bg-blue-500', 'text-white');
            
            currentDemo = demoName;
        }

        // Calculate Perkalian
        function hitungPerkalian() {
            const basis = parseFloat(document.getElementById('perkalian-basis').value);
            const m = parseFloat(document.getElementById('perkalian-m').value);
            const n = parseFloat(document.getElementById('perkalian-n').value);
            
            if (isNaN(basis) || isNaN(m) || isNaN(n)) return;
            
            const hasil1 = Math.pow(basis, m);
            const hasil2 = Math.pow(basis, n);
            const hasilAkhir = Math.pow(basis, m + n);
            
            document.getElementById('perkalian-hasil').innerHTML = `
                <div class="step-box p-4 rounded-lg">
                    <div class="math-display text-2xl mb-2">${basis}<sup>${m}</sup> × ${basis}<sup>${n}</sup></div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${hasil1} × ${hasil2}</div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${hasilAkhir}</div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${basis}<sup>${m}+${n}</sup> = ${basis}<sup>${m + n}</sup></div>
                </div>
                <div class="mt-4 p-4 bg-green-500 bg-opacity-30 rounded-lg text-center">
                    <p class="text-2xl font-bold text-yellow-300">Hasil: ${hasilAkhir}</p>
                    <p class="text-base mt-4 text-gray-200">Pangkat dijumlahkan: ${m} + ${n} = ${m + n}</p>
                </div>
            `;
        }

        // Calculate Pembagian
        function hitungPembagian() {
            const basis = parseFloat(document.getElementById('pembagian-basis').value);
            const m = parseFloat(document.getElementById('pembagian-m').value);
            const n = parseFloat(document.getElementById('pembagian-n').value);
            
            if (isNaN(basis) || isNaN(m) || isNaN(n)) return;
            
            const hasil1 = Math.pow(basis, m);
            const hasil2 = Math.pow(basis, n);
            const hasilAkhir = Math.pow(basis, m - n);
            
            document.getElementById('pembagian-hasil').innerHTML = `
                <div class="step-box p-4 rounded-lg">
                    <div class="math-display text-2xl mb-2">${basis}<sup>${m}</sup> ÷ ${basis}<sup>${n}</sup></div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${hasil1} ÷ ${hasil2}</div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${(hasil1/hasil2).toFixed(3)}</div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${basis}<sup>${m}-${n}</sup> = ${basis}<sup>${m - n}</sup></div>
                </div>
                <div class="mt-4 p-4 bg-green-500 bg-opacity-30 rounded-lg text-center">
                    <p class="text-2xl font-bold text-yellow-300">Hasil: ${hasilAkhir.toFixed(3)}</p>
                    <p class="text-base mt-4 text-gray-200">Pangkat dikurangi: ${m} - ${n} = ${m - n}</p>
                </div>
            `;
        }

        // Calculate Pangkat dari Pangkat
        function hitungPangkat2() {
            const basis = parseFloat(document.getElementById('pangkat2-basis').value);
            const m = parseFloat(document.getElementById('pangkat2-m').value);
            const n = parseFloat(document.getElementById('pangkat2-n').value);
            
            if (isNaN(basis) || isNaN(m) || isNaN(n)) return;
            
            const hasilDalam = Math.pow(basis, m);
            const hasilAkhir = Math.pow(basis, m * n);
            
            document.getElementById('pangkat2-hasil').innerHTML = `
                <div class="step-box p-4 rounded-lg">
                    <div class="math-display text-2xl mb-2">(${basis}<sup>${m}</sup>)<sup>${n}</sup></div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= (${hasilDalam})<sup>${n}</sup></div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${hasilAkhir}</div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${basis}<sup>${m}×${n}</sup> = ${basis}<sup>${m * n}</sup></div>
                </div>
                <div class="mt-4 p-4 bg-green-500 bg-opacity-30 rounded-lg text-center">
                    <p class="text-2xl font-bold text-yellow-300">Hasil: ${hasilAkhir}</p>
                    <p class="text-base mt-4 text-gray-200">Pangkat dikalikan: ${m} × ${n} = ${m * n}</p>
                </div>
            `;
        }

        // Calculate Pangkat Negatif/Nol
        function hitungNegatif() {
            const basis = parseFloat(document.getElementById('negatif-basis').value);
            const n = parseFloat(document.getElementById('negatif-n').value);
            
            if (isNaN(basis) || isNaN(n)) return;
            
            let penjelasan = '';
            let hasilAkhir = 0;
            
            if (n === 0) {
                hasilAkhir = 1;
                penjelasan = `
                    <div class="step-box p-4 rounded-lg">
                        <div class="math-display text-2xl mb-2">${basis}<sup>0</sup></div>
                    </div>
                    <div class="step-box p-4 rounded-lg">
                        <div class="text-lg">Setiap bilangan pangkat 0 = 1</div>
                    </div>
                    <div class="step-box p-4 rounded-lg">
                        <div class="text-lg">Karena: a<sup>n</sup> ÷ a<sup>n</sup> = a<sup>n-n</sup> = a<sup>0</sup></div>
                    </div>
                    <div class="step-box p-4 rounded-lg">
                        <div class="text-lg">Dan: a<sup>n</sup> ÷ a<sup>n</sup> = 1</div>
                    </div>
                `;
            } else if (n < 0) {
                const pangkatPositif = Math.pow(basis, Math.abs(n));
                hasilAkhir = 1 / pangkatPositif;
                penjelasan = `
                    <div class="step-box p-4 rounded-lg">
                        <div class="math-display text-2xl mb-2">${basis}<sup>${n}</sup></div>
                    </div>
                    <div class="step-box p-4 rounded-lg">
                        <div class="text-lg">= 1 ÷ ${basis}<sup>${Math.abs(n)}</sup></div>
                    </div>
                    <div class="step-box p-4 rounded-lg">
                        <div class="text-lg">= 1 ÷ ${pangkatPositif}</div>
                    </div>
                    <div class="step-box p-4 rounded-lg">
                        <div class="text-lg">= ${hasilAkhir.toFixed(6)}</div>
                    </div>
                `;
            } else {
                hasilAkhir = Math.pow(basis, n);
                penjelasan = `
                    <div class="step-box p-4 rounded-lg">
                        <div class="math-display text-2xl mb-2">${basis}<sup>${n}</sup></div>
                    </div>
                    <div class="step-box p-4 rounded-lg">
                        <div class="text-lg">= ${hasilAkhir}</div>
                    </div>
                `;
            }
            
            document.getElementById('negatif-hasil').innerHTML = `
                ${penjelasan}
                <div class="mt-4 p-4 bg-green-500 bg-opacity-30 rounded-lg text-center">
                    <p class="text-2xl font-bold text-yellow-300">Hasil: ${hasilAkhir.toFixed(6)}</p>
                    <p class="text-base mt-4 text-gray-200">${n === 0 ? 'Pangkat nol selalu = 1' : n < 0 ? 'Pangkat negatif = 1/pangkat positif' : 'Pangkat positif biasa'}</p>
                </div>
            `;
        }

        // Calculate Pangkat Pecahan
        function hitungPecahan() {
            const basis = parseFloat(document.getElementById('pecahan-basis').value);
            const m = parseFloat(document.getElementById('pecahan-m').value);
            const n = parseFloat(document.getElementById('pecahan-n').value);
            
            if (isNaN(basis) || isNaN(m) || isNaN(n) || n === 0) return;
            
            const hasilPecahan = Math.pow(basis, m / n);
            const basisPangkatM = Math.pow(basis, m);
            const akarN = Math.pow(basis, 1 / n);
            const alternatif = Math.pow(akarN, m);
            
            const akarNotasi = n === 2 ? '√' : n === 3 ? '³√' : `${n}√`;
            
            document.getElementById('pecahan-hasil').innerHTML = `
                <div class="step-box p-4 rounded-lg">
                    <div class="math-display text-2xl mb-2">${basis}<sup>${m}/${n}</sup></div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${akarNotasi}(${basis}<sup>${m}</sup>)</div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${akarNotasi}${basisPangkatM}</div>
                </div>
                <div class="step-box p-4 rounded-lg">
                    <div class="text-lg">= ${hasilPecahan.toFixed(3)}</div>
                </div>
                <div class="step-box p-4 rounded-lg bg-purple-500 bg-opacity-20">
                    <div class="text-lg font-semibold">Cara alternatif:</div>
                    <div class="text-lg">= (${basis}<sup>1/${n}</sup>)<sup>${m}</sup> = ${akarN.toFixed(3)}<sup>${m}</sup> = ${alternatif.toFixed(3)}</div>
                </div>
                <div class="mt-4 p-4 bg-green-500 bg-opacity-30 rounded-lg text-center">
                    <p class="text-2xl font-bold text-yellow-300">Hasil: ${hasilPecahan.toFixed(3)}</p>
                    <p class="text-base mt-4 text-gray-200">Pangkat pecahan = akar ke-${n} dari ${basis}<sup>${m}</sup></p>
                </div>
            `;
        }

        // Event listeners
        document.addEventListener('DOMContentLoaded', function() {
            // Initialize all calculations
            hitungPerkalian();
            hitungPembagian();
            hitungPangkat2();
            hitungNegatif();
            hitungPecahan();
            
            // Add input event listeners
            ['perkalian-basis', 'perkalian-m', 'perkalian-n'].forEach(id => {
                document.getElementById(id).addEventListener('input', hitungPerkalian);
            });
            
            ['pembagian-basis', 'pembagian-m', 'pembagian-n'].forEach(id => {
                document.getElementById(id).addEventListener('input', hitungPembagian);
            });
            
            ['pangkat2-basis', 'pangkat2-m', 'pangkat2-n'].forEach(id => {
                document.getElementById(id).addEventListener('input', hitungPangkat2);
            });
            
            ['negatif-basis', 'negatif-n'].forEach(id => {
                document.getElementById(id).addEventListener('input', hitungNegatif);
            });
            
            ['pecahan-basis', 'pecahan-m', 'pecahan-n'].forEach(id => {
                document.getElementById(id).addEventListener('input', hitungPecahan);
            });
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9885b42e0279f8d6',t:'MTc1OTQyMzg3OS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
