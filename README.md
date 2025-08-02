# Video-Ai-generator-Veo-3
Web
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Veo 3 Prompt Generator</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Tone.js for relaxation music -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <style>
        /* Body with background image and fallback color */
        body {
            font-family: 'Inter', sans-serif;
            background-image: url('http://googleusercontent.com/file_content/1');
            background-size: cover;
            background-repeat: no-repeat;
            background-position: center center;
            background-attachment: fixed;
            background-color: #333; /* Fallback dark color */
        }

        /* Semi-transparent container to see the background image */
        .app-container {
            background-color: rgba(31, 41, 55, 0.85);
            padding: 2rem;
            border-radius: 1rem;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            width: 100%;
            max-width: 42rem;
        }

        /* Custom CSS for the BUNGUL GENERATOR animated text */
        .animated-text-bungul-generator {
            font-size: 3rem; /* Large font size */
            font-weight: bold;
            text-align: center;
            
            /* Rainbow color animation */
            background: linear-gradient(to right, red, orange, yellow, green, blue, indigo, violet);
            background-size: 200% 200%;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            animation: rainbow-shift 5s linear infinite, move-text 3s ease-in-out infinite alternate;
        }

        @keyframes rainbow-shift {
            0% { background-position: 0% 50%; }
            100% { background-position: 100% 50%; }
        }

        @keyframes move-text {
            0% { transform: translateX(-10px); }
            100% { transform: translateX(10px); }
        }

        /* Custom CSS for the author's animated name */
        .animated-author {
            font-size: 1.25rem;
            font-weight: bold;
            text-align: center;
            margin-top: 1rem;
            
            /* Rainbow color animation */
            background: linear-gradient(to right, #ff0000, #ff7f00, #ffff00, #00ff00, #0000ff, #4b0082, #9400d3);
            background-size: 200% 200%;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            animation: rainbow-shift 5s linear infinite, wobble 1.5s ease-in-out infinite;
        }

        @keyframes wobble {
            0%, 100% { transform: rotate(0deg); }
            25% { transform: rotate(-5deg); }
            50% { transform: rotate(5deg); }
            75% { transform: rotate(-5deg); }
        }

        /* Custom CSS for the main title */
        .modern-title {
            font-family: 'Poppins', sans-serif; /* Using a modern font */
            font-size: 2.5rem;
            font-weight: 800;
            text-align: center;
            line-height: 1.2;
            margin-bottom: 1.5rem;
            
            /* Rainbow gradient animation */
            background: linear-gradient(45deg, #FF6B6B, #F6E05E, #5AD8A7, #4C84F3, #A560E5);
            background-size: 400% 400%;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            animation: gradient-shift 10s ease infinite;
        }

        @keyframes gradient-shift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
    </style>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@700;800&display=swap" rel="stylesheet">
</head>
<body class="flex items-center justify-center min-h-screen p-4">
    <!-- Main container with dark, semi-transparent background -->
    <div class="app-container">
        <!-- Alien Logo -->
        <div class="flex justify-center mb-4">
            <svg class="w-16 h-16 text-green-400 animate-pulse" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2C6.477 2 2 6.477 2 12s4.477 10 10 10 10-4.477 10-10S17.523 2 12 2zm0 18c-4.411 0-8-3.589-8-8s3.589-8 8-8 8 3.589 8 8-3.589 8-8 8zm-2.5-9a1.5 1.5 0 1 1 0-3 1.5 1.5 0 0 1 0 3zm5 0a1.5 1.5 0 1 1 0-3 1.5 1.5 0 0 1 0 3zM12 16a4 4 0 0 0 3.633-2.124l-.99-.958A2.5 2.5 0 0 1 12 15a2.5 2.5 0 0 1-2.643-2.082l-.99.958A4 4 0 0 0 12 16z"/>
            </svg>
        </div>

        <!-- Header -->
        <h1 class="modern-title">Studio Kreator Video AI Veo 3</h1>
        <!-- Text color for readability -->
        <p class="text-gray-300 mb-8 text-center">
            Buat prompt terstruktur untuk Veo 3. Isi formulir di bawah ini untuk menghasilkan prompt yang efektif.
        </p>

        <!-- BUNGUL GENERATOR animated text -->
        <div class="animated-text-bungul-generator mb-4">BUNGUL GENERATOR</div>

        <!-- NEW: Music button with a music icon -->
        <button id="music-btn" class="w-full flex items-center justify-center gap-2 bg-green-500 text-white font-bold py-3 px-4 rounded-lg hover:bg-green-600 focus:outline-none focus:ring-2 focus:ring-green-500 focus:ring-offset-2 transition-all shadow-md mb-6">
            <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                <path d="M12 3v10.55c-.59-.34-1.27-.55-2-.55-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4V7h4V3h-6zm-2 16c-1.1 0-2-.9-2-2s.9-2 2-2 2 .9 2 2-.9 2-2 2z"/>
            </svg>
            <span>Putar Musik Relaksasi</span>
        </button>

        <!-- Prompt Generation Form -->
        <div class="space-y-6">
            <!-- Scene Description -->
            <div>
                <!-- Label text color -->
                <label for="scene" class="block text-gray-200 font-semibold mb-2">1. Deskripsi Adegan:</label>
                <!-- Input color for dark theme -->
                <textarea id="scene" rows="3" class="w-full px-4 py-2 border border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all bg-gray-700 text-gray-200" placeholder="Misalnya: Seorang astronot berjalan di permukaan Mars..."></textarea>
            </div>
            
            <!-- Narrative/Action -->
            <div>
                <!-- Label text color -->
                <label for="narrative" class="block text-gray-200 font-semibold mb-2">2. Narasi atau Aksi Tambahan:</label>
                <!-- Input color for dark theme -->
                <textarea id="narrative" rows="3" class="w-full px-4 py-2 border border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all bg-gray-700 text-gray-200" placeholder="Misalnya: Kamera mengikuti astronot dari belakang, saat ia mengangkat tangannya ke arah langit."></textarea>
            </div>

            <!-- Visual Style -->
            <div>
                <!-- Label text color -->
                <label for="style" class="block text-gray-200 font-semibold mb-2">3. Gaya Visual:</label>
                <!-- Input color for dark theme -->
                <select id="style" class="w-full px-4 py-2 border border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all bg-gray-700 text-gray-200">
                    <option value="">-- Pilih Gaya Visual --</option>
                    <option value="cinematic">Sinematik</option>
                    <option value="photorealistic">Fotorealistik</option>
                    <option value="anime">Anime</option>
                    <option value="watercolor painting">Lukisan Cat Air</option>
                    <option value="pixel art">Seni Piksel</option>
                    <option value="surrealist painting">Lukisan Surealis</option>
                    <option value="3d animation">Animasi 3D</option>
                </select>
            </div>

            <!-- Camera Shot -->
            <div>
                <!-- Label text color -->
                <label for="camera" class="block text-gray-200 font-semibold mb-2">4. Sudut Kamera:</label>
                <!-- Input color for dark theme -->
                <select id="camera" class="w-full px-4 py-2 border border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all bg-gray-700 text-gray-200">
                    <option value="">-- Pilih Sudut Kamera --</option>
                    <option value="wide shot">Wide Shot</option>
                    <option value="close up">Close Up</option>
                    <option value="medium shot">Medium Shot</option>
                    <option value="dolly zoom">Dolly Zoom</option>
                    <option value="dutch angle">Dutch Angle</option>
                    <option value="pan shot">Pan Shot</option>
                    <option value="tilting shot">Tilting Shot</option>
                    <option value="low angle shot">Low Angle Shot</option>
                </select>
            </div>

            <!-- Lighting -->
            <div>
                <!-- Label text color -->
                <label for="lighting" class="block text-gray-200 font-semibold mb-2">5. Pencahayaan:</label>
                <!-- Input color for dark theme -->
                <select id="lighting" class="w-full px-4 py-2 border border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all bg-gray-700 text-gray-200">
                    <option value="">-- Pilih Pencahayaan --</option>
                    <option value="golden hour">Golden Hour</option>
                    <option value="dramatic lighting">Pencahayaan Dramatis</option>
                    <option value="soft lighting">Pencahayaan Lembut</option>
                    <option value="neon lighting">Pencahayaan Neon</option>
                    <option value="high contrast">Kontras Tinggi</option>
                </select>
            </div>

            <!-- Sound -->
            <div>
                <!-- Label text color -->
                <label for="sound" class="block text-gray-200 font-semibold mb-2">6. Suara:</label>
                <!-- Input color for dark theme -->
                <select id="sound" class="w-full px-4 py-2 border border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all bg-gray-700 text-gray-200">
                    <option value="">-- Pilih Suara --</option>
                    <option value="ominous soundtrack">Musik Latar yang Menegangkan</option>
                    <option value="upbeat music">Musik yang Ceria</option>
                    <option value="sound of crashing waves">Suara Ombak yang Berdebur</option>
                    <option value="city ambience">Suasana Kota</option>
                    <option value="birds chirping">Suara Kicauan Burung</option>
                    <option value="epic orchestral score">Musik Orkestra Epik</option>
                </select>
            </div>

            <!-- High Quality Checkbox -->
            <div class="flex items-center">
                <input type="checkbox" id="high-quality" checked class="form-checkbox h-5 w-5 text-blue-600 rounded focus:ring-blue-500">
                <!-- Checkbox label text color -->
                <label for="high-quality" class="ml-2 text-gray-200">Sertakan detail berkualitas tinggi (4K, high quality)</label>
            </div>

            <!-- Generate Button -->
            <button id="generate-btn" class="w-full bg-blue-600 text-white font-bold py-3 px-4 rounded-lg hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 transition-all shadow-md mt-4">
                Buat Prompt
            </button>
        </div>

        <!-- Generated Prompt Output -->
        <div class="mt-8">
            <!-- Label text color -->
            <label for="output" class="block text-gray-200 font-semibold mb-2">Prompt yang Dihasilkan:</label>
            <!-- Output textarea with dark theme colors -->
            <textarea id="output" rows="5" readonly class="w-full px-4 py-2 border border-gray-600 rounded-lg bg-gray-700 text-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all"></textarea>
            <!-- Copy button with dark theme colors -->
            <button id="copy-btn" class="mt-4 w-full bg-gray-700 text-gray-200 font-bold py-2 px-4 rounded-lg hover:bg-gray-600 transition-all">
                Salin ke Clipboard
            </button>
        </div>

        <!-- Author animated text -->
        <div class="animated-author">By AFIF R</div>
    </div>

    <script>
        // Get references to all the elements
        const sceneInput = document.getElementById('scene');
        const narrativeInput = document.getElementById('narrative');
        const styleSelect = document.getElementById('style');
        const cameraSelect = document.getElementById('camera');
        const lightingSelect = document.getElementById('lighting');
        const soundSelect = document.getElementById('sound');
        const highQualityCheckbox = document.getElementById('high-quality');
        const generateBtn = document.getElementById('generate-btn');
        const outputTextarea = document.getElementById('output');
        const copyBtn = document.getElementById('copy-btn');
        const musicBtn = document.getElementById('music-btn');

        // Tone.js setup for relaxation music
        let isMusicPlaying = false;
        let synth, filter, reverb, loop;

        async function initAudio() {
            // Check if audio context is running, if not, resume it
            if (Tone.context.state !== 'running') {
                await Tone.context.resume();
            }

            // Create a more complex, ambient synth
            synth = new Tone.DuoSynth({
                vibratoAmount: 0.5,
                vibratoRate: 5,
                harmonicity: 1.5,
                voice0: {
                    oscillator: { type: 'sawtooth' },
                    envelope: { attack: 4, release: 2 }
                },
                voice1: {
                    oscillator: { type: 'sine' },
                    envelope: { attack: 4, release: 2 }
                }
            });

            // Create an auto-filter to make the sound "breathe"
            filter = new Tone.AutoFilter({
                frequency: '0.2hz',
                baseFrequency: 200,
                octaves: 2
            });

            // Add some lush reverb for a spacious feel
            reverb = new Tone.Reverb({
                decay: 20,
                wet: 0.8
            });

            // Chain the effects together
            synth.connect(filter);
            filter.connect(reverb);
            reverb.toDestination();

            // Create a loop to play a simple, relaxing chord
            const notes = ['C3', 'E3', 'G3', 'A3', 'G3', 'E3'];
            let index = 0;
            loop = new Tone.Loop(time => {
                const note = notes[index % notes.length];
                synth.triggerAttackRelease(note, '4n', time);
                index++;
            }, '2n');
        }

        async function toggleMusic() {
            if (!isMusicPlaying) {
                // Initialize audio and start the loop and filter
                if (!synth) {
                    await initAudio();
                }
                
                Tone.Transport.start();
                loop.start(0);
                filter.start();
                
                isMusicPlaying = true;
                musicBtn.classList.remove('bg-green-500', 'hover:bg-green-600');
                musicBtn.classList.add('bg-red-500', 'hover:bg-red-600');
                musicBtn.querySelector('span').textContent = 'Hentikan Musik';
            } else {
                // Stop the loop and filter, and mute the synth
                loop.stop();
                filter.stop();
                synth.triggerRelease();
                
                isMusicPlaying = false;
                musicBtn.classList.remove('bg-red-500', 'hover:bg-red-600');
                musicBtn.classList.add('bg-green-500', 'hover:bg-green-600');
                musicBtn.querySelector('span').textContent = 'Putar Musik Relaksasi';
            }
        }

        // Function to construct the prompt string
        function generatePrompt() {
            const scene = sceneInput.value.trim();
            const narrative = narrativeInput.value.trim();
            const style = styleSelect.value;
            const camera = cameraSelect.value;
            const lighting = lightingSelect.value;
            const sound = soundSelect.value;
            const highQuality = highQualityCheckbox.checked;

            if (scene === '') {
                // Do not use alert(), use a message box or an inline message instead
                outputTextarea.value = 'Silakan isi deskripsi adegan terlebih dahulu.';
                return;
            }

            // Construct the prompt with the correct Veo 3 structure
            let promptParts = [];
            promptParts.push(scene);
            
            // Add narrative/action if it exists
            if (narrative !== '') {
                promptParts.push(narrative);
            }

            if (style) {
                promptParts.push(`in a ${style} style`);
            }
            if (camera) {
                promptParts.push(`${camera} shot`);
            }
            if (lighting) {
                promptParts.push(`${lighting} lighting`);
            }
            // Add sound if it exists
            if (sound) {
                promptParts.push(sound);
            }
            if (highQuality) {
                promptParts.push('4K, high quality, highly detailed');
            }

            const finalPrompt = promptParts.join(', ');
            outputTextarea.value = finalPrompt;
        }

        // Function to copy text to clipboard
        function copyToClipboard() {
            // Select the text field
            outputTextarea.select();
            outputTextarea.setSelectionRange(0, 99999); // For mobile devices

            try {
                // Copy the text inside the text field
                document.execCommand('copy');
                // Use a temporary visual feedback instead of an alert()
                const originalText = copyBtn.textContent;
                copyBtn.textContent = 'Berhasil Disalin!';
                setTimeout(() => {
                    copyBtn.textContent = originalText;
                }, 2000);
            } catch (err) {
                console.error('Failed to copy text: ', err);
                // Fallback for manual copy
                const originalText = copyBtn.textContent;
                copyBtn.textContent = 'Gagal, Salin Manual!';
                 setTimeout(() => {
                    copyBtn.textContent = originalText;
                }, 2000);
            }
        }

        // Event listeners
        generateBtn.addEventListener('click', generatePrompt);
        copyBtn.addEventListener('click', copyToClipboard);
        musicBtn.addEventListener('click', toggleMusic);

        // Make sure the audio context is initialized on first user interaction
        window.onload = function() {
            document.addEventListener('click', () => {
                if (!synth) {
                    initAudio();
                }
            }, { once: true });
        };
    </script>
</body>
</html>
