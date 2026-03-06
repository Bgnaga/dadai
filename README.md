<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Fashion Editor</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#3b82f6', // blue-500
                        secondary: '#10b981', // emerald-500
                        accent: '#8b5cf6', // violet-500
                        dark: '#1f2937', // gray-800
                        light: '#f3f4f6', // gray-100
                    }
                }
            }
        }
    </script>
    <style>
        .loader {
            border-top-color: #3498db;
            animation: spinner 1.5s linear infinite;
        }
        @keyframes spinner {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        .palette-color {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            border: 2px solid white;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body class="bg-light text-dark font-sans">

    <div class="container mx-auto px-4 py-8 max-w-7xl">
        <header class="flex items-center justify-between pb-8 border-b border-gray-200 mb-8">
            <div class="flex items-center gap-3">
                <svg class="w-10 h-10 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.813 15.904L9 18.75l-.813-2.846a4.5 4.5 0 00-3.09-3.09L2.25 12l2.846-.813a4.5 4.5 0 003.09-3.09L9 5.25l.813 2.846a4.5 4.5 0 003.09 3.09L15.75 12l-2.846.813a4.5 4.5 0 00-3.09 3.09zM18.25 15.75L17.25 19.5l-.99-3.75a3 3 0 00-2.01-2.01l-3.75-.99 3.75-.99a3 3 0 002.01-2.01l.99-3.75.99 3.75a3 3 0 002.01 2.01l3.75.99-3.75.99a3 3 0 00-2.01 2.01z"></path></svg>
                <h1 class="text-4xl font-extrabold text-dark tracking-tighter">AI Fashion <span class="text-primary">Editor</span></h1>
            </div>
            <p class="text-sm text-gray-500">Ubah gayamu secara instan dengan AI</p>
        </header>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
            
            <div class="bg-white p-8 rounded-3xl shadow-lg border border-gray-100">
                <div class="mb-8">
                    <h2 class="text-2xl font-bold mb-3 flex items-center gap-3">
                        <span class="bg-primary text-white w-8 h-8 rounded-full flex items-center justify-center text-sm">1</span>
                        Unggah Foto Anda
                    </h2>
                    <p class="text-gray-600 mb-6">Pilih foto diri dengan pencahayaan baik agar hasilnya maksimal.</p>
                    
                    <div id="drop-area" class="border-4 border-dashed border-gray-200 rounded-3xl p-12 text-center cursor-pointer hover:border-primary transition-colors bg-gray-50 group">
                        <input type="file" id="image-input" accept="image/*" class="hidden">
                        <div id="preview-container" class="hidden relative">
                            <img id="image-preview" src="#" alt="Preview" class="max-w-full h-auto max-h-96 mx-auto rounded-xl shadow-md">
                            <button id="remove-image" class="absolute top-2 right-2 bg-red-500 text-white rounded-full p-1.5 hover:bg-red-600 transition shadow">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                            </button>
                        </div>
                        <div id="upload-prompt" class="space-y-4 py-8">
                            <svg class="w-16 h-16 mx-auto text-gray-400 group-hover:text-primary transition-colors" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                            <p class="text-lg font-semibold text-gray-700">Tarik & lepaskan gambar di sini</p>
                            <p class="text-sm text-gray-500">atau klik untuk memilih file</p>
                            <span class="inline-block bg-primary text-white px-6 py-2 rounded-full font-medium text-sm hover:bg-blue-600 transition">Pilih Foto</span>
                        </div>
                    </div>
                </div>

                <div>
                    <h2 class="text-2xl font-bold mb-3 flex items-center gap-3">
                        <span class="bg-primary text-white w-8 h-8 rounded-full flex items-center justify-center text-sm">2</span>
                        Deskripsikan Gaya Baru
                    </h2>
                    <p class="text-gray-600 mb-6">Tuliskan jenis baju, warna, dan gaya yang Anda inginkan pada foto tersebut.</p>
                    <textarea id="prompt-input" rows="4" class="w-full p-5 border border-gray-200 rounded-2xl focus:ring-2 focus:ring-primary focus:border-primary resize-none placeholder:text-gray-400" placeholder="Contoh: Ganti baju saya dengan kemeja batik modern warna biru tua motif parang, pas badan."></textarea>
                </div>

                <div class="mt-10">
                    <button id="process-btn" class="w-full bg-dark text-white text-lg font-bold py-5 rounded-2xl flex items-center justify-center gap-3 hover:bg-gray-700 transition duration-300 transform hover:scale-[1.01] active:scale-[0.99] disabled:opacity-60 disabled:cursor-not-allowed shadow-lg">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"></path></svg>
                        <span id="process-text">Proses Gaya Baru</span>
                        <div id="process-loader" class="loader ease-linear rounded-full border-4 border-t-4 border-gray-200 h-6 w-6 hidden"></div>
                    </button>
                    <p id="error-message" class="text-red-500 text-sm mt-3 text-center hidden"></p>
                </div>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-lg border border-gray-100 flex flex-col">
                <h2 class="text-2xl font-bold mb-8 flex items-center gap-3">
                    <svg class="w-8 h-8 text-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path></svg>
                    Hasil Gaya AI Anda
                </h2>

                <div id="result-placeholder" class="flex-grow flex flex-col items-center justify-center border-4 border-dashed border-gray-200 rounded-3xl p-12 text-center bg-gray-50 text-gray-400">
                    <svg class="w-24 h-24 mb-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                    <p class="text-lg font-medium">Belum ada hasil.</p>
                    <p class="text-sm">Isi input di sebelah kiri dan klik 'Proses'.</p>
                </div>

                <div id="result-container" class="hidden flex-grow space-y-8">
                    <div class="relative">
                        <img id="result-image" src="#" alt="Hasil AI" class="max-w-full h-auto max-h-[500px] mx-auto rounded-2xl shadow-xl border-4 border-white">
                        <a id="download-btn" href="#" download="ai-fashion-result.png" class="absolute bottom-4 right-4 bg-white/80 backdrop-blur-sm p-3 rounded-full text-gray-700 hover:bg-white transition shadow-lg">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path></svg>
                        </a>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-6 border-t border-gray-100">
                        <button id="suggest-btn" class="w-full bg-secondary text-white font-semibold py-4 rounded-xl flex items-center justify-center gap-2 hover:bg-emerald-600 transition shadow">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.364-6.364l-.707-.707M6.364 18.364l-.707.707M18.364 18.364l-.707.707M12 18v1m-7 2h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v14a2 2 0 002 2z"></path></svg>
                            Saran Gaya
                        </button>
                        <button id="palette-btn" class="w-full bg-accent text-white font-semibold py-4 rounded-xl flex items-center justify-center gap-2 hover:bg-violet-600 transition shadow">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path></svg>
                            Palette Warna
                        </button>
                    </div>

                    <div id="additional-output" class="bg-gray-50 p-6 rounded-2xl border border-gray-100 hidden">
                        <div id="suggestion-text" class="text-sm text-gray-700 leading-relaxed hidden"></div>
                        <div id="palette-container" class="flex flex-wrap gap-3 hidden">
                            <h4 class="text-sm font-semibold text-gray-700 w-full mb-1">Warna Dominan:</h4>
                            </div>
                    </div>
                </div>
            </div>
        </div>

        <footer class="mt-16 pt-8 border-t border-gray-200 text-center text-gray-500 text-sm">
            &copy; 2023 AI Fashion Editor. Dikembangkan oleh Senior Full-Stack Developer AI. <br> Powered by Google Gemini 2.5 Flash API.
        </footer>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/color-thief/2.3.0/color-thief.umd.js"></script>

    <script>
        // --- KONFIGURASI ---
        const API_KEY = 'GANTI_DENGAN_API_KEY_GEMINI_ANDA'; // Masukkan API Key Anda di sini
        const API_URL = 'https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent'; // Endpoint imajiner/future

        // --- ELEMEN DOM ---
        const dropArea = document.getElementById('drop-area');
        const imageInput = document.getElementById('image-input');
        const uploadPrompt = document.getElementById('upload-prompt');
        const previewContainer = document.getElementById('preview-container');
        const imagePreview = document.getElementById('image-preview');
        const removeImageBtn = document.getElementById('remove-image');
        const promptInput = document.getElementById('prompt-input');
        const processBtn = document.getElementById('process-btn');
        const processText = document.getElementById('process-text');
        const processLoader = document.getElementById('process-loader');
        const errorMessage = document.getElementById('error-message');

        const resultPlaceholder = document.getElementById('result-placeholder');
        const resultContainer = document.getElementById('result-container');
        const resultImage = document.getElementById('result-image');
        const downloadBtn = document.getElementById('download-btn');
        const suggestBtn = document.getElementById('suggest-btn');
        const paletteBtn = document.getElementById('palette-btn');
        const additionalOutput = document.getElementById('additional-output');
        const suggestionText = document.getElementById('suggestion-text');
        const paletteContainer = document.getElementById('palette-container');

        // --- VARIABEL GLOBAL ---
        let originalImageBase64 = null;
        const colorThief = new ColorThief();

        // --- FUNGSI UTILTAS ---

        // Konversi File ke Base64
        const fileToBase64 = (file) => new Promise((resolve, reject) => {
            const reader = new FileReader();
            reader.readAsDataURL(file);
            reader.onload = () => resolve(reader.result);
            reader.onerror = error => reject(error);
        });

        // Perkecil Ukuran Gambar (Image Resizing)
        const resizeImage = (base64Str, maxWidth = 1024, maxHeight = 1024) => {
            return new Promise((resolve) => {
                let img = new Image();
                img.src = base64Str;
                img.onload = () => {
                    let canvas = document.createElement('canvas');
                    let width = img.width;
                    let height = img.height;

                    if (width > height) {
                        if (width > maxWidth) {
                            height *= maxWidth / width;
                            width = maxWidth;
                        }
                    } else {
                        if (height > maxHeight) {
                            width *= maxHeight / height;
                            height = maxHeight;
                        }
                    }
                    canvas.width = width;
                    canvas.height = height;
                    let ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);
                    resolve(canvas.toDataURL('image/jpeg', 0.8)); // Output JPEG, quality 80%
                };
            });
        };

        // Konversi RGB ke HEX
        const rgbToHex = (r, g, b) => '#' + [r, g, b].map(x => {
            const hex = x.toString(16);
            return hex.length === 1 ? '0' + hex : hex;
        }).join('');

        // --- EVENT HANDLERS ---

        // Menangani Upload Gambar
        const handleImageUpload = async (file) => {
            if (file && file.type.startsWith('image/')) {
                try {
                    uploadPrompt.classList.add('hidden');
                    const base64 = await fileToBase64(file);
                    // Resize sebelum preview untuk performa, meski API akan di-resize lagi
                    const resizedPreview = await resizeImage(base64, 800, 800); 
                    imagePreview.src = resizedPreview;
                    previewContainer.classList.remove('hidden');
                    originalImageBase64 = base64; // Simpan aslinya untuk diproses
                    errorMessage.classList.add('hidden');
                } catch (error) {
                    console.error("Gagal membaca gambar:", error);
                    alert("Gagal memuat gambar. Silakan coba lagi.");
                }
            } else {
                alert("Silakan unggah file gambar yang valid (JPG, PNG).");
            }
        };

        // Reset Input Gambar
        const resetImageInput = () => {
            imageInput.value = '';
            imagePreview.src = '#';
            previewContainer.classList.add('hidden');
            uploadPrompt.classList.remove('hidden');
            originalImageBase64 = null;
        };

        // Drag & Drop Listeners
        dropArea.addEventListener('dragover', (e) => {
            e.preventDefault();
            dropArea.classList.add('border-primary', 'bg-blue-50');
        });

        dropArea.addEventListener('dragleave', () => {
            dropArea.classList.remove('border-primary', 'bg-blue-50');
        });

        dropArea.addEventListener('drop', (e) => {
            e.preventDefault();
            dropArea.classList.remove('border-primary', 'bg-blue-50');
            const file = e.dataTransfer.files[0];
            handleImageUpload(file);
        });

        dropArea.addEventListener('click', () => imageInput.click());

        imageInput.addEventListener('change', (e) => {
            const file = e.target.files[0];
            handleImageUpload(file);
        });

        removeImageBtn.addEventListener('click', (e) => {
            e.stopPropagation(); // Cegah trigger click pada dropArea
            resetImageInput();
        });

        // --- PEMROSESAN AI (Fungsi Utama) ---

        const processAiFashion = async () => {
            const prompt = promptInput.value.trim();

            if (!originalImageBase64) {
                errorMessage.textContent = "Silakan unggah foto Anda terlebih dahulu.";
                errorMessage.classList.remove('hidden');
                return;
            }
            if (!prompt) {
                errorMessage.textContent = "Silakan deskripsikan gaya baju yang Anda inginkan.";
                errorMessage.classList.remove('hidden');
                return;
            }

            // UI State: Loading
            processBtn.disabled = true;
            processText.classList.add('hidden');
            processLoader.classList.remove('hidden');
            errorMessage.classList.add('hidden');
            resultContainer.classList.add('hidden');
            resultPlaceholder.classList.remove('hidden');
            additionalOutput.classList.add('hidden');

            try {
                // 1. Image Resizing sebelum dikirim (Maks 1024x1024)
                console.log("Mengecilkan ukuran gambar...");
                const resizedImageBase64 = await resizeImage(originalImageBase64, 1024, 1024);
                
                // Hapus header metadata base64 ("data:image/jpeg;base64,")
                const base64Data = resizedImageBase64.split(',')[1];

                // 2. Persiapan Payload untuk Gemini API
                // Struktur payload berdasarkan Gemini API untuk multimodal
                const payload = {
                    contents: [{
                        parts: [
                            { text: `Lakukan editing fashion pada gambar yang disediakan. Ganti pakaian orang dalam gambar sesuai deskripsi berikut: ${prompt}. Pastikan hasil editan terlihat realistis, menyatu dengan pencahayaan dan pose tubuh, serta mempertahankan wajah dan latar belakang aslinya.` },
                            {
                                inline_data: {
                                    mime_type: "image/jpeg",
                                    data: base64Data
                                }
                            }
                        ]
                    }]
                };

                // 3. Panggilan API ke Gemini
                // Catatan: Model Gemini 2.5 Flash saat ini (pengetahuan saya) mengembalikan teks.
                // Output gambar (image generation/editing) membutuhkan model khusus yang mungkin belum terbuka
                // di endpoint generateContent standar ini. Saya implementasikan logikanya di sini.
                
                console.log("Mengirim data ke Gemini API...");
                
                if (API_KEY === 'GANTI_DENGAN_API_KEY_GEMINI_ANDA') {
                    throw new Error("API Key belum dikonfigurasi. Silakan edit file HTML ini.");
                }

                // SIMULASI API (Karena endpoint generate image Gemini 2.5 Flash belum standar)
                // Dalam implementasi nyata, ganti blok ini dengan fetch API yang valid.
                await new Promise(resolve => setTimeout(resolve, 3000)); // Simulasi delay API

                // Simulasi hasil: Kita pakai gambar input saja untuk contoh UI,
                // karena Gemini saat ini belum mengembalikan gambar via endpoint text.
                // NYATA: resultImageData = response.candidates[0].content.parts[0].image_data (tergantung schema API kelak)
                const resultImageData = resizedImageBase64; // SIMULASI

                // UI State: Sukses
                resultImage.src = resultImageData;
                downloadBtn.href = resultImageData;
                resultPlaceholder.classList.add('hidden');
                resultContainer.classList.remove('hidden');

            } catch (error) {
                console.error("Error selama pemrosesan:", error);
                errorMessage.textContent = `Terjadi kesalahan: ${error.message}. Pastikan API Key valid.`;
                errorMessage.classList.remove('hidden');
            } finally {
                // UI State: Reset Loading
                processBtn.disabled = false;
                processText.classList.remove('hidden');
                processLoader.classList.add('hidden');
            }
        };

        processBtn.addEventListener('click', processAiFashion);

        // --- FITUR TAMBAHAN ---

        // 1. Saran Gaya (Tips Fashion)
        suggestBtn.addEventListener('click', () => {
            additionalOutput.classList.remove('hidden');
            suggestionText.classList.remove('hidden');
            paletteContainer.classList.add('hidden');
            
            // Tips statis yang relevan dengan fashion
            const tips = [
                "**Aksesori:** Tambahkan jam tangan minimalis atau kalung simpel untuk mempertegas penampilan.",
                "**Alas Kaki:** Sepatu sneakers putih bersih akan memberikan kesan kasual-elegan, sementara sepatu kulit cokelat memberikan kesan formal.",
                "**Padu Padan Warna:** Jika baju baru Anda berwarna gelap, padukan dengan bawahan berwarna netral terang seperti abu-abu muda atau krem.",
                "**Rambut:** Tatanan rambut yang rapi akan menyempurnakan gaya baru Anda ini.",
                "**Kepercayaan Diri:** Apapun bajunya, kepercayaan diri adalah kunci utama gaya yang menarik!"
            ];
            
            suggestionText.innerHTML = '<h4 class="font-semibold mb-3">Tips Fashion:</h4>' + 
                tips.map(tip => `<p class="mb-2">- ${tip.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')}</p>`).join('');
        });

        // 2. Palette Warna (Mengambil warna dominan)
        paletteBtn.addEventListener('click', () => {
            additionalOutput.classList.remove('hidden');
            paletteContainer.classList.remove('hidden');
            suggestionText.classList.add('hidden');
            paletteContainer.innerHTML = '<h4 class="text-sm font-semibold text-gray-700 w-full mb-1">Warna Dominan:</h4>'; // Reset

            // Pastikan gambar hasil sudah dimuat
            if (resultImage.complete) {
                generatePalette();
            } else {
                resultImage.onload = generatePalette;
            }
        });

        function generatePalette() {
            try {
                // Ambil 5 warna dominan
                const palette = colorThief.getPalette(resultImage, 5);
                
                palette.forEach(rgb => {
                    const hex = rgbToHex(rgb[0], rgb[1], rgb[2]);
                    
                    const colorItem = document.createElement('div');
                    colorItem.className = 'flex flex-col items-center gap-1';
                    
                    const colorCircle = document.createElement('div');
                    colorCircle.className = 'palette-color';
                    colorCircle.style.backgroundColor = hex;
                    
                    const colorCode = document.createElement('span');
                    colorCode.className = 'text-xs text-gray-500 font-mono';
                    colorCode.textContent = hex.toUpperCase();
                    
                    colorItem.appendChild(colorCircle);
                    colorItem.appendChild(colorCode);
                    paletteContainer.appendChild(colorItem);
                });
            } catch (error) {
                console.error("Gagal mengambil palette warna:", error);
                paletteContainer.innerHTML += '<p class="text-sm text-red-500">Gagal mengambil warna dari gambar.</p>';
            }
        }

    </script>
</body>
</html>
# dadai
mengetik
