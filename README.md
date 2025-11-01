<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


{ "en": "Apa Itu Mouse Optik?", "id": "Mouse Menggunakan Sensor Cahaya LED." },
{ "en": "Apa Itu Mouse Laser?", "id": "Mouse Menggunakan Sensor Laser Presisi." },
{ "en": "Apa Itu Mouse Mekanik?", "id": "Mouse Lama Menggunakan Bola Karet." },
{ "en": "Apa Itu Mouse Nirkabel (Wireless)?", "id": "Mouse Tanpa Kabel Koneksi." },
{ "en": "Apa Itu Koneksi Bluetooth Mouse?", "id": "Mouse Nirkabel Standar Bluetooth." },
{ "en": "Apa Itu USB Receiver Mouse?", "id": "Dongle USB Koneksi Mouse Nirkabel." },
{ "en": "Apa Itu DPI (Dots Per Inch) Mouse?", "id": "Sensitivitas Gerakan Sensor Mouse." },
{ "en": "Apa Itu Mousepad?", "id": "Alas Permukaan Untuk Mouse." },
{ "en": "Apa Itu Keyboard Mekanikal?", "id": "Keyboard Tombol Switch Mekanik." },
{ "en": "Apa Itu Keyboard Membran?", "id": "Keyboard Tombol Kubah Karet." },
{ "en": "Apa Itu Keyboard Nirkabel?", "id": "Keyboard Tanpa Kabel Koneksi." },
{ "en": "Apa Itu Keyboard Layout?", "id": "Tata Letak Tombol Keyboard." },
{ "en": "Contoh Keyboard Layout?", "id": "QWERTY, AZERTY, DVORAK." },
{ "en": "Apa Itu Tombol Function (Fn)?", "id": "Tombol Fungsi Khusus Laptop." },
{ "en": "Apa Itu Tombol Escape (Esc)?", "id": "Tombol Membatalkan Aksi Perintah." },
{ "en": "Apa Itu Tombol Panah (Arrow Keys)?", "id": "Tombol Navigasi Arah Atas Bawah." },
{ "en": "Apa Itu Numpad (Numeric Keypad)?", "id": "Blok Tombol Angka Sisi Kanan." },
{ "en": "Apa Itu Monitor CRT (Cathode Ray Tube)?", "id": "Monitor Tabung Kaca Versi Lama." },
{ "en": "Apa Itu Monitor LCD (Liquid Crystal Display)?", "id": "Monitor Layar Datar Kristal Cair." },
{ "en": "Apa Itu Monitor LED (Light Emitting Diode)?", "id": "Monitor LCD Latar Cahaya LED." },
{ "en": "Apa Itu Monitor OLED?", "id": "Monitor Piksel Organik Menyala Sendiri." },
{ "en": "Apa Itu Monitor Layar Sentuh?", "id": "Monitor Respon Input Sentuhan." },
{ "en": "Apa Itu Monitor Ultrawide?", "id": "Monitor Rasio Layar Sangat Lebar." },
{ "en": "Apa Itu Monitor Curved?", "id": "Monitor Permukaan Layar Melengkung." },
{ "en": "Apa Itu Printer Inkjet?", "id": "Printer Menyemprotkan Tinta Cair." },
{ "en": "Apa Itu Printer Laser?", "id": "Printer Menggunakan Bubuk Toner Laser." },
{ "en": "Apa Itu Printer Dot Matrix?", "id": "Printer Lama Menggunakan Pita Jarum." },
{ "en": "Apa Itu Printer 3D?", "id": "Printer Mencetak Objek Tiga Dimensi." },
{ "en": "Apa Itu Printer All-in-One (AIO)?", "id": "Printer Fungsi Scan, Copy, Fax." },
{ "en": "Apa Itu Scanner Flatbed?", "id": "Scanner Kaca Datar Pindai Dokumen." },
{ "en": "Apa Itu Scanner Sheet-Fed?", "id": "Scanner Otomatis Menarik Kertas." },
{ "en": "Apa Itu Speaker Stereo?", "id": "Speaker Dua Channel (Kiri Kanan)." },
{ "en": "Apa Itu Speaker Surround Sound?", "id": "Speaker Multi-Channel (Contoh: 5.1)." },
{ "en": "Apa Itu Subwoofer?", "id": "Speaker Khusus Suara Frekuensi Rendah." },
{ "en": "Apa Itu Headset?", "id": "Headphone Gabung Dengan Mikrofon." },
{ "en": "Apa Itu Earphone (Earbuds)?", "id": "Perangkat Audio Masuk Saluran Telinga." },
{ "en": "Apa Itu Noise Cancellation?", "id": "Teknologi Meredam Suara Latar." },
{ "en": "Apa Itu Proyektor LCD?", "id": "Proyektor Tampilan Panel LCD." },
{ "en": "Apa Itu Proyektor DLP (Digital Light Processing)?", "id": "Proyektor Tampilan Chip Cermin Mikro." },
{ "en": "Apa Itu Kecerahan Proyektor (Lumens)?", "id": "Satuan Ukuran Kecerahan Cahaya." },
{ "en": "Apa Itu UPS (Uninterruptible Power Supply)?", "id": "Catu Daya Baterai Cadangan Listrik." },
{ "en": "Apa Itu Surge Protector?", "id": "Pelindung Lonjakan Listrik Tegangan Tinggi." },
{ "en": "Apa Itu Port USB 2.0?", "id": "Standar USB Kecepatan 480 Mbps." },
{ "en": "Apa Itu Port USB 3.0 (Gen 1)?", "id": "Standar USB Biru, 5 Gbps." },
{ "en": "Apa Itu Port USB 3.1 (Gen 2)?", "id": "Standar USB Kecepatan 10 Gbps." },
{ "en": "Apa Itu Thunderbolt 3?", "id": "Port Cepat (40 Gbps) USB-C." },
{ "en": "Apa Itu Flash Drive (USB Drive)?", "id": "Media Penyimpanan Portabel Koneksi USB." },
{ "en": "Apa Itu Hard Drive Eksternal?", "id": "Hard Drive Penyimpanan Luar Komputer." },
{ "en": "Apa Itu Kartu Memori?", "id": "Penyimpanan Flash Kecil (SD Card)." },
{ "en": "Apa Itu Card Reader?", "id": "Pembaca Kartu Memori Eksternal." },
{ "en": "Apa Itu Sistem Operasi Windows?", "id": "Sistem Operasi Populer Microsoft." },
{ "en": "Apa Itu Sistem Operasi MacOS?", "id": "Sistem Operasi Komputer Apple." },
{ "en": "Apa Itu Sistem Operasi Linux?", "id": "Sistem Operasi Open Source Gratis." },
{ "en": "Apa Itu Sistem Operasi ChromeOS?", "id": "Sistem Operasi Google Berbasis Cloud." },
{ "en": "Apa Itu GUI (Graphical User Interface)?", "id": "Antarmuka Pengguna Berbasis Grafis Visual." },
{ "en": "Apa Itu CLI (Command-Line Interface)?", "id": "Antarmuka Pengguna Berbasis Teks Perintah." },
{ "en": "Apa Itu Desktop (GUI)?", "id": "Layar Kerja Utama GUI." },
{ "en": "Apa Itu Ikon (Icon)?", "id": "Gambar Kecil Representasi File Program." },
{ "en": "Apa Itu Kursor (Cursor)?", "id": "Penunjuk Mouse Pada Layar." },
{ "en": "Apa Itu Taskbar (Windows)?", "id": "Bilah Tugas Bawah Layar Windows." },
{ "en": "Apa Itu Dock (MacOS)?", "id": "Bilah Pintasan Aplikasi MacOS." },
{ "en": "Apa Itu Start Menu (Windows)?", "id": "Menu Utama Akses Program Windows." },
{ "en": "Apa Itu File Explorer (Windows)?", "id": "Manajer File Bawaan Windows." },
{ "en": "Apa Itu Finder (MacOS)?", "id": "Manajer File Bawaan MacOS." },
{ "en": "Apa Itu Recycle Bin (Windows)?", "id": "Tempat Sampah File Terhapus Windows." },
{ "en": "Apa Itu Trash (MacOS)?", "id": "Tempat Sampah File Terhapus MacOS." },
{ "en": "Apa Itu Shortcut (Pintasan)?", "id": "Tautan Cepat File Program." },
{ "en": "Apa Itu Wallpaper?", "id": "Gambar Latar Belakang Desktop." },
{ "en": "Apa Itu Screen Saver?", "id": "Gambar Gerak Saat Komputer Diam." },
{ "en": "Apa Itu Widget (Gadget)?", "id": "Aplikasi Kecil Tampilan Informasi." },
{ "en": "Apa Itu Control Panel (Windows)?", "id": "Pusat Pengaturan Konfigurasi Windows." },
{ "en": "Apa Itu System Settings?", "id": "Pengaturan Sistem Operasi Modern." },
{ "en": "Apa Itu Driver Perangkat?", "id": "Software Penghubung Hardware Sistem Operasi." },
{ "en": "Apa Itu Windows Update?", "id": "Layanan Pembaruan Sistem Windows." },
{ "en": "Apa Itu Registry (Windows)?", "id": "Database Pengaturan Konfigurasi Windows." },
{ "en": "Apa Itu Software Suite?", "id": "Kumpulan Aplikasi Terkait (Office)." },
{ "en": "Apa Itu Microsoft Office?", "id": "Paket Aplikasi Produktivitas Microsoft." },
{ "en": "Apa Itu Word Processor?", "id": "Perangkat Lunak Pengolah Kata." },
{ "en": "Apa Itu Spreadsheet?", "id": "Perangkat Lunak Pengolah Angka Lembar." },
{ "en": "Apa Itu Presentation Software?", "id": "Perangkat Lunak Pembuat Presentasi." },
{ "en": "Apa Itu PDF (Portable Document Format)?", "id": "Format File Dokumen Portabel." },
{ "en": "Apa Itu PDF Reader?", "id": "Perangkat Lunak Pembaca File PDF." },
{ "en": "Apa Itu Image Editor?", "id": "Perangkat Lunak Penyunting Gambar." },
{ "en": "Apa Itu Video Editor?", "id": "Perangkat Lunak Penyunting Video." },
{ "en": "Apa Itu Audio Editor?", "id": "Perangkat Lunak Penyunting Audio." },
{ "en": "Apa Itu Media Player?", "id": "Perangkat Lunak Pemutar Audio Video." },
{ "en": "Apa Itu Zip (Kompresi)?", "id": "Format Kompresi File Populer." },
{ "en": "Apa Itu Unzip (Dekompresi)?", "id": "Proses Mengekstrak File Kompresi." },
{ "en": "Apa Itu Software Anti-Malware?", "id": "Perangkat Lunak Anti Perangkat Berbahaya." },
{ "en": "Apa Itu VPN (Virtual Private Network)?", "id": "Jaringan Pribadi Virtual Internet Aman." },
{ "en": "Apa Itu Browser Cache?", "id": "Penyimpanan Data Situs Web Browser." },
{ "en": "Apa Itu Incognito Mode (Private Browsing)?", "id": "Mode Penjelajahan Pribadi Browser." },
{ "en": "Apa Itu Bookmark (Browser)?", "id": "Penyimpan Tautan Situs Web Favorit." },
{ "en": "Apa Itu Browser History?", "id": "Catatan Riwayat Situs Web Dikunjungi." },
{ "en": "Apa Itu Browser Extension (Add-on)?", "id": "Program Tambahan Fungsionalitas Browser." },
{ "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Tertanam Perangkat Keras." },
{ "en": "Apa Itu Driver Perangkat?", "id": "Software Penghubung Hardware Sistem Operasi." },
{ "en": "Apa Itu Booting?", "id": "Proses Awal Menghidupkan Komputer." },
{ "en": "Apa Itu Cold Boot?", "id": "Booting Komputer Dari Kondisi Mati." },
{ "en": "Apa Itu Warm Boot (Reboot)?", "id": "Memulai Ulang Komputer Saat Menyala." },
{ "en": "Apa Itu Safe Mode?", "id": "Mode Boot Diagnostik Masalah Sistem." },
{ "en": "Apa Itu Perintah 'dir' (CMD)?", "id": "Menampilkan Daftar File Direktori Windows." },
{ "en": "Apa Itu Perintah 'ls' (Linux)?", "id": "Menampilkan Daftar File Direktori Linux." },
{ "en": "Apa Itu Perintah 'cd' (CLI)?", "id": "Perintah Berpindah Antar Direktori." },
{ "en": "Apa Itu Perintah 'mkdir' (CLI)?", "id": "Perintah Membuat Direktori Baru." },
{ "en": "Apa Itu Perintah 'rmdir' (CLI)?", "id": "Perintah Menghapus Direktori Kosong." },
{ "en": "Apa Itu Perintah 'del' (CMD)?", "id": "Perintah Menghapus File Windows." },
{ "en": "Apa Itu Perintah 'rm' (Linux)?", "id": "Perintah Menghapus File Direktori Linux." },
{ "en": "Apa Itu Perintah 'copy' (CMD)?", "id": "Perintah Menyalin File Windows." },
{ "en": "Apa Itu Perintah 'cp' (Linux)?", "id": "Perintah Menyalin File Linux." },
{ "en": "Apa Itu Perintah 'move' (CMD)?", "id": "Perintah Memindahkan File Windows." },
{ "en": "Apa Itu Perintah 'mv' (Linux)?", "id": "Perintah Memindahkan Mengganti Nama Linux." },
{ "en": "Apa Itu Perintah 'rename' (CMD)?", "id": "Perintah Mengganti Nama File Windows." },
{ "en": "Apa Itu Perintah 'cls' (CMD)?", "id": "Membersihkan Layar Command Prompt." },
{ "en": "Apa Itu Perintah 'clear' (Linux)?", "id": "Membersihkan Layar Terminal Linux." },
{ "en": "Apa Itu Perintah 'ipconfig' (CMD)?", "id": "Menampilkan Konfigurasi Jaringan Windows." },
{ "en": "Apa Itu Perintah 'ifconfig' (Linux)?", "id": "Menampilkan Konfigurasi Jaringan Linux." },
{ "en": "Apa Itu Perintah 'ping' (CLI)?", "id": "Menguji Konektivitas Jaringan Host." },
{ "en": "Apa Itu Perintah 'tracert' (CMD)?", "id": "Melacak Rute Paket Jaringan Windows." },
{ "en": "Apa Itu Perintah 'traceroute' (Linux)?", "id": "Melacak Rute Paket Jaringan Linux." },
{ "en": "Apa Itu Perintah 'netstat' (CLI)?", "id": "Menampilkan Statistik Koneksi Jaringan." },
{ "en": "Apa Itu Perintah 'nslookup' (CLI)?", "id": "Mencari Informasi Server DNS." },
{ "en": "Apa Itu Perintah 'tasklist' (CMD)?", "id": "Menampilkan Daftar Proses Berjalan Windows." },
{ "en": "Apa Itu Perintah 'ps' (Linux)?", "id": "Menampilkan Daftar Proses Berjalan Linux." },
{ "en": "Apa Itu Perintah 'taskkill' (CMD)?", "id": "Menghentikan Proses Berjalan Windows." },
{ "en": "Apa Itu Perintah 'kill' (Linux)?", "id": "Menghentikan Proses Berjalan Linux." },
{ "en": "Apa Itu Perintah 'systeminfo' (CMD)?", "id": "Menampilkan Informasi Sistem Windows." },
{ "en": "Apa Itu Perintah 'uname' (Linux)?", "id": "Menampilkan Informasi Sistem Linux." },
{ "en": "Apa Itu Perintah 'help' (CMD)?", "id": "Menampilkan Bantuan Perintah CMD." },
{ "en": "Apa Itu Perintah 'man' (Linux)?", "id": "Menampilkan Manual Bantuan Perintah Linux." },
{ "en": "Apa Itu Remote Desktop Protocol (RDP)?", "id": "Protokol Akses Desktop Jarak Jauh Windows." },
{ "en": "Apa Itu Secure Shell (SSH)?", "id": "Protokol Akses Jarak Jauh Aman." },
{ "en": "Apa Itu Telnet?", "id": "Protokol Akses Jarak Jauh Tidak Aman." },
{ "en": "Apa Itu Port 3389?", "id": "Port Standar Layanan Remote Desktop (RDP)." },
{ "en": "Apa Itu Port 22?", "id": "Port Standar Layanan Secure Shell (SSH)." },
{ "en": "Apa Itu Port 23?", "id": "Port Standar Layanan Telnet." },
{ "en": "Apa Itu Digital Signature?", "id": "Tanda Tangan Elektronik Otentikasi Digital." },
{ "en": "Apa Itu Sertifikat Digital?", "id": "File Digital Mengikat Kunci Publik." },
{ "en": "Apa Itu Certificate Authority (CA)?", "id": "Otoritas Penerbit Sertifikat Digital." },
{ "en": "Apa Itu HTTPS (Hypertext Transfer Protocol Secure)?", "id": "Versi Aman HTTP Menggunakan SSL/TLS." },
{ "en": "Apa Itu SSL (Secure Sockets Layer)?", "id": "Protokol Keamanan Web Terdahulu." },
{ "en": "Apa Itu TLS (Transport Layer Security)?", "id": "Protokol Keamanan Web Pengganti SSL." },
{ "en": "Apa Itu VPN (Virtual Private Network)?", "id": "Membuat Koneksi Jaringan Aman Internet." },
{ "en": "Apa Itu Tunneling (VPN)?", "id": "Membungkus Paket Data Jaringan Lain." },
{ "en": "Apa Itu Firewall?", "id": "Sistem Keamanan Penyaring Lalu Lintas." },
{ "en": "Apa Itu Intrusion Detection System (IDS)?", "id": "Sistem Mendeteksi Aktivitas Serangan Jaringan." },
{ "en": "Apa Itu Intrusion Prevention System (IPS)?", "id": "Sistem Mencegah Aktivitas Serangan Jaringan." },
{ "en": "Apa Itu Honeypot?", "id": "Sistem Jebakan Memancing Penyerang Siber." },
{ "en": "Apa Itu Demilitarized Zone (DMZ)?", "id": "Zona Jaringan Terisolasi Keamanan Server." },
{ "en": "Apa Itu Malware?", "id": "Perangkat Lunak Berbahaya Merusak Sistem." },
{ "en": "Apa Itu Virus?", "id": "Malware Menempel File, Menggandakan Diri." },
{ "en": "Apa Itu Worm (Cacing)?", "id": "Malware Menyebar Otomatis Jaringan." },
{ "en": "Apa Itu Trojan?", "id": "Malware Menyamar Program Legal Sah." },
{ "en": "Apa Itu Ransomware?", "id": "Malware Mengenkripsi Data, Minta Tebusan." },
{ "en": "Apa Itu Spyware?", "id": "Malware Memata-matai Aktivitas Pengguna." },
{ "en": "Apa Itu Adware?", "id": "Malware Menampilkan Iklan Tidak Diinginkan." },
{ "en": "Apa Itu Keylogger?", "id": "Malware Merekam Setiap Tombol Ditekan." },
{ "en": "Apa Itu Rootkit?", "id": "Malware Bersembunyi Akses Level Root." },
{ "en": "Apa Itu Phishing?", "id": "Penipuan Online Mencuri Informasi Sensitif." },
{ "en": "Apa Itu Spear Phishing?", "id": "Phishing Tertarget Individu Organisasi." },
{ "en": "Apa Itu Whaling (Phishing)?", "id": "Phishing Tertarget Eksekutif Petinggi." },
{ "en": "Apa Itu Vishing?", "id": "Phishing Menggunakan Panggilan Suara (Telepon)." },
{ "en": "Apa Itu Smishing?", "id": "Phishing Menggunakan Pesan Teks (SMS)." },
{ "en": "Apa Itu Social Engineering?", "id": "Manipulasi Psikologis Mendapatkan Informasi." },
{ "en": "Apa Itu Denial of Service (DoS)?", "id": "Serangan Membuat Layanan Tidak Tersedia." },
{ "en": "Apa Itu Distributed Denial of Service (DDoS)?", "id": "Serangan DoS Dari Banyak Sumber." },
{ "en": "Apa Itu Botnet?", "id": "Jaringan Komputer Terinfeksi (Zombie)." },
{ "en": "Apa Itu Man-in-the-Middle (MITM) Attack?", "id": "Serangan Mencegat Komunikasi Dua Pihak." },
{ "en": "Apa Itu SQL Injection?", "id": "Serangan Memasukkan Kueri SQL Jahat." },
{ "en": "Apa Itu Cross-Site Scripting (XSS)?", "id": "Serangan Memasukkan Skrip Jahat Website." },
{ "en": "Apa Itu Zero-Day Exploit?", "id": "Serangan Memanfaatkan Celah Belum Diketahui." },
{ "en": "Apa Itu Brute Force Attack?", "id": "Serangan Mencoba Semua Kombinasi Password." },
{ "en": "Apa Itu Dictionary Attack?", "id": "Serangan Brute Force Menggunakan Kamus." },
{ "en": "Apa Itu Rainbow Table Attack?", "id": "Serangan Menebak Password Hash." },
{ "en": "Apa Itu Otentikasi?", "id": "Proses Verifikasi Identitas Pengguna." },
{ "en": "Apa Itu Otorisasi?", "id": "Proses Pemberian Hak Akses." },
{ "en": "Apa Itu Akuntansi (AAA)?", "id": "Authentication, Authorization, Accounting." },
{ "en": "Apa Itu Multi-Factor Authentication (MFA)?", "id": "Otentikasi Menggunakan Beberapa Faktor." },
{ "en": "Apa Itu Two-Factor Authentication (2FA)?", "id": "Otentikasi Menggunakan Dua Faktor Verifikasi." },
{ "en": "Contoh Faktor Otentikasi?", "id": "Password, Sidik Jari, Token." },
{ "en": "Apa Itu Biometrik?", "id": "Otentikasi Menggunakan Ciri Fisik." },
{ "en": "Apa Itu CAPTCHA (Completely Automated Public Turing test to tell Computers and Humans Apart)?", "id": "Tes Membedakan Manusia Komputer." },
{ "en": "Apa Itu Keamanan Fisik (IT)?", "id": "Perlindungan Fisik Aset Perangkat Keras." },
{ "en": "Contoh Keamanan Fisik?", "id": "Kunci Pintu, CCTV, Alarm." },
{ "en": "Apa Itu Dumpster Diving?", "id": "Mencari Informasi Berharga Sampah." },
{ "en": "Apa Itu Shoulder Surfing?", "id": "Mengintip Informasi Rahasia Pengguna." },
{ "en": "Apa Itu Access Control?", "id": "Kontrol Pembatasan Akses Sumber Daya." },
{ "en": "Apa Itu Role-Based Access Control (RBAC)?", "id": "Kontrol Akses Berdasarkan Peran Pengguna." },
{ "en": "Apa Itu Access Control List (ACL)?", "id": "Daftar Izin Akses Sumber Daya." },
{ "en": "Apa Itu Prinsip Least Privilege?", "id": "Berikan Hak Akses Minimal Diperlukan." },
{ "en": "Apa Itu Security Patch?", "id": "Pembaruan Perangkat Lunak Perbaikan Keamanan." },
{ "en": "Apa Itu Vulnerability Assessment?", "id": "Penilaian Pencarian Celah Keamanan." },
{ "en": "Apa Itu Penetration Testing?", "id": "Simulasi Serangan Sah Uji Keamanan." },
{ "en": "Apa Itu HCI (Human-Computer Interaction)?", "id": "Studi Interaksi Manusia Komputer." },
{ "en": "Apa Itu Affordance (HCI)?", "id": "Sifat Objek Menandakan Kegunaan." },
{ "en": "Apa Itu Feedback (HCI)?", "id": "Respon Sistem Terhadap Aksi Pengguna." },
{ "en": "Apa Itu Mental Model (HCI)?", "id": "Pemahaman Pengguna Cara Kerja Sistem." },
{ "en": "Apa Itu Usability Heuristics?", "id": "Panduan Prinsip Desain Antarmuka." },
{ "en": "Apa Itu Fitts's Law?", "id": "Model Waktu Tunjuk Target." },
{ "en": "Apa Itu Sistem Bilangan Oktal?", "id": "Sistem Angka Berbasis Delapan." },
{ "en": "Apa Itu EBCDIC (Extended Binary Coded Decimal Interchange Code)?", "id": "Standar Pengkodean Karakter IBM Lama." },
{ "en": "Apa Itu Floating Point Number?", "id": "Representasi Angka Desimal Pecahan." },
{ "en": "Apa Itu Single Precision (Float)?", "id": "Angka Floating Point 32-bit." },
{ "en": "Apa Itu Double Precision (Double)?", "id": "Angka Floating Point 64-bit." },
{ "en": "Apa Itu Format PNG (Portable Network Graphics)?", "id": "Format Gambar Kompresi Lossless." },
{ "en": "Apa Itu Format GIF (Graphics Interchange Format)?", "id": "Format Gambar Mendukung Animasi Sederhana." },
{ "en": "Apa Itu Format JPEG (Joint Photographic Experts Group)?", "id": "Format Gambar Kompresi Lossy Umum." },
{ "en": "Apa Itu Format TIFF (Tagged Image File Format)?", "id": "Format Gambar Kualitas Tinggi Fleksibel." },
{ "en": "Apa Itu Format BMP (Bitmap)?", "id": "Format Gambar Raster Windows Sederhana." },
{ "en": "Apa Itu Format WAV (Waveform Audio File Format)?", "id": "Format Standar Audio Tidak Terkompresi." },
{ "en": "Apa Itu Format FLAC (Free Lossless Audio Codec)?", "id": "Format Kompresi Audio Lossless." },
{ "en": "Apa Itu Format MP4 (MPEG-4 Part 14)?", "id": "Format Kontainer Multimedia Populer." },
{ "en": "Apa Itu Format AVI (Audio Video Interleave)?", "id": "Format Kontainer Multimedia Lama Microsoft." },
{ "en": "Apa Itu Format MKV (Matroska Video)?", "id": "Format Kontainer Fleksibel Open Source." },
{ "en": "Apa Itu Format MOV (QuickTime Movie)?", "id": "Format Kontainer Video Milik Apple." },
{ "en": "Apa Itu Etika Digital?", "id": "Panduan Moral Perilaku Teknologi Digital." },
{ "en": "Apa Itu Privasi Digital?", "id": "Hak Privasi Data Informasi Online." },
{ "en": "Apa Itu Hak Cipta Digital?", "id": "Hak Legal Atas Karya Digital." },
{ "en": "Apa Itu Lisensi Creative Commons?", "id": "Lisensi Publik Berbagi Karya Kreatif." },
{ "en": "Apa Itu Cybercrime?", "id": "Tindakan Kriminal Menggunakan Komputer Jaringan." },
{ "en": "Apa Itu Pencurian Identitas?", "id": "Pencurian Penggunaan Data Pribadi Ilegal." },
{ "en": "Apa Itu UU ITE (Informasi dan Transaksi Elektronik)?", "id": "Regulasi Hukum TI Indonesia." },
{ "en": "Langkah Awal Troubleshooting?", "id": "Identifikasi Gejala Masalah Spesifik." },
{ "en": "Mengapa Perlu Cek Kabel?", "id": "Memastikan Koneksi Perangkat Fisik Benar." },
{ "en": "Mengapa Restart Perangkat?", "id": "Mengatasi Masalah Perangkat Lunak Sementara." },
{ "en": "Apa Itu Metode Trial And Error?", "id": "Metodologi Coba-Coba Solusi Masalah." },
{ "en": "Mengapa Update Software Penting?", "id": "Mendapat Perbaikan Bug Fitur Keamanan." },
{ "en": "Apa Itu Data Kualitatif?", "id": "Data Deskriptif Berbentuk Teks Narasi." },
{ "en": "Apa Itu Data Kuantitatif?", "id": "Data Berbentuk Angka Numerik Terukur." },
{ "en": "Apa Itu Mean (Rata-Rata)?", "id": "Jumlah Total Nilai Dibagi Banyak Data." },
{ "en": "Apa Itu Median (Nilai Tengah)?", "id": "Nilai Data Tengah Setelah Diurutkan." },
{ "en": "Apa Itu Modus (Mode)?", "id": "Nilai Data Paling Sering Muncul." },
{ "en": "Apa Itu IT Strategy?", "id": "Rencana Penggunaan TI Capai Tujuan Bisnis." },
{ "en": "Apa Itu Return on Investment (ROI)?", "id": "Ukuran Evaluasi Efisiensi Investasi." },
{ "en": "Apa Itu Total Cost of Ownership (TCO)?", "id": "Perkiraan Total Biaya Aset TI." },
{ "en": "Apa Itu Outsourcing TI?", "id": "Menggunakan Jasa Pihak Ketiga Eksternal." },
{ "en": "Apa Itu Offshoring TI?", "id": "Outsourcing TI Ke Negara Lain." },
{ "en": "Apa Itu Business Process Management (BPM)?", "id": "Manajemen Peningkatan Proses Operasi Bisnis." },
{ "en": "Apa Itu E-Business?", "id": "Aktivitas Bisnis Menggunakan Internet." },
{ "en": "Apa Itu B2B (Business-to-Business)?", "id": "Model Transaksi Bisnis Antar Perusahaan." },
{ "en": "Apa Itu B2C (Business-to-Consumer)?", "id": "Model Transaksi Bisnis Ke Konsumen." },
{ "en": "Apa Itu C2C (Consumer-to-Consumer)?", "id": "Model Transaksi Bisnis Antar Konsumen." },
{ "en": "Apa Itu Komputasi Paralel?", "id": "Pemrosesan Banyak Tugas Secara Bersamaan." },
{ "en": "Apa Itu Komputasi Terdistribusi?", "id": "Pemrosesan Komputer Tersebar Jaringan." },
{ "en": "Apa Itu Grid Computing?", "id": "Gabungan Komputer Terdistribusi Sumber Daya." },
{ "en": "Apa Itu Superkomputer?", "id": "Komputer Performa Sangat Tinggi Cepat." },
{ "en": "Apa Itu Mainframe?", "id": "Komputer Besar Pemrosesan Data Skala Besar." },
{ "en": "Apa Itu Minicomputer?", "id": "Komputer Skala Menengah (Terminologi Lama)." },
{ "en": "Apa Itu Microcomputer?", "id": "Komputer Pribadi (PC) Mikroprosesor." },
{ "en": "Apa Itu Workstation?", "id": "Komputer Desktop Kinerja Tinggi Profesional." },
{ "en": "Apa Itu Thin Client?", "id": "Komputer Klien Minimal Bergantung Server." },
{ "en": "Apa Itu Fat Client?", "id": "Komputer Klien Pemrosesan Mandiri Lokal." },
{ "en": "Apa Itu Smart Device?", "id": "Perangkat Elektronik Konektivitas Internet." },
{ "en": "Apa Itu Wearable Technology?", "id": "Teknologi Perangkat Komputer Yang Dikenakan." },
{ "en": "Apa Itu Home Automation?", "id": "Otomatisasi Kontrol Perangkat Rumah Cerdas." },
{ "en": "Apa Itu Smart City?", "id": "Kota Menggunakan Teknologi Informasi Cerdas." },
{ "en": "Apa Itu Defense in Depth?", "id": "Strategi Keamanan Perlindungan Multi Lapis." },
{ "en": "Apa Itu Hardening (Sistem)?", "id": "Proses Mengurangi Celah Keamanan Sistem." },
{ "en": "Apa Itu Sandboxing?", "id": "Menjalankan Program Di Lingkungan Terisolasi." },
{ "en": "Apa Itu Security Baseline?", "id": "Standar Minimum Konfigurasi Keamanan." },
{ "en": "Apa Itu Air Gap (Keamanan)?", "id": "Isolasi Fisik Jaringan Dari Internet." },
{ "en": "Apa Itu Chain of Custody?", "id": "Dokumentasi Kronologis Penanganan Bukti." },
{ "en": "Apa Itu Forensik Digital?", "id": "Ilmu Investigasi Pemulihan Bukti Digital." },
{ "en": "Apa Itu Non-Repudiation?", "id": "Jaminan Pihak Tidak Bisa Menyangkal Aksi." },
{ "en": "Apa Itu Data Masking?", "id": "Proses Menyembunyikan Data Sensitif Asli." },
{ "en": "Apa Itu Data Loss Prevention (DLP)?", "id": "Strategi Mencegah Kebocoran Data Sensitif." },
{ "en": "Apa Itu Business Email Compromise (BEC)?", "id": "Serangan Penipuan Target Email Bisnis." },
{ "en": "Apa Itu Tailgating (Keamanan Fisik)?", "id": "Masuk Area Aman Tanpa Otorisasi." },
{ "en": "Apa Itu Port 139 (NetBIOS)?", "id": "Port Layanan Nama NetBIOS Windows." },
{ "en": "Apa Itu Port 445 (SMB)?", "id": "Port Protokol Berbagi File SMB." },
{ "en": "Apa Itu Port 1521 (Oracle)?", "id": "Port Default Listener Database Oracle." },
{ "en": "Apa Itu Port 27017 (MongoDB)?", "id": "Port Default Layanan Database MongoDB." },
{ "en": "Apa Itu Loopback Address?", "id": "Alamat IP Menunjuk Ke Diri Sendiri." },
{ "en": "Apa Itu APIPA (Automatic Private IP Addressing)?", "id": "Alamat IP Otomatis Gagal DHCP." },
{ "en": "Apa Rentang Alamat APIPA?", "id": "169.254.0.1 Hingga 169.254.255.254." },
{ "en": "Apa Itu Network Address?", "id": "Alamat IP Pertama Identifikasi Jaringan." },
{ "en": "Apa Itu Broadcast Address?", "id": "Alamat IP Terakhir Kirim Semua Host." },
{ "en": "Apa Itu CIDR (Classless Inter-Domain Routing)?", "id": "Metode Alokasi IP Address Fleksibel." },
{ "en": "Apa Itu Notasi CIDR?", "id": "Alamat IP Dengan Prefix Length." },
{ "en": "Apa Itu Routing Table?", "id": "Tabel Data Router Penentu Jalur." },
{ "en": "Apa Itu Static Routing?", "id": "Penentuan Rute Jaringan Secara Manual." },
{ "en": "Apa Itu Dynamic Routing?", "id": "Penentuan Rute Jaringan Otomatis Protokol." },
{ "en": "Apa Itu Routing Protocol?", "id": "Protokol Komunikasi Antar Router Dinamis." },
{ "en": "Apa Itu Default Route?", "id": "Rute Jaringan Tujuan Tidak Diketahui." },
{ "en": "Apa Itu PCH (Platform Controller Hub)?", "id": "Chipset Modern Terintegrasi Motherboard." },
{ "en": "Apa Itu TPM (Trusted Platform Module)?", "id": "Chip Keamanan Kriptografi Perangkat Keras." },
{ "en": "Apa Itu Secure Boot?", "id": "Fitur UEFI Verifikasi Keaslian Bootloader." },
{ "en": "Apa Itu Firmware Update?", "id": "Proses Memperbarui Perangkat Lunak Tertanam." },
{ "en": "Apa Itu Antarmuka Serial?", "id": "Komunikasi Data Satu Bit Sekaligus." },
{ "en": "Apa Itu Antarmuka Paralel?", "id": "Komunikasi Data Beberapa Bit Bersamaan." },
{ "en": "Apa Itu Command 'chkdsk' (CMD)?", "id": "Memeriksa Integritas File System Disk." },
{ "en": "Apa Itu Command 'format' (CMD)?", "id": "Mempersiapkan Drive Dengan File System." },
{ "en": "Apa Itu File System FAT32?", "id": "File System Lama, Kompatibilitas Luas." },
{ "en": "Apa Itu File System exFAT?", "id": "File System Modern, Optimal Flash Drive." },
{ "en": "Apa Itu File System NTFS?", "id": "File System Standar Modern Windows." },
{ "en": "Apa Itu File System APFS?", "id": "File System Standar Modern Apple." },
{ "en": "Apa Itu File System HFS+?", "id": "File System Standar Lama Apple." },
{ "en": "Apa Itu File System ext4?", "id": "File System Standar Umum Linux." },
{ "en": "Apa Itu Root Directory?", "id": "Direktori Paling Atas Pohon File." },
{ "en": "Apa Itu Parent Directory?", "id": "Direktori Satu Level Di Atas." },
{ "en": "Apa Itu Current Directory?", "id": "Direktori Tempat Pengguna Bekerja." },
{ "en": "Apa Itu Wildcard Asterisk (*)?", "id": "Mewakili Nol Atau Banyak Karakter." },
{ "en": "Apa Itu Wildcard Question Mark (?)?", "id": "Mewakili Tepat Satu Karakter." },
{ "en": "Apa Itu Command 'exit' (CLI)?", "id": "Keluar Dari Sesi Terminal Saat Ini." },
{ "en": "Apa Itu Command 'hostname' (CLI)?", "id": "Menampilkan Nama Host Sistem Komputer." },
{ "en": "Apa Itu Perintah 'date' (CLI)?", "id": "Menampilkan Mengatur Tanggal Waktu Sistem." },
{ "en": "Apa Itu Perintah 'time' (CLI)?", "id": "Menampilkan Mengatur Waktu Sistem." },
{ "en": "Apa Itu Perintah 'whoami' (CLI)?", "id": "Menampilkan Nama Pengguna Aktif." },
{ "en": "Apa Itu Perintah 'id' (Linux)?", "id": "Menampilkan Informasi ID Pengguna Grup." },
{ "en": "Apa Itu Perintah 'df' (Linux)?", "id": "Menampilkan Penggunaan Ruang Disk." },
{ "en": "Apa Itu Perintah 'du' (Linux)?", "id": "Menampilkan Penggunaan Ruang File." },
{ "en": "Apa Itu Perintah 'top' (Linux)?", "id": "Monitor Proses Sistem Real-time." },
{ "en": "Apa Itu Perintah 'htop' (Linux)?", "id": "Monitor Proses Interaktif Versi Baru." },
{ "en": "Apa Itu Perintah 'free' (Linux)?", "id": "Menampilkan Statistik Penggunaan Memori RAM." },
{ "en": "Apa Itu Perintah 'wget' (Linux)?", "id": "Alat Mengunduh File Dari Web." },
{ "en": "Apa Itu Perintah 'curl' (CLI)?", "id": "Alat Transfer Data Jaringan." },
{ "en": "Apa Itu Perintah 'grep' (Linux)?", "id": "Mencari Pola Teks Dalam File." },
{ "en": "Apa Itu Perintah 'find' (Linux)?", "id": "Mencari File Direktori Sistem." },
{ "en": "Apa Itu Perintah 'tar' (Linux)?", "id": "Membuat Mengestrak Arsip File TAR." },
{ "en": "Apa Itu Perintah 'gzip' (Linux)?", "id": "Alat Kompresi File Gzip." },
{ "en": "Apa Itu Perintah 'gunzip' (Linux)?", "id": "Alat Dekompresi File Gzip." },
{ "en": "Apa Itu Perintah 'zip' (Linux)?", "id": "Membuat Arsip Kompresi Format ZIP." },
{ "en": "Apa Itu Perintah 'unzip' (Linux)?", "id": "Mengekstrak Arsip Kompresi Format ZIP." },
{ "en": "Apa Itu Perintah 'ssh' (CLI)?", "id": "Koneksi Aman Jarak Jauh (Remote)." },
{ "en": "Apa Itu Perintah 'scp' (Linux)?", "id": "Menyalin File Aman Antar Host." },
{ "en": "Apa Itu Perintah 'rsync' (Linux)?", "id": "Sinkronisasi File Direktori Jarak Jauh." },
{ "en": "Apa Itu Perintah 'chmod' (Linux)?", "id": "Mengubah Hak Izin Akses File." },
{ "en": "Apa Itu Perintah 'chown' (Linux)?", "id": "Mengubah Kepemilikan File Pengguna Grup." },
{ "en": "Apa Itu Perintah 'sudo' (Linux)?", "id": "Menjalankan Perintah Dengan Hak Root." },
{ "en": "Apa Itu Perintah 'su' (Linux)?", "id": "Berganti Identitas Pengguna Lain (Switch User)." },
{ "en": "Apa Itu Perintah 'passwd' (Linux)?", "id": "Mengubah Kata Sandi Akun Pengguna." },
{ "en": "Apa Itu Perintah 'adduser' (Linux)?", "id": "Menambah Pengguna Baru Sistem." },
{ "en": "Apa Itu Perintah 'deluser' (Linux)?", "id": "Menghapus Pengguna Dari Sistem." },
{ "en": "Apa Itu Perintah 'addgroup' (Linux)?", "id": "Menambah Grup Baru Sistem." },
{ "en": "Apa Itu Perintah 'delgroup' (Linux)?", "id": "Menghapus Grup Dari Sistem." },
{ "en": "Apa Itu Perintah 'apt' (Linux)?", "id": "Manajer Paket Debian Ubuntu." },
{ "en": "Apa Itu Perintah 'yum' (Linux)?", "id": "Manajer Paket RHEL CentOS Lama." },
{ "en": "Apa Itu Perintah 'dnf' (Linux)?", "id": "Manajer Paket RHEL Fedora Modern." },
{ "en": "Apa Itu Perintah 'pacman' (Linux)?", "id": "Manajer Paket Arch Linux." },
{ "en": "Apa Itu Perintah 'systemctl' (Linux)?", "id": "Mengontrol Layanan Manajer Sistem Systemd." },
{ "en": "Apa Itu Perintah 'journalctl' (Linux)?", "id": "Melihat Log Dari Jurnal Systemd." },
{ "en": "Apa Itu Perintah 'reboot' (CLI)?", "id": "Memulai Ulang Sistem Komputer." },
{ "en": "Apa Itu Perintah 'shutdown' (CLI)?", "id": "Mematikan Sistem Komputer." },
{ "en": "Apa Itu ITIL (Information Technology Infrastructure Library)?", "id": "Kerangka Kerja Manajemen Layanan TI." },
{ "en": "Apa Itu Insiden (ITIL)?", "id": "Gangguan Layanan TI Tidak Terencana." },
{ "en": "Apa Itu Masalah (ITIL)?", "id": "Akar Penyebab Satu Insiden Lebih." },
{ "en": "Apa Itu Perubahan (ITIL)?", "id": "Modifikasi Layanan TI Terencana." },
{ "en": "Apa Itu Service Desk?", "id": "Titik Kontak Tunggal Layanan TI." },
{ "en": "Apa Itu SLA (Service Level Agreement)?", "id": "Perjanjian Kontrak Tingkat Layanan." },
{ "en": "Apa Itu OLA (Operational Level Agreement)?", "id": "Perjanjian Operasional Internal Pendukung SLA." },
{ "en": "Apa Itu CMDB (Configuration Management Database)?", "id": "Database Aset Konfigurasi TI." },
{ "en": "Apa Itu Penomoran Biner?", "id": "Sistem Bilangan Berbasis Dua (0, 1)." },
{ "en": "Apa Itu Penomoran Heksadesimal?", "id": "Sistem Bilangan Berbasis Enam Belas." },
{ "en": "Apa Itu Penomoran Oktal?", "id": "Sistem Bilangan Berbasis Delapan." },
{ "en": "Apa Itu Konversi Biner Ke Desimal?", "id": "Mengubah Basis Dua Ke Sepuluh." },
{ "en": "Apa Itu Konversi Desimal Ke Biner?", "id": "Mengubah Basis Sepuluh Ke Dua." },
{ "en": "Apa Itu Gerbang Logika AND?", "id": "Output 1 Jika Semua Input 1." },
{ "en": "Apa Itu Gerbang Logika OR?", "id": "Output 1 Jika Ada Input 1." },
{ "en": "Apa Itu Gerbang Logika NOT?", "id": "Output Kebalikan Nilai Input Tunggal." },
{ "en": "Apa Itu Gerbang Logika XOR?", "id": "Output 1 Jika Input Berbeda." },
{ "en": "Apa Itu Gerbang Logika NAND?", "id": "Kebalikan Output Gerbang AND." },
{ "en": "Apa Itu Gerbang Logika NOR?", "id": "Kebalikan Output Gerbang OR." },
{ "en": "Apa Itu Gerbang Logika XNOR?", "id": "Kebalikan Output Gerbang XOR." },
{ "en": "Apa Itu Tabel Kebenaran?", "id": "Tabel Menampilkan Output Logika." },
{ "en": "Apa Itu Aljabar Boolean?", "id": "Aljabar Logika Menggunakan True False." },
{ "en": "Apa Itu Flip-Flop (Elektronika)?", "id": "Sirkuit Penyimpan Satu Bit Memori." },
{ "en": "Apa Itu Register (Digital)?", "id": "Kumpulan Flip-Flop Penyimpan Data." },
{ "en": "Apa Itu Counter (Digital)?", "id": "Sirkuit Pencacah Urutan Status." },
{ "en": "Apa Itu Multiplexer (MUX)?", "id": "Memilih Satu Input Banyak Jalur." },
{ "en": "Apa Itu Demultiplexer (DEMUX)?", "id": "Meneruskan Satu Input Banyak Output." },
{ "en": "Apa Itu Encoder (Digital)?", "id": "Mengubah Input Aktif Menjadi Kode Biner." },
{ "en": "Apa Itu Decoder (Digital)?", "id": "Mengubah Kode Biner Menjadi Output Aktif." },
{ "en": "Apa Itu Half Adder?", "id": "Sirkuit Penjumlah Dua Bit Tunggal." },
{ "en": "Apa Itu Full Adder?", "id": "Sirkuit Penjumlah Tiga Bit (Carry)." },
{ "en": "Apa Itu Sirkuit Terpadu (IC)?", "id": "Chip Kumpulan Komponen Elektronik." },
{ "en": "Apa Itu VLSI (Very Large Scale Integration)?", "id": "Integrasi Sangat Besar Transistor Chip." },
{ "en": "Apa Itu ETL (Extract, Transform, Load)?", "id": "Proses Integrasi Data Warehouse." },
{ "en": "Apa Itu Data Cleansing?", "id": "Proses Membersihkan Data Kotor." },
{ "en": "Apa Itu Data Normalization (Statistik)?", "id": "Menyesuaikan Skala Nilai Data." },
{ "en": "Apa Itu Data Visualization?", "id": "Representasi Visual Data (Grafik)." },
{ "en": "Apa Itu Dashboard (BI)?", "id": "Tampilan Visual Kumpulan Metrik Data." },
{ "en": "Apa Itu Data Model?", "id": "Struktur Representasi Data Logis." },
{ "en": "Apa Itu Relational Database (RDBMS)?", "id": "Database Berbasis Tabel Relasional." },
{ "en": "Apa Itu Non-Relational Database?", "id": "Database Tanpa Skema Tabel Kaku." },
{ "en": "Contoh Database NoSQL?", "id": "MongoDB, Cassandra, Redis." },
{ "en": "Apa Itu Tipe Database Key-Value?", "id": "Database Simpan Data Pasangan Kunci-Nilai." },
{ "en": "Apa Itu Tipe Database Document?", "id": "Database Simpan Data Format Dokumen." },
{ "en": "Apa Itu Tipe Database Columnar?", "id": "Database Simpan Data Basis Kolom." },
{ "en": "Apa Itu Tipe Database Graph?", "id": "Database Simpan Data Relasi Graf." },
{ "en": "Apa Itu Skema Database?", "id": "Struktur Cetak Biru Logis Database." },
{ "en": "Apa Itu Integritas Data?", "id": "Keakuratan Konsistensi Data Database." },
{ "en": "Apa Itu Entity-Relationship (ER) Diagram?", "id": "Diagram Model Konseptual Database." },
{ "en": "Apa Itu Entitas (ER Diagram)?", "id": "Objek Dunia Nyata Disimpan Datanya." },
{ "en": "Apa Itu Atribut (ER Diagram)?", "id": "Properti Karakteristik Sebuah Entitas." },
{ "en": "Apa Itu Relasi (ER Diagram)?", "id": "Hubungan Asosiasi Antar Entitas." },
{ "en": "Apa Itu Kardinalitas Relasi?", "id": "Jumlah Keterhubungan Antar Entitas." },
{ "en": "Contoh Kardinalitas?", "id": "One-to-One, One-to-Many, Many-to-Many." },
{ "en": "Apa Itu Database Index?", "id": "Struktur Data Percepat Kueri Database." },
{ "en": "Apa Itu Database Trigger?", "id": "Prosedur Otomatis Event Database." },
{ "en": "Apa Itu Database View?", "id": "Tabel Virtual Hasil Kueri Tersimpan." },
{ "en": "Apa Itu Stored Procedure?", "id": "Kumpulan Perintah SQL Disimpan Database." },
{ "en": "Apa Itu Database Transaction?", "id": "Satu Unit Pekerjaan Database (ACID)." },
{ "en": "Apa Itu COMMIT (Transaksi)?", "id": "Menyimpan Perubahan Transaksi Permanen." },
{ "en": "Apa Itu ROLLBACK (Transaksi)?", "id": "Membatalkan Perubahan Transaksi Database." },
{ "en": "Apa Itu Database Replication?", "id": "Proses Menyalin Data Antar Server." },
{ "en": "Apa Itu Database Sharding?", "id": "Membagi Data Database Secara Horizontal." },
{ "en": "Apa Itu Database Clustering?", "id": "Grup Server Database Bekerja Sama." },
{ "en": "Apa Itu Command 'SELECT' (SQL)?", "id": "Perintah Mengambil Data Dari Database." },
{ "en": "Apa Itu Command 'INSERT INTO' (SQL)?", "id": "Perintah Menambah Baris Baru Tabel." },
{ "en": "Apa Itu Command 'UPDATE' (SQL)?", "id": "Perintah Memodifikasi Data Baris Tabel." },
{ "en": "Apa Itu Command 'DELETE' (SQL)?", "id": "Perintah Menghapus Baris Dari Tabel." },
{ "en": "Apa Itu Command 'CREATE DATABASE' (SQL)?", "id": "Perintah Membuat Database Baru." },
{ "en": "Apa Itu Command 'CREATE TABLE' (SQL)?", "id": "Perintah Membuat Tabel Baru Database." },
{ "en": "Apa Itu Command 'ALTER TABLE' (SQL)?", "id": "Perintah Memodifikasi Struktur Tabel." },
{ "en": "Apa Itu Command 'DROP TABLE' (SQL)?", "id": "Perintah Menghapus Tabel Database." },
{ "en": "Apa Itu Command 'DROP DATABASE' (SQL)?", "id": "Perintah Menghapus Database." },
{ "en": "Apa Itu Command 'GRANT' (SQL)?", "id": "Memberikan Hak Akses Pengguna Database." },
{ "en": "Apa Itu Command 'REVOKE' (SQL)?", "id": "Mencabut Hak Akses Pengguna Database." },
{ "en": "Apa Itu Klausa 'DISTINCT' (SQL)?", "id": "Menampilkan Nilai Unik Kolom." },
{ "en": "Apa Itu Klausa 'LIMIT' (SQL)?", "id": "Membatasi Jumlah Baris Hasil Kueri." },
{ "en": "Apa Itu Operator 'LIKE' (SQL)?", "id": "Pencarian Pola Teks String." },
{ "en": "Apa Itu Operator 'IN' (SQL)?", "id": "Memfilter Nilai Dalam Daftar." },
{ "en": "Apa Itu Operator 'BETWEEN' (SQL)?", "id": "Memfilter Nilai Dalam Rentang." },
{ "en": "Apa Itu Nilai 'NULL' (SQL)?", "id": "Menandakan Nilai Kosong Tidak Ada." },
{ "en": "Apa Itu Fungsi 'AS' (SQL Alias)?", "id": "Memberi Nama Alias Kolom Tabel." },
{ "en": "Apa Itu Internet of Things (IoT)?", "id": "Jaringan Perangkat Fisik Terhubung Internet." },
{ "en": "Apa Itu Sensor (IoT)?", "id": "Perangkat Pendeteksi Pengukur Data Fisik." },
{ "en": "Apa Itu Actuator (IoT)?", "id": "Perangkat Penggerak Kontrol Mekanisme." },
{ "en": "Contoh Perangkat IoT?", "id": "Smartwatch, Smart Lamp, Smart Lock." },
{ "en": "Apa Itu Edge Computing (IoT)?", "id": "Pemrosesan Data Dekat Sumber IoT." },
{ "en": "Apa Itu Cloud Computing (IoT)?", "id": "Pemrosesan Data Terpusat Server Cloud." },
{ "en": "Apa Itu MQTT (Message Queuing Telemetry Transport)?", "id": "Protokol Pesan Ringan Populer IoT." },
{ "en": "Apa Itu CoAP (Constrained Application Protocol)?", "id": "Protokol Aplikasi Perangkat Terbatas IoT." },
{ "en": "Apa Itu Big Data?", "id": "Kumpulan Data Sangat Besar Kompleks." },
{ "en": "Apa Tiga V Big Data?", "id": "Volume, Velocity, Dan Variety." },
{ "en": "Apa Itu Volume (Big Data)?", "id": "Jumlah Ukuran Data Sangat Besar." },
{ "en": "Apa Itu Velocity (Big Data)?", "id": "Kecepatan Data Dihasilkan Diproses." },
{ "en": "Apa Itu Variety (Big Data)?", "id": "Keragaman Jenis Format Data." },
{ "en": "Apa Itu Veracity (Big Data)?", "id": "Keakuratan Kepercayaan Kualitas Data." },
{ "en": "Apa Itu Value (Big Data)?", "id": "Nilai Manfaat Didapat Dari Data." },
{ "en": "Apa Itu Data Mining?", "id": "Proses Penemuan Pola Tersembunyi Data." },
{ "en": "Apa Itu Machine Learning?", "id": "Sistem Belajar Pola Data Otomatis." },
{ "en": "Apa Itu Artificial Intelligence (AI)?", "id": "Kecerdasan Tiruan Dilakukan Mesin." },
{ "en": "Apa Itu Supervised Learning?", "id": "Model Belajar Data Berlabel Input-Output." },
{ "en": "Apa Itu Unsupervised Learning?", "id": "Model Belajar Data Tidak Berlabel." },
{ "en": "Apa Itu Reinforcement Learning?", "id": "Model Belajar Umpan Balik Reward." },
{ "en": "Apa Itu Klasifikasi (ML)?", "id": "Memprediksi Kategori Diskrit (Ya/Tidak)." },
{ "en": "Apa Itu Regresi (ML)?", "id": "Memprediksi Nilai Kontinu (Angka)." },
{ "en": "Apa Itu Clustering (ML)?", "id": "Mengelompokkan Data Berdasarkan Kemiripan." },
{ "en": "Apa Itu Neural Network?", "id": "Jaringan Saraf Tiruan Inspirasi Otak." },
{ "en": "Apa Itu Deep Learning?", "id": "Neural Network Lapis Sangat Dalam." },
{ "en": "Apa Itu Natural Language Processing (NLP)?", "id": "Pemrosesan Pemahaman Bahasa Manusia." },
{ "en": "Apa Itu Computer Vision?", "id": "Pemahaman Analisis Gambar Video Komputer." },
{ "en": "Apa Itu Augmented Reality (AR)?", "id": "Menggabungkan Objek Virtual Dunia Nyata." },
{ "en": "Apa Itu Virtual Reality (VR)?", "id": "Lingkungan Imersif Sepenuhnya Virtual." },
{ "en": "Apa Itu Mixed Reality (MR)?", "id": "Interaksi Objek Virtual Dunia Nyata." },
{ "en": "Apa Itu Blockchain?", "id": "Buku Besar Digital Terdistribusi Aman." },
{ "en": "Apa Itu Cryptocurrency?", "id": "Mata Uang Digital Kriptografi." },
{ "en": "Apa Itu Bitcoin?", "id": "Mata Uang Kripto Pertama Terkenal." },
{ "en": "Apa Itu Ethereum?", "id": "Platform Blockchain Kontrak Pintar." },
{ "en": "Apa Itu Smart Contract?", "id": "Kontrak Program Otomatis Blockchain." },
{ "en": "Apa Itu Mining (Blockchain)?", "id": "Proses Validasi Transaksi Blok Baru." },
{ "en": "Apa Itu Quantum Computing?", "id": "Komputasi Menggunakan Prinsip Fisika Kuantum." },
{ "en": "Apa Itu Qubit (Quantum Bit)?", "id": "Unit Dasar Informasi Komputer Kuantum." },
{ "en": "Apa Itu Virtualisasi?", "id": "Membuat Versi Virtual Sumber Daya." },
{ "en": "Apa Itu Hypervisor?", "id": "Perangkat Lunak Pembuat Pengelola VM." },
{ "en": "Apa Itu Type 1 Hypervisor?", "id": "Hypervisor Berjalan Langsung Hardware." },
{ "en": "Apa Itu Type 2 Hypervisor?", "id": "Hypervisor Berjalan Di Atas OS." },
{ "en": "Apa Itu Virtual Machine (VM)?", "id": "Simulasi Sistem Komputer Virtual." },
{ "en": "Apa Itu Snapshot (VM)?", "id": "Simpanan Kondisi VM Waktu Tertentu." },
{ "en": "Apa Itu Container?", "id": "Paket Aplikasi Dependensi Terisolasi." },
{ "en": "Perbedaan VM Dan Container?", "id": "VM Virtualisasi Hardware, Container OS." },
{ "en": "Apa Itu Docker?", "id": "Platform Populer Membuat Menjalankan Container." },
{ "en": "Apa Itu Kubernetes (K8s)?", "id": "Platform Orkestrasi Manajemen Container." },
{ "en": "Apa Itu Microservices?", "id": "Arsitektur Aplikasi Layanan Kecil Independen." },
{ "en": "Apa Itu Monolith?", "id": "Arsitektur Aplikasi Tunggal Terintegrasi." },
{ "en": "Apa Itu Serverless Computing?", "id": "Model Eksekusi Kode Tanpa Server." },
{ "en": "Apa Itu Function as a Service (FaaS)?", "id": "Layanan Cloud Eksekusi Fungsi Kode." },
{ "en": "Apa Prinsip SOLID (Single Responsibility Principle)?", "id": "Satu Kelas Satu Tanggung Jawab." },
{ "en": "Apa Prinsip SOLID (Open/Closed Principle)?", "id": "Terbuka Ekstensi, Tertutup Modifikasi." },
{ "en": "Apa Prinsip SOLID (Liskov Substitution Principle)?", "id": "Subclass Dapat Menggantikan Superclass." },
{ "en": "Apa Prinsip SOLID (Interface Segregation Principle)?", "id": "Interface Spesifik Sesuai Kebutuhan." },
{ "en": "Apa Prinsip SOLID (Dependency Inversion Principle)?", "id": "Bergantung Abstraksi, Bukan Implementasi." },
{ "en": "Apa Itu HTTP Request Header?", "id": "Informasi Tambahan Permintaan HTTP." },
{ "en": "Apa Itu HTTP Response Header?", "id": "Informasi Tambahan Respon HTTP." },
{ "en": "Apa Itu 'User-Agent' Header?", "id": "Informasi Identitas Browser Klien." },
{ "en": "Apa Itu 'Content-Type' Header?", "id": "Informasi Jenis Tipe Media Data." },
{ "en": "Apa Itu 'Accept' Header?", "id": "Informasi Tipe Media Diterima Klien." },
{ "en": "Apa Itu 'Authorization' Header?", "id": "Informasi Kredensial Otentikasi Klien." },
{ "en": "Apa Itu 'Set-Cookie' Header?", "id": "Server Mengirim Cookie Ke Klien." },
{ "en": "Apa Itu 'Cookie' Header?", "id": "Klien Mengirim Cookie Ke Server." },
{ "en": "Apa Atribut Cookie 'Expires'?", "id": "Mengatur Waktu Kedaluwarsa Cookie." },
{ "en": "Apa Atribut Cookie 'Domain'?", "id": "Mengatur Domain Cookie Berlaku." },
{ "en": "Apa Atribut Cookie 'Path'?", "id": "Mengatur Path Cookie Berlaku." },
{ "en": "Apa Atribut Cookie 'Secure'?", "id": "Cookie Hanya Dikirim Via HTTPS." },
{ "en": "Apa Atribut Cookie 'HttpOnly'?", "id": "Cookie Tidak Bisa Diakses JavaScript." },
{ "en": "Apa Itu Cache Busting?", "id": "Teknik Memaksa Unduh Versi Baru." },
{ "en": "Apa Itu ETag (Entity Tag)?", "id": "Validator Versi Cache Sumber Daya." },
{ "en": "Apa Itu Web Storage?", "id": "Penyimpanan Data Sisi Klien Browser." },
{ "en": "Apa Itu Local Storage?", "id": "Penyimpanan Web Persisten Tanpa Kedaluwarsa." },
{ "en": "Apa Itu Session Storage?", "id": "Penyimpanan Web Sesuai Sesi Tab." },
{ "en": "Perbedaan Local Dan Session Storage?", "id": "Local Persisten, Session Per Tab." },
{ "en": "Apa Itu Constraint (Database)?", "id": "Aturan Batasan Integritas Data Kolom." },
{ "en": "Apa Itu 'NOT NULL' Constraint?", "id": "Kolom Tidak Boleh Bernilai NULL." },
{ "en": "Apa Itu 'UNIQUE' Constraint?", "id": "Kolom Harus Memiliki Nilai Unik." },
{ "en": "Apa Itu 'PRIMARY KEY' Constraint?", "id": "Kombinasi Unik Identifikasi Baris." },
{ "en": "Apa Itu 'FOREIGN KEY' Constraint?", "id": "Kunci Penghubung Integritas Antar Tabel." },
{ "en": "Apa Itu 'CHECK' Constraint?", "id": "Memastikan Nilai Kolom Penuhi Kondisi." },
{ "en": "Apa Itu 'DEFAULT' Constraint?", "id": "Memberi Nilai Default Kolom." },
{ "en": "Apa Itu Database Schema?", "id": "Struktur Logis Kumpulan Objek Database." },
{ "en": "Apa Itu Inner Join (SQL)?", "id": "Mengambil Baris Cocok Kedua Tabel." },
{ "en": "Apa Itu Left Join (SQL)?", "id": "Semua Kiri, Cocok Kanan." },
{ "en": "Apa Itu Right Join (SQL)?", "id": "Semua Kanan, Cocok Kiri." },
{ "en": "Apa Itu Full Outer Join (SQL)?", "id": "Semua Baris Kiri Dan Kanan." },
{ "en": "Apa Itu Cross Join (SQL)?", "id": "Kombinasi Cartesian Semua Baris." },
{ "en": "Apa Itu Self Join (SQL)?", "id": "Menggabungkan Tabel Dengan Dirinya Sendiri." },
{ "en": "Apa Itu Union (SQL)?", "id": "Menggabung Hasil Dua Kueri (Unik)." },
{ "en": "Apa Itu Union All (SQL)?", "id": "Menggabung Hasil Dua Kueri (Duplikat)." },
{ "en": "Apa Itu Operator Intersect (SQL)?", "id": "Mengambil Baris Ada Dikedua Kueri." },
{ "en": "Apa Itu Operator Except (SQL)?", "id": "Baris Kueri Pertama, Tidak Dikedua." },
{ "en": "Apa Itu Kriptografi Kunci Simetris?", "id": "Satu Kunci Sama Enkripsi Dekripsi." },
{ "en": "Apa Itu Kriptografi Kunci Asimetris?", "id": "Dua Kunci (Publik Privat) Berbeda." },
{ "en": "Contoh Algoritma Simetris?", "id": "AES, DES, 3DES." },
{ "en": "Contoh Algoritma Asimetris?", "id": "RSA, ECC." },
{ "en": "Apa Itu Kunci Publik?", "id": "Kunci Dibagi Bebas Untuk Enkripsi." },
{ "en": "Apa Itu Kunci Privat?", "id": "Kunci Rahasia Pribadi Untuk Dekripsi." },
{ "en": "Apa Itu Fungsi Hash Kriptografi?", "id": "Fungsi Satu Arah, Ukuran Tetap." },
{ "en": "Properti Fungsi Hash?", "id": "Cepat, Deterministik, Tahan Kolisi." },
{ "en": "Apa Itu Lapis Fisik (OSI Layer 1)?", "id": "Transmisi Bit Mentah Media Fisik." },
{ "en": "Apa Itu Lapis Data Link (OSI Layer 2)?", "id": "Pengalamatan Fisik (MAC), Kontrol Error." },
{ "en": "Apa Itu Lapis Jaringan (OSI Layer 3)?", "id": "Pengalamatan Logis (IP), Penentuan Rute." },
{ "en": "Apa Itu Lapis Transport (OSI Layer 4)?", "id": "Koneksi Antar Host (TCP, UDP)." },
{ "en": "Apa Itu Lapis Sesi (OSI Layer 5)?", "id": "Manajemen Sesi Dialog Komunikasi." },
{ "en": "Apa Itu Lapis Presentasi (OSI Layer 6)?", "id": "Translasi, Kompresi, Enkripsi Data." },
{ "en": "Apa Itu Lapis Aplikasi (OSI Layer 7)?", "id": "Antarmuka Jaringan Untuk Aplikasi." },
{ "en": "Apa Itu PDU (Protocol Data Unit)?", "id": "Unit Data Khas Setiap Lapis OSI." },
{ "en": "Apa PDU Lapis 4?", "id": "Segment (TCP) Atau Datagram (UDP)." },
{ "en": "Apa PDU Lapis 3?", "id": "Packet (Paket)." },
{ "en": "Apa PDU Lapis 2?", "id": "Frame." },
{ "en": "Apa PDU Lapis 1?", "id": "Bit." },
{ "en": "Apa Itu Enkapsulasi (Jaringan)?", "id": "Proses Menambah Header Lapis OSI." },
{ "en": "Apa Itu Dekapsulasi (Jaringan)?", "id": "Proses Melepas Header Lapis OSI." },
{ "en": "Apa Itu Collision Domain?", "id": "Area Jaringan Tempat Terjadi Tabrakan." },
{ "en": "Apa Itu Broadcast Domain?", "id": "Area Jaringan Menerima Paket Broadcast." },
{ "en": "Perangkat Lapis 1 (OSI)?", "id": "Hub, Repeater, Kabel." },
{ "en": "Perangkat Lapis 2 (OSI)?", "id": "Switch, Bridge, NIC." },
{ "en": "Perangkat Lapis 3 (OSI)?", "id": "Router." },
{ "en": "Apa Itu Desain Antarmuka Pengguna (UI)?", "id": "Desain Tampilan Visual Produk Digital." },
{ "en": "Apa Itu Pengalaman Pengguna (UX)?", "id": "Pengalaman Keseluruhan Pengguna Produk." },
{ "en": "Fokus Desain UI?", "id": "Warna, Tipografi, Tata Letak." },
{ "en": "Fokus Desain UX?", "id": "Usability, Riset Pengguna, Alur." },
{ "en": "Apa Itu Wireframe?", "id": "Kerangka Dasar Struktur Visual Halaman." },
{ "en": "Apa Itu Mockup?", "id": "Desain Statis Detail Visual Tinggi." },
{ "en": "Apa Itu Prototype?", "id": "Model Interaktif Simulasi Produk Akhir." },
{ "en": "Apa Itu Low-Fidelity Prototype?", "id": "Prototipe Sederhana Cepat (Sketsa)." },
{ "en": "Apa Itu High-Fidelity Prototype?", "id": "Prototipe Detail Mirip Produk Jadi." },
{ "en": "Apa Itu User Persona?", "id": "Representasi Fiksi Target Pengguna Ideal." },
{ "en": "Apa Itu User Flow?", "id": "Diagram Visual Langkah Pengguna." },
{ "en": "Apa Itu User Journey Map?", "id": "Peta Visualisasi Pengalaman Pengguna." },
{ "en": "Apa Itu Information Architecture (IA)?", "id": "Struktur Organisasi Pelabelan Konten." },
{ "en": "Apa Itu Usability Testing?", "id": "Pengujian Kemudahan Penggunaan Produk." },
{ "en": "Apa Itu Heuristic Evaluation?", "id": "Evaluasi Desain Berdasar Prinsip Usability." },
{ "en": "Apa Itu A/B Testing?", "id": "Membandingkan Kinerja Dua Versi Desain." },
{ "en": "Apa Itu Style Guide?", "id": "Panduan Konsistensi Visual Elemen Desain." },
{ "en": "Apa Itu Design System?", "id": "Kumpulan Komponen Panduan Desain." },
{ "en": "Apa Itu Proses (Sistem Operasi)?", "id": "Program Yang Sedang Dieksekusi Sistem." },
{ "en": "Apa Itu Thread (Sistem Operasi)?", "id": "Unit Eksekusi Terkecil Dalam Proses." },
{ "en": "Apa Itu Multitasking?", "id": "Menjalankan Banyak Tugas Tampak Bersamaan." },
{ "en": "Apa Itu Multithreading?", "id": "Proses Menjalankan Banyak Thread Sekaligus." },
{ "en": "Apa Itu Multiprocessing?", "id": "Menggunakan Dua Atau Lebih CPU Fisik." },
{ "en": "Apa Itu Context Switch?", "id": "Pengalihan CPU Antar Proses Thread." },
{ "en": "Apa Itu Scheduler (OS)?", "id": "Komponen OS Pengatur Penjadwalan Proses." },
{ "en": "Apa Itu Penjadwalan FCFS (First-Come, First-Served)?", "id": "Proses Pertama Datang, Dilayani Pertama." },
{ "en": "Apa Itu Penjadwalan SJF (Shortest Job First)?", "id": "Proses Waktu Eksekusi Terpendek Dahulu." },
{ "en": "Apa Itu Penjadwalan Round Robin?", "id": "Setiap Proses Dapat Jatah Waktu CPU." },
{ "en": "Apa Itu Penjadwalan Prioritas?", "id": "Proses Prioritas Tertinggi Dijalankan." },
{ "en": "Apa Itu Deadlock?", "id": "Dua Proses Saling Menunggu Sumber Daya." },
{ "en": "Apa Itu Mutex (Mutual Exclusion)?", "id": "Mekanisme Pencegah Akses Simultan." },
{ "en": "Apa Itu Semaphore (OS)?", "id": "Variabel Sinkronisasi Akses Sumber Daya." },
{ "en": "Apa Itu Race Condition?", "id": "Kondisi Hasil Tergantung Urutan Eksekusi." },
{ "en": "Apa Itu Critical Section?", "id": "Bagian Kode Akses Sumber Daya Bersama." },
{ "en": "Apa Itu Starvation (OS)?", "id": "Proses Tidak Dapat Giliran Eksekusi." },
{ "en": "Apa Itu Priority Inversion?", "id": "Proses Prioritas Rendah Menghalangi Tinggi." },
{ "en": "Apa Itu Web 1.0?", "id": "Era Web Statis, Read-Only." },
{ "en": "Apa Itu Web 2.0?", "id": "Era Web Dinamis, Interaktif, Sosial." },
{ "en": "Apa Itu Web 3.0 (Semantic Web)?", "id": "Era Web Cerdas, Terdesentralisasi." },
{ "en": "Apa Itu SEO (Search Engine Optimization)?", "id": "Optimasi Peringkat Pencarian Organik." },
{ "en": "Apa Itu SEM (Search Engine Marketing)?", "id": "Pemasaran Mesin Pencari (Berbayar)." },
{ "en": "Apa Itu On-Page SEO?", "id": "Optimasi Konten Halaman Situs Web." },
{ "en": "Apa Itu Off-Page SEO?", "id": "Optimasi Diluar Situs Web (Backlink)." },
{ "en": "Apa Itu Backlink?", "id": "Tautan Masuk Dari Situs Lain." },
{ "en": "Apa Itu Keyword (SEO)?", "id": "Kata Kunci Pencarian Pengguna." },
{ "en": "Apa Itu Crawler (Web)?", "id": "Bot Mesin Pencari Pengindeks Halaman." },
{ "en": "Apa Itu Indexing (Web)?", "id": "Proses Penyimpanan Halaman Web." },
{ "en": "Apa Itu SERP (Search Engine Results Page)?", "id": "Halaman Hasil Pencarian Mesin Pencari." },
{ "en": "Apa Itu Arsitektur Event-Driven?", "id": "Arsitektur Sistem Berbasis Kejadian (Event)." },
{ "en": "Apa Itu SOA (Service-Oriented Architecture)?", "id": "Arsitektur Aplikasi Berbasis Layanan." },
{ "en": "Apa Itu API Gateway?", "id": "Pintu Masuk Tunggal Permintaan API." },
{ "en": "Apa Itu Service Discovery (Microservices)?", "id": "Penemuan Lokasi Layanan Otomatis." },
{ "en": "Apa Itu Load Balancer?", "id": "Perangkat Distribusi Beban Trafik Server." },
{ "en": "Apa Itu Algoritma Round Robin (Load Balancing)?", "id": "Distribusi Beban Server Bergiliran." },
{ "en": "Apa Itu Algoritma Least Connections?", "id": "Distribusi Beban Server Koneksi Tersedikit." },
{ "en": "Apa Itu Sticky Session?", "id": "Mengarahkan Klien Ke Server Sama." },
{ "en": "Apa Itu CDN (Content Delivery Network)?", "id": "Jaringan Server Cache Konten Global." },
{ "en": "Manfaat CDN?", "id": "Mempercepat Waktu Muat Konten Web." },
{ "en": "Apa Itu Software Configuration Management (SCM)?", "id": "Manajemen Kontrol Perubahan Perangkat Lunak." },
{ "en": "Apa Itu Build (Software)?", "id": "Proses Kompilasi Kode Menjadi Program." },
{ "en": "Apa Itu Nightly Build?", "id": "Proses Build Otomatis Setiap Malam." },
{ "en": "Apa Itu Release (Software)?", "id": "Versi Perangkat Lunak Rilis Publik." },
{ "en": "Apa Itu Patch (Software)?", "id": "Perbaikan Cepat Bug Perangkat Lunak." },
{ "en": "Apa Itu Hotfix?", "id": "Patch Mendesak Perbaikan Masalah Kritis." },
{ "en": "Apa Itu Service Pack?", "id": "Kumpulan Pembaruan Patch Perangkat Lunak." },
{ "en": "Apa Itu Rollback (Software)?", "id": "Mengembalikan Sistem Ke Versi Stabil." },
{ "en": "Apa Itu Software Testing Life Cycle (STLC)?", "id": "Siklus Hidup Proses Pengujian Software." },
{ "en": "Apa Itu Test Strategy?", "id": "Pendekatan Level Tinggi Pengujian Produk." },
{ "en": "Apa Itu Test Plan?", "id": "Dokumen Detail Rencana Pengujian." },
{ "en": "Apa Itu Test Case?", "id": "Skenario Langkah Input Output Pengujian." },
{ "en": "Apa Itu Test Script?", "id": "Skrip Kode Otomatisasi Test Case." },
{ "en": "Apa Itu Test Suite?", "id": "Kumpulan Test Case Terkait." },
{ "en": "Apa Itu Test Environment?", "id": "Lingkungan Pengaturan Hardware Software Pengujian." },
{ "en": "Apa Itu Test Data?", "id": "Data Input Digunakan Eksekusi Tes." },
{ "en": "Apa Itu Test Execution?", "id": "Proses Menjalankan Test Case." },
{ "en": "Apa Itu Bug Tracking?", "id": "Proses Pencatatan Pelaporan Bug." },
{ "en": "Apa Itu Bug Tracking System?", "id": "Alat Manajemen Pelaporan Bug." },
{ "en": "Contoh Bug Tracking System?", "id": "Jira, Bugzilla." },
{ "en": "Apa Itu Bug Severity?", "id": "Tingkat Dampak Bug Fungsionalitas." },
{ "en": "Apa Itu Bug Priority?", "id": "Tingkat Urgensi Perbaikan Bug." },
{ "en": "Apa Itu Test Report?", "id": "Laporan Ringkasan Hasil Aktivitas Pengujian." },
{ "en": "Apa Itu ISO (International Organization for Standardization)?", "id": "Organisasi Internasional Penetapan Standar." },
{ "en": "Apa Itu Standar ISO 9001?", "id": "Standar Internasional Sistem Manajemen Mutu." },
{ "en": "Apa Itu Standar ISO 27001?", "id": "Standar Sistem Manajemen Keamanan Informasi." },
{ "en": "Apa Itu ISMS (Information Security Management System)?", "id": "Sistem Manajemen Keamanan Informasi." },
{ "en": "Apa Itu COBIT (Control Objectives for Information and Related Technology)?", "id": "Kerangka Kerja Tata Kelola TI." },
{ "en": "Apa Itu Tata Kelola TI (IT Governance)?", "id": "Struktur Pengarahan Kontrol TI Perusahaan." },
{ "en": "Apa Itu Audit TI (IT Audit)?", "id": "Evaluasi Kontrol Sistem Infrastruktur TI." },
{ "en": "Apa Itu Kepatuhan (Compliance)?", "id": "Kepatuhan Terhadap Aturan Regulasi Hukum." },
{ "en": "Apa Itu GDPR (General Data Protection Regulation)?", "id": "Regulasi Privasi Data Uni Eropa." },
{ "en": "Apa Itu PCI DSS (Payment Card Industry Data Security Standard)?", "id": "Standar Keamanan Data Industri Kartu." },
{ "en": "Apa Itu HIPAA (Health Insurance Portability and Accountability Act)?", "id": "Regulasi Privasi Data Kesehatan AS." },
{ "en": "Apa Itu SIEM (Security Information and Event Management)?", "id": "Manajemen Informasi Keamanan Real-time." },
{ "en": "Apa Itu Log Management?", "id": "Proses Pengumpulan Analisis File Log." },
{ "en": "Apa Itu Threat Intelligence?", "id": "Informasi Intelijen Ancaman Keamanan Siber." },
{ "en": "Apa Itu SOC (Security Operations Center)?", "id": "Pusat Operasi Keamanan Pemantauan Insiden." },
{ "en": "Apa Itu Incident Response (IR)?", "id": "Proses Penanganan Insiden Keamanan Siber." },
{ "en": "Apa Itu Digital Forensics?", "id": "Ilmu Investigasi Bukti Digital Kejahatan." },
{ "en": "Apa Itu Chain of Custody?", "id": "Catatan Kronologis Penanganan Bukti Digital." },
{ "en": "Apa Itu Data Recovery?", "id": "Proses Pemulihan Data Hilang Terhapus." },
{ "en": "Apa Itu Data Carving?", "id": "Teknik Pemulihan File Data Mentah." },
{ "en": "Apa Itu File Signature Analysis?", "id": "Analisis Tanda Tangan Tipe File." },
{ "en": "Apa Itu Steganografi?", "id": "Ilmu Menyembunyikan Pesan Data Rahasia." },
{ "en": "Apa Itu Kriptanalisis?", "id": "Ilmu Menganalisis Memecahkan Kode Enkripsi." },
{ "en": "Apa Itu Public Cloud?", "id": "Layanan Cloud Tersedia Internet Publik." },
{ "en": "Apa Itu Private Cloud?", "id": "Layanan Cloud Didedikasikan Satu Organisasi." },
{ "en": "Apa Itu Hybrid Cloud?", "id": "Gabungan Infrastruktur Public Private Cloud." },
{ "en": "Apa Itu Multi-Cloud?", "id": "Menggunakan Layanan Beberapa Penyedia Cloud." },
{ "en": "Apa Itu Community Cloud?", "id": "Cloud Dibagi Antar Organisasi Komunitas." },
{ "en": "Apa Itu Cloud Native?", "id": "Aplikasi Dirancang Arsitektur Cloud." },
{ "en": "Apa Itu Lift and Shift (Migrasi Cloud)?", "id": "Memindah Aplikasi Tanpa Desain Ulang." },
{ "en": "Apa Itu Replatforming (Migrasi Cloud)?", "id": "Modifikasi Aplikasi Optimasi Cloud." },
{ "en": "Apa Itu Refactoring (Migrasi Cloud)?", "id": "Desain Ulang Arsitektur Aplikasi Cloud." },
{ "en": "Apa Itu Vendor Lock-In (Cloud)?", "id": "Ketergantungan Tinggi Satu Penyedia Cloud." },
{ "en": "Apa Itu Cloud Agnostic?", "id": "Desain Aplikasi Tidak Terikat Vendor." },
{ "en": "Apa Itu FinOps (Cloud Financial Operations)?", "id": "Manajemen Biaya Cloud Finansial." },
{ "en": "Apa Itu Web Accessibility (a11y)?", "id": "Aksesibilitas Web Penyandang Disabilitas." },
{ "en": "Apa Itu WAI-ARIA (Web Accessibility Initiative – Accessible Rich Internet Applications)?", "id": "Spesifikasi Atribut Web Aksesibel." },
{ "en": "Apa Itu Screen Reader?", "id": "Software Pembaca Tampilan Layar Suara." },
{ "en": "Apa Itu Alt Text (Alternative Text)?", "id": "Teks Alternatif Deskripsi Gambar." },
{ "en": "Apa Itu Semantic HTML?", "id": "Penggunaan Elemen HTML Sesuai Makna." },
{ "en": "Apa Itu Keyboard Navigation?", "id": "Navigasi Situs Web Tanpa Mouse." },
{ "en": "Apa Itu Color Contrast?", "id": "Perbedaan Kontras Warna Teks Latar." },
{ "en": "Apa Itu SDK (Software Development Kit)?", "id": "Kumpulan Alat Pengembangan Perangkat Lunak." },
{ "en": "Apa Itu Software License?", "id": "Izin Legal Penggunaan Perangkat Lunak." },
{ "en": "Apa Itu Lisensi Perpetual?", "id": "Lisensi Pembelian Satu Kali, Permanen." },
{ "en": "Apa Itu Lisensi Subscription?", "id": "Lisensi Berbasis Langganan Waktu Tertentu." },
{ "en": "Apa Itu Floating License?", "id": "Lisensi Jaringan Dibagi Pengguna Bersamaan." },
{ "en": "Apa Itu EULA (End-User License Agreement)?", "id": "Perjanjian Lisensi Sah Pengguna Akhir." },
{ "en": "Apa Itu FOSS (Free and Open-Source Software)?", "id": "Perangkat Lunak Bebas Sumber Terbuka." },
{ "en": "Apa Itu Lisensi Shareware?", "id": "Perangkat Lunak Uji Coba Gratis Terbatas." },
{ "en": "Apa Itu Lisensi Freeware?", "id": "Perangkat Lunak Gratis Digunakan Penuh." },
{ "en": "Apa Itu Domain Publik (Software)?", "id": "Perangkat Lunak Tanpa Hak Cipta." },
{ "en": "Apa Itu SDK (Software Development Kit)?", "id": "Kumpulan Alat Pengembangan Perangkat Lunak." },
{ "en": "Apa Itu API (Application Programming Interface)?", "id": "Jembatan Komunikasi Antar Program." },
{ "en": "Apa Itu IDE (Integrated Development Environment)?", "id": "Lingkungan Terpadu Pengembangan Kode." },
{ "en": "Apa Itu Text Editor (Kode)?", "id": "Program Editor Teks Penulisan Kode." },
{ "en": "Contoh IDE Populer?", "id": "Visual Studio Code, IntelliJ IDEA." },
{ "en": "Apa Itu Polymorphism (OOP)?", "id": "Kemampuan Objek Berubah Bentuk." },
{ "en": "Apa Itu Inheritance (OOP)?", "id": "Kelas Mewarisi Sifat Kelas Induk." },
{ "en": "Apa Itu Encapsulation (OOP)?", "id": "Pembungkusan Data Metode Dalam Objek." },
{ "en": "Apa Itu Abstraction (OOP)?", "id": "Menyembunyikan Detail Kompleksitas Implementasi." },
{ "en": "Apa Itu Kelas (Class) OOP?", "id": "Cetakan Biru Pembuatan Objek." },
{ "en": "Apa Itu Objek (Object) OOP?", "id": "Instansi Nyata Dari Sebuah Kelas." },
{ "en": "Apa Itu Metode (OOP)?", "id": "Fungsi Perilaku Didalam Kelas." },
{ "en": "Apa Itu Atribut (OOP)?", "id": "Data Variabel Didalam Kelas." },
{ "en": "Apa Itu Konstruktor (OOP)?", "id": "Metode Khusus Inisialisasi Objek." },
{ "en": "Apa Itu Method Overloading?", "id": "Metode Sama, Parameter Berbeda." },
{ "en": "Apa Itu Method Overriding?", "id": "Mendefinisi Ulang Metode Kelas Induk." },
{ "en": "Apa Itu Kanban (Agile)?", "id": "Metode Visual Manajemen Alur Kerja." },
{ "en": "Apa Itu WIP (Work In Progress) Limit?", "id": "Batasan Tugas Dikerjakan Bersamaan." },
{ "en": "Apa Itu Product Owner (Scrum)?", "id": "Penanggung Jawab Visi Nilai Produk." },
{ "en": "Apa Itu Scrum Master (Scrum)?", "id": "Fasilitator Pemimpin Pelayan Tim." },
{ "en": "Apa Itu Development Team (Scrum)?", "id": "Tim Pengembang Lintas Fungsional." },
{ "en": "Apa Itu Sprint (Scrum)?", "id": "Iterasi Kerja Waktu Tetap." },
{ "en": "Apa Itu Product Backlog (Scrum)?", "id": "Daftar Prioritas Kebutuhan Produk." },
{ "en": "Apa Itu Sprint Backlog (Scrum)?", "id": "Daftar Tugas Dikerjakan Sprint Ini." },
{ "en": "Apa Itu Sprint Review?", "id": "Demo Hasil Kerja Sprint Ke Stakeholder." },
{ "en": "Apa Itu Sprint Retrospective?", "id": "Evaluasi Peningkatan Proses Internal Tim." },
{ "en": "Apa Itu Daily Scrum?", "id": "Rapat Harian Singkat Koordinasi Tim." },
{ "en": "Apa Itu Unit Testing?", "id": "Pengujian Unit Terkecil Kode (Fungsi)." },
{ "en": "Apa Itu Integration Testing?", "id": "Pengujian Gabungan Integrasi Antar Modul." },
{ "en": "Apa Itu System Testing?", "id": "Pengujian Sistem Lengkap Terintegrasi Penuh." },
{ "en": "Apa Itu Acceptance Testing?", "id": "Pengujian Penerimaan Fungsionalitas Pengguna." },
{ "en": "Apa Itu Smoke Testing?", "id": "Pengujian Awal Memastikan Fungsi Kritis." },
{ "en": "Apa Itu Sanity Testing?", "id": "Pengujian Cepat Fungsi Spesifik Logis." },
{ "en": "Apa Itu Regression Testing?", "id": "Pengujian Ulang Pasca Perubahan Kode." },
{ "en": "Apa Itu Performance Testing?", "id": "Pengujian Kecepatan Respon Stabilitas Sistem." },
{ "en": "Apa Itu Load Testing?", "id": "Pengujian Dibawah Beban Pengguna Normal." },
{ "en": "Apa Itu Stress Testing?", "id": "Pengujian Diluar Batas Beban Maksimal." },
{ "en": "Apa Itu Usability Testing?", "id": "Pengujian Kemudahan Penggunaan Antarmuka." },
{ "en": "Apa Itu Security Testing?", "id": "Pengujian Celah Keamanan Sistem." },
{ "en": "Apa Itu Alpha Testing?", "id": "Pengujian Internal Oleh Tim Pengembang." },
{ "en": "Apa Itu Beta Testing?", "id": "Pengujian Eksternal Pengguna Terbatas." },
{ "en": "Apa Itu Test Plan?", "id": "Dokumen Rencana Strategi Pengujian." },
{ "en": "Apa Itu Test Case?", "id": "Skenario Langkah Pengujian Spesifik." },
{ "en": "Apa Itu Bug?", "id": "Kesalahan Cacat Perangkat Lunak." },
{ "en": "Apa Itu Debugging?", "id": "Proses Mencari Memperbaiki Bug." },
{ "en": "Apa Itu Port DVI (Digital Visual Interface)?", "id": "Port Video Digital Pengganti VGA." },
{ "en": "Apa Itu Port PS/2?", "id": "Port Konektor Lama Keyboard Mouse." },
{ "en": "Apa Itu Port Serial (COM)?", "id": "Port Komunikasi Serial Lama 9-Pin." },
{ "en": "Apa Itu Port Paralel (LPT)?", "id": "Port Printer Lama 25-Pin." },
{ "en": "Apa Itu Port Audio Jack 3.5mm?", "id": "Port Standar Headphone Mikrofon." },
{ "en": "Apa Itu Port FireWire (IEEE 1394)?", "id": "Port Transfer Data Cepat Lama." },
{ "en": "Apa Itu Port Thunderbolt?", "id": "Port Transfer Data Cepat Intel." },
{ "en": "Apa Itu Port Ethernet (RJ45)?", "id": "Port Koneksi Jaringan Kabel LAN." },
{ "en": "Apa Itu Port S/PDIF (Sony/Philips Digital Interface)?", "id": "Port Output Audio Digital Optik." },
{ "en": "Apa Itu System Analyst?", "id": "Menganalisis Merancang Sistem Informasi." },
{ "en": "Apa Itu Database Administrator (DBA)?", "id": "Mengelola Merawat Sistem Database." },
{ "en": "Apa Itu Network Administrator?", "id": "Mengelola Merawat Infrastruktur Jaringan." },
{ "en": "Apa Itu System Administrator?", "id": "Mengelola Merawat Server Sistem Operasi." },
{ "en": "Apa Itu IT Support Specialist?", "id": "Memberi Bantuan Teknis Pengguna Akhir." },
{ "en": "Apa Itu UI (User Interface) Designer?", "id": "Perancang Tampilan Antarmuka Visual." },
{ "en": "Apa Itu UX (User Experience) Designer?", "id": "Perancang Pengalaman Kenyamanan Pengguna." },
{ "en": "Apa Itu Frontend Developer?", "id": "Pengembang Bagian Tampilan Sisi Klien." },
{ "en": "Apa Itu Backend Developer?", "id": "Pengembang Bagian Logika Sisi Server." },
{ "en": "Apa Itu Full Stack Developer?", "id": "Pengembang Menguasai Frontend Backend." },
{ "en": "Apa Itu Mobile Developer?", "id": "Pengembang Aplikasi Perangkat Mobile." },
{ "en": "Apa Itu DevOps Engineer?", "id": "Insinyur Otomatisasi Integrasi Pengembangan Operasi." },
{ "en": "Apa Itu Data Scientist?", "id": "Ilmuwan Penganalisis Data Kompleks." },
{ "en": "Apa Itu Data Analyst?", "id": "Penganalisis Data Menghasilkan Laporan." },
{ "en": "Apa Itu Data Engineer?", "id": "Insinyur Pembangun Alur Pipa Data." },
{ "en": "Apa Itu Cybersecurity Analyst?", "id": "Penganalisis Keamanan Siber Sistem." },
{ "en": "Apa Itu Spyware?", "id": "Malware Memata-matai Aktivitas Pengguna." },
{ "en": "Apa Itu Adware?", "id": "Malware Penampil Iklan Otomatis." },
{ "en": "Apa Itu Keylogger?", "id": "Malware Perekam Tombol Tekan Keyboard." },
{ "en": "Apa Itu Rootkit?", "id": "Malware Akses Root Tersembunyi." },
{ "en": "Apa Itu Botnet?", "id": "Jaringan Komputer Zombie Terinfeksi." },
{ "en": "Apa Itu Zombie (Komputer)?", "id": "Komputer Terinfeksi Dikendalikan Jarak Jauh." },
{ "en": "Apa Itu Subnet?", "id": "Sub-Jaringan Bagian Jaringan IP." },
{ "en": "Apa Itu Subnetting?", "id": "Proses Membagi Jaringan IP Besar." },
{ "en": "Apa Itu Subnet Mask?", "id": "Penentu Porsi Network Host IP." },
{ "en": "Apa Itu Default Gateway?", "id": "Gerbang Keluar Jaringan Lokal Internet." },
{ "en": "Apa Itu IP Publik?", "id": "Alamat IP Unik Internet Global." },
{ "en": "Apa Itu IP Privat?", "id": "Alamat IP Jaringan Lokal Internal." },
{ "en": "Apa Itu NAT (Network Address Translation)?", "id": "Translasi Alamat IP Privat Publik." },
{ "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol)?", "id": "Protokol Pemberi IP Otomatis." },
{ "en": "Apa Itu Data Mentah (Raw Data)?", "id": "Data Asli Belum Diolah Diproses." },
{ "en": "Apa Itu Informasi?", "id": "Data Telah Diolah Konteks Makna." },
{ "en": "Perbedaan Data Dan Informasi?", "id": "Data Mentah, Informasi Hasil Olah." },
{ "en": "Apa Itu Knowledge (Pengetahuan)?", "id": "Informasi Yang Dipahami Diterapkan." },
{ "en": "Apa Itu Metadata?", "id": "Data Tentang Data (Deskripsi File)." },
{ "en": "Apa Itu Big Data?", "id": "Kumpulan Data Sangat Besar Kompleks." },
{ "en": "Apa Itu Data Warehouse?", "id": "Penyimpanan Data Besar Terstruktur Analisis." },
{ "en": "Apa Itu Data Mining?", "id": "Proses Penemuan Pola Data Besar." },
{ "en": "Apa Itu ARPANET (Advanced Research Projects Agency Network)?", "id": "Jaringan Pendahulu Konsep Internet." },
{ "en": "Siapa Tim Berners-Lee?", "id": "Penemu World Wide Web (WWW)." },
{ "en": "Apa Itu Mosaic (Browser)?", "id": "Browser Web Grafis Populer Pertama." },
{ "en": "Apa Itu Gopher (Protokol)?", "id": "Protokol Distribusi Dokumen Teks Lama." },
{ "en": "Apa Itu Standar IEEE 802.3?", "id": "Standar Teknis Global Jaringan Ethernet." },
{ "en": "Apa Itu Standar IEEE 802.11?", "id": "Standar Teknis Global Jaringan Wi-Fi." },
{ "en": "Apa Itu Standar IEEE 802.15?", "id": "Standar Jaringan Personal (Contoh: Bluetooth)." },
{ "en": "Apa Itu Logical Link Control (LLC)?", "id": "Sub-Lapis Atas Lapis Data Link." },
{ "en": "Apa Itu Media Access Control (MAC)?", "id": "Sub-Lapis Bawah Lapis Data Link." },
{ "en": "Apa Itu Packet Filtering (Firewall)?", "id": "Firewall Memeriksa Header Paket Data." },
{ "en": "Apa Itu Stateful Inspection (Firewall)?", "id": "Firewall Memantau Status Koneksi Aktif." },
{ "en": "Apa Itu Proxy Firewall?", "id": "Firewall Perantara Lapis Aplikasi." },
{ "en": "Apa Itu Next-Generation Firewall (NGFW)?", "id": "Firewall Canggih Dengan Fitur Tambahan." },
{ "en": "Apa Itu Unified Threat Management (UTM)?", "id": "Perangkat Keamanan Tunggal Terintegrasi." },
{ "en": "Apa Itu Zero Trust Security?", "id": "Model Keamanan, Verifikasi Setiap Akses." },
{ "en": "Apa Itu Phreaking?", "id": "Eksploitasi Sistem Jaringan Telepon Lama." },
{ "en": "Apa Itu Bahasa Assembly?", "id": "Bahasa Pemrograman Level Sangat Rendah." },
{ "en": "Apa Itu Assembler?", "id": "Penerjemah Kode Assembly Ke Mesin." },
{ "en": "Apa Itu Disassembler?", "id": "Penerjemah Kode Mesin Ke Assembly." },
{ "en": "Apa Itu Decompiler?", "id": "Penerjemah Kode Mesin Ke Bahasa Tinggi." },
{ "en": "Apa Itu Obfuscation (Kode)?", "id": "Membuat Kode Sulit Dibaca Manusia." },
{ "en": "Apa Itu Minification (Kode)?", "id": "Mengecilkan Ukuran Kode Hapus Spasi." },
{ "en": "Apa Itu Transpiler?", "id": "Penerjemah Kode Sumber Ke Sumber." },
{ "en": "Apa Itu Just-In-Time (JIT) Compilation?", "id": "Kompilasi Kode Program Saat Eksekusi." },
{ "en": "Apa Itu Ahead-Of-Time (AOT) Compilation?", "id": "Kompilasi Kode Program Sebelum Eksekusi." },
{ "en": "Apa Itu Memory Management?", "id": "Proses Alokasi Pengelolaan Memori Komputer." },
{ "en": "Apa Itu Null Pointer Exception?", "id": "Error Program Mengakses Pointer Null." },
{ "en": "Apa Itu Buffer Overflow?", "id": "Data Melebihi Kapasitas Buffer Memori." },
{ "en": "Apa Itu Stack (Memori)?", "id": "Area Memori Alokasi Data Lokal." },
{ "en": "Apa Itu Heap (Memori)?", "id": "Area Memori Alokasi Data Dinamis." },
{ "en": "Perbedaan Stack Dan Heap?", "id": "Stack Statis Cepat, Heap Dinamis Lambat." },
{ "en": "Apa Itu Virtual Address Space?", "id": "Ruang Alamat Memori Virtual Proses." },
{ "en": "Apa Itu Memory Mapping?", "id": "Pemetaan Alamat Virtual Ke Fisik." },
{ "en": "Apa Itu Web Browser Engine?", "id": "Komponen Inti Render Halaman Web." },
{ "en": "Apa Itu Blink (Engine)?", "id": "Browser Engine Digunakan Google Chrome." },
{ "en": "Apa Itu Gecko (Engine)?", "id": "Browser Engine Digunakan Firefox." },
{ "en": "Apa Itu WebKit (Engine)?", "id": "Browser Engine Digunakan Apple Safari." },
{ "en": "Apa Itu Browser Sandbox?", "id": "Lingkungan Isolasi Keamanan Tab Browser." },
{ "en": "Apa Itu DOM Tree?", "id": "Struktur Pohon Objek Halaman HTML." },
{ "en": "Apa Itu CSSOM (CSS Object Model)?", "id": "Struktur Pohon Objek Gaya CSS." },
{ "en": "Apa Itu Render Tree?", "id": "Gabungan DOM Dan CSSOM." },
{ "en": "Apa Itu Painting (Browser)?", "id": "Proses Menggambar Piksel Ke Layar." },
{ "en": "Apa Itu Reflow (Layout)?", "id": "Perhitungan Ulang Posisi Elemen Halaman." },
{ "en": "Apa Itu Repaint?", "id": "Penggambaran Ulang Elemen Halaman." },
{ "en": "Apa Itu Critical Rendering Path?", "id": "Langkah Optimasi Render Halaman Cepat." },
{ "en": "Apa Itu Time to First Byte (TTFB)?", "id": "Waktu Tunggu Respon Byte Pertama." },
{ "en": "Apa Itu First Contentful Paint (FCP)?", "id": "Waktu Konten Pertama Tampil Layar." },
{ "en": "Apa Itu Largest Contentful Paint (LCP)?", "id": "Waktu Elemen Terbesar Tampil Layar." },
{ "en": "Apa Itu First Input Delay (FID)?", "id": "Waktu Respon Interaksi Pengguna Pertama." },
{ "en": "Apa Itu Cumulative Layout Shift (CLS)?", "id": "Ukuran Stabilitas Visual Halaman Web." },
{ "en": "Apa Itu Core Web Vitals?", "id": "Metrik Google Pengalaman Pengguna (LCP, FID, CLS)." },
{ "en": "Apa Itu Lazy Loading?", "id": "Menunda Pemuatan Aset Tidak Penting." },
{ "en": "Apa Itu Preloading (Aset)?", "id": "Memuat Aset Prioritas Tinggi Dahulu." },
{ "en": "Apa Itu Prefetching (Aset)?", "id": "Memuat Aset Kemungkinan Dibutuhkan Nanti." },
{ "en": "Apa Itu Tree Shaking?", "id": "Proses Menghapus Kode Tidak Terpakai." },
{ "en": "Apa Itu Bundling (Web)?", "id": "Menggabungkan Beberapa File Menjadi Satu." },
{ "en": "Apa Itu Web Worker?", "id": "Skrip JavaScript Latar Belakang Browser." },
{ "en": "Apa Itu Service Worker?", "id": "Skrip Proxy Latar Belakang (Offline)." },
{ "en": "Apa Itu Progressive Web App (PWA)?", "id": "Aplikasi Web Fitur Mirip Native." },
{ "en": "Apa Itu WebAssembly (WASM)?", "id": "Format Kode Biner Performa Tinggi Web." },
{ "en": "Apa Itu Headless Browser?", "id": "Browser Web Tanpa Antarmuka Grafis." },
{ "en": "Apa Itu Web Scraping?", "id": "Proses Ekstraksi Data Otomatis Website." },
{ "en": "Apa Itu Data Wrangling?", "id": "Proses Membersihkan Mengubah Data Mentah." },
{ "en": "Apa Itu Data Governance?", "id": "Tata Kelola Manajemen Aset Data." },
{ "en": "Apa Itu Data Lineage?", "id": "Jejak Alur Asal Muasal Data." },
{ "en": "Apa Itu Data Provenance?", "id": "Riwayat Detail Asal Usul Data." },
{ "en": "Apa Itu Data Steward?", "id": "Penanggung Jawab Kualitas Aset Data." },
{ "en": "Apa Itu Master Data Management (MDM)?", "id": "Manajemen Data Referensi Inti Bisnis." },
{ "en": "Apa Itu Relasi One-To-One?", "id": "Satu Entitas Terhubung Satu Entitas." },
{ "en": "Apa Itu Relasi One-To-Many?", "id": "Satu Entitas Terhubung Banyak Entitas." },
{ "en": "Apa Itu Relasi Many-To-Many?", "id": "Banyak Entitas Terhubung Banyak Entitas." },
{ "en": "Apa Itu Junction Table (Database)?", "id": "Tabel Perantara Relasi Many-To-Many." },
{ "en": "Apa Itu Database View?", "id": "Tabel Virtual Hasil Kueri SQL." },
{ "en": "Apa Itu Materialized View?", "id": "View Menyimpan Hasil Fisik Data." },
{ "en": "Apa Itu Query Optimizer?", "id": "Komponen Database Perencana Eksekusi Kueri." },
{ "en": "Apa Itu Execution Plan (SQL)?", "id": "Rencana Langkah Eksekusi Kueri Database." },
{ "en": "Apa Itu Database Deadlock?", "id": "Dua Transaksi Saling Mengunci Menunggu." },
{ "en": "Apa Itu Concurrency Control (Database)?", "id": "Manajemen Kontrol Akses Data Bersamaan." },
{ "en": "Apa Itu Pessimistic Concurrency?", "id": "Mengunci Data Mencegah Konflik Awal." },
{ "en": "Apa Itu Optimistic Concurrency?", "id": "Memeriksa Konflik Saat Proses Simpan." },
{ "en": "Apa Itu Database Isolation Level?", "id": "Tingkat Isolasi Transaksi Database." },
{ "en": "Apa Itu Read Uncommitted?", "id": "Level Isolasi Terendah, Baca Data Kotor." },
{ "en": "Apa Itu Read Committed?", "id": "Level Isolasi, Hanya Baca Data Commit." },
{ "en": "Apa Itu Repeatable Read?", "id": "Level Isolasi, Baca Ulang Data Sama." },
{ "en": "Apa Itu Serializable?", "id": "Level Isolasi Tertinggi, Transaksi Serial." },
{ "en": "Apa Itu Phantom Read?", "id": "Masalah Baris Baru Muncul Transaksi." },
{ "en": "Apa Itu Dirty Read?", "id": "Masalah Membaca Data Belum Di-Commit." },
{ "en": "Apa Itu Non-Repeatable Read?", "id": "Masalah Data Berubah Transaksi Berjalan." },
{ "en": "Apa Itu OLTP (Online Transaction Processing)?", "id": "Sistem Database Pemrosesan Transaksi Cepat." },
{ "en": "Apa Itu OLAP (Online Analytical Processing)?", "id": "Sistem Database Pemrosesan Analitik Kompleks." },
{ "en": "Perbedaan OLTP Dan OLAP?", "id": "OLTP Transaksi Cepat, OLAP Analisis." },
{ "en": "Apa Itu Data Mart?", "id": "Subset Data Warehouse Departemen Spesifik." },
{ "en": "Apa Itu Star Schema?", "id": "Model Data Warehouse (Tabel Fakta, Dimensi)." },
{ "en": "Apa Itu Snowflake Schema?", "id": "Model Star Schema, Dimensi Normalisasi." },
{ "en": "Apa Itu Fact Table?", "id": "Tabel Pusat Penyimpan Ukuran Kuantitatif." },
{ "en": "Apa Itu Dimension Table?", "id": "Tabel Penyimpan Atribut Deskriptif Konteks." },
{ "en": "Apa Itu Compile-Time Error?", "id": "Error Terdeteksi Saat Kompilasi Kode." },
{ "en": "Apa Itu Runtime Error?", "id": "Error Terjadi Saat Program Berjalan." },
{ "en": "Apa Itu Logical Error?", "id": "Program Berjalan, Hasil Logika Salah." },
{ "en": "Apa Itu Paradigma Pemrograman?", "id": "Gaya Pendekatan Penulisan Program." },
{ "en": "Apa Itu Pemrograman Prosedural?", "id": "Paradigma Berbasis Urutan Prosedur." },
{ "en": "Apa Itu Pemrograman Fungsional?", "id": "Paradigma Berbasis Evaluasi Fungsi Murni." },
{ "en": "Apa Itu Pemrograman Deklaratif?", "id": "Paradigma Menjelaskan Hasil, Bukan Cara." },
{ "en": "Apa Itu Pemrograman Imperatif?", "id": "Paradigma Menjelaskan Langkah Perintah." },
{ "en": "Apa Itu Command 'wc' (Linux)?", "id": "Menghitung Baris, Kata, Karakter File." },
{ "en": "Apa Itu Command 'sort' (Linux)?", "id": "Mengurutkan Baris Teks File." },
{ "en": "Apa Itu Command 'uniq' (Linux)?", "id": "Melaporkan Menghapus Baris Teks Duplikat." },
{ "en": "Apa Itu Command 'diff' (Linux)?", "id": "Membandingkan Perbedaan Dua File Teks." },
{ "en": "Apa Itu Command 'head' (Linux)?", "id": "Menampilkan Bagian Awal File Teks." },
{ "en": "Apa Itu Command 'tail' (Linux)?", "id": "Menampilkan Bagian Akhir File Teks." },
{ "en": "Apa Itu Command 'alias' (CLI)?", "id": "Membuat Nama Pintas Perintah Kustom." },
{ "en": "Apa Itu Perintah 'history' (CLI)?", "id": "Menampilkan Riwayat Perintah Digunakan." },
{ "en": "Apa Itu Perintah 'nohup' (Linux)?", "id": "Menjalankan Perintah Lanjut Setelah Logout." },
{ "en": "Apa Itu Perintah 'jobs' (Linux)?", "id": "Menampilkan Tugas Berjalan Latar Belakang." },
{ "en": "Apa Itu Perintah 'fg' (Linux)?", "id": "Membawa Tugas Latar Ke Foreground." },
{ "en": "Apa Itu Perintah 'bg' (Linux)?", "id": "Menjalankan Tugas Terhenti Ke Latar Belakang." },
{ "en": "Apa Itu Intranet?", "id": "Jaringan Internal Pribadi Organisasi Perusahaan." },
{ "en": "Apa Itu Extranet?", "id": "Intranet Dibuka Pihak Ketiga Eksternal." },
{ "en": "Apa Itu Kabel Koaksial?", "id": "Kabel Jaringan Konduktor Tembaga Pusat." },
{ "en": "Apa Itu Kabel Twisted Pair?", "id": "Kabel Pasangan Berpilin (Contoh: Ethernet)." },
{ "en": "Apa Itu STP (Shielded Twisted Pair)?", "id": "Kabel Twisted Pair Lapisan Pelindung." },
{ "en": "Apa Itu UTP (Unshielded Twisted Pair)?", "id": "Kabel Twisted Pair Tanpa Pelindung." },
{ "en": "Apa Itu Crosstalk (Jaringan)?", "id": "Interferensi Gangguan Antar Kabel Berdekatan." },
{ "en": "Apa Itu Atenuasi (Sinyal)?", "id": "Pelemahan Kekuatan Sinyal Jarak Jauh." },
{ "en": "Apa Itu Repeater?", "id": "Perangkat Penguat Sinyal Jaringan Kembali." },
{ "en": "Apa Itu Bridge (Jaringan)?", "id": "Penghubung Dua Segmen Jaringan Lapis 2." },
{ "en": "Apa Itu Middleware?", "id": "Perangkat Lunak Perantara Antar Aplikasi." },
{ "en": "Apa Itu DAC (Discretionary Access Control)?", "id": "Kontrol Akses Kebijakan Ditentukan Pemilik." },
{ "en": "Apa Itu MAC (Mandatory Access Control)?", "id": "Kontrol Akses Aturan Sistem Keamanan." },
{ "en": "Apa Itu RBAC (Role-Based Access Control)?", "id": "Kontrol Akses Berdasarkan Peran Jabatan." },
{ "en": "Apa Itu ABAC (Attribute-Based Access Control)?", "id": "Kontrol Akses Berbasis Atribut Subjek." },
{ "en": "Apa Itu Backup Penuh (Full)?", "id": "Menyalin Semua Data Setiap Kali." },
{ "en": "Apa Itu Backup Inkremental (Incremental)?", "id": "Menyalin Data Berubah Sejak Backup Terakhir." },
{ "en": "Apa Itu Backup Diferensial (Differential)?", "id": "Menyalin Data Berubah Sejak Backup Penuh." },
{ "en": "Kelebihan Backup Inkremental?", "id": "Cepat, Ukuran File Kecil Harian." },
{ "en": "Kekurangan Backup Inkremental?", "id": "Pemulihan Lambat, Butuh Semua File." },
{ "en": "Kelebihan Backup Diferensial?", "id": "Pemulihan Cepat (Butuh Dua File)." },
{ "en": "Kekurangan Backup Diferensial?", "id": "File Harian Tumbuh Membesar." },
{ "en": "Apa Itu RAID 6?", "id": "Striping Dengan Dua Blok Paritas." },
{ "en": "Apa Itu RAID 50?", "id": "Kombinasi Striping (RAID 0) Paritas (RAID 5)." },
{ "en": "Apa Itu RAID 0+1?", "id": "Kombinasi Mirror (RAID 1) Striping (RAID 0)." },
{ "en": "Apa Itu Hot Spare (RAID)?", "id": "Disk Cadangan Otomatis Gantikan Gagal." },
{ "en": "Apa Itu Business Analyst (BA)?", "id": "Analis Penjembatan Kebutuhan Bisnis TI." },
{ "en": "Apa Itu Technical Architect?", "id": "Perancang Solusi Teknis Sistem TI." },
{ "en": "Apa Itu QA Lead?", "id": "Pemimpin Tim Penjamin Kualitas Produk." },
{ "en": "Apa Itu Enterprise Architect?", "id": "Perancang Arsitektur TI Keseluruhan Perusahaan." },
{ "en": "Apa Itu Solutions Architect?", "id": "Perancang Solusi Spesifik Masalah Bisnis." },
{ "en": "Apa Itu Command 'awk' (Linux)?", "id": "Alat Pemroses Teks Pola Lanjutan." },
{ "en": "Apa Itu Command 'sed' (Linux)?", "id": "Stream Editor Mengedit Teks Aliran." },
{ "en": "Apa Itu Shell Prompt?", "id": "Tanda Tunggu Input Perintah CLI." },
{ "en": "Apa Itu Command 'touch' (Linux)?", "id": "Membuat File Kosong Memperbarui Waktu." },
{ "en": "Apa Itu Command 'cal' (Linux)?", "id": "Menampilkan Kalender Bulan Terminal." },
{ "en": "Apa Itu Command 'uptime' (Linux)?", "id": "Menampilkan Waktu Hidup Sistem (Uptime)." },
{ "en": "Apa Itu Command 'who' (Linux)?", "id": "Menampilkan Daftar Pengguna Login." },
{ "en": "Apa Itu Command 'which' (Linux)?", "id": "Menampilkan Lokasi Path File Perintah." },
{ "en": "Apa Itu Command 'whereis' (Linux)?", "id": "Mencari Lokasi Biner Source Manual." },
{ "en": "Apa Itu Command 'locate' (Linux)?", "id": "Mencari File Cepat Database Sistem." },
{ "en": "Apa Itu Perintah 'shutdown -h'?", "id": "Mematikan Sistem (Halt) Sekarang." },
{ "en": "Apa Itu Perintah 'shutdown -r'?", "id": "Memulai Ulang Sistem (Reboot) Sekarang." },
{ "en": "Apa Itu Standar ANSI (American National Standards Institute)?", "id": "Organisasi Standarisasi Nasional Amerika." },
{ "en": "Apa Itu Standar ISO (International Organization for Standardization)?", "id": "Organisasi Standarisasi Internasional Global." },
{ "en": "Apa Itu Standar IEEE (Institute of Electrical and Electronics Engineers)?", "id": "Organisasi Standar Profesional Teknik." },
{ "en": "Apa Itu IETF (Internet Engineering Task Force)?", "id": "Organisasi Standar Protokol Internet (RFC)." },
{ "en": "Apa Itu RFC (Request for Comments)?", "id": "Dokumen Publikasi Standar Internet IETF." },
{ "en": "Apa Itu W3C (World Wide Web Consortium)?", "id": "Organisasi Standar Utama World Wide Web." },
{ "en": "Apa Itu Format Audio MP3?", "id": "Format Kompresi Audio Lossy Populer." },
{ "en": "Apa Itu Format Audio AAC?", "id": "Format Audio Kompresi Lossy (Apple)." },
{ "en": "Apa Itu Format Audio FLAC?", "id": "Format Kompresi Audio Lossless Gratis." },
{ "en": "Apa Itu Format Audio WAV?", "id": "Format Audio Tidak Terkompresi Windows." },
{ "en": "Apa Itu Format Audio AIFF?", "id": "Format Audio Tidak Terkompresi Apple." },
{ "en": "Apa Itu Format Video MP4?", "id": "Format Kontainer Video Audio Populer." },
{ "en": "Apa Itu Format Video AVI?", "id": "Format Kontainer Video Lama Microsoft." },
{ "en": "Apa Itu Format Video MKV?", "id": "Format Kontainer Fleksibel Open Source." },
{ "en": "Apa Itu Format Video MOV?", "id": "Format Kontainer Video Apple QuickTime." },
{ "en": "Apa Itu Format Video WMV?", "id": "Format Video Kompresi Microsoft Windows." },
{ "en": "Apa Itu Kodek (Codec)?", "id": "Enkoder Dekoder Kompresi Data Media." },
{ "en": "Apa Itu Kodek H.264 (AVC)?", "id": "Standar Kompresi Video Populer Umum." },
{ "en": "Apa Itu Kodek H.265 (HEVC)?", "id": "Standar Kompresi Video Efisien (Baru)." },
{ "en": "Apa Itu Bitrate (Media)?", "id": "Jumlah Bit Data Diproses Detik." },
{ "en": "Apa Itu Variable Bitrate (VBR)?", "id": "Bitrate Berubah Sesuai Kompleksitas Media." },
{ "en": "Apa Itu Constant Bitrate (CBR)?", "id": "Bitrate Tetap Stabil Selama Media." },
{ "en": "Apa Itu Sample Rate (Audio)?", "id": "Jumlah Sampel Audio Diambil Detik." },
{ "en": "Apa Itu Bit Depth (Audio)?", "id": "Jumlah Bit Informasi Per Sampel Audio." },
{ "en": "Apa Itu Motherboard Standoff?", "id": "Sekrup Penyangga Pemasangan Motherboard Casing." },
{ "en": "Apa Itu I/O Shield?", "id": "Pelat Logam Penutup Port Belakang." },
{ "en": "Apa Itu Kabel Jumper (PC)?", "id": "Konektor Kecil Pengaturan Motherboard." },
{ "en": "Apa Itu Kabel SATA?", "id": "Kabel Transfer Data Drive SATA." },
{ "en": "Apa Itu Kabel Daya SATA?", "id": "Kabel Daya Listrik Drive SATA." },
{ "en": "Apa Itu Konektor 24-Pin ATX?", "id": "Konektor Daya Utama PSU Motherboard." },
{ "en": "Apa Itu Konektor 8-Pin (4+4) CPU?", "id": "Konektor Daya Tambahan CPU Motherboard." },
{ "en": "Apa Itu Konektor 6+2 Pin PCIe?", "id": "Konektor Daya Tambahan Kartu Grafis." },
{ "en": "Apa Itu M.2 Slot?", "id": "Slot Konektor SSD Ringkas Motherboard." },
{ "en": "Apa Itu NVMe (Non-Volatile Memory Express)?", "id": "Protokol SSD Cepat Melalui PCIe." },
{ "en": "Apa Itu AHCI (Advanced Host Controller Interface)?", "id": "Standar Mode Operasi Drive SATA." },
{ "en": "Apa Itu Mode IDE (PATA)?", "id": "Mode Kompatibilitas Drive Lama." },
{ "en": "Apa Itu Sinkronisasi Data?", "id": "Proses Menjaga Konsistensi Data." },
{ "en": "Apa Itu Cache?", "id": "Memori Penyimpanan Sementara Akses Cepat." },
{ "en": "Apa Itu Cache CPU?", "id": "Memori Cache Internal Prosesor." },
{ "en": "Apa Itu Cache Web?", "id": "Menyimpan Salinan Halaman Web Sementara." },
{ "en": "Apa Itu Cache Browser?", "id": "Cache Web Disimpan Perangkat Klien." },
{ "en": "Apa Itu Cache Server?", "id": "Cache Web Disimpan Server Proxy." },
{ "en": "Apa Itu Purge Cache?", "id": "Proses Menghapus Data Cache." },
{ "en": "Apa Itu Cache Hit?", "id": "Data Ditemukan Didalam Cache." },
{ "en": "Apa Itu Cache Miss?", "id": "Data Tidak Ditemukan Didalam Cache." },
{ "en": "Apa Itu Latency?", "id": "Waktu Tunda Pengiriman Data Jaringan." },
{ "en": "Apa Itu Jitter?", "id": "Variasi Waktu Tunda Paket Data." },
{ "en": "Apa Itu Packet Loss?", "id": "Paket Data Hilang Selama Transmisi." },
{ "en": "Apa Itu Bandwidth?", "id": "Kapasitas Maksimal Transfer Data Jaringan." },
{ "en": "Apa Itu Throughput?", "id": "Kapasitas Transfer Data Aktual Nyata." },
{ "en": "Apa Itu Quality of Service (QoS)?", "id": "Manajemen Kualitas Kinerja Jaringan." },
{ "en": "Apa Itu Service Level Agreement (SLA)?", "id": "Perjanjian Tingkat Layanan Kontrak." },
{ "en": "Apa Itu Uptime?", "id": "Waktu Sistem Layanan Beroperasi." },
{ "en": "Apa Itu Downtime?", "id": "Waktu Sistem Layanan Tidak Beroperasi." },
{ "en": "Apa Itu Ketersediaan (Availability)?", "id": "Persentase Waktu Layanan Tersedia." },
{ "en": "Apa Itu High Availability (HA)?", "id": "Sistem Ketersediaan Tinggi Minim Downtime." },
{ "en": "Apa Itu Failover?", "id": "Pengalihan Otomatis Sistem Cadangan." },
{ "en": "Apa Itu Load Balancing?", "id": "Distribusi Beban Trafik Antar Server." },
{ "en": "Apa Itu Redundansi?", "id": "Duplikasi Komponen Sistem Cadangan." },
{ "en": "Apa Itu Single Point of Failure (SPOF)?", "id": "Satu Titik Kegagalan Rusak Sistem." },
{ "en": "Apa Itu Disaster Recovery (DR)?", "id": "Pemulihan Bencana Sistem Teknologi Informasi." },
{ "en": "Apa Itu Business Continuity Plan (BCP)?", "id": "Rencana Keberlangsungan Operasi Bisnis." },
{ "en": "Apa Itu Recovery Time Objective (RTO)?", "id": "Target Waktu Maksimal Pemulihan Sistem." },
{ "en": "Apa Itu Recovery Point Objective (RPO)?", "id": "Target Toleransi Maksimal Kehilangan Data." },
{ "en": "Apa Itu Hot Site (DR)?", "id": "Situs Cadangan Penuh Siap Pakai." },
{ "en": "Apa Itu Cold Site (DR)?", "id": "Situs Cadangan Infrastruktur Dasar Kosong." },
{ "en": "Apa Itu Warm Site (DR)?", "id": "Situs Cadangan Sebagian Siap Pakai." },
{ "en": "Apa Itu SAN (Storage Area Network)?", "id": "Jaringan Penyimpanan Data Level Blok." },
{ "en": "Apa Itu NAS (Network-Attached Storage)?", "id": "Penyimpanan Jaringan Level File." },
{ "en": "Perbedaan SAN Dan NAS?", "id": "SAN Blok, NAS File." },
{ "en": "Apa Itu iSCSI (Internet Small Computer System Interface)?", "id": "Protokol SAN Berbasis Jaringan IP." },
{ "en": "Apa Itu Fibre Channel (FC)?", "id": "Protokol Jaringan Kecepatan Tinggi SAN." },
{ "en": "Apa Itu Zoning (SAN)?", "id": "Membatasi Akses Port Switch SAN." },
{ "en": "Apa Itu LUN (Logical Unit Number)?", "id": "Nomor Identifikasi Perangkat Penyimpanan Logis." },
{ "en": "Apa Itu Virtualisasi Penyimpanan?", "id": "Menggabungkan Penyimpanan Fisik Logis." },
{ "en": "Apa Itu Thin Provisioning?", "id": "Alokasi Ruang Penyimpanan Sesuai Kebutuhan." },
{ "en": "Apa Itu Thick Provisioning?", "id": "Alokasi Ruang Penyimpanan Penuh Awal." },
{ "en": "Apa Itu Snapshot (Penyimpanan)?", "id": "Salinan Tampilan Data Waktu Tertentu." },
{ "en": "Apa Itu Replikasi Data?", "id": "Proses Menyalin Data Antar Lokasi." },
{ "en": "Apa Itu Replikasi Sinkron?", "id": "Penulisan Data Menunggu Konfirmasi Target." },
{ "en": "Apa Itu Replikasi Asinkron?", "id": "Penulisan Data Tidak Menunggu Target." },
{ "en": "Apa Itu Data Archiving?", "id": "Proses Penyimpanan Data Jangka Panjang." },
{ "en": "Apa Itu Data Tiering?", "id": "Memindah Data Antar Level Penyimpanan." },
{ "en": "Apa Itu Object Storage?", "id": "Penyimpanan Data Sebagai Objek (Cloud)." },
{ "en": "Apa Itu Block Storage?", "id": "Penyimpanan Data Level Blok (SAN)." },
{ "en": "Apa Itu File Storage?", "id": "Penyimpanan Data Hirarki File (NAS)." },
{ "en": "Apa Itu Software-Defined Storage (SDS)?", "id": "Penyimpanan Dikelola Perangkat Lunak." },
{ "en": "Apa Itu Hyper-Converged Infrastructure (HCI)?", "id": "Infrastruktur Gabungan Komputasi Penyimpanan Jaringan." },
{ "en": "Apa Itu Mainframe?", "id": "Komputer Besar Pemrosesan Data Masif." },
{ "en": "Apa Itu Supercomputer?", "id": "Komputer Tercepat Perhitungan Ilmiah." },
{ "en": "Apa Itu Batch Processing?", "id": "Pemrosesan Tugas Sekaligus Tanpa Interaksi." },
{ "en": "Apa Itu Real-Time Processing?", "id": "Pemrosesan Data Instan Saat Diterima." },
{ "en": "Apa Itu Command 'du' (Disk Usage)?", "id": "Menampilkan Ukuran Penggunaan File Direktori." },
{ "en": "Apa Itu Command 'df' (Disk Free)?", "id": "Menampilkan Sisa Ruang Disk Sistem." },
{ "en": "Apa Itu Command 'fdisk' (Linux)?", "id": "Alat Manajemen Partisi Disk CLI." },
{ "en": "Apa Itu Command 'mount' (Linux)?", "id": "Menghubungkan File System Ke Direktori." },
{ "en": "Apa Itu Command 'umount' (Linux)?", "id": "Melepas Hubungan File System Direktori." },
{ "en": "Apa Itu File '/etc/fstab' (Linux)?", "id": "File Konfigurasi Mounting Disk Otomatis." },
{ "en": "Apa Itu Inode (Linux)?", "id": "Struktur Data Penyimpan Metadata File." },
{ "en": "Apa Itu Hard Link (Linux)?", "id": "Nama File Lain Menunjuk Inode Sama." },
{ "en": "Apa Itu Soft Link (Symbolic Link)?", "id": "File Pintasan Menunjuk Ke Nama File." },
{ "en": "Perbedaan Hard Link Soft Link?", "id": "Hard Link Inode, Soft Link Nama." },
{ "en": "Apa Itu Command 'ln' (Linux)?", "id": "Perintah Membuat Tautan (Link) File." },
{ "en": "Apa Itu Command 'lsof' (List Open Files)?", "id": "Menampilkan Daftar File Terbuka Sistem." },
{ "en": "Apa Itu Command 'nc' (netcat)?", "id": "Alat Bantu Jaringan Serbaguna CLI." },
{ "en": "Apa Itu Command 'tcpdump' (Linux)?", "id": "Alat Analisis Penampil Paket Jaringan." },
{ "en": "Apa Itu Wireshark?", "id": "Alat Analisis Protokol Jaringan Grafis." },
{ "en": "Apa Itu Nmap (Network Mapper)?", "id": "Alat Pemindai Jaringan Port Security." },
{ "en": "Apa Itu Tanda '>/dev/null'?", "id": "Mengalihkan Output Standar Ke Kosong." },
{ "en": "Apa Itu Tanda '2>&1'?", "id": "Mengalihkan Standard Error Ke Standard Output." },
{ "en": "Apa Itu Standard Input (stdin)?", "id": "Aliran Input Standar (Keyboard)." },
{ "en": "Apa Itu Standard Output (stdout)?", "id": "Aliran Output Standar (Layar)." },
{ "en": "Apa Itu Standard Error (stderr)?", "id": "Aliran Output Error Standar (Layar)." },
{ "en": "Apa Itu Pipa '|' (CLI)?", "id": "Menyalurkan Output Perintah Ke Input." },
{ "en": "Apa Itu Skrip Shell?", "id": "Kumpulan Perintah Otomatisasi Shell." },
{ "en": "Apa Itu Shebang '#!/bin/bash'?", "id": "Baris Pertama Penentu Interpreter Skrip." },
{ "en": "Apa Itu Environment Variable?", "id": "Variabel Dinamis Konfigurasi Lingkungan Shell." },
{ "en": "Apa Itu Variabel '$PATH'?", "id": "Variabel Lingkungan Daftar Direktori Perintah." },
{ "en": "Apa Itu Command 'export' (Shell)?", "id": "Mengatur Variabel Lingkungan Sesi Turunan." },
{ "en": "Apa Itu File '.bash_profile'?", "id": "File Konfigurasi Shell Login Bash." },
{ "en": "Apa Itu File '.bashrc'?", "id": "File Konfigurasi Shell Interaktif Bash." },
{ "en": "Apa Itu Command 'source' (Shell)?", "id": "Menjalankan Skrip Konfigurasi Sesi Saat Ini." },
{ "en": "Apa Itu Cron (Linux)?", "id": "Layanan Penjadwal Tugas Otomatis Linux." },
{ "en": "Apa Itu Crontab?", "id": "File Teks Konfigurasi Penjadwalan Cron." },
{ "en": "Apa Itu 'at' (Command Linux)?", "id": "Menjalankan Perintah Satu Kali Waktu Nanti." },
{ "en": "Apa Itu Command 'killall' (Linux)?", "id": "Menghentikan Proses Berdasarkan Nama Program." },
{ "en": "Apa Itu Sinyal 'SIGKILL' (9)?", "id": "Sinyal Paksa Menghentikan Proses." },
{ "en": "Apa Itu Sinyal 'SIGTERM' (15)?", "id": "Sinyal Meminta Proses Berhenti Normal." },
{ "en": "Apa Itu Proses Zombie (OS)?", "id": "Proses Selesai, Masih Ada Tabel Proses." },
{ "en": "Apa Itu Proses Orphan (OS)?", "id": "Proses Induk Mati, Diadopsi 'init'." },
{ "en": "Apa Itu 'init' (Proses OS)?", "id": "Proses Pertama (PID 1) Induk Semua." },
{ "en": "Apa Itu Systemd (Linux)?", "id": "Manajer Sistem Layanan Modern Linux." },
{ "en": "Apa Itu Runlevel (Linux Lama)?", "id": "Mode Operasi Sistem Linux Lama." },
{ "en": "Apa Itu Layanan 'syslog' (Linux)?", "id": "Standar Pencatatan Log Sistem Terpusat." },
{ "en": "Apa Itu 'dmesg' (Command Linux)?", "id": "Menampilkan Pesan Log Kernel Driver." },
{ "en": "Apa Itu Command 'lspci' (Linux)?", "id": "Menampilkan Daftar Perangkat Bus PCI." },
{ "en": "Apa Itu Command 'lsusb' (Linux)?", "id": "Menampilkan Daftar Perangkat Bus USB." },
{ "en": "Apa Itu Command 'lscpu' (Linux)?", "id": "Menampilkan Informasi Arsitektur CPU." },
{ "en": "Apa Itu Command 'modprobe' (Linux)?", "id": "Menambah Menghapus Modul Kernel Linux." },
{ "en": "Apa Itu Command 'lsmod' (Linux)?", "id": "Menampilkan Status Modul Kernel Linux." },
{ "en": "Apa Itu Command 'uname -r'?", "id": "Menampilkan Versi Rilis Kernel Linux." },
{ "en": "Apa Itu Command 'uname -a'?", "id": "Menampilkan Semua Informasi Sistem (uname)." },
{ "en": "Apa Itu Kernel Linux?", "id": "Inti Utama Sistem Operasi Linux." },
{ "en": "Apa Itu Distro Linux?", "id": "Varian Sistem Operasi Berbasis Linux." },
{ "en": "Contoh Distro Linux Populer?", "id": "Ubuntu, Debian, Fedora, CentOS." },
{ "en": "Apa Itu 'apt' (Advanced Package Tool)?", "id": "Manajer Paket Debian Ubuntu." },
{ "en": "Apa Itu 'dpkg' (Debian Package)?", "id": "Manajer Paket Level Rendah Debian." },
{ "en": "Apa Itu 'rpm' (Red Hat Package Manager)?", "id": "Manajer Paket Format Red Hat." },
{ "en": "Apa Itu 'yum' (Yellowdog Updater, Modified)?", "id": "Manajer Paket RHEL CentOS Lama." },
{ "en": "Apa Itu 'dnf' (Dandified YUM)?", "id": "Manajer Paket Modern RHEL Fedora." },
{ "en": "Apa Itu Repositori Paket?", "id": "Server Penyimpanan Paket Perangkat Lunak." },
{ "en": "Apa Itu PPA (Personal Package Archive)?", "id": "Repositori Paket Komunitas Ubuntu." },
{ "en": "Apa Itu Kompilasi Dari Sumber?", "id": "Membangun Program Dari Source Code." },
{ "en": "Apa Itu Perintah 'make' (Linux)?", "id": "Alat Otomatisasi Proses Kompilasi." },
{ "en": "Apa Itu Makefile?", "id": "File Konfigurasi Instruksi Perintah 'make'." },
{ "en": "Apa Itu Command 'configure'?", "id": "Skrip Konfigurasi Build Source Code." },
{ "en": "Apa Itu GUI (Graphical User Interface)?", "id": "Antarmuka Pengguna Berbasis Grafis Visual." },
{ "en": "Apa Itu CLI (Command-Line Interface)?", "id": "Antarmuka Pengguna Berbasis Teks Perintah." },
{ "en": "Apa Itu Desktop Environment (DE)?", "id": "Kumpulan GUI Lengkap Linux." },
{ "en": "Contoh Desktop Environment?", "id": "GNOME, KDE Plasma, XFCE." },
{ "en": "Apa Itu Window Manager (WM)?", "id": "Program Pengelola Jendela Tampilan Grafis." },
{ "en": "Apa Itu X11 (X Window System)?", "id": "Protokol Sistem Jendela Dasar Linux." },
{ "en": "Apa Itu Wayland?", "id": "Protokol Server Tampilan Pengganti X11." },
{ "en": "Apa Itu Bash (Bourne Again Shell)?", "id": "Shell Baris Perintah Standar Linux." },
{ "en": "Apa Itu Zsh (Z Shell)?", "id": "Shell Alternatif Populer Fitur Tambahan." },
{ "en": "Apa Itu PowerShell?", "id": "Shell Baris Perintah Canggih Microsoft." },
{ "en": "Apa Itu Command Prompt (CMD)?", "id": "Shell Baris Perintah Lama Windows." },
{ "en": "Apa Itu Regex (Regular Expression)?", "id": "Ekspresi Pola Pencarian Teks String." },
{ "en": "Apa Itu Metakarakter (Regex)?", "id": "Karakter Khusus Makna Pola Regex." },
{ "en": "Contoh Metakarakter Regex?", "id": "Bintang (*), Titik (.), Plus (+)." },
{ "en": "Apa Itu Quantifier (Regex)?", "id": "Penentu Jumlah Kemunculan Karakter." },
{ "en": "Apa Itu Character Class (Regex)?", "id": "Set Karakter Spesifik (Contoh: [a-z])." },
{ "en": "Apa Itu Anchor (Regex)?", "id": "Penanda Posisi Awal (^) Akhir ($)." },
{ "en": "Apa Itu Escaping (Regex)?", "id": "Memperlakukan Metakarakter Sebagai Literal (\\.)." },
{ "en": "Apa Itu Grouping (Regex)?", "id": "Mengelompokkan Pola Menggunakan Kurung ()." },
{ "en": "Apa Itu Lookahead (Regex)?", "id": "Pola Pencocokan Tanpa Dikonsumsi." },
{ "en": "Apa Itu Lookbehind (Regex)?", "id": "Pola Pencocokan Dibelakang Posisi Saat Ini." },
{ "en": "Apa Itu Capture Group (Regex)?", "id": "Grup Pola Disimpan Hasilnya." },
{ "en": "Apa Itu Model Waterfall (SDLC)?", "id": "Model Pengembangan Sekuensial Linier." },
{ "en": "Kelebihan Model Waterfall?", "id": "Sederhana, Mudah Dikelola, Dokumentasi Jelas." },
{ "en": "Kekurangan Model Waterfall?", "id": "Kaku, Sulit Berubah, Umpan Balik Lambat." },
{ "en": "Apa Itu Model V (SDLC)?", "id": "Model Waterfall Modifikasi Penekanan Pengujian." },
{ "en": "Apa Itu Model Spiral (SDLC)?", "id": "Model Iteratif Fokus Analisis Risiko." },
{ "en": "Apa Itu Model Agile (SDLC)?", "id": "Model Iteratif Fleksibel Adaptif Perubahan." },
{ "en": "Apa Itu Scrum?", "id": "Kerangka Kerja Manajemen Proyek Agile." },
{ "en": "Apa Itu Extreme Programming (XP)?", "id": "Metodologi Agile Fokus Kualitas Teknis." },
{ "en": "Apa Itu Pair Programming?", "id": "Dua Programmer Bekerja Satu Komputer." },
{ "en": "Apa Itu Test-Driven Development (TDD)?", "id": "Pengembangan Berbasis Penulisan Tes Dahulu." },
{ "en": "Apa Itu Refactoring?", "id": "Memperbaiki Struktur Kode Tanpa Ubah Fungsi." },
{ "en": "Apa Itu User Story?", "id": "Deskripsi Kebutuhan Fitur Sudut Pandang Pengguna." },
{ "en": "Apa Itu Kanban?", "id": "Metode Visual Manajemen Alur Kerja." },
{ "en": "Apa Itu Lean Software Development?", "id": "Metodologi Fokus Nilai, Minimalkan Pemborosan." },
{ "en": "Apa Itu Continuous Integration (CI)?", "id": "Integrasi Pengujian Kode Otomatis Teratur." },
{ "en": "Apa Itu Continuous Delivery (CD)?", "id": "Rilis Perubahan Kode Otomatis Teruji." },
{ "en": "Apa Itu Continuous Deployment (CD)?", "id": "Rilis Otomatis Setiap Perubahan Produksi." },
{ "en": "Apa Itu CI/CD Pipeline?", "id": "Alur Otomatisasi Proses Build, Test, Deploy." },
{ "en": "Apa Itu Jenkins?", "id": "Server Otomatisasi Open Source CI/CD." },
{ "en": "Apa Itu GitLab CI?", "id": "Fitur CI/CD Terintegrasi Platform GitLab." },
{ "en": "Apa Itu GitHub Actions?", "id": "Platform Otomatisasi Alur Kerja GitHub." },
{ "en": "Apa Itu Infrastructure as Code (IaC)?", "id": "Manajemen Infrastruktur TI Melalui Kode." },
{ "en": "Apa Itu Terraform?", "id": "Alat Populer IaC Deklaratif." },
{ "en": "Apa Itu Ansible?", "id": "Alat Manajemen Konfigurasi Otomatisasi." },
{ "en": "Apa Itu Puppet?", "id": "Alat Manajemen Konfigurasi Berbasis Model." },
{ "en": "Apa Itu Chef?", "id": "Alat Manajemen Konfigurasi Berbasis Resep." },
{ "en": "Perbedaan Ansible Dan Terraform?", "id": "Ansible Konfigurasi, Terraform Penyediaan." },
{ "en": "Apa Itu Idempotent (IaC)?", "id": "Operasi Dijalankan Berulang, Hasil Konsisten." },
{ "en": "Apa Itu Mutable Infrastructure?", "id": "Infrastruktur Diperbarui Modifikasi Langsung." },
{ "en": "Apa Itu Immutable Infrastructure?", "id": "Infrastruktur Diganti Baru, Tidak Dimodifikasi." },
{ "en": "Apa Itu Container Image?", "id": "Paket Template Read-Only Container." },
{ "en": "Apa Itu Dockerfile?", "id": "Skrip Teks Instruksi Membangun Docker Image." },
{ "en": "Apa Itu Docker Hub?", "id": "Registry Publik Penyimpanan Docker Image." },
{ "en": "Apa Itu Docker Compose?", "id": "Alat Definisi Menjalankan Aplikasi Multi-Container." },
{ "en": "Apa Itu Kubernetes Cluster?", "id": "Kumpulan Node (Mesin) Orkestrasi K8s." },
{ "en": "Apa Itu Pod (Kubernetes)?", "id": "Unit Terkecil Kubernetes (Grup Container)." },
{ "en": "Apa Itu Node (Kubernetes)?", "id": "Mesin Pekerja (VM/Fisik) Cluster K8s." },
{ "en": "Apa Itu Kubelet?", "id": "Agen Berjalan Setiap Node Kubernetes." },
{ "en": "Apa Itu Kubectl?", "id": "Alat Baris Perintah (CLI) Kubernetes." },
{ "en": "Apa Itu Service (Kubernetes)?", "id": "Abstraksi Jaringan Ekspos Sekelompok Pod." },
{ "en": "Apa Itu Deployment (Kubernetes)?", "id": "Mengelola Pembaruan Replikasi Set Pod." },
{ "en": "Apa Itu ReplicaSet (Kubernetes)?", "id": "Memastikan Jumlah Replika Pod Berjalan." },
{ "en": "Apa Itu Namespace (Kubernetes)?", "id": "Lingkup Virtual Isolasi Sumber Daya Cluster." },
{ "en": "Apa Itu ConfigMap (Kubernetes)?", "id": "Menyimpan Data Konfigurasi Non-Sensitif." },
{ "en": "Apa Itu Secret (Kubernetes)?", "id": "Menyimpan Data Sensitif (Password, Token)." },
{ "en": "Apa Itu Ingress (Kubernetes)?", "id": "Mengelola Akses Eksternal Layanan HTTP/HTTPS." },
{ "en": "Apa Itu Helm (Kubernetes)?", "id": "Manajer Paket Aplikasi Kubernetes." },
{ "en": "Apa Itu Virtualisasi Jaringan?", "id": "Abstraksi Sumber Daya Jaringan Fisik." },
{ "en": "Apa Itu Software-Defined Networking (SDN)?", "id": "Arsitektur Jaringan Pemisahan Kontrol Data." },
{ "en": "Apa Itu Control Plane (SDN)?", "id": "Bagian Logika Pengambilan Keputusan Jaringan." },
{ "en": "Apa Itu Data Plane (SDN)?", "id": "Bagian Penerusan Lalu Lintas Data Jaringan." },
{ "en": "Apa Itu OpenFlow (Protokol)?", "id": "Protokol Komunikasi Standar SDN." },
{ "en": "Apa Itu Network Address Translation (NAT)?", "id": "Mengubah Alamat IP Privat Publik." },
{ "en": "Apa Itu Port Address Translation (PAT)?", "id": "NAT Menggunakan Port Berbeda." },
{ "en": "Apa Itu VLAN (Virtual Local Area Network)?", "id": "Jaringan LAN Logis Terisolasi." },
{ "en": "Apa Itu Trunking (VLAN)?", "id": "Membawa Trafik Multi VLAN Antar Switch." },
{ "en": "Apa Itu Protokol VTP (VLAN Trunking Protocol)?", "id": "Protokol Manajemen VLAN Cisco." },
{ "en": "Apa Itu Inter-VLAN Routing?", "id": "Proses Routing Antar VLAN Berbeda." },
{ "en": "Apa Itu Router on a Stick?", "id": "Metode Inter-VLAN Routing Satu Interface." },
{ "en": "Apa Itu Switch Multilayer?", "id": "Switch Mampu Melakukan Routing (Lapis 3)." },
{ "en": "Apa Itu Spanning Tree Protocol (STP)?", "id": "Protokol Pencegah Looping Jaringan Lapis 2." },
{ "en": "Apa Itu Root Bridge (STP)?", "id": "Switch Referensi Utama Jaringan STP." },
{ "en": "Apa Itu PortFast (STP)?", "id": "Mempercepat Transisi Port STP Ke Host." },
{ "en": "Apa Itu BPDU (Bridge Protocol Data Unit)?", "id": "Paket Data Komunikasi Protokol STP." },
{ "en": "Apa Itu EtherChannel?", "id": "Menggabungkan Port Fisik Menjadi Logis." },
{ "en": "Apa Itu Protokol PAgP (Port Aggregation Protocol)?", "id": "Protokol EtherChannel Propietari Cisco." },
{ "en": "Apa Itu Protokol LACP (Link Aggregation Control Protocol)?", "id": "Protokol EtherChannel Standar Terbuka (IEEE)." },
{ "en": "Apa Itu HSRP (Hot Standby Router Protocol)?", "id": "Protokol Redundansi Gateway Cisco." },
{ "en": "Apa Itu VRRP (Virtual Router Redundancy Protocol)?", "id": "Protokol Redundansi Gateway Standar Terbuka." },
{ "en": "Apa Itu GLBP (Gateway Load Balancing Protocol)?", "id": "Protokol Redundansi Gateway Load Balancing Cisco." },
{ "en": "Apa Itu Access Control List (ACL)?", "id": "Daftar Aturan Filter Paket Jaringan." },
{ "en": "Apa Itu Standard ACL?", "id": "ACL Filter Berdasarkan Alamat IP Sumber." },
{ "en": "Apa Itu Extended ACL?", "id": "ACL Filter IP Sumber Tujuan Port." },
{ "en": "Apa Itu Wildcard Mask (ACL)?", "id": "Mask Penentu Rentang Alamat IP ACL." },
{ "en": "Apa Itu Perintah 'show ip interface brief'?", "id": "Tampilkan Status Singkat Interface Jaringan." },
{ "en": "Apa Itu Perintah 'show running-config'?", "id": "Tampilkan Konfigurasi Berjalan Saat Ini." },
{ "en": "Apa Itu Perintah 'show startup-config'?", "id": "Tampilkan Konfigurasi Tersimpan Saat Boot." },
{ "en": "Apa Itu Perintah 'copy running-config startup-config'?", "id": "Menyimpan Konfigurasi Berjalan Ke Startup." },
{ "en": "Apa Itu NVRAM (Non-Volatile Random Access Memory)?", "id": "Memori Penyimpan Startup-Config Perangkat." },
{ "en": "Apa Itu Flash Memory (Router)?", "id": "Memori Penyimpan Sistem Operasi (IOS)." },
{ "en": "Apa Itu ROM (Read-Only Memory) (Router)?", "id": "Memori Berisi Program Bootstrap." },
{ "en": "Apa Itu POST (Power-On Self-Test) (Router)?", "id": "Tes Mandiri Hardware Saat Boot." },
{ "en": "Apa Itu Mode User EXEC?", "id": "Mode CLI Level Pengguna Terbatas." },
{ "en": "Apa Itu Mode Privileged EXEC?", "id": "Mode CLI Level Administrator Penuh." },
{ "en": "Apa Itu Mode Global Configuration?", "id": "Mode CLI Konfigurasi Perangkat Global." },
{ "en": "Apa Itu Mode Interface Configuration?", "id": "Mode CLI Konfigurasi Interface Spesifik." },
{ "en": "Apa Itu Perintah 'enable' (CLI)?", "id": "Masuk Ke Mode Privileged EXEC." },
{ "en": "Apa Itu Perintah 'configure terminal' (CLI)?", "id": "Masuk Ke Mode Global Configuration." },
{ "en": "Apa Itu Perintah 'interface' (CLI)?", "id": "Masuk Ke Mode Konfigurasi Interface." },
{ "en": "Apa Itu Perintah 'shutdown' (Interface)?", "id": "Mematikan Interface Jaringan Secara Administratif." },
{ "en": "Apa Itu Perintah 'no shutdown' (Interface)?", "id": "Menghidupkan Interface Jaringan." },
{ "en": "Apa Itu Console Port?", "id": "Port Manajemen Lokal Perangkat Jaringan." },
{ "en": "Apa Itu Auxiliary (AUX) Port?", "id": "Port Manajemen Jarak Jauh (Dial-up)." },
{ "en": "Apa Itu VTY (Virtual Teletype) Line?", "id": "Jalur Akses CLI Jarak Jauh (SSH/Telnet)." },
{ "en": "Apa Itu Console Cable (Rollover)?", "id": "Kabel Khusus Koneksi Port Console." },
{ "en": "Apa Itu Straight-Through Cable?", "id": "Kabel Ethernet Perangkat Berbeda (PC-Switch)." },
{ "en": "Apa Itu Crossover Cable?", "id": "Kabel Ethernet Perangkat Sejenis (Switch-Switch)." },
{ "en": "Apa Itu Auto-MDIX?", "id": "Fitur Interface Deteksi Kabel Otomatis." },
{ "en": "Apa Itu Routing Information Protocol (RIP)?", "id": "Protokol Routing Distance Vector Lama." },
{ "en": "Apa Itu Open Shortest Path First (OSPF)?", "id": "Protokol Routing Link-State Standar." },
{ "en": "Apa Itu EIGRP (Enhanced Interior Gateway Routing Protocol)?", "id": "Protokol Routing Hybrid Propietari Cisco." },
{ "en": "Apa Itu Border Gateway Protocol (BGP)?", "id": "Protokol Routing Eksterior Inti Internet." },
{ "en": "Apa Itu Interior Gateway Protocol (IGP)?", "id": "Protokol Routing Dalam Satu Autonomous System." },
{ "en": "Apa Itu Exterior Gateway Protocol (EGP)?", "id": "Protokol Routing Antar Autonomous System." },
{ "en": "Apa Itu Autonomous System (AS)?", "id": "Kumpulan Jaringan Dalam Satu Administrasi." },
{ "en": "Apa Itu Administrative Distance (AD)?", "id": "Nilai Kepercayaan Sumber Rute Jaringan." },
{ "en": "Apa Itu Metric (Routing)?", "id": "Nilai Penentu Jalur Terbaik Rute." },
{ "en": "Apa Itu Hop Count (RIP)?", "id": "Metrik RIP, Jumlah Router Dilewati." },
{ "en": "Apa Itu Cost (OSPF)?", "id": "Metrik OSPF Berbasis Bandwidth." },
{ "en": "Apa Itu Distance Vector Protocol?", "id": "Routing Berbagi Informasi Jarak Vektor." },
{ "en": "Apa Itu Link-State Protocol?", "id": "Routing Berbagi Peta Topologi Jaringan." },
{ "en": "Apa Itu Convergence (Routing)?", "id": "Waktu Router Sinkronisasi Tabel Routing." },
{ "en": "Apa Itu Routing Loop?", "id": "Masalah Paket Berputar Jaringan Terus." },
{ "en": "Apa Itu Split Horizon?", "id": "Mekanisme Pencegah Routing Loop." },
{ "en": "Apa Itu Route Poisoning?", "id": "Mekanisme Pencegah Loop, Metrik Tak Terhingga." },
{ "en": "Apa Itu WEP (Wired Equivalent Privacy)?", "id": "Standar Keamanan Wi-Fi Lama Lemah." },
{ "en": "Apa Itu WPA (Wi-Fi Protected Access)?", "id": "Standar Keamanan Wi-Fi Pengganti WEP." },
{ "en": "Apa Itu WPA2 (Wi-Fi Protected Access 2)?", "id": "Standar Keamanan Wi-Fi Modern Kuat." },
{ "en": "Apa Itu WPA3 (Wi-Fi Protected Access 3)?", "id": "Standar Keamanan Wi-Fi Terbaru." },
{ "en": "Apa Itu TKIP (Temporal Key Integrity Protocol)?", "id": "Protokol Enkripsi Digunakan WPA." },
{ "en": "Apa Itu AES (Advanced Encryption Standard) (Wi-Fi)?", "id": "Standar Enkripsi Kuat Digunakan WPA2." },
{ "en": "Apa Itu SSID (Service Set Identifier)?", "id": "Nama Jaringan Wi-Fi Publik." },
{ "en": "Apa Itu BSSID (Basic Service Set Identifier)?", "id": "Alamat MAC Titik Akses (AP)." },
{ "en": "Apa Itu Extended Service Set (ESS)?", "id": "Kumpulan Titik Akses SSID Sama." },
{ "en": "Apa Itu Roaming (Wi-Fi)?", "id": "Perpindahan Klien Antar Titik Akses." },
{ "en": "Apa Itu Wi-Fi Channel?", "id": "Frekuensi Spesifik Operasi Wi-Fi." },
{ "en": "Apa Itu Channel Overlap (Wi-Fi)?", "id": "Interferensi Antar Sinyal Channel Berdekatan." },
{ "en": "Apa Itu Site Survey (Wi-Fi)?", "id": "Survei Penempatan Perencanaan Jaringan Wi-Fi." },
{ "en": "Apa Itu Wi-Fi Analyzer?", "id": "Alat Analisis Sinyal Jaringan Wi-Fi." },
{ "en": "Apa Itu Heatmap (Wi-Fi)?", "id": "Peta Visual Kekuatan Sinyal Wi-Fi." },
{ "en": "Apa Itu Wireless Access Point (WAP)?", "id": "Perangkat Penghubung Nirkabel Ke Jaringan." },
{ "en": "Apa Itu Wireless Controller?", "id": "Perangkat Manajemen Titik Akses Terpusat." },
{ "en": "Apa Itu Lightweight Access Point (LWAP)?", "id": "Titik Akses Dikelola Wireless Controller." },
{ "en": "Apa Itu Autonomous Access Point?", "id": "Titik Akses Independen Dikelola Sendiri." },
{ "en": "Apa Itu Power over Ethernet (PoE)?", "id": "Daya Listrik Melalui Kabel Ethernet." },
{ "en": "Apa Itu Standar IEEE 802.1Q?", "id": "Standar Protokol VLAN Tagging (Trunking)." },
{ "en": "Apa Itu Native VLAN?", "id": "VLAN Tidak Di-Tag Jalur Trunk." },
{ "en": "Apa Itu MAC Address Filtering?", "id": "Keamanan Jaringan Membatasi Alamat MAC." },
{ "en": "Apa Itu Port Security (Switch)?", "id": "Fitur Keamanan Switch Batasi MAC Port." },
{ "en": "Apa Itu Sticky MAC Address?", "id": "MAC Address Dipelajari Otomatis Port Security." },
{ "en": "Apa Itu DORA (Discover, Offer, Request, Acknowledge)?", "id": "Proses Empat Langkah Layanan DHCP." },
{ "en": "Apa Itu DHCP Lease?", "id": "Waktu Sewa Alamat IP DHCP." },
{ "en": "Apa Itu DHCP Relay Agent?", "id": "Meneruskan Permintaan DHCP Antar Subnet." },
{ "en": "Apa Itu DHCP Snooping?", "id": "Fitur Keamanan Pencegah Server DHCP Palsu." },
{ "en": "Apa Itu Dynamic ARP Inspection (DAI)?", "id": "Keamanan Pencegah Serangan ARP Spoofing." },
{ "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Tertanam Perangkat Keras." },
{ "en": "Apa Itu Driver Perangkat?", "id": "Software Penghubung Hardware Sistem Operasi." },
{ "en": "Apa Itu Booting?", "id": "Proses Awal Menghidupkan Komputer." },
{ "en": "Apa Itu Cold Boot?", "id": "Booting Komputer Dari Kondisi Mati." },
{ "en": "Apa Itu Warm Boot (Reboot)?", "id": "Memulai Ulang Komputer Saat Menyala." },
{ "en": "Apa Itu Safe Mode?", "id": "Mode Boot Diagnostik Masalah Sistem." },
{ "en": "Apa Itu Perintah 'dir' (CMD)?", "id": "Menampilkan Daftar File Direktori Windows." },
{ "en": "Apa Itu Perintah 'ls' (Linux)?", "id": "Menampilkan Daftar File Direktori Linux." },
{ "en": "Apa Itu Perintah 'cd' (CLI)?", "id": "Perintah Berpindah Antar Direktori." },
{ "en": "Apa Itu Perintah 'mkdir' (CLI)?", "id": "Perintah Membuat Direktori Baru." },
{ "en": "Apa Itu Perintah 'rmdir' (CLI)?", "id": "Perintah Menghapus Direktori Kosong." },
{ "en": "Apa Itu Perintah 'del' (CMD)?", "id": "Perintah Menghapus File Windows." },
{ "en": "Apa Itu Perintah 'rm' (Linux)?", "id": "Perintah Menghapus File Direktori Linux." },
{ "en": "Apa Itu Perintah 'copy' (CMD)?", "id": "Perintah Menyalin File Windows." },
{ "en": "Apa Itu Perintah 'cp' (Linux)?", "id": "Perintah Menyalin File Linux." },
{ "en": "Apa Itu Perintah 'move' (CMD)?", "id": "Perintah Memindahkan File Windows." },
{ "en": "Apa Itu Perintah 'mv' (Linux)?", "id": "Perintah Memindahkan Mengganti Nama Linux." },
{ "en": "Apa Itu Perintah 'rename' (CMD)?", "id": "Perintah Mengganti Nama File Windows." },
{ "en": "Apa Itu Perintah 'cls' (CMD)?", "id": "Membersihkan Layar Command Prompt." },
{ "en": "Apa Itu Perintah 'clear' (Linux)?", "id": "Membersihkan Layar Terminal Linux." },
{ "en": "Apa Itu Perintah 'ipconfig' (CMD)?", "id": "Menampilkan Konfigurasi Jaringan Windows." },
{ "en": "Apa Itu Perintah 'ifconfig' (Linux)?", "id": "Menampilkan Konfigurasi Jaringan Linux." },
{ "en": "Apa Itu Perintah 'ping' (CLI)?", "id": "Menguji Konektivitas Jaringan Host." },
{ "en": "Apa Itu Perintah 'tracert' (CMD)?", "id": "Melacak Rute Paket Jaringan Windows." },
{ "en": "Apa Itu Perintah 'traceroute' (Linux)?", "id": "Melacak Rute Paket Jaringan Linux." },
{ "en": "Apa Itu Perintah 'netstat' (CLI)?", "id": "Menampilkan Statistik Koneksi Jaringan." },
{ "en": "Apa Itu Perintah 'nslookup' (CLI)?", "id": "Mencari Informasi Server DNS." },
{ "en": "Apa Itu Perintah 'tasklist' (CMD)?", "id": "Menampilkan Daftar Proses Berjalan Windows." },
{ "en": "Apa Itu Perintah 'ps' (Linux)?", "id": "Menampilkan Daftar Proses Berjalan Linux." },
{ "en": "Apa Itu Perintah 'taskkill' (CMD)?", "id": "Menghentikan Proses Berjalan Windows." },
{ "en": "Apa Itu Perintah 'kill' (Linux)?", "id": "Menghentikan Proses Berjalan Linux." },
{ "en": "Apa Itu Perintah 'systeminfo' (CMD)?", "id": "Menampilkan Informasi Sistem Windows." },
{ "en": "Apa Itu Perintah 'uname' (Linux)?", "id": "Menampilkan Informasi Sistem Linux." },
{ "en": "Apa Itu Perintah 'help' (CMD)?", "id": "Menampilkan Bantuan Perintah CMD." },
{ "en": "Apa Itu Perintah 'man' (Linux)?", "id": "Menampilkan Manual Bantuan Perintah Linux." },
{ "en": "Apa Itu Remote Desktop Protocol (RDP)?", "id": "Protokol Akses Desktop Jarak Jauh Windows." },
{ "en": "Apa Itu Secure Shell (SSH)?", "id": "Protokol Akses Jarak Jauh Aman." },
{ "en": "Apa Itu Telnet?", "id": "Protokol Akses Jarak Jauh Tidak Aman." },
{ "en": "Apa Itu Port 3389?", "id": "Port Standar Layanan Remote Desktop (RDP)." },
{ "en": "Apa Itu Port 22?", "id": "Port Standar Layanan Secure Shell (SSH)." },
{ "en": "Apa Itu Port 23?", "id": "Port Standar Layanan Telnet." },
{ "en": "Apa Itu Digital Signature?", "id": "Tanda Tangan Elektronik Otentikasi Digital." },
{ "en": "Apa Itu Sertifikat Digital?", "id": "File Digital Mengikat Kunci Publik." },
{ "en": "Apa Itu Certificate Authority (CA)?", "id": "Otoritas Penerbit Sertifikat Digital." },
{ "en": "Apa Itu HTTPS (Hypertext Transfer Protocol Secure)?", "id": "Versi Aman HTTP Menggunakan SSL/TLS." },
{ "en": "Apa Itu SSL (Secure Sockets Layer)?", "id": "Protokol Keamanan Web Terdahulu." },
{ "en": "Apa Itu TLS (Transport Layer Security)?", "id": "Protokol Keamanan Web Pengganti SSL." },
{ "en": "Apa Itu VPN (Virtual Private Network)?", "id": "Membuat Koneksi Jaringan Aman Internet." },
{ "en": "Apa Itu Tunneling (VPN)?", "id": "Membungkus Paket Data Jaringan Lain." },
{ "en": "Apa Itu Firewall?", "id": "Sistem Keamanan Penyaring Lalu Lintas." },
{ "en": "Apa Itu Intrusion Detection System (IDS)?", "id": "Sistem Mendeteksi Aktivitas Serangan Jaringan." },
{ "en": "Apa Itu Intrusion Prevention System (IPS)?", "id": "Sistem Mencegah Aktivitas Serangan Jaringan." },
{ "en": "Apa Itu Honeypot?", "id": "Sistem Jebakan Memancing Penyerang Siber." },
{ "en": "Apa Itu Demilitarized Zone (DMZ)?", "id": "Zona Jaringan Terisolasi Keamanan Server." },
{ "en": "Apa Itu Malware?", "id": "Perangkat Lunak Berbahaya Merusak Sistem." },
{ "en": "Apa Itu Virus?", "id": "Malware Menempel File, Menggandakan Diri." },
{ "en": "Apa Itu Worm (Cacing)?", "id": "Malware Menyebar Otomatis Jaringan." },
{ "en": "Apa Itu Trojan?", "id": "Malware Menyamar Program Legal Sah." },
{ "en": "Apa Itu Ransomware?", "id": "Malware Mengenkripsi Data, Minta Tebusan." },
{ "en": "Apa Itu Spyware?", "id": "Malware Memata-matai Aktivitas Pengguna." },
{ "en": "Apa Itu Adware?", "id": "Malware Menampilkan Iklan Tidak Diinginkan." },
{ "en": "Apa Itu Keylogger?", "id": "Malware Merekam Setiap Tombol Ditekan." },
{ "en": "Apa Itu Rootkit?", "id": "Malware Bersembunyi Akses Level Root." },
{ "en": "Apa Itu Phishing?", "id": "Penipuan Online Mencuri Informasi Sensitif." },
{ "en": "Apa Itu Spear Phishing?", "id": "Phishing Tertarget Individu Organisasi." },
{ "en": "Apa Itu Whaling (Phishing)?", "id": "Phishing Tertarget Eksekutif Petinggi." },
{ "en": "Apa Itu Vishing?", "id": "Phishing Menggunakan Panggilan Suara (Telepon)." },
{ "en": "Apa Itu Smishing?", "id": "Phishing Menggunakan Pesan Teks (SMS)." },
{ "en": "Apa Itu Social Engineering?", "id": "Manipulasi Psikologis Mendapatkan Informasi." },
{ "en": "Apa Itu Denial of Service (DoS)?", "id": "Serangan Membuat Layanan Tidak Tersedia." },
{ "en": "Apa Itu Distributed Denial of Service (DDoS)?", "id": "Serangan DoS Dari Banyak Sumber." },
{ "en": "Apa Itu Botnet?", "id": "Jaringan Komputer Terinfeksi (Zombie)." },
{ "en": "Apa Itu Man-in-the-Middle (MITM) Attack?", "id": "Serangan Mencegat Komunikasi Dua Pihak." },
{ "en": "Apa Itu SQL Injection?", "id": "Serangan Memasukkan Kueri SQL Jahat." },
{ "en": "Apa Itu Cross-Site Scripting (XSS)?", "id": "Serangan Memasukkan Skrip Jahat Website." },
{ "en": "Apa Itu Zero-Day Exploit?", "id": "Serangan Memanfaatkan Celah Belum Diketahui." },
{ "en": "Apa Itu Brute Force Attack?", "id": "Serangan Mencoba Semua Kombinasi Password." },
{ "en": "Apa Itu Dictionary Attack?", "id": "Serangan Brute Force Menggunakan Kamus." },
{ "en": "Apa Itu Rainbow Table Attack?", "id": "Serangan Menebak Password Hash." },
{ "en": "Apa Itu Otentikasi?", "id": "Proses Verifikasi Identitas Pengguna." },
{ "en": "Apa Itu Otorisasi?", "id": "Proses Pemberian Hak Akses." },
{ "en": "Apa Itu Akuntansi (AAA)?", "id": "Authentication, Authorization, Accounting." },
{ "en": "Apa Itu Multi-Factor Authentication (MFA)?", "id": "Otentikasi Menggunakan Beberapa Faktor." },
{ "en": "Apa Itu Two-Factor Authentication (2FA)?", "id": "Otentikasi Menggunakan Dua Faktor Verifikasi." },
{ "en": "Contoh Faktor Otentikasi?", "id": "Password, Sidik Jari, Token." },
{ "en": "Apa Itu Biometrik?", "id": "Otentikasi Menggunakan Ciri Fisik." },
{ "en": "Apa Itu CAPTCHA (Completely Automated Public Turing test to tell Computers and Humans Apart)?", "id": "Tes Membedakan Manusia Komputer." },
{ "en": "Apa Itu Keamanan Fisik (IT)?", "id": "Perlindungan Fisik Aset Perangkat Keras." },
{ "en": "Contoh Keamanan Fisik?", "id": "Kunci Pintu, CCTV, Alarm." },
{ "en": "Apa Itu Dumpster Diving?", "id": "Mencari Informasi Berharga Sampah." },
{ "en": "Apa Itu Shoulder Surfing?", "id": "Mengintip Informasi Rahasia Pengguna." },
{ "en": "Apa Itu Access Control?", "id": "Kontrol Pembatasan Akses Sumber Daya." },
{ "en": "Apa Itu Role-Based Access Control (RBAC)?", "id": "Kontrol Akses Berdasarkan Peran Pengguna." },
{ "en": "Apa Itu Access Control List (ACL)?", "id": "Daftar Izin Akses Sumber Daya." },
{ "en": "Apa Itu Prinsip Least Privilege?", "id": "Berikan Hak Akses Minimal Diperlukan." },
{ "en": "Apa Itu Security Patch?", "id": "Pembaruan Perangkat Lunak Perbaikan Keamanan." },
{ "en": "Apa Itu Vulnerability Assessment?", "id": "Penilaian Pencarian Celah Keamanan." },
{ "en": "Apa Itu Penetration Testing?", "id": "Simulasi Serangan Sah Uji Keamanan." },
{ "en": "Apa Itu Prinsip DRY (Don't Repeat Yourself)?", "id": "Prinsip Hindari Duplikasi Kode." },
{ "en": "Apa Itu Prinsip KISS (Keep It Simple, Stupid)?", "id": "Prinsip Jaga Desain Tetap Sederhana." },
{ "en": "Apa Itu Prinsip YAGNI (You Ain't Gonna Need It)?", "id": "Prinsip Jangan Tambah Fitur Sia-sia." },
{ "en": "Apa Itu SOLID (Single Responsibility Principle)?", "id": "Satu Kelas Satu Tanggung Jawab." },
{ "en": "Apa Itu SOLID (Open/Closed Principle)?", "id": "Terbuka Ekstensi, Tertutup Modifikasi." },
{ "en": "Apa Itu SOLID (Liskov Substitution Principle)?", "id": "Subclass Menggantikan Superclass." },
{ "en": "Apa Itu SOLID (Interface Segregation Principle)?", "id": "Interface Kecil Spesifik Kebutuhan." },
{ "en": "Apa Itu SOLID (Dependency Inversion Principle)?", "id": "Bergantung Abstraksi, Bukan Implementasi." },
{ "en": "Apa Itu Technical Debt?", "id": "Hutang Teknis Akibat Solusi Cepat." },
{ "en": "Apa Itu Code Smell?", "id": "Indikasi Gejala Masalah Desain Kode." },
{ "en": "Apa Itu Refactoring Kode?", "id": "Memperbaiki Struktur Kode Tanpa Ubah Fungsi." },
{ "en": "Apa Itu Pola Desain (Design Pattern)?", "id": "Solusi Umum Masalah Desain Software." },
{ "en": "Apa Itu Pola Singleton?", "id": "Memastikan Kelas Hanya Satu Instansi." },
{ "en": "Apa Itu Pola Factory?", "id": "Membuat Objek Tanpa Tahu Kelasnya." },
{ "en": "Apa Itu Pola Observer?", "id": "Notifikasi Perubahan Objek Ke Dependen." },
{ "en": "Apa Itu Pola MVC (Model-View-Controller)?", "id": "Pola Arsitektur (Model, Tampilan, Kontroler)." },
{ "en": "Apa Itu Model (MVC)?", "id": "Merepresentasikan Data Logika Bisnis." },
{ "en": "Apa Itu View (MVC)?", "id": "Merepresentasikan Tampilan Antarmuka Pengguna." },
{ "en": "Apa Itu Controller (MVC)?", "id": "Mengelola Input Pengguna Interaksi." },
{ "en": "Apa Itu MVVM (Model-View-ViewModel)?", "id": "Pola Arsitektur (Data Binding)." },
{ "en": "Apa Itu Set (Struktur Data)?", "id": "Kumpulan Elemen Unik Tidak Terurut." },
{ "en": "Apa Itu Map (Struktur Data)?", "id": "Kumpulan Pasangan Kunci-Nilai Unik." },
{ "en": "Apa Itu Dictionary (Python)?", "id": "Implementasi Map Atau Hash Table." },
{ "en": "Apa Itu Hash Collision?", "id": "Dua Kunci Menghasilkan Nilai Hash Sama." },
{ "en": "Apa Itu Time To First Byte (TTFB)?", "id": "Waktu Respon Byte Pertama Server." },
{ "en": "Apa Itu First Contentful Paint (FCP)?", "id": "Waktu Elemen Konten Pertama Muncul." },
{ "en": "Apa Itu Largest Contentful Paint (LCP)?", "id": "Waktu Elemen Terbesar Muncul Halaman." },
{ "en": "Apa Itu First Input Delay (FID)?", "id": "Waktu Respon Browser Input Pengguna." },
{ "en": "Apa Itu Cumulative Layout Shift (CLS)?", "id": "Ukuran Stabilitas Visual Pergeseran Layout." },
{ "en": "Apa Itu Core Web Vitals?", "id": "Metrik Kinerja Pengalaman Pengguna Google." },
{ "en": "Apa Itu Tree Shaking?", "id": "Proses Menghapus Kode Tidak Terpakai." },
{ "en": "Apa Itu Lazy Loading?", "id": "Menunda Memuat Aset Sampai Dibutuhkan." },
{ "en": "Apa Itu Critical Rendering Path?", "id": "Langkah Browser Render Halaman Web." },
{ "en": "Apa Itu Web Worker?", "id": "Menjalankan Skrip Latar Belakang Browser." },
{ "en": "Apa Itu Service Worker?", "id": "Proxy Skrip Latar (Offline, Notifikasi)." },
{ "en": "Apa Itu WebAssembly (WASM)?", "id": "Format Biner Performa Tinggi Web." },
{ "en": "Apa Itu Headless Browser?", "id": "Browser Tanpa Antarmuka Grafis Visual." },
{ "en": "Apa Itu Web Scraping?", "id": "Proses Ekstraksi Data Otomatis Website." },
{ "en": "Apa Itu Data Wrangling (Munging)?", "id": "Proses Membersihkan Mengubah Data Mentah." },
{ "en": "Apa Itu Data Governance?", "id": "Kebijakan Standar Manajemen Aset Data." },
{ "en": "Apa Itu Data Lineage?", "id": "Jejak Alur Asal Muasal Data." },
{ "en": "Apa Itu Data Provenance?", "id": "Riwayat Detail Asal Usul Data." },
{ "en": "Apa Itu Data Steward?", "id": "Penanggung Jawab Kualitas Aset Data." },
{ "en": "Apa Itu Master Data Management (MDM)?", "id": "Manajemen Data Referensi Inti Bisnis." },
{ "en": "Apa Itu Relasi One-To-One?", "id": "Satu Entitas Terhubung Satu Entitas." },
{ "en": "Apa Itu Relasi One-To-Many?", "id": "Satu Entitas Terhubung Banyak Entitas." },
{ "en": "Apa Itu Relasi Many-To-Many?", "id": "Banyak Entitas Terhubung Banyak Entitas." },
{ "en": "Apa Itu Junction Table (Database)?", "id": "Tabel Perantara Relasi Many-To-Many." },
{ "en": "Apa Itu Materialized View?", "id": "View Menyimpan Hasil Fisik Data." },
{ "en": "Apa Itu Query Optimizer?", "id": "Komponen Database Perencana Eksekusi Kueri." },
{ "en": "Apa Itu Execution Plan (SQL)?", "id": "Rencana Langkah Eksekusi Kueri Database." },
{ "en": "Apa Itu Concurrency Control (Database)?", "id": "Manajemen Kontrol Akses Data Bersamaan." },
{ "en": "Apa Itu Pessimistic Concurrency?", "id": "Mengunci Data Mencegah Konflik Awal." },
{ "en": "Apa Itu Optimistic Concurrency?", "id": "Memeriksa Konflik Saat Proses Simpan." },
{ "en": "Apa Itu Database Isolation Level?", "id": "Tingkat Isolasi Transaksi Database." },
{ "en": "Apa Itu Read Uncommitted?", "id": "Level Isolasi Terendah, Baca Data Kotor." },
{ "en": "Apa Itu Read Committed?", "id": "Level Isolasi, Hanya Baca Data Commit." },
{ "en": "Apa Itu Repeatable Read?", "id": "Level Isolasi, Baca Ulang Data Sama." },
{ "en": "Apa Itu Serializable?", "id": "Level Isolasi Tertinggi, Transaksi Serial." },
{ "en": "Apa Itu Phantom Read?", "id": "Masalah Baris Baru Muncul Transaksi." },
{ "en": "Apa Itu Dirty Read?", "id": "Masalah Membaca Data Belum Di-Commit." },
{ "en": "Apa Itu Non-Repeatable Read?", "id": "Masalah Data Berubah Transaksi Berjalan." },
{ "en": "Apa Itu OLTP (Online Transaction Processing)?", "id": "Sistem Database Pemrosesan Transaksi Cepat." },
{ "en": "Apa Itu OLAP (Online Analytical Processing)?", "id": "Sistem Database Pemrosesan Analitik Kompleks." },
{ "en": "Perbedaan OLTP Dan OLAP?", "id": "OLTP Transaksi Cepat, OLAP Analisis." },
{ "en": "Apa Itu Data Mart?", "id": "Subset Data Warehouse Departemen Spesifik." },
{ "en": "Apa Itu Star Schema?", "id": "Model Data Warehouse (Tabel Fakta, Dimensi)." },
{ "en": "Apa Itu Snowflake Schema?", "id": "Model Star Schema, Dimensi Normalisasi." },
{ "en": "Apa Itu Fact Table?", "id": "Tabel Pusat Penyimpan Ukuran Kuantitatif." },
{ "en": "Apa Itu Dimension Table?", "id": "Tabel Penyimpan Atribut Deskriptif Konteks." },
{ "en": "Apa Itu Command 'wc' (Linux)?", "id": "Menghitung Baris, Kata, Karakter File." },
{ "en": "Apa Itu Command 'sort' (Linux)?", "id": "Mengurutkan Baris Teks File." },
{ "en": "Apa Itu Command 'uniq' (Linux)?", "id": "Melaporkan Menghapus Baris Teks Duplikat." },
{ "en": "Apa Itu Command 'diff' (Linux)?", "id": "Membandingkan Perbedaan Dua File Teks." },
{ "en": "Apa Itu Command 'head' (Linux)?", "id": "Menampilkan Bagian Awal File Teks." },
{ "en": "Apa Itu Command 'tail' (Linux)?", "id": "Menampilkan Bagian Akhir File Teks." },
{ "en": "Apa Itu Perintah 'nohup' (Linux)?", "id": "Menjalankan Perintah Lanjut Setelah Logout." },
{ "en": "Apa Itu Perintah 'jobs' (Linux)?", "id": "Menampilkan Tugas Berjalan Latar Belakang." },
{ "en": "Apa Itu Perintah 'fg' (Linux)?", "id": "Membawa Tugas Latar Ke Foreground." },
{ "en": "Apa Itu Perintah 'bg' (Linux)?", "id": "Menjalankan Tugas Terhenti Ke Latar Belakang." },
{ "en": "Apa Itu Intranet?", "id": "Jaringan Internal Pribadi Organisasi Perusahaan." },
{ "en": "Apa Itu Extranet?", "id": "Intranet Dibuka Pihak Ketiga Eksternal." },
{ "en": "Apa Itu Kabel Koaksial?", "id": "Kabel Jaringan Konduktor Tembaga Pusat." },
{ "en": "Apa Itu Kabel Twisted Pair?", "id": "Kabel Pasangan Berpilin (Contoh: Ethernet)." },
{ "en": "Apa Itu STP (Shielded Twisted Pair)?", "id": "Kabel Twisted Pair Lapisan Pelindung." },
{ "en": "Apa Itu UTP (Unshielded Twisted Pair)?", "id": "Kabel Twisted Pair Tanpa Pelindung." },
{ "en": "Apa Itu Crosstalk (Jaringan)?", "id": "Interferensi Gangguan Antar Kabel Berdekatan." },
{ "en": "Apa Itu Atenuasi (Sinyal)?", "id": "Pelemahan Kekuatan Sinyal Jarak Jauh." },
{ "en": "Apa Itu Repeater?", "id": "Perangkat Penguat Sinyal Jaringan Kembali." },
{ "en": "Apa Itu Bridge (Jaringan)?", "id": "Penghubung Dua Segmen Jaringan Lapis 2." },
{ "en": "Apa Itu Middleware?", "id": "Perangkat Lunak Perantara Antar Aplikasi." },
{ "en": "Apa Itu DAC (Discretionary Access Control)?", "id": "Kontrol Akses Kebijakan Ditentukan Pemilik." },
{ "en": "Apa Itu MAC (Mandatory Access Control)?", "id": "Kontrol Akses Aturan Sistem Keamanan." },
{ "en": "Apa Itu ABAC (Attribute-Based Access Control)?", "id": "Kontrol Akses Berbasis Atribut Subjek." },
{ "en": "Apa Itu Business Analyst (BA)?", "id": "Analis Penjembatan Kebutuhan Bisnis TI." },
{ "en": "Apa Itu Technical Architect?", "id": "Perancang Solusi Teknis Sistem TI." },
{ "en": "Apa Itu QA Lead?", "id": "Pemimpin Tim Penjamin Kualitas Produk." },
{ "en": "Apa Itu Enterprise Architect?", "id": "Perancang Arsitektur TI Keseluruhan Perusahaan." },
{ "en": "Apa Itu Solutions Architect?", "id": "Perancang Solusi Spesifik Masalah Bisnis." },
{ "en": "Apa Itu Command 'awk' (Linux)?", "id": "Alat Pemroses Teks Pola Lanjutan." },
{ "en": "Apa Itu Command 'sed' (Linux)?", "id": "Stream Editor Mengedit Teks Aliran." },
{ "en": "Apa Itu Shell Prompt?", "id": "Tanda Tunggu Input Perintah CLI." },
{ "en": "Apa Itu Command 'touch' (Linux)?", "id": "Membuat File Kosong Memperbarui Waktu." },
{ "en": "Apa Itu Command 'cal' (Linux)?", "id": "Menampilkan Kalender Bulan Terminal." },
{ "en": "Apa Itu Command 'uptime' (Linux)?", "id": "Menampilkan Waktu Hidup Sistem (Uptime)." },
{ "en": "Apa Itu Command 'who' (Linux)?", "id": "Menampilkan Daftar Pengguna Login." },
{ "en": "Apa Itu Command 'which' (Linux)?", "id": "Menampilkan Lokasi Path File Perintah." },
{ "en": "Apa Itu Command 'whereis' (Linux)?", "id": "Mencari Lokasi Biner Source Manual." },
{ "en": "Apa Itu Command 'locate' (Linux)?", "id": "Mencari File Cepat Database Sistem." },
{ "en": "Apa Itu Perintah 'shutdown -h'?", "id": "Mematikan Sistem (Halt) Sekarang." },
{ "en": "Apa Itu Perintah 'shutdown -r'?", "id": "Memulai Ulang Sistem (Reboot) Sekarang." },
{ "en": "Apa Itu Standar ANSI (American National Standards Institute)?", "id": "Organisasi Standarisasi Nasional Amerika." },
{ "en": "Apa Itu Standar ISO (International Organization for Standardization)?", "id": "Organisasi Standarisasi Internasional Global." },
{ "en": "Apa Itu Standar IEEE (Institute of Electrical and Electronics Engineers)?", "id": "Organisasi Standar Profesional Teknik." },
{ "en": "Apa Itu IETF (Internet Engineering Task Force)?", "id": "Organisasi Standar Protokol Internet (RFC)." },
{ "en": "Apa Itu RFC (Request for Comments)?", "id": "Dokumen Publikasi Standar Internet IETF." },
{ "en": "Apa Itu W3C (World Wide Web Consortium)?", "id": "Organisasi Standar Utama World Wide Web." },
{ "en": "Apa Itu Format Audio MP3?", "id": "Format Kompresi Audio Lossy Populer." },
{ "en": "Apa Itu Format Audio AAC?", "id": "Format Audio Kompresi Lossy (Apple)." },
{ "en": "Apa Itu Format Audio FLAC?", "id": "Format Kompresi Audio Lossless Gratis." },
{ "en": "Apa Itu Format Audio WAV?", "id": "Format Audio Tidak Terkompresi Windows." },
{ "en": "Apa Itu Format Audio AIFF?", "id": "Format Audio Tidak Terkompresi Apple." },
{ "en": "Apa Itu Format Video MP4?", "id": "Format Kontainer Video Audio Populer." },
{ "en": "Apa Itu Format Video AVI?", "id": "Format Kontainer Video Lama Microsoft." },
{ "en": "Apa Itu Format Video MKV?", "id": "Format Kontainer Fleksibel Open Source." },
{ "en": "Apa Itu Format Video MOV?", "id": "Format Kontainer Video Apple QuickTime." },
{ "en": "Apa Itu Format Video WMV?", "id": "Format Video Kompresi Microsoft Windows." },
{ "en": "Apa Itu Kodek (Codec)?", "id": "Enkoder Dekoder Kompresi Data Media." },
{ "en": "Apa Itu Kodek H.264 (AVC)?", "id": "Standar Kompresi Video Populer Umum." },
{ "en": "Apa Itu Kodek H.265 (HEVC)?", "id": "Standar Kompresi Video Efisien (Baru)." },
{ "en": "Apa Itu Bitrate (Media)?", "id": "Jumlah Bit Data Diproses Detik." },
{ "en": "Apa Itu Variable Bitrate (VBR)?", "id": "Bitrate Berubah Sesuai Kompleksitas Media." },
{ "en": "Apa Itu Constant Bitrate (CBR)?", "id": "Bitrate Tetap Stabil Selama Media." },
{ "en": "Apa Itu Sample Rate (Audio)?", "id": "Jumlah Sampel Audio Diambil Detik." },
{ "en": "Apa Itu Bit Depth (Audio)?", "id": "Jumlah Bit Informasi Per Sampel Audio." },
{ "en": "Apa Itu Motherboard Standoff?", "id": "Sekrup Penyangga Pemasangan Motherboard Casing." },
{ "en": "Apa Itu I/O Shield?", "id": "Pelat Logam Penutup Port Belakang." },
{ "en": "Apa Itu Kabel Jumper (PC)?", "id": "Konektor Kecil Pengaturan Motherboard." },
{ "en": "Apa Itu Kabel SATA?", "id": "Kabel Transfer Data Drive SATA." },
{ "en": "Apa Itu Kabel Daya SATA?", "id": "Kabel Daya Listrik Drive SATA." },
{ "en": "Apa Itu Konektor 24-Pin ATX?", "id": "Konektor Daya Utama PSU Motherboard." },
{ "en": "Apa Itu Konektor 8-Pin (4+4) CPU?", "id": "Konektor Daya Tambahan CPU Motherboard." },
{ "en": "Apa Itu Konektor 6+2 Pin PCIe?", "id": "Konektor Daya Tambahan Kartu Grafis." },
{ "en": "Apa Itu M.2 Slot?", "id": "Slot Konektor SSD Ringkas Motherboard." },
{ "en": "Apa Itu NVMe (Non-Volatile Memory Express)?", "id": "Protokol SSD Cepat Melalui PCIe." },
{ "en": "Apa Itu AHCI (Advanced Host Controller Interface)?", "id": "Standar Mode Operasi Drive SATA." },
{ "en": "Apa Itu Mode IDE (PATA)?", "id": "Mode Kompatibilitas Drive Lama." },
{ "en": "Apa Itu Sinkronisasi Data?", "id": "Proses Menjaga Konsistensi Data." },
{ "en": "Apa Itu Cache?", "id": "Memori Penyimpanan Sementara Akses Cepat." },
{ "en": "Apa Itu Cache CPU?", "id": "Memori Cache Internal Prosesor." },
{ "en": "Apa Itu Cache Web?", "id": "Menyimpan Salinan Halaman Web Sementara." },
{ "en": "Apa Itu Cache Browser?", "id": "Cache Web Disimpan Perangkat Klien." },
{ "en": "Apa Itu Cache Server?", "id": "Cache Web Disimpan Server Proxy." },
{ "en": "Apa Itu Purge Cache?", "id": "Proses Menghapus Data Cache." },
{ "en": "Apa Itu Cache Hit?", "id": "Data Ditemukan Didalam Cache." },
{ "en": "Apa Itu Cache Miss?", "id": "Data Tidak Ditemukan Didalam Cache." },
{ "en": "Apa Itu Latency?", "id": "Waktu Tunda Pengiriman Data Jaringan." },
{ "en": "Apa Itu Jitter?", "id": "Variasi Waktu Tunda Paket Data." },
{ "en": "Apa Itu Packet Loss?", "id": "Paket Data Hilang Selama Transmisi." },
{ "en": "Apa Itu Bandwidth?", "id": "Kapasitas Maksimal Transfer Data Jaringan." },
{ "en": "Apa Itu Throughput?", "id": "Kapasitas Transfer Data Aktual Nyata." },
{ "en": "Apa Itu Quality of Service (QoS)?", "id": "Manajemen Kualitas Kinerja Jaringan." },
{ "en": "Apa Itu Uptime?", "id": "Waktu Sistem Layanan Beroperasi." },
{ "en": "Apa Itu Downtime?", "id": "Waktu Sistem Layanan Tidak Beroperasi." },
{ "en": "Apa Itu Ketersediaan (Availability)?", "id": "Persentase Waktu Layanan Tersedia." },
{ "en": "Apa Itu High Availability (HA)?", "id": "Sistem Ketersediaan Tinggi Minim Downtime." },
{ "en": "Apa Itu Failover?", "id": "Pengalihan Otomatis Sistem Cadangan." },
{ "en": "Apa Itu Redundansi?", "id": "Duplikasi Komponen Sistem Cadangan." },
{ "en": "Apa Itu Single Point of Failure (SPOF)?", "id": "Satu Titik Kegagalan Rusak Sistem." },
{ "en": "Apa Itu Disaster Recovery (DR)?", "id": "Pemulihan Bencana Sistem Teknologi Informasi." },
{ "en": "Apa Itu Business Continuity Plan (BCP)?", "id": "Rencana Keberlangsungan Operasi Bisnis." },
{ "en": "Apa Itu Recovery Time Objective (RTO)?", "id": "Target Waktu Maksimal Pemulihan Sistem." },
{ "en": "Apa Itu Recovery Point Objective (RPO)?", "id": "Target Toleransi Maksimal Kehilangan Data." },
{ "en": "Apa Itu Hot Site (DR)?", "id": "Situs Cadangan Penuh Siap Pakai." },
{ "en": "Apa Itu Cold Site (DR)?", "id": "Situs Cadangan Infrastruktur Dasar Kosong." },
{ "en": "Apa Itu Warm Site (DR)?", "id": "Situs Cadangan Sebagian Siap Pakai." },
{ "en": "Apa Itu SAN (Storage Area Network)?", "id": "Jaringan Penyimpanan Data Level Blok." },
{ "en": "Apa Itu NAS (Network-Attached Storage)?", "id": "Penyimpanan Jaringan Level File." },
{ "en": "Perbedaan SAN Dan NAS?", "id": "SAN Blok, NAS File." },
{ "en": "Apa Itu iSCSI (Internet Small Computer System Interface)?", "id": "Protokol SAN Berbasis Jaringan IP." },
{ "en": "Apa Itu Fibre Channel (FC)?", "id": "Protokol Jaringan Kecepatan Tinggi SAN." },
{ "en": "Apa Itu Zoning (SAN)?", "id": "Membatasi Akses Port Switch SAN." },
{ "en": "Apa Itu LUN (Logical Unit Number)?", "id": "Nomor Identifikasi Perangkat Penyimpanan Logis." },
{ "en": "Apa Itu Virtualisasi Penyimpanan?", "id": "Menggabungkan Penyimpanan Fisik Logis." },
{ "en": "Apa Itu Thin Provisioning?", "id": "Alokasi Ruang Penyimpanan Sesuai Kebutuhan." },
{ "en": "Apa Itu Thick Provisioning?", "id": "Alokasi Ruang Penyimpanan Penuh Awal." },
{ "en": "Apa Itu Snapshot (Penyimpanan)?", "id": "Salinan Tampilan Data Waktu Tertentu." },
{ "en": "Apa Itu Replikasi Data?", "id": "Proses Menyalin Data Antar Lokasi." },
{ "en": "Apa Itu Replikasi Sinkron?", "id": "Penulisan Data Menunggu Konfirmasi Target." },
{ "en": "Apa Itu Replikasi Asinkron?", "id": "Penulisan Data Tidak Menunggu Target." },
{ "en": "Apa Itu Data Archiving?", "id": "Proses Penyimpanan Data Jangka Panjang." },
{ "en": "Apa Itu Data Tiering?", "id": "Memindah Data Antar Level Penyimpanan." },
{ "en": "Apa Itu Object Storage?", "id": "Penyimpanan Data Sebagai Objek (Cloud)." },
{ "en": "Apa Itu Block Storage?", "id": "Penyimpanan Data Level Blok (SAN)." },
{ "en": "Apa Itu File Storage?", "id": "Penyimpanan Data Hirarki File (NAS)." },
{ "en": "Apa Itu Software-Defined Storage (SDS)?", "id": "Penyimpanan Dikelola Perangkat Lunak." },
{ "en": "Apa Itu API (Application Programming Interface)?", "id": "Antarmuka Penghubung Antar Aplikasi." },
{ "en": "Apa Itu REST (Representational State Transfer)?", "id": "Arsitektur Populer Layanan Web." },
{ "en": "Apa Itu RESTful API?", "id": "API Yang Mengikuti Prinsip REST." },
{ "en": "Apa Itu Endpoint (API)?", "id": "URL Spesifik Titik Akses API." },
{ "en": "Apa Itu Metode HTTP GET?", "id": "Meminta Data Dari Sumber Daya." },
{ "en": "Apa Itu Metode HTTP POST?", "id": "Mengirim Data Baru Sumber Daya." },
{ "en": "Apa Itu Metode HTTP PUT?", "id": "Memperbarui Data Sumber Daya Penuh." },
{ "en": "Apa Itu Metode HTTP PATCH?", "id": "Memperbarui Data Sumber Daya Sebagian." },
{ "en": "Apa Itu Metode HTTP DELETE?", "id": "Menghapus Data Sumber Daya." },
{ "en": "Apa Itu JSON (JavaScript Object Notation)?", "id": "Format Pertukaran Data Ringan Populer." },
{ "en": "Apa Itu XML (Extensible Markup Language)?", "id": "Format Pertukaran Data Berbasis Tag." },
{ "en": "Apa Itu API Key?", "id": "Kunci Unik Otentikasi Akses API." },
{ "en": "Apa Itu OAuth (Open Authorization)?", "id": "Standar Protokol Otorisasi Terdelegasi." },
{ "en": "Apa Itu Access Token?", "id": "Token Kredensial Akses Sumber Daya." },
{ "en": "Apa Itu Refresh Token?", "id": "Token Memperbarui Access Token Kedaluwarsa." },
{ "en": "Apa Itu SOAP (Simple Object Access Protocol)?", "id": "Protokol Layanan Web Berbasis XML." },
{ "en": "Perbedaan REST Dan SOAP?", "id": "REST Arsitektur, SOAP Protokol." },
{ "en": "Apa Itu GraphQL?", "id": "Bahasa Kueri API Alternatif REST." },
{ "en": "Apa Itu Webhook?", "id": "Callback HTTP Otomatis Antar Aplikasi." },
{ "en": "Apa Itu API Documentation?", "id": "Dokumentasi Panduan Penggunaan API." },
{ "en": "Apa Itu Swagger (OpenAPI)?", "id": "Standar Spesifikasi Dokumentasi REST API." },
{ "en": "Apa Itu Rate Limiting (API)?", "id": "Pembatasan Jumlah Permintaan Akses API." },
{ "en": "Apa Itu HTTP Status Code 200 (OK)?", "id": "Permintaan Berhasil Diproses." },
{ "en": "Apa Itu HTTP Status Code 201 (Created)?", "id": "Sumber Daya Baru Berhasil Dibuat." },
{ "en": "Apa Itu HTTP Status Code 204 (No Content)?", "id": "Permintaan Berhasil, Tanpa Konten Respon." },
{ "en": "Apa Itu HTTP Status Code 400 (Bad Request)?", "id": "Permintaan Klien Tidak Valid Sintaks." },
{ "en": "Apa Itu HTTP Status Code 401 (Unauthorized)?", "id": "Klien Membutuhkan Otentikasi Valid." },
{ "en": "Apa Itu HTTP Status Code 403 (Forbidden)?", "id": "Klien Tidak Punya Hak Akses." },
{ "en": "Apa Itu HTTP Status Code 404 (Not Found)?", "id": "Sumber Daya Target Tidak Ditemukan." },
{ "en": "Apa Itu HTTP Status Code 500 (Internal Server Error)?", "id": "Kesalahan Internal Sisi Server." },
{ "en": "Apa Itu Idempotent (API)?", "id": "Permintaan Sama Berulang, Hasil Konsisten." },
{ "en": "Apa Itu CORS (Cross-Origin Resource Sharing)?", "id": "Mekanisme Izin Akses Lintas Domain." },
{ "en": "Apa Itu Server Virtual?", "id": "Mesin Virtual Simulasi Server Fisik." },
{ "en": "Apa Itu Data Center?", "id": "Fasilitas Pusat Penyimpanan Server Data." },
{ "en": "Apa Itu Server Rack?", "id": "Rak Logam Standar Penempatan Server." },
{ "en": "Apa Itu Server Blade?", "id": "Server Tipis Modular Hemat Ruang." },
{ "en": "Apa Itu Server Tower?", "id": "Server Bentuk Casing Komputer Biasa." },
{ "en": "Apa Itu KVM (Keyboard, Video, Mouse) Switch?", "id": "Perangkat Kontrol Multi Server Satu KVM." },
{ "en": "Apa Itu PDU (Power Distribution Unit)?", "id": "Unit Distribusi Daya Listrik Rak." },
{ "en": "Apa Itu Colocation (Server)?", "id": "Menitipkan Server Milik Pribadi Data Center." },
{ "en": "Apa Itu Dedicated Server?", "id": "Server Fisik Disewa Satu Klien." },
{ "en": "Apa Itu VPS (Virtual Private Server)?", "id": "Server Virtual Pribadi Lingkungan Shared." },
{ "en": "Apa Itu Shared Hosting?", "id": "Layanan Hosting Berbagi Sumber Daya." },
{ "en": "Apa Itu WordPress Hosting?", "id": "Hosting Optimal Platform WordPress." },
{ "en": "Apa Itu cPanel?", "id": "Panel Kontrol Hosting Web Populer." },
{ "en": "Apa Itu Plesk?", "id": "Panel Kontrol Hosting Web Alternatif." },
{ "en": "Apa Itu Web Server?", "id": "Perangkat Lunak Penyaji Halaman Web." },
{ "en": "Apa Itu Apache (Web Server)?", "id": "Perangkat Lunak Web Server Populer." },
{ "en": "Apa Itu Nginx (Web Server)?", "id": "Web Server Performa Tinggi (Reverse Proxy)." },
{ "en": "Apa Itu LiteSpeed (Web Server)?", "id": "Web Server Performa Tinggi Pengganti Apache." },
{ "en": "Apa Itu Microsoft IIS (Internet Information Services)?", "id": "Web Server Bawaan Windows Server." },
{ "en": "Apa Itu Reverse Proxy?", "id": "Server Perantara Permintaan Klien Server." },
{ "en": "Manfaat Reverse Proxy?", "id": "Load Balancing, Keamanan, Caching." },
{ "en": "Apa Itu File 'robots.txt'?", "id": "File Teks Aturan Crawler Web." },
{ "en": "Apa Itu Sitemap.xml?", "id": "File Peta Situs Struktur Halaman." },
{ "en": "Apa Itu Error Log?", "id": "File Catatan Pesan Error Server." },
{ "en": "Apa Itu Access Log?", "id": "File Catatan Semua Permintaan Server." },
{ "en": "Apa Itu HTTP/1.1?", "id": "Versi Standar Protokol HTTP Lama." },
{ "en": "Apa Itu HTTP/2?", "id": "Versi HTTP Modern Multiplexing." },
{ "en": "Apa Itu HTTP/3?", "id": "Versi HTTP Terbaru Berbasis QUIC." },
{ "en": "Apa Itu QUIC (Protokol)?", "id": "Protokol Transport Jaringan (Basis UDP)." },
{ "en": "Apa Itu Multiplexing (HTTP/2)?", "id": "Mengirim Multi Request Satu Koneksi." },
{ "en": "Apa Itu Server Push (HTTP/2)?", "id": "Server Mendorong Aset Tanpa Diminta." },
{ "en": "Apa Itu Header Compression (HTTP/2)?", "id": "Kompresi Header Mengurangi Ukuran Data." },
{ "en": "Apa Itu LAMP Stack?", "id": "Linux, Apache, MySQL, PHP." },
{ "en": "Apa Itu LEMP Stack?", "id": "Linux, Nginx, MySQL, PHP." },
{ "en": "Apa Itu MEAN Stack?", "id": "MongoDB, Express.js, Angular, Node.js." },
{ "en": "Apa Itu MERN Stack?", "id": "MongoDB, Express.js, React, Node.js." },
{ "en": "Apa Itu XAMPP?", "id": "Paket Instalasi LAMP Multi Platform." },
{ "en": "Apa Itu WAMP?", "id": "Paket Instalasi LAMP Windows." },
{ "en": "Apa Itu MAMP?", "id": "Paket Instalasi LAMP MacOS." },
{ "en": "Apa Itu Bahasa PHP (Hypertext Preprocessor)?", "id": "Bahasa Skrip Populer Sisi Server." },
{ "en": "Apa Itu Bahasa Python?", "id": "Bahasa Pemrograman Serbaguna Populer." },
{ "en": "Apa Itu Bahasa Ruby?", "id": "Bahasa Pemrograman Dinamis Fokus Produktivitas." },
{ "en": "Apa Itu Bahasa Java?", "id": "Bahasa Pemrograman Multi Platform Populer." },
{ "en": "Apa Itu Bahasa C# (C Sharp)?", "id": "Bahasa Pemrograman Microsoft (.NET)." },
{ "en": "Apa Itu Bahasa Go (Golang)?", "id": "Bahasa Pemrograman Google (Konkurensi)." },
{ "en": "Apa Itu Bahasa Rust?", "id": "Bahasa Pemrograman Fokus Keamanan Memori." },
{ "en": "Apa Itu Bahasa Swift?", "id": "Bahasa Pemrograman Apple (iOS, MacOS)." },
{ "en": "Apa Itu Bahasa Kotlin?", "id": "Bahasa Pemrograman Modern (Android, JVM)." },
{ "en": "Apa Itu Node.js?", "id": "Lingkungan Runtime JavaScript Sisi Server." },
{ "en": "Apa Itu NPM (Node Package Manager)?", "id": "Manajer Paket Bawaan Node.js." },
{ "en": "Apa Itu Yarn (Manajer Paket)?", "id": "Manajer Paket Alternatif NPM." },
{ "en": "Apa Itu Django (Framework)?", "id": "Framework Web Python Level Tinggi." },
{ "en": "Apa Itu Flask (Framework)?", "id": "Framework Web Mikro Bahasa Python." },
{ "en": "Apa Itu Ruby on Rails (Framework)?", "id": "Framework Web Bahasa Ruby." },
{ "en": "Apa Itu Laravel (Framework)?", "id": "Framework Web Bahasa PHP Modern." },
{ "en": "Apa Itu Symfony (Framework)?", "id": "Framework Komponen PHP Populer." },
{ "en": "Apa Itu Spring (Framework)?", "id": "Framework Aplikasi Bahasa Java Populer." },
{ "en": "Apa Itu Express.js (Framework)?", "id": "Framework Web Minimalis Node.js." },
{ "en": "Apa Itu .NET Core?", "id": "Framework Multi Platform Microsoft." },
{ "en": "Apa Itu Bahasa HTML (HyperText Markup Language)?", "id": "Bahasa Markup Standar Halaman Web." },
{ "en": "Apa Itu Bahasa CSS (Cascading Style Sheets)?", "id": "Bahasa Mengatur Tampilan Halaman Web." },
{ "en": "Apa Itu Bahasa JavaScript?", "id": "Bahasa Pemrograman Interaktivitas Web." },
{ "en": "Apa Itu DOM (Document Object Model)?", "id": "Representasi Objek Struktur Halaman Web." },
{ "en": "Apa Itu AJAX (Asynchronous JavaScript and XML)?", "id": "Teknik Update Halaman Tanpa Reload." },
{ "en": "Apa Itu jQuery?", "id": "Library JavaScript Populer (Manipulasi DOM)." },
{ "en": "Apa Itu React.js?", "id": "Library JavaScript Membangun Antarmuka Pengguna." },
{ "en": "Apa Itu Angular?", "id": "Framework JavaScript Komprehensif Google." },
{ "en": "Apa Itu Vue.js?", "id": "Framework JavaScript Progresif Frontend." },
{ "en": "Apa Itu Svelte?", "id": "Framework JavaScript Kompilasi Tanpa Virtual DOM." },
{ "en": "Apa Itu TypeScript?", "id": "Superset JavaScript Dengan Tipe Statis." },
{ "en": "Manfaat TypeScript?", "id": "Deteksi Error Cepat, Skalabilitas Kode." },
{ "en": "Apa Itu Babel (JavaScript)?", "id": "Transpiler JavaScript Modern Ke Versi Lama." },
{ "en": "Apa Itu Webpack?", "id": "Module Bundler JavaScript Populer." },
{ "en": "Apa Itu Rollup?", "id": "Module Bundler Alternatif, Fokus ES Modules." },
{ "en": "Apa Itu Parcel?", "id": "Module Bundler Konfigurasi Minimal Cepat." },
{ "en": "Apa Itu Linter?", "id": "Alat Analisis Kode Statis (Gaya)." },
{ "en": "Apa Itu ESLint?", "id": "Linter Populer Untuk Kode JavaScript." },
{ "en": "Apa Itu Prettier?", "id": "Alat Pemformat Kode Otomatis." },
{ "en": "Apa Itu Package Manager?", "id": "Alat Manajemen Dependensi Pustaka Kode." },
{ "en": "Apa Itu File 'package.json'?", "id": "File Metadata Dependensi Proyek Node.js." },
{ "en": "Apa Itu 'node_modules' Direktori?", "id": "Direktori Penyimpanan Dependensi Proyek." },
{ "en": "Apa Itu Semantic Versioning (SemVer)?", "id": "Standar Penomoran Versi (Major.Minor.Patch)." },
{ "en": "Apa Arti Versi Major (SemVer)?", "id": "Perubahan Besar Tidak Kompatibel." },
{ "en": "Apa Arti Versi Minor (SemVer)?", "id": "Penambahan Fitur Kompatibel Mundur." },
{ "en": "Apa Arti Versi Patch (SemVer)?", "id": "Perbaikan Bug Kompatibel Mundur." },
{ "en": "Apa Itu Tanda Caret (^) (SemVer)?", "id": "Izinkan Update Minor Patch." },
{ "en": "Apa Itu Tanda Tilde (~) (SemVer)?", "id": "Izinkan Update Patch Saja." },
{ "en": "Apa Itu State (React)?", "id": "Data Internal Komponen Dapat Berubah." },
{ "en": "Apa Itu Props (React)?", "id": "Data Eksternal Diteruskan Ke Komponen." },
{ "en": "Perbedaan State Dan Props?", "id": "State Internal, Props Eksternal (Read-Only)." },
{ "en": "Apa Itu Komponen (React)?", "id": "Unit Bangunan UI Independen." },
{ "en": "Apa Itu Class Component (React)?", "id": "Komponen React Berbasis Kelas ES6." },
{ "en": "Apa Itu Function Component (React)?", "id": "Komponen React Berbasis Fungsi JavaScript." },
{ "en": "Apa Itu React Hooks?", "id": "Fitur Penggunaan State Di Function Component." },
{ "en": "Contoh React Hook?", "id": "useState, useEffect." },
{ "en": "Apa Itu Virtual DOM (React)?", "id": "Representasi DOM Virtual Dalam Memori." },
{ "en": "Apa Itu JSX (JavaScript XML)?", "id": "Sintaks Ekstensi JavaScript Mirip HTML." },
{ "en": "Apa Itu Conditional Rendering (React)?", "id": "Menampilkan UI Berdasarkan Kondisi." },
{ "en": "Apa Itu React Router?", "id": "Library Routing Navigasi Halaman React." },
{ "en": "Apa Itu Redux?", "id": "Library Manajemen State Global JavaScript." },
{ "en": "Apa Itu Store (Redux)?", "id": "Objek Penyimpan State Global Aplikasi." },
{ "en": "Apa Itu Action (Redux)?", "id": "Objek Pembawa Informasi Perubahan State." },
{ "en": "Apa Itu Reducer (Redux)?", "id": "Fungsi Murni Penghitung State Baru." },
{ "en": "Apa Itu Context API (React)?", "id": "Fitur Bawaan Manajemen State React." },
{ "en": "Apa Itu Single Page Application (SPA)?", "id": "Aplikasi Web Halaman Tunggal Dinamis." },
{ "en": "Apa Itu Server-Side Rendering (SSR)?", "id": "Render Halaman HTML Awal Server." },
{ "en": "Apa Itu Client-Side Rendering (CSR)?", "id": "Render Halaman HTML Awal Browser." },
{ "en": "Manfaat SSR?", "id": "SEO Lebih Baik, FCP Cepat." },
{ "en": "Manfaat CSR?", "id": "Interaktivitas Cepat Pasca Muat." },
{ "en": "Apa Itu Next.js?", "id": "Framework React (SSR, Static Site)." },
{ "en": "Apa Itu Gatsby.js?", "id": "Framework Static Site Generator React." },
{ "en": "Apa Itu Static Site Generator (SSG)?", "id": "Pembuat Situs Web HTML Statis." },
{ "en": "Apa Itu Jamstack?", "id": "Arsitektur Web (JavaScript, API, Markup)." },
{ "en": "Apa Itu Bootstrap (CSS)?", "id": "Framework CSS Populer Desain Responsif." },
{ "en": "Apa Itu Tailwind CSS?", "id": "Framework CSS Utility-First Modern." },
{ "en": "Apa Itu SASS (Syntactically Awesome Style Sheets)?", "id": "Preprocessor CSS Fitur Tambahan." },
{ "en": "Apa Itu LESS (CSS Preprocessor)?", "id": "Preprocessor CSS Alternatif SASS." },
{ "en": "Apa Itu CSS Preprocessor?", "id": "Alat Skrip CSS (Variabel, Nesting)." },
{ "en": "Apa Itu CSS-in-JS?", "id": "Metode Penulisan CSS Didalam JavaScript." },
{ "en": "Contoh Library CSS-in-JS?", "id": "Styled-Components, Emotion." },
{ "en": "Apa Itu BEM (Block, Element, Modifier)?", "id": "Metodologi Penamaan Kelas CSS." },
{ "en": "Apa Itu CSS Grid?", "id": "Sistem Layout CSS Dua Dimensi." },
{ "en": "Apa Itu CSS Flexbox?", "id": "Sistem Layout CSS Satu Dimensi." },
{ "en": "Apa Itu Responsive Web Design?", "id": "Desain Web Adaptif Ukuran Layar." },
{ "en": "Apa Itu Media Query (CSS)?", "id": "Aturan CSS Berdasarkan Karakteristik Perangkat." },
{ "en": "Apa Itu Mobile-First Design?", "id": "Desain Web Mulai Dari Mobile." },
{ "en": "Apa Itu Desktop-First Design?", "id": "Desain Web Mulai Dari Desktop." },
{ "en": "Apa Itu CSS Selector?", "id": "Pola Pemilih Elemen HTML Styling." },
{ "en": "Apa Itu CSS Specificity?", "id": "Aturan Penentu Prioritas Gaya CSS." },
{ "en": "Apa Itu 'Box Model' (CSS)?", "id": "Model Box (Content, Padding, Border, Margin)." },
{ "en": "Apa Itu 'padding' (CSS)?", "id": "Ruang Antara Konten Dan Border." },
{ "en": "Apa Itu 'margin' (CSS)?", "id": "Ruang Diluar Border Elemen." },
{ "en": "Apa Itu 'border' (CSS)?", "id": "Garis Tepi Mengelilingi Elemen." },
{ "en": "Apa Itu Properti 'position' (CSS)?", "id": "Properti Mengatur Posisi Elemen." },
{ "en": "Apa Itu 'position: static'?", "id": "Posisi Default Aliran Dokumen Normal." },
{ "en": "Apa Itu 'position: relative'?", "id": "Posisi Relatif Posisi Normal." },
{ "en": "Apa Itu 'position: absolute'?", "id": "Posisi Absolut Relatif Induk Terdekat." },
{ "en": "Apa Itu 'position: fixed'?", "id": "Posisi Tetap Relatif Viewport Browser." },
{ "en": "Apa Itu 'position: sticky'?", "id": "Posisi Campuran Relative Fixed (Scroll)." },
{ "en": "Apa Itu Properti 'display' (CSS)?", "id": "Properti Mengatur Tipe Tampilan Elemen." },
{ "en": "Apa Itu 'display: block'?", "id": "Elemen Blok (Lebar Penuh, Baris Baru)." },
{ "en": "Apa Itu 'display: inline'?", "id": "Elemen Inline (Sesuai Konten, Satu Baris)." },
{ "en": "Apa Itu 'display: inline-block'?", "id": "Elemen Inline (Margin, Padding, Lebar)." },
{ "en": "Apa Itu 'display: none'?", "id": "Menyembunyikan Elemen Dari Tampilan." },
{ "en": "Apa Itu 'z-index' (CSS)?", "id": "Properti Mengatur Urutan Tumpukan Elemen." },
{ "en": "Apa Itu Pseudoelemen (CSS)?", "id": "Menata Bagian Elemen (Contoh: ::before)." },
{ "en": "Apa Itu Pseudokelas (CSS)?", "id": "Menata Status Elemen (Contoh: :hover)." },
{ "en": "Apa Itu Event (JavaScript)?", "id": "Kejadian Aksi Pengguna (Klik, Hover)." },
{ "en": "Apa Itu Event Handler?", "id": "Fungsi Respon Penanganan Event." },
{ "en": "Apa Itu Event Listener?", "id": "Fungsi Menunggu Terjadinya Event." },
{ "en": "Apa Itu Event Bubbling?", "id": "Event M propagasi Elemen Anak Induk." },
{ "en": "Apa Itu Event Capturing?", "id": "Event Propagasi Elemen Induk Anak." },
{ "en": "Apa Itu 'this' (JavaScript)?", "id": "Keyword Merujuk Konteks Objek Saat Ini." },
{ "en": "Apa Itu 'Hoisting' (JavaScript)?", "id": "Deklarasi Variabel Fungsi Dipindah Ke Atas." },
{ "en": "Apa Itu 'Closure' (JavaScript)?", "id": "Fungsi Mengakses Variabel Lingkup Luar." },
{ "en": "Apa Itu 'Scope' (JavaScript)?", "id": "Konteks Aksesibilitas Variabel Fungsi." },
{ "en": "Apa Itu Global Scope?", "id": "Variabel Dapat Diakses Seluruh Program." },
{ "en": "Apa Itu Local Scope (Function Scope)?", "id": "Variabel Terbatas Didalam Fungsi." },
{ "en": "Apa Itu Block Scope (ES6)?", "id": "Variabel Terbatas Didalam Blok ({})." },
{ "en": "Perbedaan 'var', 'let', 'const'?", "id": "'Var' Fungsi, 'Let/Const' Blok." },
{ "en": "Apa Itu Tipe Data Primitif?", "id": "Tipe Data Dasar (String, Number, Boolean)." },
{ "en": "Apa Itu Tipe Data Non-Primitif?", "id": "Tipe Data Objek (Object, Array)." },
{ "en": "Perbedaan '==' Dan '==='?", "id": "'==' Nilai, '===' Nilai Tipe." },
{ "en": "Apa Itu 'NaN' (Not a Number)?", "id": "Nilai Representasi Angka Tidak Valid." },
{ "en": "Apa Itu 'undefined' (JavaScript)?", "id": "Variabel Dideklarasi, Belum Diisi Nilai." },
{ "en": "Apa Itu 'null' (JavaScript)?", "id": "Nilai Kosong Sengaja Diberikan." },
{ "en": "Apa Itu Arrow Function (ES6)?", "id": "Sintaks Fungsi Singkat (=>)." },
{ "en": "Apa Itu Template Literals (ES6)?", "id": "String Interpolasi Variabel (`${}`)." },
{ "en": "Apa Itu Destructuring (ES6)?", "id": "Membongkar Nilai Array Objek." },
{ "en": "Apa Itu Spread Operator (...)?", "id": "Menyebarkan Elemen Array Objek." },
{ "en": "Apa Itu Rest Operator (...)?", "id": "Mengumpulkan Sisa Elemen Array Fungsi." },
{ "en": "Apa Itu Promise (JavaScript)?", "id": "Objek Representasi Hasil Asinkron." },
{ "en": "Status Promise 'Pending'?", "id": "Status Awal Promise, Belum Selesai." },
{ "en": "Status Promise 'Fulfilled'?", "id": "Status Promise Operasi Berhasil." },
{ "en": "Status Promise 'Rejected'?", "id": "Status Promise Operasi Gagal." },
{ "en": "Apa Itu '.then()' (Promise)?", "id": "Menangani Hasil Promise 'Fulfilled'." },
{ "en": "Apa Itu '.catch()' (Promise)?", "id": "Menangani Hasil Promise 'Rejected' (Error)." },
{ "en": "Apa Itu 'Async/Await' (ES8)?", "id": "Sintaks Modern Penanganan Promise Asinkron." },
{ "en": "Apa Itu 'Async' (Keyword)?", "id": "Menandakan Fungsi Mengembalikan Promise." },
{ "en": "Apa Itu 'Await' (Keyword)?", "id": "Menjeda Eksekusi Menunggu Hasil Promise." },
{ "en": "Apa Itu 'Fetch' API?", "id": "API Browser Modern Permintaan Jaringan." },
{ "en": "Apa Itu 'XMLHttpRequest' (XHR)?", "id": "API Browser Lama Permintaan Jaringan." },
{ "en": "Apa Itu 'Ternary Operator'?", "id": "Operator Kondisional Singkat (?:)." },
{ "en": "Apa Itu 'Truthy' (JavaScript)?", "id": "Nilai Dianggap Benar Konteks Boolean." },
{ "en": "Apa Itu 'Falsy' (JavaScript)?", "id": "Nilai Dianggap Salah Konteks Boolean." },
{ "en": "Contoh Nilai 'Falsy'?", "id": "False, 0, String Kosong, Null." },
{ "en": "Apa Itu 'ES6' (ECMAScript 2015)?", "id": "Versi Standar Utama Pembaruan JavaScript." },
{ "en": "Apa Itu 'ECMAScript' (ES)?", "id": "Standar Spesifikasi Bahasa JavaScript." },
{ "en": "Apa Itu Modul (JavaScript)?", "id": "File Kode JavaScript Independen Terisolasi." },
{ "en": "Apa Itu 'import' (ES6 Module)?", "id": "Mengambil Fungsi Variabel Modul Lain." },
{ "en": "Apa Itu 'export' (ES6 Module)?", "id": "Membagikan Fungsi Variabel Modul Lain." },
{ "en": "Apa Itu 'CommonJS' (Modul)?", "id": "Sistem Modul Standar Node.js (Require)." },
{ "en": "Apa Itu 'require()' (CommonJS)?", "id": "Fungsi Import Modul CommonJS." },
{ "en": "Apa Itu 'module.exports' (CommonJS)?", "id": "Objek Export Modul CommonJS." },
{ "en": "Apa Itu 'Pure Function'?", "id": "Fungsi Hasil Sama Input Sama." },
{ "en": "Apa Itu 'Side Effect' (Fungsi)?", "id": "Fungsi Mengubah State Luar Dirinya." },
{ "en": "Apa Itu 'Immutability'?", "id": "Properti Objek Tidak Bisa Diubah." },
{ "en": "Apa Itu 'Callback Function'?", "id": "Fungsi Diteruskan Argumen Fungsi Lain." },
{ "en": "Apa Itu 'Callback Hell'?", "id": "Masalah Nesting Callback Bertingkat." },
{ "en": "Apa Itu 'Higher-Order Function' (HOF)?", "id": "Fungsi Menerima Mengembalikan Fungsi." },
{ "en": "Contoh HOF (JavaScript)?", "id": "Map, Filter, Reduce." },
{ "en": "Apa Itu '.map()' (Array)?", "id": "Membuat Array Baru Hasil Transformasi." },
{ "en": "Apa Itu '.filter()' (Array)?", "id": "Membuat Array Baru Elemen Lolos Tes." },
{ "en": "Apa Itu '.reduce()' (Array)?", "id": "Mengurangi Array Menjadi Satu Nilai." },
{ "en": "Apa Itu 'JSON.stringify()'?", "id": "Mengubah Objek JavaScript Menjadi String JSON." },
{ "en": "Apa Itu 'JSON.parse()'?", "id": "Mengubah String JSON Menjadi Objek JavaScript." },
{ "en": "Apa Itu 'localStorage.setItem()'?", "id": "Menyimpan Data Ke Local Storage." },
{ "en": "Apa Itu 'localStorage.getItem()'?", "id": "Mengambil Data Dari Local Storage." },
{ "en": 'Apa Itu \'sessionStorage.setItem()\'?', "id": "Menyimpan Data Ke Session Storage." },
{ "en": "Apa Itu 'sessionStorage.getItem()'?", "id": "Mengambil Data Dari Session Storage." },
{ "en": "Apa Itu WebGL (Web Graphics Library)?", "id": "API JavaScript Render Grafis 3D." },
{ "en": "Apa Itu Canvas (HTML)?", "id": "Elemen HTML Menggambar Grafis JavaScript." },
{ "en": "Apa Itu SVG (Scalable Vector Graphics)?", "id": "Format Gambar Vektor Berbasis XML." },
{ "en": "Perbedaan SVG Dan Canvas?", "id": "SVG Vektor DOM, Canvas Piksel." },
{ "en": "Apa Itu Geolocation API?", "id": "API Mendapatkan Lokasi Geografis Pengguna." },
{ "en": "Apa Itu Drag and Drop API?", "id": "API Fitur Seret Lepas Elemen." },
{ "en": "Apa Itu WebRTC (Web Real-Time Communication)?", "id": "API Komunikasi Audio Video Real-time." },
{ "en": "Apa Itu Framework?", "id": "Kerangka Kerja Pengembangan Perangkat Lunak." },
{ "en": "Apa Itu Library (Pustaka)?", "id": "Kumpulan Kode Jadi Siap Pakai." },
{ "en": "Perbedaan Framework Dan Library?", "id": "Framework Mengatur Alur, Library Dipanggil." },
{ "en": "Apa Itu Inversion of Control (IoC)?", "id": "Prinsip Framework Mengontrol Alur Kode." },
{ "en": "Apa Itu Dependency Injection (DI)?", "id": "Pola Desain Injeksi Dependensi Eksternal." },
{ "en": "Apa Itu ORM (Object-Relational Mapping)?", "id": "Teknik Pemetaan Objek Ke Database." },
{ "en": "Contoh ORM?", "id": "Sequelize, TypeORM, SQLAlchemy." },
{ "en": "Manfaat ORM?", "id": "Abstraksi Database, Produktivitas Pengembang." },
{ "en": "Apa Itu ODM (Object-Document Mapping)?", "id": "Pemetaan Objek Ke Database Dokumen." },
{ "en": "Contoh ODM?", "id": "Mongoose (Untuk MongoDB)." },
{ "en": "Apa Itu CRUD (Create, Read, Update, Delete)?", "id": "Empat Operasi Dasar Database." },
{ "en": "Apa Itu API Testing?", "id": "Pengujian Fungsionalitas Reliabilitas API." },
{ "en": "Alat API Testing Populer?", "id": "Postman, Insomnia." },
{ "en": "Apa Itu Unit Test?", "id": "Pengujian Unit Terkecil Kode Program." },
{ "en": "Apa Itu Framework Unit Test JS?", "id": "Jest, Mocha, Jasmine." },
{ "en": "Apa Itu End-to-End (E2E) Testing?", "id": "Pengujian Alur Aplikasi Penuh Pengguna." },
{ "en": "Framework E2E Testing Populer?", "id": "Cypress, Selenium, Playwright." },
{ "en": "Apa Itu Selenium?", "id": "Alat Otomatisasi Interaksi Browser Web." },
{ "en": "Apa Itu Cypress?", "id": "Framework E2E Testing JavaScript Modern." },
{ "en": "Apa Itu Headless Testing?", "id": "Pengujian Browser Tanpa Antarmuka Grafis." },
{ "en": "Apa Itu Mocking (Testing)?", "id": "Simulasi Objek Dependensi Saat Pengujian." },
{ "en": "Apa Itu Stub (Testing)?", "id": "Objek Pengganti Respon Palsu Sederhana." },
{ "en": "Apa Itu Assertion (Testing)?", "id": "Verifikasi Hasil Aktual Sesuai Harapan." },
{ "en": "Apa Itu Test Coverage?", "id": "Ukuran Persentase Kode Tercakup Tes." },
{ "en": "Apa Itu Tipe Data Integer?", "id": "Tipe Data Bilangan Bulat Positif Negatif." },
{ "en": "Apa Itu Tipe Data Float?", "id": "Tipe Data Bilangan Desimal (Pecahan)." },
{ "en": "Apa Itu Tipe Data Double?", "id": "Tipe Data Float Presisi Ganda." },
{ "en": "Apa Itu Tipe Data Boolean?", "id": "Tipe Data Logis (True, False)." },
{ "en": "Apa Itu Tipe Data Char?", "id": "Tipe Data Satu Karakter Huruf." },
{ "en": "Apa Itu Tipe Data String?", "id": "Tipe Data Kumpulan Karakter Teks." },
{ "en": "Apa Itu Tipe Data Array?", "id": "Kumpulan Elemen Data Tipe Sama." },
{ "en": "Apa Itu Tipe Data Object?", "id": "Kumpulan Pasangan Kunci-Nilai Properti." },
{ "en": "Apa Itu Tipe Data Null?", "id": "Tipe Data Nilai Kosong Sengaja." },
{ "en": "Apa Itu Tipe Data Undefined?", "id": "Tipe Data Variabel Belum Diinisialisasi." },
{ "en": "Apa Itu Casting (Tipe Data)?", "id": "Proses Konversi Tipe Data." },
{ "en": "Apa Itu Implicit Casting?", "id": "Konversi Tipe Data Otomatis Bahasa." },
{ "en": "Apa Itu Explicit Casting?", "id": "Konversi Tipe Data Manual Programmer." },
{ "en": "Apa Itu Concatenation (String)?", "id": "Proses Penggabungan Dua String Teks." },
{ "en": "Apa Itu Substring?", "id": "Bagian Potongan Dari String Teks." },
{ "en": "Apa Itu Stack (Struktur Data)?", "id": "Struktur Data LIFO (Last-In, First-Out)." },
{ "en": "Operasi Stack 'Push'?", "id": "Menambah Elemen Ke Atas Tumpukan." },
{ "en": "Operasi Stack 'Pop'?", "id": "Menghapus Elemen Teratas Tumpukan." },
{ "en": "Operasi Stack 'Peek'?", "id": "Melihat Elemen Teratas Tanpa Menghapus." },
{ "en": "Apa Itu Queue (Struktur Data)?", "id": "Struktur Data FIFO (First-In, First-Out)." },
{ "en": "Operasi Queue 'Enqueue'?", "id": "Menambah Elemen Ke Belakang Antrean." },
{ "en": "Operasi Queue 'Dequeue'?", "id": "Menghapus Elemen Terdepan Antrean." },
{ "en": "Apa Itu Linked List?", "id": "Struktur Data Elemen Terhubung Pointer." },
{ "en": "Apa Itu Node (Linked List)?", "id": "Elemen Data Pointer Berikutnya." },
{ "en": "Apa Itu Head (Linked List)?", "id": "Pointer Penunjuk Node Pertama List." },
{ "en": "Apa Itu Tail (Linked List)?", "id": "Pointer Penunjuk Node Terakhir List." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
