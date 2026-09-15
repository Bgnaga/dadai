<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Magic Studio - Mode Terus-Menerus</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .custom-shadow { box-shadow: 0 10px 30px -5px rgba(0, 0, 0, 0.1); }
        .glass { background: rgba(255, 255, 255, 0.85); backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px); }
        .active-upload { border-color: #6366f1; background-color: #f5f3ff; }
        .result-card { animation: slideIn 0.4s cubic-bezier(0.16, 1, 0.3, 1); }
        @keyframes slideIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        .no-scrollbar::-webkit-scrollbar { display: none; }
    </style>
</head>
<body class="bg-slate-50 min-h-screen">

    <div class="max-w-xl mx-auto min-h-screen flex flex-col shadow-2xl bg-white">
        
        <!-- Header & Upload Sticky -->
        <div class="sticky top-0 z-30 p-4 space-y-4 glass border-b border-slate-200 shadow-sm">
            <div class="flex justify-between items-center">
                <h1 class="text-xl font-bold text-slate-800 flex items-center gap-2">
                    <span class="bg-indigo-600 text-white p-1 rounded-lg text-sm">AI</span> 
                    Magic Studio <span class="text-indigo-600">v4</span>
                </h1>
                <button onclick="resetAll()" class="text-[10px] font-extrabold text-slate-400 hover:text-red-500 transition-colors tracking-tighter uppercase">Reset Semua</button>
            </div>

            <!-- Upload Area -->
            <div class="grid grid-cols-2 gap-3">
                <div onclick="document.getElementById('file1').click()" id="box1" class="h-32 bg-white border-2 border-dashed border-slate-200 rounded-2xl flex flex-col items-center justify-center cursor-pointer overflow-hidden relative transition-all hover:border-indigo-400 shadow-sm">
                    <input type="file" id="file1" accept="image/*" class="hidden">
                    <img id="p1" class="hidden w-full h-full object-cover">
                    <div id="h1" class="text-center p-2">
                        <span class="text-xl">👤</span>
                        <p class="text-[9px] text-slate-400 font-bold uppercase mt-1">Foto Orang 1</p>
                    </div>
                </div>

                <div onclick="document.getElementById('file2').click()" id="box2" class="h-32 bg-white border-2 border-dashed border-slate-200 rounded-2xl flex flex-col items-center justify-center cursor-pointer overflow-hidden relative transition-all hover:border-indigo-400 shadow-sm">
                    <input type="file" id="file2" accept="image/*" class="hidden">
                    <img id="p2" class="hidden w-full h-full object-cover">
                    <div id="h2" class="text-center p-2">
                        <span class="text-xl">📸</span>
                        <p class="text-[9px] text-slate-400 font-bold uppercase mt-1">Foto Orang 2</p>
                    </div>
                </div>
            </div>

            <!-- Panel Kontrol Pose -->
            <div id="controls" class="space-y-3">
                <div class="relative group">
                    <input type="text" id="manualPrompt" 
                        class="w-full pl-4 pr-24 py-4 bg-slate-100 border border-slate-200 rounded-2xl text-sm font-medium focus:bg-white focus:ring-2 focus:ring-indigo-500 outline-none transition-all shadow-inner" 
                        placeholder="Ketik pose baru (misal: berpelukan)...">
                    <button id="btnRun" class="absolute right-1.5 top-1.5 bottom-1.5 px-5 bg-indigo-600 text-white text-[11px] font-black rounded-xl hover:bg-indigo-700 transition-all active:scale-95 disabled:opacity-50 shadow-md">
                        PROSES
                    </button>
                </div>
                
                <div class="flex gap-2 overflow-x-auto pb-1 no-scrollbar">
                    <button onclick="quick('Sedang berpelukan hangat')" class="whitespace-nowrap px-4 py-2 bg-white border border-slate-200 rounded-xl text-[10px] font-bold text-slate-600 hover:bg-indigo-50 shadow-sm">🫂 Pelukan</button>
                    <button onclick="quick('Tertawa lepas sambil bercanda')" class="whitespace-nowrap px-4 py-2 bg-white border border-slate-200 rounded-xl text-[10px] font-bold text-slate-600 hover:bg-indigo-50 shadow-sm">😂 Tertawa</button>
                    <button onclick="quick('Berjalan santai bergandengan tangan')" class="whitespace-nowrap px-4 py-2 bg-white border border-slate-200 rounded-xl text-[10px] font-bold text-slate-600 hover:bg-indigo-50 shadow-sm">🤝 Gandengan</button>
                    <button onclick="quick('Pose formal berdiri tegak')" class="whitespace-nowrap px-4 py-2 bg-white border border-slate-200 rounded-xl text-[10px] font-bold text-slate-600 hover:bg-indigo-50 shadow-sm">👔 Formal</button>
                </div>
            </div>
        </div>

        <!-- Galeri Hasil Pose -->
        <div id="resultsFeed" class="p-4 space-y-8 pb-24">
            <div id="loading" class="hidden flex flex-col items-center py-12 space-y-4">
                <div class="w-10 h-10 border-4 border-slate-200 border-t-indigo-600 rounded-full animate-spin"></div>
                <p class="text-[10px] font-black text-slate-400 animate-pulse tracking-widest uppercase">Menciptakan Pose...</p>
            </div>

            <div id="emptyState" class="text-center py-24 border-2 border-dashed border-slate-200 rounded-3xl">
                <div class="text-5xl mb-4 opacity-30">✨</div>
                <p class="text-sm text-slate-400 font-bold uppercase tracking-tight">Belum ada hasil.<br>Upload foto & ketik pose!</p>
            </div>
        </div>

    </div>

    <script>
        const apiKey = ""; 
        let imgData = [null, null];

        document.getElementById('file1').onchange = (e) => loadFile(e, 0);
        document.getElementById('file2').onchange = (e) => loadFile(e, 1);

        function loadFile(e, idx) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (ev) => {
                imgData[idx] = { base64: ev.target.result.split(',')[1], mime: file.type };
                const p = document.getElementById('p' + (idx+1));
                p.src = ev.target.result;
                p.classList.remove('hidden');
                document.getElementById('h' + (idx+1)).classList.add('hidden');
                document.getElementById('box' + (idx+1)).classList.add('active-upload');
                document.getElementById('box' + (idx+1)).classList.remove('border-dashed');
            };
            reader.readAsDataURL(file);
        }

        function quick(txt) {
            document.getElementById('manualPrompt').value = txt;
        }

        function resetAll() {
            if(confirm("Hapus semua foto dan riwayat hasil?")) location.reload();
        }

        document.getElementById('btnRun').onclick = async () => {
            const prompt = document.getElementById('manualPrompt').value.trim();
            if (!imgData[0] || !imgData[1]) return alert("Harap upload kedua foto terlebih dahulu!");
            if (!prompt) return alert("Silakan ketik pose yang diinginkan!");

            const btn = document.getElementById('btnRun');
            const loader = document.getElementById('loading');
            const empty = document.getElementById('emptyState');

            btn.disabled = true;
            loader.classList.remove('hidden');
            empty.classList.add('hidden');
            loader.scrollIntoView({ behavior: 'smooth' });

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-image-preview:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{
                            parts: [
                                { text: "High quality realistic photo. Precise faces. Pose: " + prompt },
                                { inlineData: { mimeType: imgData[0].mime, data: imgData[0].base64 } },
                                { inlineData: { mimeType: imgData[1].mime, data: imgData[1].base64 } }
                            ]
                        }],
                        generationConfig: { responseModalities: ["IMAGE"] }
                    })
                });

                if (!response.ok) throw new Error("Koneksi gagal.");

                const json = await response.json();
                const b64 = json.candidates?.[0]?.content?.parts?.find(p => p.inlineData)?.inlineData?.data;

                if (b64) {
                    addResultToFeed(b64, prompt);
                    document.getElementById('manualPrompt').value = "";
                } else {
                    throw new Error("Gagal menghasilkan gambar.");
                }
            } catch (err) {
                alert("Kesalahan: " + err.message);
                empty.classList.remove('hidden');
            } finally {
                btn.disabled = false;
                loader.classList.add('hidden');
            }
        };

        // Fungsi unduh baru menggunakan Blob untuk kompatibilitas lebih baik
        async function downloadImage(base64, filename) {
            try {
                const byteCharacters = atob(base64);
                const byteNumbers = new Array(byteCharacters.length);
                for (let i = 0; i < byteCharacters.length; i++) {
                    byteNumbers[i] = byteCharacters.charCodeAt(i);
                }
                const byteArray = new Uint8Array(byteNumbers);
                const blob = new Blob([byteArray], {type: 'image/png'});
                
                const url = window.URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.style.display = 'none';
                a.href = url;
                a.download = filename;
                document.body.appendChild(a);
                a.click();
                window.URL.revokeObjectURL(url);
                document.body.removeChild(a);
            } catch (e) {
                alert("Gagal mengunduh otomatis. Silakan tekan lama gambar dan pilih 'Simpan Gambar'.");
            }
        }

        function addResultToFeed(base64, prompt) {
            const feed = document.getElementById('resultsFeed');
            const card = document.createElement('div');
            card.className = "result-card bg-white rounded-[2rem] overflow-hidden shadow-2xl border border-slate-100 mb-8";
            
            const timestamp = Date.now();
            
            card.innerHTML = `
                <div class="p-4 bg-slate-50 flex justify-between items-center border-b border-slate-100">
                    <div class="flex flex-col">
                        <span class="text-[8px] font-black text-slate-300 uppercase tracking-[0.2em] mb-0.5">Berhasil Dibuat</span>
                        <span class="text-xs font-bold text-indigo-600 truncate max-w-[200px]">${prompt}</span>
                    </div>
                    <button onclick="this.parentElement.parentElement.remove()" class="h-8 w-8 flex items-center justify-center bg-white rounded-full shadow-sm text-slate-300 hover:text-red-500 transition-colors">✕</button>
                </div>
                <img src="data:image/png;base64,${base64}" class="w-full h-auto" id="img-${timestamp}">
                <div class="p-4 grid grid-cols-1 gap-2">
                    <button onclick="downloadImage('${base64}', 'magic-pose-${timestamp}.png')" 
                       class="w-full text-center py-3 bg-indigo-600 text-white text-[11px] font-black rounded-2xl hover:bg-indigo-700 transition-all shadow-lg active:scale-95">
                        UNDUH SEKARANG
                    </button>
                    <p class="text-[9px] text-slate-400 text-center italic mt-1">Jika unduhan tidak jalan, tekan lama pada gambar lalu pilih 'Simpan'.</p>
                </div>
            `;
            
            feed.insertBefore(card, feed.children[1]);
        }
    </script>
</body>
</html>
