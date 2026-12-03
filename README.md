# Leskaarten-buitenspelen[gemini-code-1796301423017.html](https://github.com/user-attachments/files/35812958/gemini-code-1796301423017.html)
<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Leskaart Generator - Primair Onderwijs</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- FontAwesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- html2pdf.js for A4 PDF download -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .font-fredoka {
            font-family: 'Fredoka', cursive, sans-serif;
        }
        #printable-card {
            aspect-ratio: 1 / 1.414;
            max-height: 1120px;
        }
        @media print {
            body * {
                visibility: hidden;
            }
            #printable-card, #printable-card * {
                visibility: visible;
            }
            #printable-card {
                position: absolute;
                left: 0;
                top: 0;
                width: 100%;
                height: 100%;
                box-shadow: none !important;
                border: none !important;
            }
            .no-print {
                display: none !important;
            }
        }
    </style>
</head>
<body class="bg-sky-50 text-slate-800 min-h-screen flex flex-col">

    <header class="bg-white shadow-sm border-b border-sky-100 py-4 px-6 no-print">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-4">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-2xl bg-amber-400 flex items-center justify-center text-white shadow-md transform rotate-3">
                    <i class="fa-solid fa-graduation-cap text-xl"></i>
                </div>
                <div>
                    <h1 class="text-2xl font-bold font-fredoka text-sky-900">Leskaart Generator</h1>
                    <p class="text-xs text-sky-600 font-medium">Vakgroep Bewegingsonderwijs Almere</p>
                </div>
            </div>

            <!-- VASTE NAVIGATIEMENU BOVENIN -->
            <div class="flex items-center bg-sky-100/70 p-1.5 rounded-2xl gap-1">
                <button type="button" id="navGeneratorBtn" onclick="switchTab('generator')" class="px-4 py-2 text-sm font-bold font-fredoka rounded-xl transition bg-white text-sky-900 shadow-sm flex items-center gap-2">
                    <i class="fa-solid fa-wand-magic-sparkles text-amber-500"></i> Leskaart genereren
                </button>
                <button type="button" id="navLibraryBtn" onclick="switchTab('library')" class="px-4 py-2 text-sm font-bold font-fredoka rounded-xl transition text-slate-600 hover:text-sky-900 flex items-center gap-2">
                    <i class="fa-solid fa-book-bookmark text-purple-500"></i> Bibliotheek
                </button>
            </div>

            <!-- RECHTER ACTIES -->
            <div class="flex items-center gap-3">
                <div id="generatorActions" class="flex items-center gap-3">
                    <button type="button" onclick="resetForm()" class="px-4 py-2 text-sm font-semibold text-slate-600 hover:text-red-600 hover:bg-red-50 rounded-xl transition flex items-center gap-2">
                        <i class="fa-solid fa-rotate-right"></i> Leegmaken
                    </button>
                    <!-- Dynamische Opslaan knoppen -->
                    <div id="saveButtonsContainer" class="flex items-center gap-2">
                        <button type="button" onclick="saveToLibrary()" class="px-4 py-2.5 bg-purple-600 hover:bg-purple-700 text-white font-semibold text-sm rounded-2xl shadow-md transition flex items-center gap-2">
                            <i class="fa-solid fa-bookmark"></i> Opslaan in bibliotheek
                        </button>
                    </div>
                    <button type="button" onclick="downloadPDF()" class="px-5 py-2.5 bg-emerald-500 hover:bg-emerald-600 text-white font-semibold text-sm rounded-2xl shadow-lg shadow-emerald-200 transition transform hover:-translate-y-0.5 flex items-center gap-2">
                        <i class="fa-solid fa-file-pdf"></i> Download A4 PDF
                    </button>
                </div>
                <div id="libraryActions" class="hidden flex items-center gap-3">
                    <button type="button" onclick="switchTab('generator')" class="px-5 py-2.5 bg-sky-600 hover:bg-sky-700 text-white font-semibold text-sm rounded-2xl shadow-md transition flex items-center gap-2">
                        <i class="fa-solid fa-plus"></i> Nieuwe leskaart maken
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- TAB 1: GENERATOR ENVIRONMENT -->
    <main id="generatorView" class="flex-grow max-w-7xl w-full mx-auto p-4 sm:p-6 lg:p-8 grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        
        <!-- EDITOR PANEL (LEFT) -->
        <div class="lg:col-span-5 xl:col-span-4 bg-white rounded-3xl shadow-xl shadow-sky-100 p-6 border border-sky-100 no-print space-y-6">
            <div class="flex items-center justify-between pb-4 border-b border-slate-100">
                <h2 class="text-xl font-bold font-fredoka text-sky-900 flex items-center gap-2">
                    <i class="fa-solid fa-sliders text-amber-500"></i> Inhoud
                </h2>
                <span id="editingStatusBadge" class="hidden text-[10px] font-semibold px-2 py-1 bg-amber-100 text-amber-800 rounded-full">Bewerkt bestaande kaart</span>
                <span class="text-[10px] font-semibold px-2 py-1 bg-sky-100 text-sky-700 rounded-full">Live bijgewerkt</span>
            </div>

            <form id="leskaartForm" class="space-y-5" onsubmit="return false;">
                
                <!-- 1. TITEL -->
                <div class="space-y-1.5">
                    <label for="inputTitle" class="block text-sm font-bold text-slate-700 font-fredoka flex items-center gap-2">
                        <span class="w-5 h-5 rounded-md bg-sky-500 text-white flex items-center justify-center text-xs">1</span>
                        Titel
                    </label>
                    <input type="text" id="inputTitle" oninput="updatePreview()" placeholder="Bijv. Trefbal Avontuur..." 
                        class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 focus:border-sky-500 focus:ring-2 focus:ring-sky-100 outline-none transition font-medium text-slate-700">
                </div>

                <!-- WERKVORM SELECTOR -->
                <div class="space-y-1.5">
                    <label for="inputTheme" class="block text-sm font-bold text-slate-700 font-fredoka flex items-center gap-2">
                        <i class="fa-solid fa-palette text-purple-500"></i> Werkvorm
                    </label>
                    <select id="inputTheme" onchange="updatePreview()" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 focus:border-purple-500 focus:ring-2 focus:ring-purple-100 outline-none transition font-semibold text-slate-700 bg-white">
                        <option value="wit">Rust</option>
                        <option value="blauw">Naast elkaar</option>
                        <option value="geel">Om de beurt</option>
                        <option value="oranje">Samen delen</option>
                        <option value="groen" selected>Samenwerken</option>
                        <option value="rood">Tegen elkaar</option>
                    </select>
                </div>

                <!-- DOELGROEP / GROEP SELECTOR -->
                <div class="space-y-1.5">
                    <label for="inputGroup" class="block text-sm font-bold text-slate-700 font-fredoka flex items-center gap-2">
                        <i class="fa-solid fa-users text-sky-500"></i> Groep
                    </label>
                    <select id="inputGroup" onchange="updatePreview()" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 focus:border-sky-500 focus:ring-2 focus:ring-sky-100 outline-none transition font-semibold text-slate-700 bg-white">
                        <option value="Alle" selected>Alle</option>
                        <option value="1,2">1,2</option>
                        <option value="3,4,5">3,4,5</option>
                        <option value="6,7,8">6,7,8</option>
                    </select>
                </div>

                <!-- AANTAL LEERLINGEN SELECTOR -->
                <div class="space-y-1.5">
                    <label for="inputPlayers" class="block text-sm font-bold text-slate-700 font-fredoka flex items-center gap-2">
                        <i class="fa-solid fa-user-group text-sky-500"></i> Aantal leerlingen
                    </label>
                    <select id="inputPlayers" onchange="updatePreview()" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 focus:border-sky-500 focus:ring-2 focus:ring-sky-100 outline-none transition font-semibold text-slate-700 bg-white">
                        <option value="2">2</option>
                        <option value="4" selected>4</option>
                        <option value="6">6</option>
                        <option value="8">8</option>
                        <option value="∞">&infin;</option>
                    </select>
                </div>

                <!-- EXTRA LOGO INFORMATIEBALK MET AANGEPASTE VOORINGESTELDE GEBIEDEN -->
                <div class="space-y-2 pt-2 border-t border-slate-100">
                    <label class="block text-sm font-bold text-slate-700 font-fredoka flex items-center gap-2">
                        <i class="fa-solid fa-children text-sky-500"></i> Extra logo informatiebalk <span class="text-xs font-normal text-slate-400">(Optioneel)</span>
                    </label>
                    
                    <select id="inputPresetLogo" onchange="handlePresetLogoChange(event)" class="w-full px-3 py-2 text-xs rounded-xl border border-slate-200 focus:border-sky-500 focus:ring-2 focus:ring-sky-100 outline-none transition font-semibold text-slate-700 bg-white">
                        <option value="">-- Kies een standaard gebied --</option>
                        <option value="schoolplein">Schoolplein</option>
                        <option value="tipitent">Tipi tent</option>
                        <option value="brink">Brink</option>
                        <option value="speeltuin">Speeltuin</option>
                    </select>

                    <div class="flex items-center gap-2">
                        <label class="flex-grow flex items-center justify-center gap-2 px-3 py-2 border-2 border-dashed border-slate-300 hover:border-sky-500 rounded-xl cursor-pointer bg-slate-50 hover:bg-sky-50/50 transition">
                            <i class="fa-solid fa-image text-sky-500"></i>
                            <span class="text-xs font-semibold text-slate-600">Of kies eigen logo bestand...</span>
                            <input type="file" id="logoImageInput" accept="image/*" onchange="handleLogoUpload(event)" class="hidden">
                        </label>
                        <button type="button" onclick="clearLogoImage()" id="clearLogoBtn" class="hidden px-3 py-2 text-red-500 hover:bg-red-50 rounded-xl transition border border-slate-200">
                            <i class="fa-solid fa-trash"></i>
                        </button>
                    </div>
                </div>

                <!-- PLATTEGROND / AFBEELDING -->
                <div class="space-y-1.5 pt-2 border-t border-slate-100">
                    <label for="inputMap" class="block text-sm font-bold text-slate-700 font-fredoka flex items-center gap-2">
                        <span class="w-5 h-5 rounded-md bg-purple-500 text-white flex items-center justify-center text-xs">2</span>
                        Plattegrond / Afbeelding
                    </label>
                    <div class="flex items-center gap-2">
                        <label class="flex-grow flex items-center justify-center gap-2 px-3 py-2 border-2 border-dashed border-slate-300 hover:border-purple-500 rounded-xl cursor-pointer bg-slate-50 hover:bg-purple-50/50 transition">
                            <i class="fa-solid fa-image text-purple-500"></i>
                            <span class="text-xs font-semibold text-slate-600">Kies bestand...</span>
                            <input type="file" id="mapImageInput" accept="image/*" onchange="handleImageUpload(event)" class="hidden">
                        </label>
                        <button type="button" onclick="clearMapImage()" id="clearImgBtn" class="hidden px-3 py-2 text-red-500 hover:bg-red-50 rounded-xl transition border border-slate-200">
                            <i class="fa-solid fa-trash"></i>
                        </button>
                    </div>
                </div>

                <!-- 3. SPELREGELS -->
                <div class="space-y-1.5">
                    <label for="inputRules" class="block text-sm font-bold text-slate-700 font-fredoka flex items-center gap-2">
                        <span class="w-5 h-5 rounded-md bg-amber-500 text-white flex items-center justify-center text-xs">3</span>
                        Spelregels
                    </label>
                    <textarea id="inputRules" rows="3" oninput="updatePreview()" placeholder="Buiten de lijnen is uit&#10;Gooi rustig over naar je medespeler" 
                        class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 focus:border-amber-500 focus:ring-2 focus:ring-amber-100 outline-none transition font-medium text-slate-700 resize-y"></textarea>
                </div>

                <!-- 4. MATERIAAL -->
                <div class="space-y-1.5">
                    <label for="inputMaterials" class="block text-sm font-bold text-slate-700 font-fredoka flex items-center gap-2">
                        <span class="w-5 h-5 rounded-md bg-emerald-500 text-white flex items-center justify-center text-xs">4</span>
                        Materiaal (bijv. 4 ballen)
                    </label>
                    <textarea id="inputMaterials" rows="3" oninput="updatePreview()" placeholder="4 zachte ballen&#10;8 pionnen" 
                        class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-100 outline-none transition font-medium text-slate-700 resize-y"></textarea>
                </div>

                <!-- TIP VOOR DE LEERKRACHT -->
                <div class="space-y-1.5 pt-2 border-t border-slate-100">
                    <label for="inputTip" class="block text-sm font-bold text-slate-700 font-fredoka flex items-center gap-2">
                        <i class="fa-solid fa-lightbulb text-amber-400"></i> Tip voor de leerkracht (Optioneel)
                    </label>
                    <input type="text" id="inputTip" oninput="updatePreview()" placeholder="Differentiatie: Maak veld groter." 
                        class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 focus:border-sky-500 focus:ring-2 focus:ring-sky-100 outline-none transition font-medium text-slate-700">
                </div>

            </form>
        </div>

        <!-- PREVIEW PANEL (RIGHT) -->
        <div class="lg:col-span-7 xl:col-span-8 flex flex-col items-center sticky top-6">
            <div class="w-full flex justify-between items-center mb-4 px-2 no-print">
                <span class="text-xs font-bold uppercase tracking-wider text-slate-500 flex items-center gap-1.5">
                    <i class="fa-solid fa-eye text-sky-600"></i> Live Voorbeeld (Vast A4 Formaat)
                </span>
                <span class="text-xs text-slate-400 bg-white px-2.5 py-1 rounded-lg border border-slate-200 shadow-sm">100% Pagina-passend</span>
            </div>

            <!-- PRINTABLE LESKAART CONTAINER -->
            <div id="printable-card" class="w-full max-w-[800px] bg-white rounded-3xl shadow-2xl border-4 border-slate-100 overflow-hidden transition-all duration-300 relative flex flex-col p-4 justify-between">
                
                <!-- TOP HEADER & BODY CONTAINER -->
                <div class="space-y-4">
                    <!-- TOP HEADER -->
                    <div id="cardHeader" class="p-6 sm:p-7 rounded-2xl transition-colors duration-300 relative overflow-hidden bg-emerald-500 text-white border border-emerald-600">
                        <div class="flex justify-between items-start gap-4 relative z-10">
                            <div class="flex-grow">
                                <span id="cardBadge" class="inline-block px-3 py-1 bg-white/30 backdrop-blur-md rounded-full text-xs font-bold uppercase tracking-wider mb-2 font-fredoka text-slate-900 shadow-xs">
                                    Samenwerken
                                </span>
                                <h3 id="previewTitle" class="text-2xl sm:text-4xl font-extrabold font-fredoka tracking-tight text-white leading-tight">
                                    Leskaart omschrijving
                                </h3>
                            </div>
                            
                            <!-- Groep, Deelnemers & Optioneel Logo -->
                            <div class="flex items-center gap-2.5 shrink-0">
                                <div class="w-24 h-24 sm:w-28 sm:h-28 bg-white/95 backdrop-blur-md rounded-2xl p-2 shadow-xl flex flex-col items-center justify-center text-center border-2 border-sky-200 transform rotate-1 hover:rotate-0 transition">
                                    <span class="text-[10px] sm:text-xs font-extrabold uppercase tracking-widest text-sky-600 font-fredoka">GROEP</span>
                                    <span id="previewGroupMain" class="font-fredoka text-2xl sm:text-3xl font-black text-slate-900 leading-none mt-1 px-1">Alle</span>
                                </div>

                                <div class="w-24 h-24 sm:w-28 sm:h-28 bg-white/95 backdrop-blur-md rounded-2xl p-2 shadow-xl flex flex-col items-center justify-center text-center border-2 border-sky-200 transform -rotate-1 hover:rotate-0 transition">
                                    <span class="text-[9px] sm:text-[10px] font-extrabold uppercase tracking-widest text-sky-600 font-fredoka">DEELNEMERS</span>
                                    <span id="previewPlayersMain" class="font-fredoka text-3xl sm:text-4xl font-black text-slate-900 leading-none mt-1 px-1">4</span>
                                </div>

                                <!-- Logo container (vullender en aangepaste iconen) -->
                                <div id="previewLogoContainer" class="hidden w-24 h-24 sm:w-28 sm:h-28 bg-white rounded-2xl p-1.5 shadow-lg flex items-center justify-center border border-slate-100 overflow-hidden">
                                    <!-- Geïnjecteerd logo of illustratie -->
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Plattegrond Section BOVENAAN -->
                    <div id="previewMapSection" class="hidden space-y-1.5 shrink-0">
                        <div class="flex items-center gap-2 border-b-2 border-purple-200 pb-1">
                            <div class="w-6 h-6 rounded-lg bg-purple-500 text-white flex items-center justify-center shadow-md">
                                <i class="fa-solid fa-map text-xs"></i>
                            </div>
                            <h4 class="font-fredoka text-sm font-bold text-slate-800 tracking-wide">Plattegrond / Veldopstelling</h4>
                        </div>
                        <div id="previewMapContainer" class="bg-purple-50/40 rounded-2xl p-2 border border-purple-100 flex justify-center items-center overflow-hidden max-h-72">
                            <!-- Injected uploaded image preview -->
                        </div>
                    </div>

                    <!-- 2-KOLOMMEN LAY-OUT VOOR REGELS & MATERIALEN -->
                    <div class="grid grid-cols-2 gap-4 w-full">
                        <!-- Spelregels Section -->
                        <div class="space-y-1.5 flex flex-col">
                            <div class="flex items-center gap-2 border-b-2 border-amber-200 pb-1">
                                <div class="w-6 h-6 rounded-lg bg-amber-500 text-white flex items-center justify-center shadow-md">
                                    <i class="fa-solid fa-list-check text-xs"></i>
                                </div>
                                <h4 class="font-fredoka text-sm font-bold text-slate-800 tracking-wide">Spelregels</h4>
                            </div>
                            <div id="previewRules" class="bg-amber-50/60 rounded-2xl p-3 border border-amber-100">
                                <p class="text-slate-400 italic text-sm">Nog geen spelregels ingevoerd...</p>
                            </div>
                        </div>

                        <!-- Materialen Section -->
                        <div class="space-y-1.5 flex flex-col">
                            <div class="flex items-center gap-2 border-b-2 border-emerald-200 pb-1">
                                <div class="w-6 h-6 rounded-lg bg-emerald-500 text-white flex items-center justify-center shadow-md">
                                    <i class="fa-solid fa-futbol text-xs"></i>
                                </div>
                                <h4 class="font-fredoka text-sm font-bold text-slate-800 tracking-wide">Materiaal</h4>
                            </div>
                            <div id="previewMaterials" class="bg-emerald-50/60 rounded-2xl p-3 border border-emerald-100">
                                <p class="text-slate-400 italic text-sm">Nog geen materiaal ingevoerd...</p>
                            </div>
                        </div>
                    </div>

                    <!-- Tip Section -->
                    <div id="previewTipContainer" class="hidden space-y-1 shrink-0">
                        <div class="bg-sky-100/70 border border-sky-200 rounded-2xl p-3 flex items-start gap-3">
                            <div class="w-5 h-5 rounded-lg bg-sky-500 text-white flex items-center justify-center shrink-0 mt-0.5 shadow-sm">
                                <i class="fa-solid fa-lightbulb text-xs"></i>
                            </div>
                            <div>
                                <h5 class="font-fredoka text-xs font-bold uppercase tracking-wider text-sky-900 mb-0.5">Tip voor de leerkracht</h5>
                                <p id="previewTip" class="text-xs text-sky-900 font-medium"></p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- FOOTER -->
                <div class="px-4 py-2.5 bg-slate-50 border-t border-slate-100 flex justify-between items-center text-xs text-slate-400 font-medium rounded-2xl shrink-0 mt-4">
                    <span>Vakgroep Bewegingsonderwijs Almere</span>
                    <span class="font-fredoka text-sky-600">Leskaart Generator</span>
                </div>

            </div>
        </div>

    </main>

    <!-- TAB 2: LIBRARY ENVIRONMENT (BIBLIOTHEEK) -->
    <main id="libraryView" class="hidden flex-grow max-w-7xl w-full mx-auto p-4 sm:p-6 lg:p-8 space-y-6">
        <div class="bg-white rounded-3xl shadow-xl shadow-sky-100 p-8 border border-sky-100 space-y-6">
            
            <!-- HEADER MET EXPORT/IMPORT KNOPPEN -->
            <div class="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-4 pb-6 border-b border-slate-100">
                <div>
                    <h2 class="text-2xl font-bold font-fredoka text-sky-900 flex items-center gap-3">
                        <i class="fa-solid fa-book-bookmark text-purple-500"></i> Leskaarten Bibliotheek
                    </h2>
                    <p class="text-sm text-slate-500 mt-1">Beheer, bekijk, download of pas eerder opgeslagen leskaarten aan.</p>
                </div>

                <div class="flex items-center gap-2">
                    <button type="button" onclick="exportAllLibraryJSON()" class="px-3.5 py-2.5 bg-purple-600 hover:bg-purple-700 text-white font-semibold text-xs rounded-xl transition flex items-center gap-1.5 shadow-xs">
                        <i class="fa-solid fa-file-arrow-down"></i> Exporteer alles (JSON)
                    </button>
                    <label class="px-3.5 py-2.5 bg-purple-100 hover:bg-purple-200 text-purple-800 font-semibold text-xs rounded-xl transition cursor-pointer flex items-center gap-1.5 shadow-xs">
                        <i class="fa-solid fa-file-arrow-up"></i> Importeer JSON
                        <input type="file" id="importJsonInput" accept=".json" onchange="importLibraryJSON(event)" class="hidden">
                    </label>
                </div>
            </div>

            <!-- FILTERS -->
            <div class="flex flex-wrap items-center gap-2.5">
                <div class="flex items-center gap-1.5 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs font-semibold text-slate-700">
                    <i class="fa-solid fa-filter text-purple-500"></i>
                    <span>Filters:</span>
                </div>

                <select id="filterTheme" onchange="renderLibrary()" class="px-3 py-2 text-xs rounded-xl border border-slate-200 focus:border-purple-500 focus:ring-2 focus:ring-purple-100 outline-none transition font-semibold text-slate-700 bg-white">
                    <option value="">Alle werkvormen</option>
                    <option value="Rust">Rust</option>
                    <option value="Naast elkaar">Naast elkaar</option>
                    <option value="Om de beurt">Om de beurt</option>
                    <option value="Samen delen">Samen delen</option>
                    <option value="Samenwerken">Samenwerken</option>
                    <option value="Tegen elkaar">Tegen elkaar</option>
                </select>

                <select id="filterGroup" onchange="renderLibrary()" class="px-3 py-2 text-xs rounded-xl border border-slate-200 focus:border-purple-500 focus:ring-2 focus:ring-purple-100 outline-none transition font-semibold text-slate-700 bg-white">
                    <option value="">Alle groepen</option>
                    <option value="Alle">Alle</option>
                    <option value="1,2">1,2</option>
                    <option value="3,4,5">3,4,5</option>
                    <option value="6,7,8">6,7,8</option>
                </select>

                <select id="filterPlayers" onchange="renderLibrary()" class="px-3 py-2 text-xs rounded-xl border border-slate-200 focus:border-purple-500 focus:ring-2 focus:ring-purple-100 outline-none transition font-semibold text-slate-700 bg-white">
                    <option value="">Alle aantallen</option>
                    <option value="2">2</option>
                    <option value="4">4</option>
                    <option value="6">6</option>
                    <option value="8">8</option>
                    <option value="∞">&infin;</option>
                </select>
            </div>

            <!-- Bibliotheek Items Container -->
            <div id="libraryContainer" class="space-y-3">
                <!-- Wordt dynamisch gevuld -->
            </div>
        </div>
    </main>

    <script>
        let uploadedImageSrc = null;
        let uploadedLogoSrc = null;
        let selectedPresetLogo = '';
        let libraryItems = [];
        let editingLibraryIndex = null;

        // Vullende iconen met de specifieke aanpassingen (Raket, groene Tipi, blauwe Kraan, Bootje)
        const presetLogos = {
            schoolplein: `<div class="w-full h-full flex flex-col items-center justify-center text-sky-700"><i class="fa-solid fa-rocket text-4xl"></i><span class="text-[9px] font-bold font-fredoka mt-1">Schoolplein</span></div>`,
            tipitent: `<div class="w-full h-full flex flex-col items-center justify-center text-emerald-600"><i class="fa-solid fa-campground text-4xl"></i><span class="text-[9px] font-bold font-fredoka mt-1">Tipi tent</span></div>`,
            brink: `<div class="w-full h-full flex flex-col items-center justify-center text-blue-500"><i class="fa-solid fa-faucet-drip text-4xl"></i><span class="text-[9px] font-bold font-fredoka mt-1">Brink</span></div>`,
            speeltuin: `<div class="w-full h-full flex flex-col items-center justify-center text-orange-600"><i class="fa-solid fa-sailboat text-4xl"></i><span class="text-[9px] font-bold font-fredoka mt-1">Speeltuin</span></div>`
        };

        window.onload = function() {
            loadFromLocalStorage();
            updatePreview();
            updateSaveButtons();
        };

        const themes = {
            wit: { badge: 'Rust', bg: 'bg-amber-100', text: 'text-slate-900', border: 'border-amber-300' },
            blauw: { badge: 'Naast elkaar', bg: 'bg-blue-500', text: 'text-white', border: 'border-blue-600' },
            geel: { badge: 'Om de beurt', bg: 'bg-amber-400', text: 'text-slate-900', border: 'border-amber-500' },
            oranje: { badge: 'Samen delen', bg: 'bg-orange-500', text: 'text-white', border: 'border-orange-600' },
            groen: { badge: 'Samenwerken', bg: 'bg-emerald-500', text: 'text-white', border: 'border-emerald-600' },
            rood: { badge: 'Tegen elkaar', bg: 'bg-rose-500', text: 'text-white', border: 'border-rose-600' }
        };

        function switchTab(tab) {
            const generatorView = document.getElementById('generatorView');
            const libraryView = document.getElementById('libraryView');
            const generatorActions = document.getElementById('generatorActions');
            const libraryActions = document.getElementById('libraryActions');
            const navGeneratorBtn = document.getElementById('navGeneratorBtn');
            const navLibraryBtn = document.getElementById('navLibraryBtn');

            if (tab === 'generator') {
                generatorView.classList.remove('hidden');
                libraryView.classList.add('hidden');
                generatorActions.classList.remove('hidden');
                libraryActions.classList.add('hidden');

                navGeneratorBtn.className = 'px-4 py-2 text-sm font-bold font-fredoka rounded-xl transition bg-white text-sky-900 shadow-sm flex items-center gap-2';
                navLibraryBtn.className = 'px-4 py-2 text-sm font-bold font-fredoka rounded-xl transition text-slate-600 hover:text-sky-900 flex items-center gap-2';
            } else if (tab === 'library') {
                generatorView.classList.add('hidden');
                libraryView.classList.remove('hidden');
                generatorActions.classList.add('hidden');
                libraryActions.classList.remove('hidden');

                navLibraryBtn.className = 'px-4 py-2 text-sm font-bold font-fredoka rounded-xl transition bg-white text-sky-900 shadow-sm flex items-center gap-2';
                navGeneratorBtn.className = 'px-4 py-2 text-sm font-bold font-fredoka rounded-xl transition text-slate-600 hover:text-sky-900 flex items-center gap-2';
                renderLibrary();
            }
        }

        function handlePresetLogoChange(event) {
            selectedPresetLogo = event.target.value;
            if (selectedPresetLogo) {
                uploadedLogoSrc = null;
                document.getElementById('logoImageInput').value = '';
                document.getElementById('clearLogoBtn').classList.add('hidden');
            }
            updatePreview();
        }

        function handleLogoUpload(event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    uploadedLogoSrc = e.target.result;
                    selectedPresetLogo = '';
                    document.getElementById('inputPresetLogo').value = '';
                    document.getElementById('clearLogoBtn').classList.remove('hidden');
                    updatePreview();
                }
                reader.readAsDataURL(file);
            }
        }

        function clearLogoImage() {
            uploadedLogoSrc = null;
            selectedPresetLogo = '';
            document.getElementById('logoImageInput').value = '';
            document.getElementById('inputPresetLogo').value = '';
            document.getElementById('clearLogoBtn').classList.add('hidden');
            updatePreview();
        }

        function handleImageUpload(event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    uploadedImageSrc = e.target.result;
                    document.getElementById('clearImgBtn').classList.remove('hidden');
                    updatePreview();
                }
                reader.readAsDataURL(file);
            }
        }

        function clearMapImage() {
            uploadedImageSrc = null;
            document.getElementById('mapImageInput').value = '';
            document.getElementById('clearImgBtn').classList.add('hidden');
            updatePreview();
        }

        function updatePreview() {
            const titleVal = document.getElementById('inputTitle').value.trim();
            document.getElementById('previewTitle').innerText = titleVal !== '' ? titleVal : 'Leskaart omschrijving';

            const groupVal = document.getElementById('inputGroup').value;
            document.getElementById('previewGroupMain').innerText = groupVal;

            const playersVal = document.getElementById('inputPlayers').value;
            const playersElem = document.getElementById('previewPlayersMain');
            playersElem.innerText = playersVal;
            if (playersVal === '∞') {
                playersElem.className = 'font-fredoka text-4xl sm:text-5xl font-black text-slate-900 leading-none mt-0.5 px-1';
            } else {
                playersElem.className = 'font-fredoka text-3xl sm:text-4xl font-black text-slate-900 leading-none mt-1 px-1';
            }

            const themeKey = document.getElementById('inputTheme').value;
            const t = themes[themeKey] || themes.groen;
            
            const header = document.getElementById('cardHeader');
            header.className = `p-6 sm:p-7 rounded-2xl transition-colors duration-300 relative overflow-hidden border ${t.bg} ${t.border}`;
            
            const badge = document.getElementById('cardBadge');
            badge.innerText = t.badge;
            
            const previewTitleElem = document.getElementById('previewTitle');
            if (themeKey === 'wit' || themeKey === 'geel') {
                badge.className = 'inline-block px-3 py-1 bg-slate-900/10 rounded-full text-xs font-bold uppercase tracking-wider mb-2 font-fredoka text-slate-900';
                previewTitleElem.className = 'text-2xl sm:text-4xl font-extrabold font-fredoka tracking-tight text-slate-900 leading-tight';
            } else {
                badge.className = 'inline-block px-3 py-1 bg-white/25 backdrop-blur-sm rounded-full text-xs font-bold uppercase tracking-wider mb-2 font-fredoka text-white';
                previewTitleElem.className = 'text-2xl sm:text-4xl font-extrabold font-fredoka tracking-tight text-white leading-tight';
            }

            const logoContainer = document.getElementById('previewLogoContainer');
            if (uploadedLogoSrc) {
                logoContainer.innerHTML = `<img src="${uploadedLogoSrc}" class="w-full h-full object-contain">`;
                logoContainer.classList.remove('hidden');
                logoContainer.classList.add('flex');
            } else if (selectedPresetLogo && presetLogos[selectedPresetLogo]) {
                logoContainer.innerHTML = presetLogos[selectedPresetLogo];
                logoContainer.classList.remove('hidden');
                logoContainer.classList.add('flex');
            } else {
                logoContainer.innerHTML = '';
                logoContainer.classList.add('hidden');
                logoContainer.classList.remove('flex');
            }

            const rulesVal = document.getElementById('inputRules').value.trim();
            const previewRules = document.getElementById('previewRules');
            if (rulesVal !== '') {
                const rulesArray = rulesVal.split('\n').filter(r => r.trim() !== '');
                let html = '<ol class="space-y-1.5">';
                rulesArray.forEach((rule, idx) => {
                    html += `<li class="flex items-start gap-2 text-slate-700 font-medium text-xs sm:text-sm">
                        <span class="w-5 h-5 rounded-lg bg-amber-500 text-white font-fredoka text-xs font-bold flex items-center justify-center shrink-0 mt-0.5 shadow-sm">${idx + 1}</span>
                        <span>${escapeHtml(rule)}</span>
                    </li>`;
                });
                html += '</ol>';
                previewRules.innerHTML = html;
            } else {
                previewRules.innerHTML = '<p class="text-slate-400 italic text-sm">Nog geen spelregels ingevoerd...</p>';
            }

            const materialsVal = document.getElementById('inputMaterials').value.trim();
            const previewMaterials = document.getElementById('previewMaterials');
            if (materialsVal !== '') {
                const matsArray = materialsVal.split('\n').filter(m => m.trim() !== '');
                let html = '<ul class="flex flex-col gap-2">';
                matsArray.forEach(mat => {
                    let trimmedMat = mat.trim();
                    let badgeSymbol = '•';
                    let descriptionText = trimmedMat;

                    const match = trimmedMat.match(/^(\d+)\s*(.*)$/);
                    if (match) {
                        badgeSymbol = match[1];
                        descriptionText = match[2];
                    }

                    html += `<li class="flex items-center gap-2.5 text-slate-700 font-medium text-xs sm:text-sm bg-white/90 p-2 rounded-xl border border-emerald-100 shadow-sm">
                        <span class="w-6 h-6 rounded-lg bg-emerald-500 text-white font-fredoka text-xs font-bold flex items-center justify-center shrink-0 shadow-sm">${badgeSymbol}</span>
                        <span>${escapeHtml(descriptionText)}</span>
                    </li>`;
                });
                html += '</ul>';
                previewMaterials.innerHTML = html;
            } else {
                previewMaterials.innerHTML = '<p class="text-slate-400 italic text-sm">Nog geen materiaal ingevoerd...</p>';
            }

            const mapSection = document.getElementById('previewMapSection');
            const mapContainer = document.getElementById('previewMapContainer');
            
            if (uploadedImageSrc) {
                mapContainer.innerHTML = `<img src="${uploadedImageSrc}" style="max-height: 250px; width: auto; object-fit: contain;" class="rounded-xl shadow-sm border border-purple-200 bg-white mx-auto block">`;
                mapSection.classList.remove('hidden');
            } else {
                mapSection.classList.add('hidden');
            }

            const tipVal = document.getElementById('inputTip').value.trim();
            const tipContainer = document.getElementById('previewTipContainer');
            const previewTip = document.getElementById('previewTip');
            if (tipVal !== '') {
                previewTip.innerText = tipVal;
                tipContainer.classList.remove('hidden');
            } else {
                tipContainer.classList.add('hidden');
            }
        }

        function isDuplicate(newItem, excludeIndex = -1) {
            return libraryItems.some((item, idx) => {
                if (idx === excludeIndex) return false;
                return (
                    item.title.trim().toLowerCase() === newItem.title.trim().toLowerCase() &&
                    item.group === newItem.group &&
                    item.players === newItem.players &&
                    item.theme === newItem.theme &&
                    item.rules.trim() === newItem.rules.trim() &&
                    item.materials.trim() === newItem.materials.trim()
                );
            });
        }

        function createCardDataObject() {
            const themeKey = document.getElementById('inputTheme').value;
            const themeText = themes[themeKey] ? themes[themeKey].badge : themeKey;

            return {
                id: Date.now(),
                title: document.getElementById('inputTitle').value.trim() || 'Naamloze leskaart',
                theme: themeText,
                themeKey: themeKey,
                group: document.getElementById('inputGroup').value,
                players: document.getElementById('inputPlayers').value,
                rules: document.getElementById('inputRules').value,
                materials: document.getElementById('inputMaterials').value,
                tip: document.getElementById('inputTip').value,
                image: uploadedImageSrc,
                logo: uploadedLogoSrc,
                presetLogo: selectedPresetLogo,
                date: new Date().toLocaleDateString('nl-NL')
            };
        }

        function saveToLibrary() {
            const cardData = createCardDataObject();

            if (isDuplicate(cardData)) {
                alert('Deze leskaart staat al exact zo in de bibliotheek en is daarom overgeslagen.');
                return;
            }

            libraryItems.push(cardData);
            saveToLocalStorage();
            alert('Leskaart succesvol opgeslagen in de bibliotheek!');
        }

        function updateExistingLibraryItem() {
            if (editingLibraryIndex === null || editingLibraryIndex >= libraryItems.length) {
                alert('Geen bestaande kaart geselecteerd om te bijwerken.');
                return;
            }

            const cardData = createCardDataObject();
            cardData.id = libraryItems[editingLibraryIndex].id;
            cardData.date = libraryItems[editingLibraryIndex].date;

            if (isDuplicate(cardData, editingLibraryIndex)) {
                alert('Er bestaat al een andere identieke leskaart in de bibliotheek.');
                return;
            }

            libraryItems[editingLibraryIndex] = cardData;
            saveToLocalStorage();
            alert('Bestaande leskaart succesvol bijgewerkt!');
            
            editingLibraryIndex = null;
            updateSaveButtons();
        }

        function updateSaveButtons() {
            const container = document.getElementById('saveButtonsContainer');
            const statusBadge = document.getElementById('editingStatusBadge');

            if (editingLibraryIndex !== null) {
                statusBadge.classList.remove('hidden');
                container.innerHTML = `
                    <button type="button" onclick="updateExistingLibraryItem()" class="px-4 py-2.5 bg-amber-500 hover:bg-amber-600 text-white font-semibold text-sm rounded-2xl shadow-md transition flex items-center gap-2">
                        <i class="fa-solid fa-floppy-disk"></i> Wijzigingen opslaan
                    </button>
                    <button type="button" onclick="saveToLibrary()" class="px-4 py-2.5 bg-purple-600 hover:bg-purple-700 text-white font-semibold text-sm rounded-2xl shadow-md transition flex items-center gap-2">
                        <i class="fa-solid fa-bookmark"></i> Opslaan als nieuw
                    </button>
                `;
            } else {
                statusBadge.classList.add('hidden');
                container.innerHTML = `
                    <button type="button" onclick="saveToLibrary()" class="px-4 py-2.5 bg-purple-600 hover:bg-purple-700 text-white font-semibold text-sm rounded-2xl shadow-md transition flex items-center gap-2">
                        <i class="fa-solid fa-bookmark"></i> Opslaan in bibliotheek
                    </button>
                `;
            }
        }

        function saveToLocalStorage() {
            try {
                localStorage.setItem('almere_leskaarten', JSON.stringify(libraryItems));
            } catch (e) {
                console.error('Kon niet opslaan in localStorage:', e);
            }
        }

        function loadFromLocalStorage() {
            try {
                const stored = localStorage.getItem('almere_leskaarten');
                if (stored) {
                    libraryItems = JSON.parse(stored);
                }
            } catch (e) {
                console.error('Kon niet laden uit localStorage:', e);
                libraryItems = [];
            }
        }

        function renderLibrary() {
            const container = document.getElementById('libraryContainer');
            
            const selectedTheme = document.getElementById('filterTheme').value;
            const selectedGroup = document.getElementById('filterGroup').value;
            const selectedPlayers = document.getElementById('filterPlayers').value;

            const filteredItems = libraryItems.filter(item => {
                if (selectedTheme && item.theme !== selectedTheme) return false;
                if (selectedGroup && item.group !== selectedGroup) return false;
                if (selectedPlayers && item.players !== selectedPlayers) return false;
                return true;
            });

            if (libraryItems.length === 0) {
                container.innerHTML = `
                    <div class="py-16 text-center space-y-4">
                        <div class="w-16 h-16 bg-purple-50 text-purple-500 rounded-3xl mx-auto flex items-center justify-center text-2xl shadow-inner">
                            <i class="fa-solid fa-folder-open"></i>
                        </div>
                        <div class="space-y-1">
                            <h3 class="text-lg font-bold font-fredoka text-slate-700">Geen opgeslagen leskaarten gevonden</h3>
                            <p class="text-sm text-slate-400 max-w-md mx-auto">Sla een gemaakte leskaart op in de generator om deze hier terug te zien.</p>
                        </div>
                    </div>`;
                return;
            }

            if (filteredItems.length === 0) {
                container.innerHTML = `
                    <div class="py-12 text-center space-y-3">
                        <div class="w-12 h-12 bg-amber-50 text-amber-500 rounded-2xl mx-auto flex items-center justify-center text-xl shadow-inner">
                            <i class="fa-solid fa-filter-circle-xmark"></i>
                        </div>
                        <div class="space-y-1">
                            <h3 class="text-base font-bold font-fredoka text-slate-700">Geen leskaarten met deze filters</h3>
                            <p class="text-xs text-slate-400">Probeer andere filteropties om resultaten te zien.</p>
                        </div>
                    </div>`;
                return;
            }

            let html = '<div class="space-y-3">';
            filteredItems.forEach((item) => {
                const originalIndex = libraryItems.findIndex(i => i.id === item.id);

                html += `
                    <div class="bg-slate-50 border border-slate-200 rounded-xl px-4 py-3.5 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 shadow-xs">
                        <div class="flex flex-col gap-1 flex-grow">
                            <div class="flex items-center gap-3">
                                <h4 class="font-fredoka text-2xl font-bold text-sky-900 leading-tight">${escapeHtml(item.title)}</h4>
                                <span class="text-[10px] text-slate-400">(${item.date})</span>
                            </div>
                            <div class="flex flex-wrap items-center gap-2 text-xs text-slate-600 font-medium">
                                <span>Groep: <strong class="text-slate-900">${item.group}</strong></span>
                                <span>&bull;</span>
                                <span>Deelnemers: <strong class="text-slate-900">${item.players}</strong></span>
                                <span>&bull;</span>
                                <span>Werkvorm: <strong class="text-slate-900">${item.theme}</strong></span>
                            </div>
                        </div>
                        <div class="flex flex-wrap items-center gap-2 shrink-0 w-full sm:w-auto justify-end pt-2 sm:pt-0 border-t sm:border-t-0 border-slate-200">
                            <button type="button" onclick="deleteLibraryItem(${originalIndex})" class="px-3.5 py-2 bg-red-500 hover:bg-red-600 text-white font-semibold text-xs rounded-lg transition flex items-center gap-1.5 shadow-xs">
                                <i class="fa-solid fa-trash"></i> Verwijderen
                            </button>
                            <button type="button" onclick="loadLibraryItem(${originalIndex})" class="px-3.5 py-2 bg-sky-600 hover:bg-sky-700 text-white font-semibold text-xs rounded-lg transition flex items-center gap-1.5 shadow-xs">
                                <i class="fa-solid fa-pen-to-square"></i> Aanpassen
                            </button>
                            <button type="button" onclick="downloadLibraryPDF(${originalIndex})" class="px-3.5 py-2 bg-emerald-500 hover:bg-emerald-600 text-white font-semibold text-xs rounded-lg transition flex items-center gap-1.5 shadow-xs">
                                <i class="fa-solid fa-file-pdf"></i> Download PDF
                            </button>
                        </div>
                    </div>`;
            });
            html += '</div>';
            container.innerHTML = html;
        }

        function deleteLibraryItem(index) {
            if (confirm('Weet je zeker dat je deze leskaart wilt verwijderen?')) {
                if (editingLibraryIndex === index) {
                    editingLibraryIndex = null;
                    updateSaveButtons();
                } else if (editingLibraryIndex > index) {
                    editingLibraryIndex--;
                }
                libraryItems.splice(index, 1);
                saveToLocalStorage();
                renderLibrary();
            }
        }

        function loadLibraryItem(index) {
            editingLibraryIndex = index;
            const item = libraryItems[index];
            
            document.getElementById('inputTitle').value = item.title;
            
            if (item.themeKey) {
                document.getElementById('inputTheme').value = item.themeKey;
            } else {
                const themeMap = { 'Rust': 'wit', 'Naast elkaar': 'blauw', 'Om de beurt': 'geel', 'Samen delen': 'oranje', 'Samenwerken': 'groen', 'Tegen elkaar': 'rood' };
                document.getElementById('inputTheme').value = themeMap[item.theme] || 'groen';
            }

            document.getElementById('inputGroup').value = item.group;
            document.getElementById('inputPlayers').value = item.players;
            document.getElementById('inputRules').value = item.rules;
            document.getElementById('inputMaterials').value = item.materials;
            document.getElementById('inputTip').value = item.tip || '';
            
            uploadedImageSrc = item.image;
            if (uploadedImageSrc) {
                document.getElementById('clearImgBtn').classList.remove('hidden');
            } else {
                document.getElementById('clearImgBtn').classList.add('hidden');
            }

            uploadedLogoSrc = item.logo;
            selectedPresetLogo = item.presetLogo || '';
            document.getElementById('inputPresetLogo').value = selectedPresetLogo;

            if (uploadedLogoSrc) {
                document.getElementById('clearLogoBtn').classList.remove('hidden');
            } else {
                document.getElementById('clearLogoBtn').classList.add('hidden');
            }

            updatePreview();
            updateSaveButtons();
            switchTab('generator');
        }

        function exportAllLibraryJSON() {
            if (libraryItems.length === 0) {
                alert('Er zijn geen leskaarten in de bibliotheek om te exporteren.');
                return;
            }

            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(libraryItems, null, 2));
            const downloadAnchor = document.createElement('a');
            downloadAnchor.setAttribute("href", dataStr);
            downloadAnchor.setAttribute("download", "alle_leskaarten_bibliotheek.json");
            document.body.appendChild(downloadAnchor);
            downloadAnchor.click();
            downloadAnchor.remove();
        }

        function importLibraryJSON(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const importedData = JSON.parse(e.target.result);
                    const itemsToAdd = Array.isArray(importedData) ? importedData : [importedData];
                    
                    let addedCount = 0;
                    let skippedCount = 0;

                    itemsToAdd.forEach(newItem => {
                        if (newItem && newItem.title) {
                            if (!newItem.id) newItem.id = Date.now() + Math.random();
                            
                            if (isDuplicate(newItem)) {
                                skippedCount++;
                            } else {
                                libraryItems.push(newItem);
                                addedCount++;
                            }
                        }
                    });

                    saveToLocalStorage();
                    renderLibrary();
                    alert(`Importeren voltooid!\n- Toegevoegd: ${addedCount}\n- Overgeslagen (reeds aanwezig): ${skippedCount}`);
                } catch (err) {
                    console.error('Fout bij parsen van JSON:', err);
                    alert('Het bestand kon niet worden gelezen als een geldig JSON-bestand.');
                }
                event.target.value = '';
            };
            reader.readAsText(file);
        }

        function downloadLibraryPDF(index) {
            loadLibraryItem(index);
            setTimeout(() => {
                downloadPDF();
            }, 100);
        }

        function downloadPDF() {
            const element = document.getElementById('printable-card');
            const titleVal = document.getElementById('inputTitle').value.trim();
            const filename = (titleVal !== '' ? titleVal.toLowerCase().replace(/[^a-z0-9]/g, '_') : 'leskaart') + '.pdf';

            const opt = {
                margin:       10,
                filename:     filename,
                image:        { type: 'jpeg', quality: 0.98 },
                html2canvas:  { scale: 2, useCORS: true, logging: false },
                jsPDF:        { unit: 'mm', format: 'a4', orientation: 'portrait' }
            };

            html2pdf().from(element).set(opt).save();
        }

        function resetForm() {
            document.getElementById('leskaartForm').reset();
            uploadedImageSrc = null;
            uploadedLogoSrc = null;
            selectedPresetLogo = '';
            document.getElementById('clearImgBtn').classList.add('hidden');
            document.getElementById('clearLogoBtn').classList.add('hidden');
            editingLibraryIndex = null;
            updateSaveButtons();
            updatePreview();
        }

        function escapeHtml(text) {
            const map = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#039;' };
            return text.replace(/[&<>"']/g, function(m) { return map[m]; });
        }
    </script>
</body>
</html>
