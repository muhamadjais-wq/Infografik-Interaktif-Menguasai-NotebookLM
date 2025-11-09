# Infografik-Interaktif-Menguasai-NotebookLM
<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NotebookLM: Pembantu Penyelidikan Berasaskan Sumber</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Chosen Palette: Corporate Innovation (Deep Teal/Cyan #06B6D4, Gold/Amber #FBBF24, Deep Gray #1F2937) -->
    <!-- Application Structure Plan: SPA ini ialah infografik naratif, boleh-skrol yang distrukturkan mengikut aliran kerja pengguna, bukan mengikut slaid asal. Ia mengikuti 6 bahagian logik: 1. Pengenalan (Apa itu, Prinsip Teras), 2. Asas Pengetahuan (Input/Sumber), 3. Proses & Sintesis (Cara ia berfikir, Merentas-Sumber), 4. Output & Laporan (Apa yang ia cipta, termasuk Audio), 5. Integriti & Interaksi (Cara mempercayainya, Alat Pembelajaran), 6. Penguasaan (Cara menggunakannya, Arahan). Naratif berasaskan aliran kerja ini lebih menarik dan intuitif untuk format infografik. -->
    <!-- Visualization & Content Choices:
        - Info (Slide 1: CAN vs CANNOT): Goal: Compare. Viz: Styled HTML Table. Justification: Perbandingan langsung yang jelas, menggunakan warna korporat. (HTML/CSS, NO SVG).
        - Info (Slide 2: Source Types): Goal: Organize. Viz: HTML Card Grid w/ Unicode Icons (📄, 📺, 🎧). Justification: Lebih menarik secara visual daripada senarai. (HTML/CSS, NO SVG).
        - Info (Slide 3: Cross-Source Synthesis): Goal: Organize (Process). Viz: HTML/CSS Flow Diagram. Justification: Menerangkan konsep abstrak 'sintesis' secara visual. (HTML/CSS, NO SVG/Mermaid).
        - Info (Slide 3/5: Output Types): Goal: Inform/Compare. Viz: 2x Chart.js Doughnut Charts (Reports, Audio). Justification: Memecahkan teks & menunjukkan kategori output secara visual. (Chart.js/Canvas, NO SVG).
        - Info (Slide 4: Integrity Tools): Goal: Inform. Viz: 3-Column Icon + Text Cards (Citations, Flashcards, Quizzes). Justification: Serlahan yang kuat untuk ciri kepercayaan utama. (HTML/CSS, NO SVG).
        - Info (Slide 6: Prompting Steps): Goal: Organize (Process). Viz: HTML/CSS 3-Step Process Flow Diagram. Justification: Menunjukkan proses 3-langkah dengan jelas. (HTML/CSS, NO SVG/Mermaid).
        -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #FFFFFF; 
            color: #1F2937; /* Deep Gray text */
            line-height: 1.6;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 550px; 
            margin-left: auto;
            margin-right: auto;
            height: 320px;
            max-height: 450px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 380px;
            }
        }
        .card {
            background-color: #F9FAFB; /* Light subtle background for cards */
            border-radius: 0.75rem;
            box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05), 0 1px 2px 0 rgba(0, 0, 0, 0.03); /* Minimal shadow */
            border: 1px solid #E5E7EB; /* Subtle border */
            padding: 2rem; /* Increased padding for spacious feel */
            transition: border-color 0.3s ease;
        }
        .card:hover {
            border-color: #06B6D4; /* Highlight on hover (Teal) */
        }
        h2 {
            font-size: 2.5rem;
            font-weight: 800; /* Extra bold for corporate feel */
            margin-bottom: 0.5rem;
            color: #06B6D4; /* Teal accent */
            text-align: center;
        }
        h3 {
            font-size: 1.625rem;
            font-weight: 700;
            color: #1F2937;
            margin-bottom: 0.75rem;
        }
        .section-intro {
            font-size: 1.125rem;
            color: #4B5563; /* Medium gray for supporting text */
            max-width: 4xl;
            margin-left: auto;
            margin-right: auto;
            text-align: center;
            margin-bottom: 4rem;
        }
        .section-divider {
            background-color: #06B6D4;
            height: 4px;
            width: 80px;
            margin: 0 auto 3rem auto;
            border-radius: 2px;
        }
    </style>
</head>
<body class="antialiased">

    <main class="max-w-6xl mx-auto p-6 md:p-12">

        <section id="pengenalan" class="py-12 md:py-24 text-center">
            <h1 class="text-5xl md:text-6xl font-extrabold mb-4" style="color: #1F2937;">Menguasai NotebookLM</h1>
            <p class="text-2xl font-semibold mb-8" style="color: #06B6D4;">Pembantu Penyelidikan AI Berasaskan Sumber Kelas Dunia</p>
            <p class="section-intro">NotebookLM adalah alat AI revolusioner yang berfungsi sebagai pembantu penyelidikan peribadi anda. Ia dibina di atas prinsip **Grounded AI**—prinsip yang memastikan integriti fakta melalui rujukan eksklusif kepada sumber yang anda muat naik.</p>
            
            <div class="card max-w-5xl mx-auto text-left">
                <h3>Prinsip Teras: Grounded AI (Integriti Maksimum)</h3>
                <p class="mb-6 text-gray-600">NotebookLM direka untuk hanya menggunakan maklumat daripada sumber yang **ANDA muat naik**. Ini menghalang "halusinasi" AI, menjadikan setiap cerapan terikat kepada bukti yang sahih.</p>
                <div class="overflow-x-auto">
                    <table class="w-full min-w-full text-left border-collapse border border-gray-300">
                        <thead>
                            <tr class="bg-gray-100">
                                <th class="p-4 font-bold text-sm uppercase" style="color: #06B6D4; border-bottom: 2px solid #06B6D4;">Keupayaan Teras (CAN) ✅</th>
                                <th class="p-4 font-bold text-sm uppercase" style="color: #FBBF24; border-bottom: 2px solid #FBBF24;">Had Teras (CANNOT) ❌</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr class="border-b border-gray-200">
                                <td class="p-4">Menganalisis dan menyintesis data merentas berbilang dokumen.</td>
                                <td class="p-4">Mengakses atau melayari web secara langsung untuk maklumat luar.</td>
                            </tr>
                            <tr class="border-b border-gray-200">
                                <td class="p-4">Menjana output berstruktur (Garis Masa, Peta Minda).</td>
                                <td class="p-4">Menganalisis kandungan dari imej sahaja (ia memerlukan teks/transkrip).</td>
                            </tr>
                            <tr class="border-b border-gray-200">
                                <td class="p-4">Menyediakan petikan rujukan yang tepat untuk setiap fakta.</td>
                                <td class="p-4">Membuat spekulasi yang tidak disokong oleh sumber anda.</td>
                            </tr>
                            <tr>
                                <td class="p-4">Menjana Kuiz & Flashcard untuk pembelajaran aktif.</td>
                                <td class="p-4">Menggantikan penilaian kritikal manusia sepenuhnya.</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <div class="section-divider"></div>

        <section id="input" class="py-12 md:py-16">
            <h2>Langkah 1: Integrasi Basis Pengetahuan</h2>
            <p class="section-intro">Anda boleh memuat naik pelbagai format sumber ke dalam "Notebook" yang berasingan, membolehkan AI merujuk silang semua maklumat anda di bawah satu projek penyelidikan yang tersusun.</p>
            <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-6 text-center max-w-6xl mx-auto">
                <div class="card"><span class="text-5xl block" style="color: #06B6D4;">📄</span><h3 class="mt-4 text-xl font-medium">Fail PDF</h3></div>
                <div class="card"><span class="text-5xl block" style="color: #06B6D4;">📑</span><h3 class="mt-4 text-xl font-medium">Google Docs & Slides</h3></div>
                <div class="card"><span class="text-5xl block" style="color: #06B6D4;">🌐</span><h3 class="mt-4 text-xl font-medium">Pautan Web</h3></div>
                <div class="card"><span class="text-5xl block" style="color: #06B6D4;">📺</span><h3 class="mt-4 text-xl font-medium">Video YouTube<span class="block text-sm font-normal text-gray-500">(Transkrip)</span></h3></div>
                <div class="card col-span-2 md:col-span-1 lg:col-span-1"><span class="text-5xl block" style="color: #06B6D4;">🎧</span><h3 class="mt-4 text-xl font-medium">Fail Audio<span class="block text-sm font-normal text-gray-500">(Rakaman)</span></h3></div>
            </div>
        </section>

        <div class="section-divider"></div>

        <section id="sintesis" class="py-12 md:py-16 bg-gray-50 rounded-lg">
            <h2>Langkah 2: Proses & Kuasa Sintesis Merentas Sumber</h2>
            <p class="section-intro">NotebookLM cemerlang dalam merapatkan jurang maklumat. Ia membaca *semua* dokumen dalam Notebook anda untuk membuat perkaitan logik, menjana jawapan sintesis yang mustahil dengan ringkasan tunggal.</p>
            <div class="card max-w-5xl mx-auto bg-white">
                <h3 class="text-center text-2xl mb-6">Visualisasi Sintesis Data (Cross-Source Synthesis)</h3>
                <div class="flex flex-col md:flex-row items-center justify-center space-y-6 md:space-y-0 md:space-x-8 py-8">
                    <div class="text-center p-4 rounded-lg bg-white border border-gray-300 shadow-sm">
                        <span class="text-4xl">📄</span>
                        <p class="font-semibold text-gray-700">Dokumen A<br>(Laporan Jurnal)</p>
                    </div>
                    <div class="text-5xl font-extrabold" style="color: #FBBF24;">+</div>
                    <div class="text-center p-4 rounded-lg bg-white border border-gray-300 shadow-sm">
                        <span class="text-4xl">🎧</span>
                        <p class="font-semibold text-gray-700">Audio B<br>(Transkrip Kuliah)</p>
                    </div>
                    <div class="text-5xl font-extrabold" style="color: #06B6D4;">⇉</div>
                    <div class="text-center p-6 rounded-lg border-2 border-dashed" style="background-color: #E0F7FA; border-color: #06B6D4;">
                        <span class="text-5xl">💡</span>
                        <p class="font-bold text-lg text-gray-800 mt-2">Jawapan Sintesis Baru</p>
                        <p class="text-sm text-gray-600">Perbandingan & Korelasi</p>
                    </div>
                </div>
            </div>
        </section>

        <div class="section-divider"></div>

        <section id="output" class="py-12 md:py-16">
            <h2>Langkah 3: Output Laporan & Format Pembelajaran</h2>
            <p class="section-intro">NotebookLM boleh menjana pelbagai output berstruktur yang melampaui ringkasan biasa, menyokong keperluan penyelidikan, pembentangan, dan pembelajaran *hands-free*.</p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center max-w-5xl mx-auto">
                <div class="card">
                    <h3>Output Berstruktur Utama</h3>
                    <p class="mb-6 text-gray-600">Format yang direka untuk pemahaman segera: Garis Masa, FAQ, Peta Minda Interaktif, dan Garis Kasar Pembentangan.</p>
                    <div class="chart-container">
                        <canvas id="reportsChart"></canvas>
                    </div>
                    <p class="text-center mt-4 text-sm text-gray-500">Peta Minda dan Garis Kasar memudahkan penyediaan pembentangan.</p>
                </div>
                <div class="card">
                    <h3>Keupayaan Audio & Interaksi Hos</h3>
                    <p class="mb-6 text-gray-600">Tukar sumber anda kepada audio gaya podcast, membolehkan pembelajaran semasa *multitasking* dengan pilihan format spesifik.</p>
                    <div class="chart-container">
                        <canvas id="audioChart"></canvas>
                    </div>
                    <p class="text-center mt-4 text-sm text-gray-500">Format audio yang tersedia termasuk *Brief*, *Critique* dan *Debate*.</p>
                </div>
            </div>
        </section>

        <div class="section-divider"></div>

        <section id="integriti" class="py-12 md:py-16 bg-gray-50 rounded-lg">
            <h2>Langkah 4: Integriti Fakta & Verifikasi</h2>
            <p class="section-intro">Kepercayaan dibina melalui ketelusan. NotebookLM menyediakan mekanisma untuk mengesahkan setiap maklumat yang dijana, bersama dengan alat pembelajaran aktif yang berkuasa.</p>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 max-w-6xl mx-auto">
                <div class="card text-center bg-white border-l-4 border-l-amber-500">
                    <span class="text-5xl block mb-3" style="color: #FBBF24;">🔗</span>
                    <h3 class="mt-2 text-xl font-bold">Pembuktian Rujukan</h3>
                    <p class="text-gray-600">Setiap fakta disertakan dengan petikan yang boleh diklik, membawa anda terus ke bahagian dokumen sumber asal untuk verifikasi segera.</p>
                </div>
                <div class="card text-center bg-white border-l-4 border-l-cyan-500">
                    <span class="text-5xl block mb-3" style="color: #06B6D4;">🗂️</span>
                    <h3 class="mt-2 text-xl font-bold">Flashcard Automatik</h3>
                    <p class="text-gray-600">Menjana 'flashcard' secara automatik daripada konsep utama untuk memudahkan proses menghafal dan mengulang kaji.</p>
                </div>
                <div class="card text-center bg-white border-l-4 border-l-green-600">
                    <span class="text-5xl block mb-3" style="color: #10B981;">📝</span>
                    <h3 class="mt-2 text-xl font-bold">Kuiz Boleh Disesuaikan</h3>
                    <p class="text-gray-600">Uji kefahaman anda. Jika jawapan salah, AI memberikan huraian terperinci dan petikan rujukan yang betul.</p>
                </div>
            </div>
        </section>

        <div class="section-divider"></div>

        <section id="penguasaan" class="py-12 md:py-16">
            <h2>Langkah 5: Menguasai Arahan (Prompting)</h2>
            <p class="section-intro">Kualiti output bergantung pada kualiti arahan anda. Gunakan Rangka Kerja 3-Langkah ini untuk memastikan NotebookLM berfungsi dengan kecekapan maksimum dan fokus pada sumber anda.</p>
            
            <div class="card max-w-5xl mx-auto bg-gray-50">
                <h3 class="text-center mb-6">Rangka Kerja Arahan 3-Langkah</h3>
                <div class="flex flex-col md:flex-row justify-around items-start space-y-8 md:space-y-0 md:space-x-4 py-8">
                    
                    <div class="text-center w-full md:w-1/3 p-4">
                        <div class="flex items-center justify-center w-20 h-20 rounded-full font-extrabold text-3xl mx-auto mb-4 border-4" style="background-color: #FBBF24; color: #1F2937; border-color: #FBBF24;">1</div>
                        <h4 class="text-xl font-bold mb-2">Peranan & Matlamat</h4>
                        <p class="text-gray-600 text-sm">Beritahu AI **siapa** ia (cth: *Tutor Sejarah*) dan **apa** yang perlu dilakukan.</p>
                    </div>

                    <div class="text-5xl font-light hidden md:block mt-8" style="color: #06B6D4;">→</div>

                    <div class="text-center w-full md:w-1/3 p-4">
                        <div class="flex items-center justify-center w-20 h-20 rounded-full font-extrabold text-3xl mx-auto mb-4 border-4" style="background-color: #06B6D4; color: white; border-color: #06B6D4;">2</div>
                        <h4 class="text-xl font-bold mb-2">Grounding (WAJIB)</h4>
                        <p class="text-gray-600 text-sm">Wajibkan AI: *Berdasarkan **semua sumber** yang dimuat naik* dan *Sediakan **petikan**.*</p>
                    </div>
                    
                    <div class="text-5xl font-light hidden md:block mt-8" style="color: #06B6D4;">→</div>

                    <div class="text-center w-full md:w-1/3 p-4">
                        <div class="flex items-center justify-center w-20 h-20 rounded-full font-extrabold text-3xl mx-auto mb-4 border-4" style="background-color: #10B981; color: white; border-color: #10B981;">3</div>
                        <h4 class="text-xl font-bold mb-2">Format & Had</h4>
                        <p class="text-gray-600 text-sm">Tetapkan output: *Jana dalam bentuk jadual* atau *Hadkan jawapan kepada 300 perkataan.*</p>
                    </div>
                </div>
            </div>

            <div class="max-w-4xl mx-auto mt-12 p-6 rounded-lg shadow-lg" style="background-color: #FFFBEB; border-left: 5px solid #FBBF24;">
                <h4 class="text-xl font-bold" style="color: #D97706;">⚠️ Peringatan Penting: Elakkan Spekulasi</h4>
                <ul class="list-disc list-inside mt-2 text-gray-700 font-medium">
                    <li>Elakkan arahan yang menggalakkan spekulasi: "Apa pendapat anda tentang...?"</li>
                    <li>Elakkan arahan yang cuba melanggar Had Teras: "Guna Google untuk mencari data terkini."</li>
                </ul>
            </div>
        </section>

    </main>

    <footer class="text-center p-8 mt-16 border-t border-gray-200 bg-gray-50">
        <p class="text-sm text-gray-500">© 2024 NotebookLM. Pembantu Penyelidikan Dikuasakan AI. | Infografik SPA Direka untuk Integriti Fakta.</p>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const colors = {
                teal: '#06B6D4',
                gold: '#FBBF24',
                green: '#10B981',
                indigo: '#6366F1',
                red: '#EF4444',
                primaryText: '#1F2937',
                lightGray: '#F9FAFB'
            };

            const chartOptions = {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'bottom',
                        labels: {
                            font: {
                                family: 'Inter',
                                size: 12
                            },
                            color: colors.primaryText
                        }
                    },
                    tooltip: {
                        callbacks: {
                            title: function(tooltipItems) {
                                const item = tooltipItems[0];
                                let label = item.chart.data.labels[item.dataIndex];
                                if (Array.isArray(label)) {
                                  return label.join(' ');
                                } else {
                                  return label;
                                }
                            }
                        }
                    }
                }
            };

            const ctxReports = document.getElementById('reportsChart');
            if (ctxReports) {
                new Chart(ctxReports, {
                    type: 'doughnut',
                    data: {
                        labels: ['Garis Masa', 'Soalan Lazim (FAQ)', 'Peta Minda', 'Garis Kasar'],
                        datasets: [{
                            label: 'Jenis Laporan',
                            data: [1, 1, 1, 1],
                            backgroundColor: [
                                colors.teal,
                                colors.green,
                                colors.gold,
                                colors.indigo
                            ],
                            borderColor: '#FFFFFF',
                            borderWidth: 4
                        }]
                    },
                    options: chartOptions
                });
            }

            const ctxAudio = document.getElementById('audioChart');
            if (ctxAudio) {
                new Chart(ctxAudio, {
                    type: 'doughnut',
                    data: {
                        labels: ['Brief (Ringkasan)', 'Critique (Kritikan)', 'Debate (Perbahasan)'],
                        datasets: [{
                            label: 'Format Audio',
                            data: [1, 1, 1],
                            backgroundColor: [
                                colors.teal,
                                colors.green,
                                colors.gold
                            ],
                            borderColor: '#FFFFFF',
                            borderWidth: 4
                        }]
                    },
                    options: chartOptions
                });
            }
        });
    </script>

</body>
</html>
