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


  { "en": "Apa Itu Jaringan Komputer?", "id": "Kumpulan Perangkat Terhubung Untuk Berbagi Sumber Daya." },
  { "en": "Apa Fungsi Utama Dari Router?", "id": "Meneruskan Paket Data Antar Jaringan Berbeda." },
  { "en": "Apa Kepanjangan Dari LAN (Local Area Network)?", "id": "Jaringan Area Lokal." },
  { "en": "Apa Perbedaan Antara Hub Dan Switch?", "id": "Switch Lebih Cerdas Dalam Mengirimkan Data." },
  { "en": "Apa Itu Alamat IP (Internet Protocol)?", "id": "Alamat Unik Perangkat Di Jaringan." },
  { "en": "Apa Fungsi Dari DNS (Domain Name System)?", "id": "Menerjemahkan Nama Domain Menjadi Alamat IP." },
  { "en": "Apa Itu Firewall Dalam Keamanan Jaringan?", "id": "Sistem Keamanan Yang Mengontrol Lalu Lintas." },
  { "en": "Apa Kepanjangan Dari WAN (Wide Area Network)?", "id": "Jaringan Area Luas." },
  { "en": "Apa Itu Topologi Jaringan?", "id": "Tata Letak Fisik Atau Logis Jaringan." },
  { "en": "Sebutkan Contoh Topologi Fisik?", "id": "Bus, Cincin, Bintang, Dan Jala." },
  { "en": "Apa Itu Protokol Jaringan?", "id": "Aturan Komunikasi Antar Perangkat Jaringan." },
  { "en": "Apa Kepanjangan Dari TCP/IP (Transmission Control Protocol/Internet Protocol)?", "id": "Protokol Standar Untuk Internet." },
  { "en": "Apa Fungsi Lapisan Fisik Dalam Model OSI?", "id": "Transmisi Bit Mentah Melalui Media Fisik." },
  { "en": "Apa Itu Bandwidth Dalam Jaringan?", "id": "Kapasitas Maksimal Transfer Data Suatu Jalur." },
  { "en": "Apa Kepanjangan Dari MAC (Media Access Control) Address?", "id": "Alamat Kontrol Akses Media." },
  { "en": "Apa Peran Dari Kabel Ethernet?", "id": "Menghubungkan Perangkat Dalam Jaringan Kabel." },
  { "en": "Apa Itu Jaringan Nirkabel?", "id": "Jaringan Yang Tidak Menggunakan Kabel Fisik." },
  { "en": "Apa Kepanjangan Dari Wi-Fi (Wireless Fidelity)?", "id": "Teknologi Jaringan Nirkabel Populer." },
  { "en": "Apa Fungsi Dari Access Point?", "id": "Menghubungkan Perangkat Nirkabel Ke Jaringan Kabel." },
  { "en": "Apa Itu Malware?", "id": "Perangkat Lunak Berbahaya Yang Merusak Sistem." },
  { "en": "Sebutkan Contoh Malware?", "id": "Virus, Worm, Trojan, Dan Ransomware." },
  { "en": "Apa Itu Enkripsi?", "id": "Proses Mengamankan Data Dengan Kode Rahasia." },
  { "en": "Apa Fungsi Dari VPN (Virtual Private Network)?", "id": "Membuat Koneksi Aman Melalui Jaringan Publik." },
  { "en": "Apa Itu Phishing?", "id": "Upaya Penipuan Untuk Mendapatkan Informasi Sensitif." },
  { "en": "Apa Perbedaan Antara IPv4 Dan IPv6?", "id": "IPv6 Memiliki Ruang Alamat Lebih Besar." },
  { "en": "Apa Itu Laten?", "id": "Waktu Tunda Pengiriman Data Di Jaringan." },
  { "en": "Apa Fungsi Dari DHCP (Dynamic Host Configuration Protocol)?", "id": "Memberikan Alamat IP Secara Otomatis." },
  { "en": "Apa Itu Model OSI (Open Systems Interconnection)?", "id": "Kerangka Konseptual Untuk Fungsi Jaringan." },
  { "en": "Berapa Jumlah Lapisan Pada Model OSI?", "id": "Tujuh Lapisan Fungsional Yang Berbeda." },
  { "en": "Apa Itu Lapisan Aplikasi Pada Model OSI?", "id": "Lapisan Yang Berinteraksi Langsung Dengan Pengguna." },
  { "en": "Apa Itu Gateway Dalam Jaringan?", "id": "Titik Keluar Dari Satu Jaringan." },
  { "en": "Apa Fungsi Dari Network Interface Card (NIC)?", "id": "Menghubungkan Komputer Ke Jaringan Komputer." },
  { "en": "Apa Itu Subnet Mask?", "id": "Membagi Jaringan Menjadi Sub-Jaringan." },
  { "en": "Apa Itu Serangan DDoS (Distributed Denial of Service)?", "id": "Serangan Yang Membuat Layanan Tidak Tersedia." },
  { "en": "Apa Itu Packet Switching?", "id": "Metode Pengelompokan Data Untuk Transmisi." },
  { "en": "Apa Fungsi Dari Repeater?", "id": "Memperkuat Sinyal Jaringan Untuk Jarak Jauh." },
  { "en": "Apa Itu Port Jaringan?", "id": "Titik Akhir Komunikasi Dalam Sistem Operasi." },
  { "en": "Apa Perbedaan Antara Protokol TCP Dan UDP?", "id": "TCP Andal, UDP Lebih Cepat." },
  { "en": "Apa Itu Intrusion Detection System (IDS)?", "id": "Sistem Yang Mendeteksi Aktivitas Jaringan Mencurigakan." },
  { "en": "Apa Itu Kabel Serat Optik?", "id": "Media Transmisi Data Menggunakan Cahaya." },
  { "en": "Apa Keuntungan Menggunakan Serat Optik?", "id": "Kecepatan Tinggi Dan Tahan Terhadap Gangguan." },
  { "en": "Apa Itu Server?", "id": "Komputer Yang Menyediakan Layanan Untuk Klien." },
  { "en": "Apa Itu Klien Dalam Model Klien-Server?", "id": "Komputer Yang Meminta Layanan Dari Server." },
  { "en": "Apa Itu Jaringan Peer-to-Peer (P2P)?", "id": "Setiap Perangkat Dapat Bertindak Sebagai Klien/Server." },
  { "en": "Apa Itu Bluetooth?", "id": "Teknologi Nirkabel Untuk Jarak Pendek." },
  { "en": "Apa Fungsi Dari Proxy Server?", "id": "Bertindak Sebagai Perantara Antara Pengguna Dan Internet." },
  { "en": "Apa Itu Authentication?", "id": "Proses Verifikasi Identitas Pengguna Atau Perangkat." },
  { "en": "Apa Itu Otorisasi?", "id": "Proses Pemberian Hak Akses Sumber Daya." },
  { "en": "Apa Itu Social Engineering Dalam Keamanan?", "id": "Manipulasi Psikologis Untuk Mendapatkan Informasi." },
  { "en": "Apa Itu Two-Factor Authentication (2FA)?", "id": "Metode Keamanan Dengan Dua Langkah Verifikasi." },
  { "en": "Apa Itu Throughput?", "id": "Tingkat Transfer Data Aktual Yang Berhasil." },
  { "en": "Apa Fungsi Dari Bridge?", "id": "Menghubungkan Dua Segmen Jaringan Lokal." },
  { "en": "Apa Itu Packet Sniffing?", "id": "Mencegat Dan Menganalisis Lalu Lintas Jaringan." },
  { "en": "Apa Itu Kriptografi?", "id": "Ilmu Dan Seni Menjaga Keamanan Pesan." },
  { "en": "Apa Perbedaan Antara Enkripsi Simetris Dan Asimetris?", "id": "Simetris Satu Kunci, Asimetris Dua Kunci." },
  { "en": "Apa Itu Sertifikat Digital?", "id": "File Elektronik Untuk Membuktikan Identitas Online." },
  { "en": "Apa Kepanjangan Dari HTTP (Hypertext Transfer Protocol)?", "id": "Protokol Untuk Mentransfer Halaman Web." },
  { "en": "Apa Kepanjangan Dari HTTPS (Hypertext Transfer Protocol Secure)?", "id": "Versi Aman Dari Protokol HTTP." },
  { "en": "Apa Itu Cookie?", "id": "File Kecil Yang Disimpan Di Komputer Pengguna." },
  { "en": "Apa Fungsi Dari Command Ping?", "id": "Menguji Konektivitas Antara Dua Perangkat Jaringan." },
  { "en": "Apa Itu VLAN (Virtual Local Area Network)?", "id": "Jaringan Logis Pada Jaringan Fisik Tunggal." },
  { "en": "Apa Keuntungan Menggunakan VLAN?", "id": "Meningkatkan Keamanan Dan Manajemen Jaringan." },
  { "en": "Apa Itu Network Address Translation (NAT)?", "id": "Mengubah Alamat IP Privat Menjadi Publik." },
  { "en": "Apa Itu Topologi Mesh?", "id": "Setiap Perangkat Terhubung Ke Setiap Perangkat Lain." },
  { "en": "Apa Keuntungan Topologi Mesh?", "id": "Sangat Andal Dan Tahan Terhadap Kegagalan." },
  { "en": "Apa Itu Spyware?", "id": "Malware Yang Memata-matai Aktivitas Pengguna." },
  { "en": "Apa Itu Adware?", "id": "Malware Yang Menampilkan Iklan Tidak Diinginkan." },
  { "en": "Apa Itu Botnet?", "id": "Jaringan Komputer Terinfeksi Yang Dikendalikan Penyerang." },
  { "en": "Apa Fungsi Dari Antivirus?", "id": "Mendeteksi Dan Menghapus Perangkat Lunak Berbahaya." },
  { "en": "Apa Itu Patch Keamanan?", "id": "Pembaruan Perangkat Lunak Untuk Memperbaiki Kerentanan." },
  { "en": "Apa Itu Zero-Day Exploit?", "id": "Serangan Yang Memanfaatkan Kerentanan Tidak Dikenal." },
  { "en": "Apa Itu Topologi Bintang?", "id": "Semua Perangkat Terhubung Ke Titik Pusat." },
  { "en": "Apa Kerugian Topologi Bintang?", "id": "Kegagalan Pusat Melumpuhkan Seluruh Jaringan." },
  { "en": "Apa Itu Ethernet Frame?", "id": "Unit Data Pada Lapisan Data Link." },
  { "en": "Apa Fungsi Dari Switch Layer 2?", "id": "Meneruskan Data Berdasarkan Alamat MAC." },
  { "en": "Apa Fungsi Dari Router Layer 3?", "id": "Meneruskan Data Berdasarkan Alamat IP." },
  { "en": "Apa Itu Kabel Coaxial?", "id": "Jenis Kabel Tembaga Dengan Pelindung Logam." },
  { "en": "Apa Itu Jitter Dalam Jaringan?", "id": "Variasi Waktu Tiba Paket Data." },
  { "en": "Apa Itu Quality of Service (QoS)?", "id": "Manajemen Lalu Lintas Jaringan Untuk Kinerja." },
  { "en": "Apa Itu Spoofing?", "id": "Pemalsuan Identitas Dalam Komunikasi Jaringan." },
  { "en": "Apa Itu SQL Injection?", "id": "Serangan Yang Mengeksploitasi Celah Keamanan Database." },
  { "en": "Apa Itu Cross-Site Scripting (XSS)?", "id": "Jenis Serangan Injeksi Kode Pada Web." },
  { "en": "Apa Itu Topologi Bus?", "id": "Semua Perangkat Terhubung Ke Kabel Tunggal." },
  { "en": "Apa Kerugian Topologi Bus?", "id": "Satu Kerusakan Kabel Dapat Mempengaruhi Jaringan." },
  { "en": "Apa Itu Access Control List (ACL)?", "id": "Daftar Aturan Izin Akses Jaringan." },
  { "en": "Apa Itu Honeypot?", "id": "Sistem Umpan Untuk Menarik Penyerang Siber." },
  { "en": "Apa Itu Biometrik Dalam Keamanan?", "id": "Otentikasi Berdasarkan Karakteristik Fisik Unik." },
  { "en": "Apa Itu Protokol FTP (File Transfer Protocol)?", "id": "Protokol Untuk Mentransfer File Antar Komputer." },
  { "en": "Apa Itu Protokol SMTP (Simple Mail Transfer Protocol)?", "id": "Protokol Standar Untuk Mengirim Email." },
  { "en": "Apa Itu Protokol POP3 (Post Office Protocol version 3)?", "id": "Protokol Untuk Menerima Email Dari Server." },
  { "en": "Apa Itu Protokol IMAP (Internet Message Access Protocol)?", "id": "Protokol Untuk Mengakses Email Di Server." },
  { "en": "Apa Itu Data Center?", "id": "Fasilitas Pusat Untuk Menyimpan Data Komputer." },
  { "en": "Apa Itu Cloud Computing?", "id": "Penyediaan Layanan Komputasi Melalui Internet." },
  { "en": "Apa Itu Internet of Things (IoT)?", "id": "Jaringan Perangkat Fisik Yang Terhubung Internet." },
  { "en": "Apa Itu Topologi Cincin?", "id": "Perangkat Terhubung Dalam Konfigurasi Lingkaran." },
  { "en": "Bagaimana Data Bergerak Dalam Topologi Cincin?", "id": "Dalam Satu Arah Mengelilingi Cincin." },
  { "en": "Apa Itu Token Ring?", "id": "Protokol Jaringan Yang Menggunakan Token." },
  { "en": "Apa Itu Collision Domain?", "id": "Segmen Jaringan Tempat Terjadinya Tabrakan Paket." },
  { "en": "Apa Itu Broadcast Domain?", "id": "Area Jaringan Tempat Pesan Broadcast Dikirim." },
  { "en": "Apa Peran Dari Address Resolution Protocol (ARP)?", "id": "Memetakan Alamat IP Ke Alamat MAC." },
  { "en": "Apa Itu Man-in-the-Middle (MITM) Attack?", "id": "Penyerang Mencegat Komunikasi Dua Pihak." },
  { "en": "Apa Itu Demilitarized Zone (DMZ) Dalam Jaringan?", "id": "Subjaringan Terisolasi Antara Jaringan Internal Dan Eksternal." },
  { "en": "Apa Fungsi Dari Protokol ICMP (Internet Control Message Protocol)?", "id": "Mengirim Pesan Kesalahan Dan Informasi Operasional." },
  { "en": "Apa Itu Virtualisasi Jaringan?", "id": "Membuat Beberapa Jaringan Virtual Di Atas Jaringan Fisik." },
  { "en": "Apa Itu Software-Defined Networking (SDN)?", "id": "Pendekatan Untuk Mengelola Jaringan Secara Terpusat." },
  { "en": "Apa Perbedaan Antara Kabel UTP Dan STP?", "id": "STP Memiliki Pelindung Untuk Mengurangi Interferensi." },
  { "en": "Apa Kepanjangan Dari UTP (Unshielded Twisted Pair)?", "id": "Pasangan Terpilin Tanpa Pelindung." },
  { "en": "Apa Kepanjangan Dari STP (Shielded Twisted Pair)?", "id": "Pasangan Terpilin Dengan Pelindung." },
  { "en": "Apa Itu Denial of Service (DoS) Attack?", "id": "Serangan Yang Membuat Sumber Daya Tidak Tersedia." },
  { "en": "Apa Itu Kerentanan (Vulnerability) Dalam Keamanan?", "id": "Kelemahan Dalam Sistem Yang Dapat Dieksploitasi." },
  { "en": "Apa Itu Exploit?", "id": "Kode Yang Memanfaatkan Kerentanan Sistem." },
  { "en": "Apa Fungsi Dari Port Scanning?", "id": "Memeriksa Port Terbuka Pada Suatu Sistem." },
  { "en": "Apa Itu Standar IEEE 802.11?", "id": "Spesifikasi Untuk Jaringan Area Lokal Nirkabel." },
  { "en": "Apa Itu Handshake Tiga Arah TCP?", "id": "Proses Membangun Koneksi TCP Antara Klien-Server." },
  { "en": "Apa Itu Session Hijacking?", "id": "Pengambilalihan Sesi Pengguna Yang Valid." },
  { "en": "Apa Itu Cookie Poisoning?", "id": "Memodifikasi Cookie Untuk Mendapatkan Akses Tidak Sah." },
  { "en": "Apa Fungsi Dari Lapisan Sesi Model OSI?", "id": "Mengelola Dan Mengakhiri Sesi Antar Aplikasi." },
  { "en": "Apa Itu Lapisan Presentasi Model OSI?", "id": "Memformat Dan Mengenkripsi Data Untuk Lapisan Aplikasi." },
  { "en": "Apa Itu Full-Duplex?", "id": "Komunikasi Dua Arah Yang Terjadi Secara Bersamaan." },
  { "en": "Apa Itu Half-Duplex?", "id": "Komunikasi Dua Arah Tetapi Tidak Secara Bersamaan." },
  { "en": "Apa Itu Simplex?", "id": "Komunikasi Satu Arah Saja." },
  { "en": "Apa Itu Network Topology Diagram?", "id": "Representasi Visual Dari Sebuah Jaringan Komputer." },
  { "en": "Apa Itu Routing Protocol?", "id": "Protokol Yang Digunakan Router Untuk Bertukar Informasi." },
  { "en": "Sebutkan Contoh Routing Protocol Dinamis?", "id": "RIP, OSPF, Dan BGP." },
  { "en": "Apa Itu Static Routing?", "id": "Rute Jaringan Yang Dikonfigurasi Secara Manual." },
  { "en": "Apa Itu Dynamic Routing?", "id": "Router Secara Otomatis Mempelajari Rute Jaringan." },
  { "en": "Apa Kepanjangan Dari RIP (Routing Information Protocol)?", "id": "Protokol Informasi Perutean." },
  { "en": "Apa Kepanjangan Dari OSPF (Open Shortest Path First)?", "id": "Protokol Perutean Link-State Interior." },
  { "en": "Apa Itu Autonomous System (AS)?", "id": "Sekelompok Jaringan IP Di Bawah Satu Kontrol." },
  { "en": "Apa Itu Border Gateway Protocol (BGP)?", "id": "Protokol Perutean Standar Untuk Internet." },
  { "en": "Apa Itu Time to Live (TTL)?", "id": "Mekanisme Yang Membatasi Umur Paket Data." },
  { "en": "Apa Itu Keamanan Fisik Dalam Jaringan?", "id": "Melindungi Peralatan Jaringan Dari Akses Fisik." },
  { "en": "Apa Itu Tailgating Atau Piggybacking?", "id": "Mengikuti Seseorang Untuk Masuk Area Terlarang." },
  { "en": "Apa Itu Rootkit?", "id": "Jenis Malware Yang Dirancang Untuk Tetap Tersembunyi." },
  { "en": "Apa Itu Data Breach?", "id": "Insiden Keamanan Dimana Data Sensitif Dicuri." },
  { "en": "Apa Itu Cyber Espionage?", "id": "Penggunaan Teknik Siber Untuk Mendapatkan Informasi Rahasia." },
  { "en": "Apa Itu Penetration Testing?", "id": "Simulasi Serangan Siber Untuk Menguji Keamanan." },
  { "en": "Apa Itu Ethical Hacking?", "id": "Peretasan Resmi Untuk Menemukan Kerentanan." },
  { "en": "Apa Itu Cyberspace?", "id": "Lingkungan Virtual Yang Diciptakan Oleh Jaringan Komputer." },
  { "en": "Apa Itu Dark Web?", "id": "Bagian Internet Yang Memerlukan Perangkat Lunak Khusus." },
  { "en": "Apa Itu TOR (The Onion Router)?", "id": "Jaringan Yang Memungkinkan Komunikasi Anonim." },
  { "en": "Apa Itu Blockchain?", "id": "Buku Besar Digital Terdistribusi Yang Aman." },
  { "en": "Apa Itu Cryptocurrency?", "id": "Mata Uang Digital Yang Menggunakan Kriptografi." },
  { "en": "Apa Itu Domain Name Registrar?", "id": "Perusahaan Yang Mengelola Reservasi Nama Domain." },
  { "en": "Apa Itu Top-Level Domain (TLD)?", "id": "Bagian Terakhir Dari Sebuah Nama Domain." },
  { "en": "Sebutkan Contoh Top-Level Domain?", "id": ".Com, .Org, Dan .Net." },
  { "en": "Apa Itu Subdomain?", "id": "Domain Yang Merupakan Bagian Dari Domain Utama." },
  { "en": "Apa Itu World Wide Web (WWW)?", "id": "Sistem Informasi Dokumen Hypertext Yang Terhubung." },
  { "en": "Apa Perbedaan Antara Internet Dan WWW?", "id": "Internet Infrastruktur, WWW Layanan Di Atasnya." },
  { "en": "Apa Itu Uniform Resource Locator (URL)?", "id": "Alamat Spesifik Sumber Daya Di Web." },
  { "en": "Apa Itu Web Browser?", "id": "Perangkat Lunak Untuk Mengakses World Wide Web." },
  { "en": "Apa Itu Web Server?", "id": "Menyimpan Dan Mengirimkan Konten Web Ke Pengguna." },
  { "en": "Apa Itu Caching?", "id": "Menyimpan Data Sementara Untuk Akses Lebih Cepat." },
  { "en": "Apa Itu Load Balancing?", "id": "Mendistribusikan Lalu Lintas Jaringan Ke Beberapa Server." },
  { "en": "Apa Itu Failover?", "id": "Sistem Cadangan Yang Aktif Saat Utama Gagal." },
  { "en": "Apa Itu Redundancy Dalam Jaringan?", "id": "Duplikasi Komponen Kritis Untuk Cadangan." },
  { "en": "Apa Itu Uptime?", "id": "Waktu Suatu Sistem Beroperasi Tanpa Gangguan." },
  { "en": "Apa Itu Downtime?", "id": "Waktu Suatu Sistem Tidak Beroperasi." },
  { "en": "Apa Itu Service Level Agreement (SLA)?", "id": "Perjanjian Tingkat Layanan Antara Penyedia Dan Klien." },
  { "en": "Apa Itu Brute Force Attack?", "id": "Mencoba Semua Kombinasi Kata Sandi." },
  { "en": "Apa Itu Dictionary Attack?", "id": "Menggunakan Daftar Kata Untuk Menebak Kata Sandi." },
  { "en": "Apa Itu Rainbow Table Attack?", "id": "Serangan Kata Sandi Menggunakan Tabel Hash." },
  { "en": "Apa Itu Salting Dalam Kriptografi?", "id": "Menambahkan Data Acak Sebelum Proses Hashing." },
  { "en": "Apa Itu Hashing?", "id": "Mengubah Data Menjadi String Karakter Unik." },
  { "en": "Apa Itu Digital Signature?", "id": "Skema Matematika Untuk Memverifikasi Keaslian Pesan." },
  { "en": "Apa Itu Public Key Infrastructure (PKI)?", "id": "Sistem Untuk Mengelola Kunci Kriptografi Publik." },
  { "en": "Apa Itu Certificate Authority (CA)?", "id": "Entitas Yang Menerbitkan Sertifikat Digital." },
  { "en": "Apa Itu Manfaat Dari Jaringan Komputer?", "id": "Berbagi Sumber Daya, Komunikasi, Dan Akses Informasi." },
  { "en": "Apa Itu Network Latency?", "id": "Total Waktu Tunda Dalam Perjalanan Data." },
  { "en": "Apa Itu Packet Loss?", "id": "Kegagalan Satu Atau Lebih Paket Mencapai Tujuan." },
  { "en": "Apa Itu Congestion?", "id": "Kelebihan Beban Lalu Lintas Pada Jaringan." },
  { "en": "Apa Itu Flow Control?", "id": "Mekanisme Untuk Mengatur Laju Transmisi Data." },
  { "en": "Apa Itu Error Detection?", "id": "Teknik Untuk Mendeteksi Kesalahan Transmisi Data." },
  { "en": "Apa Itu Parity Check?", "id": "Metode Sederhana Untuk Deteksi Kesalahan." },
  { "en": "Apa Itu Cyclic Redundancy Check (CRC)?", "id": "Kode Pendeteksi Kesalahan Yang Lebih Kuat." },
  { "en": "Apa Itu Data Encapsulation?", "id": "Proses Menambahkan Informasi Header Ke Data." },
  { "en": "Apa Itu Protokol SSH (Secure Shell)?", "id": "Protokol Jaringan Kriptografi Untuk Komunikasi Aman." },
  { "en": "Apa Itu Telnet?", "id": "Protokol Jaringan Lama Yang Tidak Aman." },
  { "en": "Apa Itu Intrusion Prevention System (IPS)?", "id": "Sistem Yang Mendeteksi Dan Mencegah Serangan." },
  { "en": "Apa Perbedaan Antara IDS Dan IPS?", "id": "IPS Dapat Memblokir, IDS Hanya Mendeteksi." },
  { "en": "Apa Itu End-to-End Encryption?", "id": "Hanya Pengirim Dan Penerima Yang Bisa Membaca." },
  { "en": "Apa Itu Wireless Access Point (WAP)?", "id": "Perangkat Keras Yang Memungkinkan Koneksi Nirkabel." },
  { "en": "Apa Itu Service Set Identifier (SSID)?", "id": "Nama Unik Dari Sebuah Jaringan Nirkabel." },
  { "en": "Apa Itu Wi-Fi Protected Access (WPA)?", "id": "Protokol Keamanan Untuk Jaringan Nirkabel." },
  { "en": "Apa Itu Wired Equivalent Privacy (WEP)?", "id": "Standar Keamanan Nirkabel Lama Yang Rentan." },
  { "en": "Apa Itu MAC Filtering?", "id": "Membatasi Akses Jaringan Berdasarkan Alamat MAC." },
  { "en": "Apa Itu Network Segmentation?", "id": "Membagi Jaringan Menjadi Sub-Jaringan Terisolasi." },
  { "en": "Apa Itu Air Gap Security?", "id": "Mengisolasi Komputer Secara Fisik Dari Jaringan." },
  { "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Permanen Pada Perangkat Keras." },
  { "en": "Apa Itu Patch Management?", "id": "Proses Mengelola Pembaruan Perangkat Lunak." },
  { "en": "Apa Itu Command and Control (C2) Server?", "id": "Server Terpusat Yang Mengontrol Jaringan Botnet." },
  { "en": "Apa Itu Threat Intelligence?", "id": "Informasi Untuk Memahami Ancaman Siber." },
  { "en": "Apa Itu Cyber Forensics?", "id": "Investigasi Kejahatan Yang Terjadi Di Dunia Maya." },
  { "en": "Apa Itu Network Sniffing?", "id": "Aktivitas Mencegat Paket Data Di Jaringan." },
  { "en": "Apa Fungsi Dari Command Traceroute Atau Tracert?", "id": "Melacak Rute Paket Data Ke Tujuan." },
  { "en": "Apa Itu Port Forwarding?", "id": "Mengarahkan Lalu Lintas Dari Satu Port Ke Lainnya." },
  { "en": "Apa Itu Bastion Host?", "id": "Komputer Yang Dikeraskan Khusus Di Jaringan." },
  { "en": "Apa Kepanjangan Dari WPA2 (Wi-Fi Protected Access 2)?", "id": "Versi Peningkatan Keamanan Jaringan Nirkabel." },
  { "en": "Apa Itu Keylogger?", "id": "Perangkat Lunak Yang Merekam Setiap Tombol Ditekan." },
  { "en": "Apa Itu Metrik Routing?", "id": "Nilai Yang Digunakan Untuk Mengukur Kelayakan Rute." },
  { "en": "Apa Itu Hop Count Dalam Jaringan?", "id": "Jumlah Router Yang Dilewati Paket Data." },
  { "en": "Apa Itu Default Gateway?", "id": "Router Tujuan Saat Tidak Ada Rute Lain." },
  { "en": "Apa Itu Classless Inter-Domain Routing (CIDR)?", "id": "Metode Alokasi Alamat IP Yang Fleksibel." },
  { "en": "Apa Itu Unicast?", "id": "Pengiriman Pesan Ke Satu Tujuan Tunggal." },
  { "en": "Apa Itu Multicast?", "id": "Pengiriman Pesan Ke Grup Tujuan Tertentu." },
  { "en": "Apa Itu Broadcast?", "id": "Pengiriman Pesan Ke Semua Perangkat Di Jaringan." },
  { "en": "Apa Itu Broadcast Storm?", "id": "Jumlah Pesan Broadcast Yang Sangat Tinggi." },
  { "en": "Apa Fungsi Loopback Address (127.0.0.1)?", "id": "Menguji Tumpukan Jaringan Pada Host Lokal." },
  { "en": "Apa Itu Power over Ethernet (PoE)?", "id": "Menyalurkan Daya Listrik Melalui Kabel Ethernet." },
  { "en": "Apa Keuntungan Menggunakan Power over Ethernet (PoE)?", "id": "Mengurangi Kebutuhan Kabel Daya Terpisah." },
  { "en": "Apa Itu Internet Service Provider (ISP)?", "id": "Perusahaan Yang Menyediakan Akses Ke Internet." },
  { "en": "Apa Itu Point of Presence (PoP)?", "id": "Titik Akses Fisik Ke Jaringan Operator." },
  { "en": "Apa Itu Network Backbone?", "id": "Infrastruktur Utama Jaringan Yang Berkecepatan Tinggi." },
  { "en": "Apa Itu Evil Twin Attack?", "id": "Titik Akses Nirkabel Palsu Yang Menipu." },
  { "en": "Apa Itu War Driving?", "id": "Mencari Jaringan Wi-Fi Sambil Berkendara." },
  { "en": "Apa Itu Data Integrity?", "id": "Menjaga Keakuratan Dan Konsistensi Data." },
  { "en": "Apa Itu Confidentiality Dalam Keamanan Informasi?", "id": "Mencegah Pengungkapan Informasi Kepada Pihak Tak Berwenang." },
  { "en": "Apa Itu Availability Dalam Keamanan Informasi?", "id": "Memastikan Sistem Dan Data Selalu Tersedia." },
  { "en": "Apa Itu Tiga Serangkai CIA (Confidentiality, Integrity, Availability)?", "id": "Model Dasar Untuk Keamanan Informasi." },
  { "en": "Apa Itu Non-Repudiation?", "id": "Memastikan Seseorang Tidak Dapat Menyangkal Suatu Tindakan." },
  { "en": "Apa Itu Risk Assessment Dalam Keamanan?", "id": "Proses Mengidentifikasi Dan Menganalisis Potensi Risiko." },
  { "en": "Apa Itu Threat Actor?", "id": "Individu Atau Grup Yang Menimbulkan Ancaman." },
  { "en": "Apa Itu Security Policy?", "id": "Dokumen Aturan Dan Prosedur Keamanan." },
  { "en": "Apa Itu Disaster Recovery Plan (DRP)?", "id": "Rencana Pemulihan Sistem Setelah Terjadi Bencana." },
  { "en": "Apa Itu Business Continuity Plan (BCP)?", "id": "Rencana Untuk Menjaga Operasi Bisnis Tetap Berjalan." },
  { "en": "Apa Itu Hot Site?", "id": "Situs Pemulihan Bencana Yang Sepenuhnya Siap." },
  { "en": "Apa Itu Cold Site?", "id": "Situs Pemulihan Bencana Dengan Infrastruktur Dasar." },
  { "en": "Apa Itu Warm Site?", "id": "Situs Pemulihan Bencana Yang Setengah Siap." },
  { "en": "Apa Itu Single Point of Failure?", "id": "Satu Komponen Yang Kegagalannya Melumpuhkan Sistem." },
  { "en": "Apa Itu Fault Tolerance?", "id": "Kemampuan Sistem Terus Beroperasi Meski Gagal." },
  { "en": "Apa Itu High Availability?", "id": "Sistem Yang Dirancang Untuk Beroperasi Terus-Menerus." },
  { "en": "Apa Itu RAID (Redundant Array of Independent Disks)?", "id": "Teknologi Penyimpanan Data Untuk Redundansi." },
  { "en": "Apa Itu Network Attached Storage (NAS)?", "id": "Penyimpanan Terpusat Yang Terhubung Ke Jaringan." },
  { "en": "Apa Itu Storage Area Network (SAN)?", "id": "Jaringan Berkecepatan Tinggi Untuk Penyimpanan Data." },
  { "en": "Apa Perbedaan NAS Dan SAN?", "id": "NAS Berbasis File, SAN Berbasis Blok." },
  { "en": "Apa Itu Ping of Death Attack?", "id": "Serangan Menggunakan Paket ICMP Yang Rusak." },
  { "en": "Apa Itu Smurf Attack?", "id": "Jenis Serangan DDoS Menggunakan Pesan ICMP." },
  { "en": "Apa Itu Session ID?", "id": "Data Unik Untuk Mengelola Sesi Pengguna." },
  { "en": "Apa Itu Secure Sockets Layer (SSL)?", "id": "Protokol Kriptografi Pendahulu Transport Layer Security (TLS)." },
  { "en": "Apa Itu Transport Layer Security (TLS)?", "id": "Protokol Kriptografi Untuk Komunikasi Aman." },
  { "en": "Apa Fungsi Dari Protokol HTTPS?", "id": "Memberikan Lapisan Keamanan Pada Protokol HTTP." },
  { "en": "Apa Itu Man-in-the-Browser (MITB) Attack?", "id": "Trojan Yang Menginfeksi Browser Web." },
  { "en": "Apa Itu Clickjacking?", "id": "Menipu Pengguna Untuk Mengklik Sesuatu Yang Berbeda." },
  { "en": "Apa Itu Security Information and Event Management (SIEM)?", "id": "Sistem Untuk Analisis Log Keamanan." },
  { "en": "Apa Itu Log File?", "id": "Catatan Peristiwa Yang Terjadi Dalam Sistem." },
  { "en": "Apa Itu Firewall Stateful?", "id": "Firewall Yang Melacak Status Koneksi Jaringan." },
  { "en": "Apa Itu Firewall Stateless?", "id": "Firewall Yang Memeriksa Paket Secara Terisolasi." },
  { "en": "Apa Itu Next-Generation Firewall (NGFW)?", "id": "Firewall Dengan Fitur Keamanan Tingkat Lanjut." },
  { "en": "Apa Itu Unified Threat Management (UTM)?", "id": "Solusi Keamanan Tunggal Dengan Berbagai Fungsi." },
  { "en": "Apa Itu Sandbox Dalam Keamanan?", "id": "Lingkungan Terisolasi Untuk Menjalankan Program Mencurigakan." },
  { "en": "Apa Itu Whitelisting?", "id": "Hanya Mengizinkan Aplikasi Yang Telah Disetujui." },
  { "en": "Apa Itu Blacklisting?", "id": "Memblokir Aplikasi Atau Entitas Yang Dikenal Buruk." },
  { "en": "Apa Itu Principle of Least Privilege?", "id": "Memberikan Hak Akses Minimum Yang Dibutuhkan." },
  { "en": "Apa Itu Defense in Depth?", "id": "Menerapkan Beberapa Lapis Kontrol Keamanan." },
  { "en": "Apa Itu Attack Surface?", "id": "Total Titik Masuk Potensial Untuk Penyerang." },
  { "en": "Apa Itu Threat Modeling?", "id": "Proses Mengidentifikasi Dan Menganalisis Potensi Ancaman." },
  { "en": "Apa Itu Data Loss Prevention (DLP)?", "id": "Strategi Untuk Mencegah Kebocoran Data Sensitif." },
  { "en": "Apa Itu Digital Footprint?", "id": "Jejak Data Yang Ditinggalkan Saat Online." },
  { "en": "Apa Itu Doxing?", "id": "Mempublikasikan Informasi Pribadi Seseorang Secara Online." },
  { "en": "Apa Itu Swatting?", "id": "Membuat Laporan Palsu Berbahaya Ke Polisi." },
  { "en": "Apa Itu Class A IP Address Range?", "id": "Dari 1.0.0.0 Hingga 126.255.255.255." },
  { "en": "Apa Itu Class B IP Address Range?", "id": "Dari 128.0.0.0 Hingga 191.255.255.255." },
  { "en": "Apa Itu Class C IP Address Range?", "id": "Dari 192.0.0.0 Hingga 223.255.255.255." },
  { "en": "Apa Itu Private IP Address?", "id": "Alamat IP Yang Digunakan Dalam Jaringan Internal." },
  { "en": "Apa Itu Public IP Address?", "id": "Alamat IP Yang Dapat Diakses Dari Internet." },
  { "en": "Sebutkan Contoh Private IP Address Range?", "id": "10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16." },
  { "en": "Apa Itu Automatic Private IP Addressing (APIPA)?", "id": "Alamat IP Otomatis Saat DHCP Gagal." },
  { "en": "Apa Itu Port 80?", "id": "Port Standar Untuk Layanan HTTP." },
  { "en": "Apa Itu Port 443?", "id": "Port Standar Untuk Layanan HTTPS." },
  { "en": "Apa Itu Port 22?", "id": "Port Standar Untuk Layanan SSH." },
  { "en": "Apa Itu Port 25?", "id": "Port Standar Untuk Layanan SMTP." },
  { "en": "Apa Itu Network Time Protocol (NTP)?", "id": "Protokol Untuk Sinkronisasi Waktu Jam Komputer." },
  { "en": "Apa Itu Simple Network Management Protocol (SNMP)?", "id": "Protokol Untuk Mengelola Perangkat Jaringan." },
  { "en": "Apa Itu Internet Control Message Protocol (ICMP) Flood Attack?", "id": "Serangan Yang Membanjiri Target Dengan Permintaan Echo." },
  { "en": "Apa Itu Teardrop Attack?", "id": "Serangan Yang Mengirimkan Fragmen IP Tumpang Tindih." },
  { "en": "Apa Itu Identity and Access Management (IAM)?", "id": "Kerangka Kerja Untuk Mengelola Identitas Digital." },
  { "en": "Apa Itu Single Sign-On (SSO)?", "id": "Mengakses Beberapa Aplikasi Dengan Satu Kredensial." },
  { "en": "Apa Itu Multi-Factor Authentication (MFA)?", "id": "Memerlukan Dua Atau Lebih Faktor Verifikasi." },
  { "en": "Apa Itu Kerberos?", "id": "Protokol Otentikasi Jaringan Berbasis Tiket." },
  { "en": "Apa Itu Remote Desktop Protocol (RDP)?", "id": "Protokol Untuk Mengakses Komputer Dari Jarak Jauh." },
  { "en": "Apa Itu Virtual Network Computing (VNC)?", "id": "Sistem Berbagi Desktop Grafis Jarak Jauh." },
  { "en": "Apa Itu Network Latency Vs Bandwidth?", "id": "Latensi Adalah Waktu, Bandwidth Adalah Kapasitas." },
  { "en": "Apa Itu Industrial Control System (ICS)?", "id": "Sistem Komputer Yang Mengontrol Proses Industri." },
  { "en": "Apa Itu Supervisory Control and Data Acquisition (SCADA)?", "id": "Sistem Kontrol Arsitektur Untuk Proses Industri." },
  { "en": "Mengapa Keamanan SCADA Sangat Penting?", "id": "Karena Mengontrol Infrastruktur Kritis Fisik." },
  { "en": "Apa Itu Air Gapping?", "id": "Mengisolasi Jaringan Secara Fisik Dari Jaringan Lain." },
  { "en": "Apa Itu Security Token?", "id": "Perangkat Keras Kecil Untuk Otentikasi Pengguna." },
  { "en": "Apa Itu Logic Bomb?", "id": "Kode Jahat Yang Aktif Saat Kondisi Tertentu." },
  { "en": "Apa Itu Backdoor Dalam Keamanan Komputer?", "id": "Metode Tersembunyi Untuk Melewati Otentikasi Normal." },
  { "en": "Apa Itu Spanning Tree Protocol (STP)?", "id": "Protokol Jaringan Untuk Mencegah Bridge Loop." },
  { "en": "Apa Itu Bridge Loop?", "id": "Kondisi Jalur Redundan Menyebabkan Badai Siaran." },
  { "en": "Apa Itu Root Bridge Dalam Spanning Tree Protocol?", "id": "Bridge Pusat Dalam Topologi Spanning Tree." },
  { "en": "Apa Itu Port Mirroring Atau SPAN?", "id": "Menyalin Lalu Lintas Port Ke Port Lain." },
  { "en": "Apa Itu Network Tap?", "id": "Perangkat Keras Untuk Memantau Lalu Lintas Jaringan." },
  { "en": "Apa Itu Steganografi?", "id": "Seni Menyembunyikan Pesan Dalam File Lain." },
  { "en": "Apa Itu Polymorphic Virus?", "id": "Virus Yang Mengubah Kodenya Untuk Hindari Deteksi." },
  { "en": "Apa Itu Metamorphic Virus?", "id": "Virus Yang Menulis Ulang Dirinya Setiap Infeksi." },
  { "en": "Apa Itu Fileless Malware?", "id": "Malware Yang Beroperasi Di Memori Tanpa File." },
  { "en": "Apa Itu Advanced Persistent Threat (APT)?", "id": "Serangan Siber Jangka Panjang Dan Tersembunyi." },
  { "en": "Apa Itu Cyber Kill Chain?", "id": "Model Tahapan Serangan Siber." },
  { "en": "Apa Itu Indicators of Compromise (IoC)?", "id": "Bukti Forensik Adanya Intrusi Jaringan." },
  { "en": "Apa Itu Honeynet?", "id": "Jaringan Honeypot Untuk Mempelajari Penyerang." },
  { "en": "Apa Itu Anomaly-Based Intrusion Detection System?", "id": "Mendeteksi Serangan Berdasarkan Penyimpangan Perilaku Normal." },
  { "en": "Apa Itu Signature-Based Intrusion Detection System?", "id": "Mendeteksi Serangan Berdasarkan Pola Yang Dikenal." },
  { "en": "Apa Itu Heuristic Analysis Dalam Antivirus?", "id": "Metode Deteksi Berdasarkan Karakteristik Mencurigakan." },
  { "en": "Apa Itu Deep Packet Inspection (DPI)?", "id": "Teknik Memeriksa Konten Detail Paket Data." },
  { "en": "Apa Itu Session Replay Attack?", "id": "Mencegat Dan Menggunakan Kembali Session ID Valid." },
  { "en": "Apa Itu Credential Stuffing?", "id": "Menggunakan Kredensial Bocor Untuk Akses Sistem." },
  { "en": "Apa Itu Security Orchestration, Automation and Response (SOAR)?", "id": "Teknologi Untuk Mengotomatiskan Respons Insiden Keamanan." },
  { "en": "Apa Itu User and Entity Behavior Analytics (UEBA)?", "id": "Menganalisis Perilaku Pengguna Untuk Deteksi Ancaman." },
  { "en": "Apa Itu Chain of Custody?", "id": "Dokumentasi Kronologis Penanganan Bukti Digital." },
  { "en": "Apa Itu Order of Volatility?", "id": "Urutan Pengumpulan Bukti Digital Berdasarkan Sifatnya." },
  { "en": "Apa Itu Memory Forensics?", "id": "Analisis Memori Komputer Untuk Investigasi." },
  { "en": "Apa Itu Network Forensics?", "id": "Pemantauan Dan Analisis Lalu Lintas Jaringan." },
  { "en": "Apa Itu Mobile Forensics?", "id": "Pemulihan Bukti Digital Dari Perangkat Seluler." },
  { "en": "Apa Itu Cloud Forensics?", "id": "Investigasi Forensik Yang Melibatkan Data Cloud." },
  { "en": "Apa Itu Hash Collision?", "id": "Dua Input Berbeda Menghasilkan Hash Sama." },
  { "en": "Apa Itu Birthday Attack?", "id": "Serangan Kriptografi Berdasarkan Probabilitas Tabrakan Hash." },
  { "en": "Apa Itu Downgrade Attack?", "id": "Memaksa Sistem Menggunakan Protokol Keamanan Lemah." },
  { "en": "Apa Itu Race Condition?", "id": "Celah Keamanan Terkait Urutan Eksekusi Peristiwa." },
  { "en": "Apa Itu Buffer Overflow?", "id": "Anomali Program Menulis Data Melebihi Buffer." },
  { "en": "Apa Itu Heap Spraying?", "id": "Teknik Mengeksploitasi Dengan Menempatkan Kode Di Heap." },
  { "en": "Apa Itu Integer Overflow?", "id": "Hasil Perhitungan Melebihi Kapasitas Penyimpanan Integer." },
  { "en": "Apa Itu Directory Traversal Attack?", "id": "Mengakses File Di Luar Direktori Web Root." },
  { "en": "Apa Itu Command Injection?", "id": "Menjalankan Perintah Sewenang-wenang Pada Sistem Operasi Host." },
  { "en": "Apa Itu Code Signing?", "id": "Memberi Tanda Tangan Digital Pada Kode." },
  { "en": "Apa Itu Secure Coding Practices?", "id": "Praktik Pengembangan Perangkat Lunak Yang Aman." },
  { "en": "Apa Itu Fuzzing?", "id": "Teknik Pengujian Perangkat Lunak Dengan Input Acak." },
  { "en": "Apa Itu Reverse Engineering?", "id": "Menganalisis Produk Untuk Memahami Cara Kerjanya." },
  { "en": "Apa Itu Decompilation?", "id": "Mengubah Kode Mesin Menjadi Kode Sumber." },
  { "en": "Apa Itu Obfuscation?", "id": "Membuat Kode Sulit Untuk Dipahami Manusia." },
  { "en": "Apa Itu Link Aggregation Control Protocol (LACP)?", "id": "Menggabungkan Beberapa Port Jaringan Secara Dinamis." },
  { "en": "Apa Itu Port Aggregation?", "id": "Menggabungkan Beberapa Link Jaringan Menjadi Satu." },
  { "en": "Apa Itu Jumbo Frames?", "id": "Frame Ethernet Dengan Ukuran Lebih Besar." },
  { "en": "Apa Itu Maximum Transmission Unit (MTU)?", "id": "Ukuran Paket Data Terbesar Di Jaringan." },
  { "en": "Apa Itu Path MTU Discovery (PMTUD)?", "id": "Menentukan MTU Optimal Dalam Jalur Jaringan." },
  { "en": "Apa Itu Packet Fragmentation?", "id": "Memecah Paket Data Menjadi Bagian Lebih Kecil." },
  { "en": "Apa Itu IP Spoofing?", "id": "Memalsukan Alamat IP Sumber Dalam Paket." },
  { "en": "Apa Itu ARP Spoofing Atau ARP Poisoning?", "id": "Mengirim Pesan ARP Palsu Di Jaringan." },
  { "en": "Apa Itu DNS Spoofing Atau DNS Cache Poisoning?", "id": "Memasukkan Data DNS Palsu Ke Cache." },
  { "en": "Apa Itu Pharming?", "id": "Mengarahkan Lalu Lintas Situs Web Ke Situs Palsu." },
  { "en": "Apa Itu Typosquatting?", "id": "Mendaftarkan Nama Domain Mirip Dengan Kesalahan Ketik." },
  { "en": "Apa Itu Watering Hole Attack?", "id": "Menyerang Situs Web Yang Sering Dikunjungi Target." },
  { "en": "Apa Itu Whaling?", "id": "Serangan Phishing Yang Menargetkan Eksekutif Senior." },
  { "en": "Apa Itu Spear Phishing?", "id": "Serangan Phishing Yang Ditargetkan Ke Individu Tertentu." },
  { "en": "Apa Itu Vishing?", "id": "Phishing Yang Dilakukan Melalui Panggilan Suara." },
  { "en": "Apa Itu Smishing?", "id": "Phishing Yang Dilakukan Melalui Pesan Teks (SMS)." },
  { "en": "Apa Itu Business Email Compromise (BEC)?", "id": "Penipuan Yang Menargetkan Bisnis Melalui Email." },
  { "en": "Apa Itu Information Security Management System (ISMS)?", "id": "Sistem Manajemen Keamanan Informasi." },
  { "en": "Apa Itu ISO/IEC 27001?", "id": "Standar Internasional Untuk Manajemen Keamanan Informasi." },
  { "en": "Apa Itu Penetration Test Report?", "id": "Laporan Yang Merinci Temuan Uji Penetrasi." },
  { "en": "Apa Itu Executive Summary Dalam Laporan Keamanan?", "id": "Ringkasan Tingkat Tinggi Untuk Manajemen." },
  { "en": "Apa Itu Red Team Dalam Keamanan?", "id": "Tim Yang Berperan Sebagai Penyerang." },
  { "en": "Apa Itu Blue Team Dalam Keamanan?", "id": "Tim Yang Berperan Sebagai Pembela Jaringan." },
  { "en": "Apa Itu Purple Team Dalam Keamanan?", "id": "Tim Yang Memfasilitasi Kolaborasi Merah Dan Biru." },
  { "en": "Apa Itu Threat Hunting?", "id": "Proses Proaktif Mencari Ancaman Di Jaringan." },
  { "en": "Apa Itu Incident Response Plan?", "id": "Prosedur Untuk Menangani Insiden Keamanan." },
  { "en": "Apa Itu First Responder Dalam Insiden?", "id": "Orang Pertama Yang Merespons Insiden Keamanan." },
  { "en": "Apa Itu Escalation Path?", "id": "Jalur Untuk Melaporkan Insiden Ke Tingkat Lebih Tinggi." },
  { "en": "Apa Itu Security Awareness Training?", "id": "Pelatihan Karyawan Mengenai Praktik Keamanan." },
  { "en": "Apa Itu Data at Rest?", "id": "Data Yang Disimpan Dalam Media Penyimpanan." },
  { "en": "Apa Itu Data in Transit?", "id": "Data Yang Sedang Ditransfer Melalui Jaringan." },
  { "en": "Apa Itu Data in Use?", "id": "Data Yang Sedang Diproses Oleh Sistem." },
  { "en": "Apa Itu Full Disk Encryption (FDE)?", "id": "Mengenkripsi Seluruh Drive Penyimpanan Fisik." },
  { "en": "Apa Itu Trusted Platform Module (TPM)?", "id": "Chip Khusus Untuk Menyimpan Kunci Kriptografi." },
  { "en": "Apa Itu Hardware Security Module (HSM)?", "id": "Perangkat Keras Untuk Mengelola Kunci Digital." },
  { "en": "Apa Itu Acceptable Use Policy (AUP)?", "id": "Kebijakan Penggunaan Sumber Daya Teknologi Informasi." },
  { "en": "Apa Itu Data Classification?", "id": "Mengategorikan Data Berdasarkan Tingkat Sensitivitasnya." },
  { "en": "Apa Itu Data Masking?", "id": "Menyembunyikan Data Asli Dengan Data Rekayasa." },
  { "en": "Apa Itu Tokenization?", "id": "Mengganti Data Sensitif Dengan Token Non-Sensitif." },
  { "en": "Apa Itu Anonymization?", "id": "Menghapus Informasi Identitas Pribadi Dari Data." },
  { "en": "Apa Itu Pseudonymization?", "id": "Mengganti Pengenal Data Dengan Nama Samaran." },
  { "en": "Apa Itu General Data Protection Regulation (GDPR)?", "id": "Regulasi Privasi Data Uni Eropa." },
  { "en": "Apa Itu Personally Identifiable Information (PII)?", "id": "Informasi Yang Dapat Mengidentifikasi Individu." },
  { "en": "Apa Itu Protected Health Information (PHI)?", "id": "Informasi Kesehatan Yang Dilindungi." },
  { "en": "Apa Itu Security Operations Center (SOC)?", "id": "Fasilitas Terpusat Untuk Memantau Keamanan." },
  { "en": "Apa Itu Infrastructure as a Service (IaaS)?", "id": "Model Layanan Cloud Menyediakan Infrastruktur Virtual." },
  { "en": "Apa Itu Platform as a Service (PaaS)?", "id": "Model Layanan Cloud Menyediakan Platform Pengembangan." },
  { "en": "Apa Itu Software as a Service (SaaS)?", "id": "Model Layanan Cloud Menyediakan Aplikasi Perangkat Lunak." },
  { "en": "Apa Itu Serverless Computing?", "id": "Model Eksekusi Cloud Tanpa Mengelola Server." },
  { "en": "Apa Itu Containerization?", "id": "Mengemas Aplikasi Dan Dependensinya Dalam Container." },
  { "en": "Apa Itu Docker?", "id": "Platform Populer Untuk Containerization." },
  { "en": "Apa Itu Kubernetes?", "id": "Sistem Orkestrasi Container Open-Source." },
  { "en": "Apa Itu Microsegmentation Dalam Keamanan Jaringan?", "id": "Membagi Jaringan Pusat Data Menjadi Zona Aman." },
  { "en": "Apa Itu Zero Trust Security Model?", "id": "Model Keamanan Yang Tidak Mempercayai Siapapun." },
  { "en": "Apa Prinsip Utama Dari Zero Trust?", "id": "Jangan Pernah Percaya, Selalu Verifikasi." },
  { "en": "Apa Itu Cloud Access Security Broker (CASB)?", "id": "Titik Kontrol Keamanan Antara Pengguna Dan Cloud." },
  { "en": "Apa Itu Secure Web Gateway (SWG)?", "id": "Solusi Untuk Menyaring Lalu Lintas Web Berbahaya." },
  { "en": "Apa Itu Endpoint Detection and Response (EDR)?", "id": "Solusi Keamanan Untuk Memantau Dan Merespons Endpoint." },
  { "en": "Apa Itu Endpoint?", "id": "Perangkat Pengguna Akhir Seperti Laptop Atau Ponsel." },
  { "en": "Apa Itu Mobile Device Management (MDM)?", "id": "Mengelola Dan Mengamankan Perangkat Seluler Organisasi." },
  { "en": "Apa Itu Bring Your Own Device (BYOD)?", "id": "Kebijakan Mengizinkan Karyawan Menggunakan Perangkat Pribadi." },
  { "en": "Apa Risiko Keamanan Dari Bring Your Own Device?", "id": "Pencampuran Data Pribadi Dan Data Perusahaan." },
  { "en": "Apa Itu Geofencing?", "id": "Membuat Batas Virtual Berdasarkan Lokasi Geografis." },
  { "en": "Apa Itu Time-based One-Time Password (TOTP)?", "id": "Kata Sandi Sekali Pakai Berbasis Waktu." },
  { "en": "Apa Itu HMAC-based One-Time Password (HOTP)?", "id": "Kata Sandi Sekali Pakai Berbasis Penghitung." },
  { "en": "Apa Itu Password Manager?", "id": "Aplikasi Untuk Menyimpan Dan Mengelola Kata Sandi." },
  { "en": "Apa Itu Password Salting?", "id": "Menambahkan Nilai Unik Sebelum Melakukan Hash." },
  { "en": "Apa Itu Key Stretching?", "id": "Membuat Kunci Kriptografi Lebih Kuat Dan Lambat." },
  { "en": "Apa Itu Perfect Forward Secrecy (PFS)?", "id": "Sistem Yang Melindungi Sesi Lampau Dari Kompromi." },
  { "en": "Apa Itu Elliptic Curve Cryptography (ECC)?", "id": "Kriptografi Kunci Publik Berbasis Kurva Eliptik." },
  { "en": "Apa Itu Quantum Cryptography?", "id": "Menggunakan Prinsip Mekanika Kuantum Untuk Kriptografi." },
  { "en": "Apa Itu Side-Channel Attack?", "id": "Serangan Berdasarkan Informasi Dari Implementasi Fisik." },
  { "en": "Apa Itu Timing Attack?", "id": "Serangan Saluran Samping Berdasarkan Waktu Komputasi." },
  { "en": "Apa Itu Power Analysis Attack?", "id": "Menganalisis Konsumsi Daya Untuk Ekstrak Informasi." },
  { "en": "Apa Itu Fault Injection Attack?", "id": "Menyebabkan Kesalahan Fisik Untuk Membongkar Keamanan." },
  { "en": "Apa Itu De-encapsulation?", "id": "Proses Membuka Header Data Di Lapisan Penerima." },
  { "en": "Apa Itu Protocol Data Unit (PDU)?", "id": "Bentuk Data Spesifik Pada Setiap Lapisan OSI." },
  { "en": "Apa Nama PDU Untuk Lapisan Transport?", "id": "Segmen (TCP) Atau Datagram (UDP)." },
  { "en": "Apa Nama PDU Untuk Lapisan Jaringan?", "id": "Paket." },
  { "en": "Apa Nama PDU Untuk Lapisan Data Link?", "id": "Frame." },
  { "en": "Apa Nama PDU Untuk Lapisan Fisik?", "id": "Bit." },
  { "en": "Apa Itu Carrier-Sense Multiple Access (CSMA)?", "id": "Protokol Kontrol Akses Media." },
  { "en": "Apa Itu Collision Detection (CD) Dalam CSMA/CD?", "id": "Mendeteksi Tabrakan Data Dan Mengirim Ulang." },
  { "en": "Apa Itu Collision Avoidance (CA) Dalam CSMA/CA?", "id": "Mencoba Menghindari Tabrakan Sebelum Terjadi." },
  { "en": "Dimana CSMA/CD Biasanya Digunakan?", "id": "Pada Jaringan Ethernet Kabel Tradisional." },
  { "en": "Dimana CSMA/CA Biasanya Digunakan?", "id": "Pada Jaringan Nirkabel Seperti Wi-Fi." },
  { "en": "Apa Itu Controlled Substance Analogue?", "id": "Istilah Hukum Bukan Jaringan Komputer." },
  { "en": "Apa Itu Attenuation?", "id": "Pelemahan Kekuatan Sinyal Seiring Jarak." },
  { "en": "Apa Itu Noise Dalam Transmisi Data?", "id": "Sinyal Tidak Diinginkan Yang Mengganggu Komunikasi." },
  { "en": "Apa Itu Signal-to-Noise Ratio (SNR)?", "id": "Rasio Kekuatan Sinyal Terhadap Kekuatan Noise." },
  { "en": "Apa Itu Crosstalk?", "id": "Gangguan Antara Kabel Yang Berdekatan." },
  { "en": "Apa Itu Link-State Routing Protocol?", "id": "Router Membangun Peta Lengkap Topologi Jaringan." },
  { "en": "Apa Itu Distance-Vector Routing Protocol?", "id": "Router Hanya Tahu Tetangga Terdekatnya Saja." },
  { "en": "Apakah OSPF Termasuk Link-State Atau Distance-Vector?", "id": "OSPF Adalah Protokol Link-State." },
  { "en": "Apakah RIP Termasuk Link-State Atau Distance-Vector?", "id": "RIP Adalah Protokol Distance-Vector." },
  { "en": "Apa Itu Administrative Distance?", "id": "Ukuran Kepercayaan Terhadap Sumber Informasi Routing." },
  { "en": "Apa Itu Split-Horizon Rule?", "id": "Mencegah Loop Routing Dalam Protokol Distance-Vector." },
  { "en": "Apa Itu Route Poisoning?", "id": "Mengiklankan Rute Gagal Dengan Metrik Tak Terhingga." },
  { "en": "Apa Itu Convergence Dalam Routing?", "id": "Waktu Yang Dibutuhkan Semua Router Berbagi Informasi." },
  { "en": "Apa Itu Floating Static Route?", "id": "Rute Statis Cadangan Dengan Jarak Administratif Tinggi." },
  { "en": "Apa Itu Anycast?", "id": "Mengirim Paket Ke Anggota Terdekat Grup." },
  { "en": "Apa Itu Geocast?", "id": "Mengirim Pesan Ke Area Geografis Tertentu." },
  { "en": "Apa Itu Bastion Host Architecture?", "id": "Arsitektur Jaringan Dengan Host Yang Dikeraskan." },
  { "en": "Apa Itu Dual-Homed Firewall?", "id": "Firewall Dengan Setidaknya Dua Antarmuka Jaringan." },
  { "en": "Apa Itu Screened Subnet (DMZ)?", "id": "Arsitektur Firewall Yang Menggunakan Subnet Terisolasi." },
  { "en": "Apa Itu Circuit-Level Gateway?", "id": "Firewall Yang Beroperasi Pada Lapisan Sesi." },
  { "en": "Apa Itu Application-Level Gateway (Proxy Firewall)?", "id": "Firewall Yang Memahami Protokol Lapisan Aplikasi." },
  { "en": "Apa Itu Stateful Packet Inspection (SPI)?", "id": "Teknologi Firewall Yang Memeriksa Status Koneksi." },
  { "en": "Apa Itu Shodan?", "id": "Mesin Pencari Untuk Perangkat Yang Terhubung Internet." },
  { "en": "Apa Itu Common Vulnerabilities and Exposures (CVE)?", "id": "Daftar Kerentanan Keamanan Informasi Publik." },
  { "en": "Apa Itu Common Vulnerability Scoring System (CVSS)?", "id": "Sistem Peringkat Keparahan Kerentanan Keamanan." },
  { "en": "Apa Itu National Vulnerability Database (NVD)?", "id": "Repositori Data Manajemen Kerentanan Pemerintah AS." },
  { "en": "Apa Itu Open Web Application Security Project (OWASP)?", "id": "Komunitas Online Yang Berfokus Keamanan Aplikasi Web." },
  { "en": "Apa Itu OWASP Top 10?", "id": "Daftar Risiko Keamanan Aplikasi Web Paling Kritis." },
  { "en": "Apa Itu Insecure Direct Object References (IDOR)?", "id": "Celah Keamanan Aplikasi Web Terkait Referensi Objek." },
  { "en": "Apa Itu Security Misconfiguration?", "id": "Kesalahan Konfigurasi Yang Menciptakan Celah Keamanan." },
  { "en": "Apa Itu Using Components with Known Vulnerabilities?", "id": "Risiko Menggunakan Komponen Dengan Celah Keamanan." },
  { "en": "Apa Itu Insufficient Logging and Monitoring?", "id": "Kegagalan Mencatat Aktivitas Untuk Mendeteksi Pelanggaran." },
  { "en": "Apa Itu Server-Side Request Forgery (SSRF)?", "id": "Memaksa Server Membuat Permintaan Ke Domain Lain." },
  { "en": "Apa Itu XML External Entity (XXE) Injection?", "id": "Serangan Terhadap Aplikasi Yang Mem-parsing Input XML." },
  { "en": "Apa Itu Wireless Intrusion Prevention System (WIPS)?", "id": "Sistem Untuk Melindungi Jaringan Nirkabel Dari Ancaman." },
  { "en": "Apa Itu Rogue Access Point?", "id": "Titik Akses Nirkabel Tidak Resmi Di Jaringan." },
  { "en": "Apa Itu Deauthentication Attack?", "id": "Serangan Yang Memutuskan Koneksi Klien Dari Jaringan." },
  { "en": "Apa Itu Wi-Fi Pineapple?", "id": "Alat Uji Penetrasi Untuk Audit Jaringan Nirkabel." },
  { "en": "Apa Itu Faraday Cage?", "id": "Selungkup Yang Memblokir Medan Elektromagnetik." },
  { "en": "Apa Kegunaan Faraday Cage Dalam Keamanan?", "id": "Mencegah Komunikasi Nirkabel Masuk Atau Keluar." },
  { "en": "Apa Itu TEMPEST (Telecommunications Electronics Material Protected from Emanating Spurious Transmissions)?", "id": "Standar Keamanan Untuk Mencegah Spionase Sinyal." },
  { "en": "Apa Itu Cable Tensiometer?", "id": "Alat Mekanis, Bukan Alat Jaringan." },
  { "en": "Apa Itu Time-Domain Reflectometer (TDR)?", "id": "Menguji Lokasi Kerusakan Pada Kabel Logam." },
  { "en": "Apa Itu Optical Time-Domain Reflectometer (OTDR)?", "id": "Menguji Lokasi Kerusakan Pada Kabel Serat Optik." },
  { "en": "Apa Itu Crimper?", "id": "Alat Untuk Menghubungkan Konektor Ke Kabel." },
  { "en": "Apa Itu Punch-Down Tool?", "id": "Alat Untuk Memasukkan Kabel Ke Blok Punch-Down." },
  { "en": "Apa Itu Tone Generator and Probe?", "id": "Alat Untuk Melacak Kabel Di Dinding." },
  { "en": "Apa Itu Cable Tester?", "id": "Memverifikasi Konektivitas Dan Pengkabelan Yang Benar." },
  { "en": "Apa Itu Loopback Plug?", "id": "Menguji Kemampuan Transmisi Dan Penerimaan Port." },
  { "en": "Apa Itu Network Bottleneck?", "id": "Titik Kemacetan Yang Membatasi Aliran Data." },
  { "en": "Apa Itu Baseline Kinerja Jaringan?", "id": "Ukuran Kinerja Normal Jaringan." },
  { "en": "Apa Manfaat Menetapkan Baseline Kinerja?", "id": "Membantu Mengidentifikasi Masalah Dan Perubahan." },
  { "en": "Apa Itu Threat Vector?", "id": "Jalur Atau Cara Penyerang Mendapatkan Akses." },
  { "en": "Apa Itu Pivoting Dalam Uji Penetrasi?", "id": "Menggunakan Sistem Yang Diretas Untuk Menyerang Lainnya." },
  { "en": "Apa Itu Initial Exploitation?", "id": "Langkah Awal Mendapatkan Akses Dalam Serangan." },
  { "en": "Apa Itu Persistence Dalam Serangan Siber?", "id": "Mekanisme Untuk Mempertahankan Akses Jangka Panjang." },
  { "en": "Apa Itu Privilege Escalation?", "id": "Mendapatkan Tingkat Akses Yang Lebih Tinggi." },
  { "en": "Apa Itu Lateral Movement?", "id": "Bergerak Melintasi Jaringan Setelah Mendapat Akses." },
  { "en": "Apa Itu Data Exfiltration?", "id": "Transfer Data Tidak Sah Dari Jaringan." },
  { "en": "Apa Itu Clean Desk Policy?", "id": "Kebijakan Keamanan Untuk Menjaga Meja Tetap Bersih." },
  { "en": "Apa Itu Covert Channel?", "id": "Saluran Komunikasi Tersembunyi Yang Melanggar Kebijakan." },
  { "en": "Apa Itu Information Rights Management (IRM)?", "id": "Teknologi Untuk Mengontrol Akses Informasi Sensitif." },
  { "en": "Apa Itu Active Directory (AD)?", "id": "Layanan Direktori Microsoft Untuk Jaringan Windows." },
  { "en": "Apa Itu Lightweight Directory Access Protocol (LDAP)?", "id": "Protokol Untuk Mengakses Dan Memelihara Direktori." },
  { "en": "Apa Itu RADIUS (Remote Authentication Dial-In User Service)?", "id": "Protokol Terpusat Untuk Otentikasi, Otorisasi, Akuntansi." },
  { "en": "Apa Itu Terminal Access Controller Access-Control System Plus (TACACS+)?", "id": "Protokol Keamanan Cisco Untuk Otentikasi." },
  { "en": "Apa Perbedaan Utama RADIUS Dan TACACS+?", "id": "TACACS+ Mengenkripsi Seluruh Paket, RADIUS Tidak." },
  { "en": "Apa Itu Kerberos Ticket-Granting Ticket (TGT)?", "id": "Tiket Yang Digunakan Untuk Meminta Tiket Layanan." },
  { "en": "Apa Itu Golden Ticket Attack?", "id": "Serangan Kerberos Yang Membuat Tiket Otorisasi Palsu." },
  { "en": "Apa Itu Pass the Hash Attack?", "id": "Menggunakan Hash Kata Sandi Untuk Otentikasi." },
  { "en": "Apa Itu OpenID Connect?", "id": "Lapisan Identitas Sederhana Di Atas OAuth 2.0." },
  { "en": "Apa Itu Security Assertion Markup Language (SAML)?", "id": "Standar Terbuka Untuk Pertukaran Data Otentikasi." },
  { "en": "Apa Itu OAuth (Open Authorization)?", "id": "Kerangka Kerja Otorisasi Terdelegasi." },
  { "en": "Apa Itu Federation Dalam Manajemen Identitas?", "id": "Menghubungkan Sistem Identitas Di Berbagai Organisasi." },
  { "en": "Apa Itu Identity Provider (IdP)?", "id": "Entitas Yang Membuat Dan Mengelola Identitas." },
  { "en": "Apa Itu Service Provider (SP) Dalam SAML?", "id": "Entitas Yang Menyediakan Layanan Kepada Pengguna." },
  { "en": "Apa Itu Internet Key Exchange (IKE)?", "id": "Protokol Untuk Mengatur Asosiasi Keamanan IPsec." },
  { "en": "Apa Itu IPsec (Internet Protocol Security)?", "id": "Rangkaian Protokol Untuk Mengamankan Koneksi Jaringan IP." },
  { "en": "Apa Itu Tunnel Mode Dalam IPsec?", "id": "Mengenkripsi Seluruh Paket IP Asli." },
  { "en": "Apa Itu Transport Mode Dalam IPsec?", "id": "Hanya Mengenkripsi Payload Dari Paket IP." },
  { "en": "Apa Itu Authentication Header (AH) Dalam IPsec?", "id": "Memberikan Integritas Dan Otentikasi Tanpa Enkripsi." },
  { "en": "Apa Itu Encapsulating Security Payload (ESP) Dalam IPsec?", "id": "Memberikan Kerahasiaan, Integritas, Dan Otentikasi." },
  { "en": "Apa Itu Virtual Private Network (VPN) Concentrator?", "id": "Perangkat Yang Mengelola Sejumlah Besar Tunnel VPN." },
  { "en": "Apa Itu Split Tunneling Dalam VPN?", "id": "Membagi Lalu Lintas Antara Jaringan VPN Dan Internet." },
  { "en": "Apa Itu Full Tunneling Dalam VPN?", "id": "Semua Lalu Lintas Melewati Tunnel VPN." },
  { "en": "Apa Itu Remote Access VPN?", "id": "Menghubungkan Pengguna Jarak Jauh Ke Jaringan Pribadi." },
  { "en": "Apa Itu Site-to-Site VPN?", "id": "Menghubungkan Dua Jaringan Pribadi Melalui Internet." },
  { "en": "Apa Itu Dynamic Multipoint VPN (DMVPN)?", "id": "Solusi Cisco Untuk Membangun Jaringan VPN Skalabel." },
  { "en": "Apa Itu War Chalking?", "id": "Menggambar Simbol Untuk Menandai Jaringan Wi-Fi." },
  { "en": "Apa Itu Bluesnarfing?", "id": "Mencuri Informasi Dari Perangkat Bluetooth." },
  { "en": "Apa Itu Bluebugging?", "id": "Mengambil Alih Kontrol Perangkat Melalui Bluetooth." },
  { "en": "Apa Itu Near Field Communication (NFC)?", "id": "Teknologi Komunikasi Nirkabel Jarak Sangat Dekat." },
  { "en": "Apa Risiko Keamanan Near Field Communication (NFC)?", "id": "Penyadapan Dan Modifikasi Data Jarak Dekat." },
  { "en": "Apa Itu Radio-Frequency Identification (RFID)?", "id": "Menggunakan Gelombang Radio Untuk Mengidentifikasi Objek." },
  { "en": "Apa Itu RFID Skimming?", "id": "Membaca Data RFID Tanpa Izin." },
  { "en": "Apa Itu Port Security Pada Switch?", "id": "Membatasi Akses Port Berdasarkan Alamat MAC." },
  { "en": "Apa Itu Sticky MAC Address?", "id": "Fitur Keamanan Port Yang Mempelajari Alamat MAC." },
  { "en": "Apa Itu DHCP Snooping?", "id": "Fitur Keamanan Untuk Melindungi Dari Server DHCP Palsu." },
  { "en": "Apa Itu Dynamic ARP Inspection (DAI)?", "id": "Mencegah Serangan ARP Spoofing Di Jaringan." },
  { "en": "Apa Itu IP Source Guard?", "id": "Mencegah Serangan IP Spoofing Di Jaringan." },
  { "en": "Apa Itu Control Plane Policing (CoPP)?", "id": "Melindungi CPU Router Dari Lalu Lintas Berlebih." },
  { "en": "Apa Itu Control Plane?", "id": "Bagian Jaringan Yang Mengelola Fungsi Routing." },
  { "en": "Apa Itu Data Plane?", "id": "Bagian Jaringan Yang Meneruskan Lalu Lintas Pengguna." },
  { "en": "Apa Itu Management Plane?", "id": "Bagian Jaringan Yang Mengelola Konfigurasi Perangkat." },
  { "en": "Apa Itu Out-of-Band (OOB) Management?", "id": "Mengelola Perangkat Jaringan Melalui Saluran Terpisah." },
  { "en": "Apa Itu Syslog?", "id": "Standar Untuk Mengirim Pesan Log Jaringan." },
  { "en": "Apa Itu Severity Level Dalam Syslog?", "id": "Tingkat Keparahan Pesan Log (0-7)." },
  { "en": "Apa Itu NetFlow?", "id": "Protokol Cisco Untuk Mengumpulkan Informasi Lalu Lintas IP." },
  { "en": "Apa Itu J-Flow?", "id": "Teknologi Pemantauan Lalu Lintas Jaringan Juniper." },
  { "en": "Apa Itu sFlow?", "id": "Standar Industri Untuk Pemantauan Jaringan Berkecepatan Tinggi." },
  { "en": "Apa Itu IP Flow Information Export (IPFIX)?", "id": "Standar IETF Untuk Mengekspor Informasi Aliran IP." },
  { "en": "Apa Itu Configuration Management Database (CMDB)?", "id": "Repositori Yang Menyimpan Informasi Aset Teknologi Informasi." },
  { "en": "Apa Itu Change Management?", "id": "Proses Terkendali Untuk Mengelola Perubahan Infrastruktur." },
  { "en": "Apa Itu Request for Change (RFC)?", "id": "Dokumen Formal Yang Mengusulkan Perubahan." },
  { "en": "Apa Itu Rollback Plan?", "id": "Rencana Untuk Kembali Ke Keadaan Semula." },
  { "en": "Apa Itu Mean Time To Failure (MTTF)?", "id": "Rata-rata Waktu Operasi Sebelum Kegagalan Pertama." },
  { "en": "Apa Itu Mean Time Between Failures (MTBF)?", "id": "Rata-rata Waktu Antara Kegagalan Sistem." },
  { "en": "Apa Itu Mean Time To Repair (MTTR)?", "id": "Rata-rata Waktu Yang Dibutuhkan Untuk Perbaikan." },
  { "en": "Apa Itu Availability Formula?", "id": "MTBF Dibagi (MTBF Ditambah MTTR)." },
  { "en": "Apa Itu Port 53?", "id": "Port Standar Untuk Layanan DNS." },
  { "en": "Apa Itu Port 20 Dan 21?", "id": "Port Standar Untuk Layanan FTP." },
  { "en": "Apa Itu Port 23?", "id": "Port Standar Untuk Layanan Telnet." },
  { "en": "Apa Itu Port 110?", "id": "Port Standar Untuk Layanan POP3." },
  { "en": "Apa Itu Port 143?", "id": "Port Standar Untuk Layanan IMAP." },
  { "en": "Apa Itu Port 3389?", "id": "Port Standar Untuk Layanan RDP." },
  { "en": "Apa Itu Well-Known Ports?", "id": "Rentang Port Dari 0 Hingga 1023." },
  { "en": "Apa Itu Registered Ports?", "id": "Rentang Port Dari 1024 Hingga 49151." },
  { "en": "Apa Itu Dynamic Atau Private Ports?", "id": "Rentang Port Dari 49152 Hingga 65535." },
  { "en": "Apa Itu IEEE 802.1X?", "id": "Standar Untuk Kontrol Akses Jaringan Berbasis Port." },
  { "en": "Apa Itu Supplicant Dalam 802.1X?", "id": "Perangkat Lunak Klien Yang Meminta Akses." },
  { "en": "Apa Itu Authenticator Dalam 802.1X?", "id": "Perangkat Jaringan (Switch) Yang Mengontrol Akses." },
  { "en": "Apa Itu Authentication Server Dalam 802.1X?", "id": "Server (RADIUS) Yang Memvalidasi Kredensial." },
  { "en": "Apa Itu Extensible Authentication Protocol (EAP)?", "id": "Kerangka Kerja Otentikasi Yang Digunakan Dalam 802.1X." },
  { "en": "Apa Itu EAP-TLS (Transport Layer Security)?", "id": "Metode EAP Yang Menggunakan Sertifikat Digital." },
  { "en": "Apa Itu Protected EAP (PEAP)?", "id": "Metode EAP Yang Membuat Tunnel TLS." },
  { "en": "Apa Itu False Positive Dalam Keamanan?", "id": "Peringatan Salah Tentang Ancaman Yang Tidak Ada." },
  { "en": "Apa Itu False Negative Dalam Keamanan?", "id": "Kegagalan Mendeteksi Ancaman Yang Sebenarnya Ada." },
  { "en": "Apa Itu True Positive Dalam Keamanan?", "id": "Peringatan Benar Tentang Ancaman Yang Ada." },
  { "en": "Apa Itu True Negative Dalam Keamanan?", "id": "Tidak Ada Peringatan, Tidak Ada Ancaman." },
  { "en": "Apa Yang Paling Berbahaya: False Positive Atau False Negative?", "id": "False Negative, Karena Ancaman Terlewatkan." },
  { "en": "Apa Itu Zombie Computer?", "id": "Komputer Yang Dikendalikan Penyerang Tanpa Sepengetahuan Pemilik." },
  { "en": "Apa Itu Drive-by Download?", "id": "Unduhan Malware Otomatis Saat Mengunjungi Situs." },
  { "en": "Apa Itu Malvertising?", "id": "Penggunaan Iklan Online Untuk Menyebarkan Malware." },
  { "en": "Apa Itu Scareware?", "id": "Malware Yang Menakut-nakuti Pengguna Untuk Membeli Sesuatu." },
  { "en": "Apa Itu Ransomware?", "id": "Malware Yang Mengenkripsi File Dan Meminta Tebusan." },
  { "en": "Apa Itu Crypto-Malware?", "id": "Bentuk Spesifik Ransomware Yang Menggunakan Enkripsi." },
  { "en": "Apa Itu Wiper Malware?", "id": "Malware Yang Dirancang Untuk Menghapus Data Secara Permanen." },
  { "en": "Apa Itu Data Sanitization?", "id": "Proses Menghapus Data Secara Aman Dan Permanen." },
  { "en": "Apa Itu Degaussing?", "id": "Menghapus Data Dari Media Magnetik." },
  { "en": "Apa Itu Physical Destruction?", "id": "Menghancurkan Media Penyimpanan Secara Fisik." },
  { "en": "Apa Itu Data Retention Policy?", "id": "Kebijakan Tentang Berapa Lama Data Disimpan." },
  { "en": "Apa Itu Data Owner?", "id": "Pihak Yang Bertanggung Jawab Atas Data Tertentu." },
  { "en": "Apa Itu Data Steward?", "id": "Bertanggung Jawab Atas Kualitas Data Sehari-hari." },
  { "en": "Apa Itu Data Custodian?", "id": "Bertanggung Jawab Atas Infrastruktur Teknis Data." },
  { "en": "Apa Itu Privacy Enhancing Technologies (PET)?", "id": "Teknologi Yang Mendukung Perlindungan Privasi." },
  { "en": "Apa Itu Privacy Impact Assessment (PIA)?", "id": "Proses Untuk Mengevaluasi Dampak Privasi." },
  { "en": "Apa Itu System on a Chip (SoC)?", "id": "Sirkuit Terpadu Yang Mengintegrasikan Seluruh Sistem." },
  { "en": "Apa Itu Field-Programmable Gate Array (FPGA)?", "id": "Sirkuit Terpadu Yang Dapat Diprogram Setelah Manufaktur." },
  { "en": "Apa Itu Real-Time Operating System (RTOS)?", "id": "Sistem Operasi Untuk Aplikasi Real-Time." },
  { "en": "Mengapa Real-Time Operating System Penting Dalam Sistem Tertanam?", "id": "Karena Menjamin Respons Waktu Yang Tepat." },
  { "en": "Apa Itu Zigbee?", "id": "Protokol Komunikasi Nirkabel Berdaya Rendah." },
  { "en": "Apa Itu Z-Wave?", "id": "Protokol Nirkabel Terutama Untuk Otomasi Rumah." },
  { "en": "Apa Itu 5G?", "id": "Teknologi Jaringan Seluler Generasi Kelima." },
  { "en": "Apa Keunggulan Utama Jaringan 5G?", "id": "Kecepatan Sangat Tinggi Dan Latensi Sangat Rendah." },
  { "en": "Apa Itu Network Slicing?", "id": "Arsitektur Yang Memungkinkan Multiple Jaringan Virtual." },
  { "en": "Apa Itu Edge Computing?", "id": "Memproses Data Dekat Dengan Sumber Data." },
  { "en": "Apa Manfaat Edge Computing?", "id": "Mengurangi Latensi Dan Beban Jaringan Pusat." },
  { "en": "Apa Itu Fog Computing?", "id": "Lapisan Komputasi Antara Edge Dan Cloud." },
  { "en": "Apa Itu Supervisory Control and Data Acquisition (SCADA) Security?", "id": "Mengamankan Sistem Kontrol Industri Dari Serangan." },
  { "en": "Apa Itu Purdue Model for Control Hierarchy?", "id": "Model Arsitektur Untuk Keamanan Jaringan Industri." },
  { "en": "Apa Itu Industrial Internet of Things (IIoT)?", "id": "Aplikasi IoT Dalam Lingkungan Industri." },
  { "en": "Apa Itu On-Premises?", "id": "Infrastruktur Teknologi Informasi Di Lokasi Fisik Organisasi." },
  { "en": "Apa Itu Colocation Center?", "id": "Fasilitas Pusat Data Tempat Menyewa Ruang Server." },
  { "en": "Apa Itu Hybrid Cloud?", "id": "Kombinasi Infrastruktur Cloud Publik Dan Privat." },
  { "en": "Apa Itu Multi-Cloud?", "id": "Menggunakan Layanan Cloud Dari Beberapa Penyedia Berbeda." },
  { "en": "Apa Itu Cloud Native?", "id": "Aplikasi Yang Dirancang Khusus Untuk Lingkungan Cloud." },
  { "en": "Apa Itu Infrastructure as Code (IaC)?", "id": "Mengelola Infrastruktur Teknologi Informasi Melalui Kode." },
  { "en": "Apa Itu Continuous Integration (CI)?", "id": "Praktik Mengintegrasikan Perubahan Kode Secara Teratur." },
  { "en": "Apa Itu Continuous Deployment (CD)?", "id": "Secara Otomatis Menyebarkan Perubahan Kode Ke Produksi." },
  { "en": "Apa Itu DevOps?", "id": "Kombinasi Pengembangan Perangkat Lunak Dan Operasi Teknologi Informasi." },
  { "en": "Apa Itu DevSecOps?", "id": "Mengintegrasikan Keamanan Ke Dalam Siklus Hidup DevOps." },
  { "en": "Apa Itu Shift Left Security?", "id": "Memasukkan Keamanan Di Tahap Awal Pengembangan." },
  { "en": "Apa Itu Static Application Security Testing (SAST)?", "id": "Menganalisis Kode Sumber Untuk Kerentanan Keamanan." },
  { "en": "Apa Itu Dynamic Application Security Testing (DAST)?", "id": "Menguji Aplikasi Saat Berjalan Untuk Kerentanan." },
  { "en": "Apa Itu Interactive Application Security Testing (IAST)?", "id": "Menggabungkan Pendekatan SAST Dan DAST." },
  { "en": "Apa Itu Runtime Application Self-Protection (RASP)?", "id": "Teknologi Keamanan Yang Melindungi Aplikasi Aktif." },
  { "en": "Apa Itu Content Delivery Network (CDN)?", "id": "Jaringan Server Terdistribusi Untuk Konten Cepat." },
  { "en": "Bagaimana Content Delivery Network Meningkatkan Kinerja?", "id": "Menyimpan Cache Konten Lebih Dekat Pengguna." },
  { "en": "Apa Itu Domain Name System Security Extensions (DNSSEC)?", "id": "Fitur Keamanan Untuk Melindungi Dari Pemalsuan DNS." },
  { "en": "Apa Itu DNS Tunneling?", "id": "Menyembunyikan Lalu Lintas Data Dalam Kueri DNS." },
  { "en": "Apa Itu DNS Sinkhole?", "id": "Mengarahkan Lalu Lintas Berbahaya Ke Server Aman." },
  { "en": "Apa Itu Response Policy Zone (RPZ)?", "id": "Mekanisme Untuk Mengontrol Konten Dalam DNS." },
  { "en": "Apa Itu Bastion Server?", "id": "Server Yang Ditempatkan Di Jaringan Publik." },
  { "en": "Apa Itu Jump Server?", "id": "Server Perantara Untuk Mengakses Jaringan Aman." },
  { "en": "Apa Itu Canonical Name (CNAME) Record?", "id": "Jenis Catatan DNS Yang Memetakan Nama Alias." },
  { "en": "Apa Itu Mail Exchanger (MX) Record?", "id": "Catatan DNS Yang Menentukan Server Email." },
  { "en": "Apa Itu Address (A) Record?", "id": "Catatan DNS Yang Memetakan Host Ke Alamat IPv4." },
  { "en": "Apa Itu AAAA Record?", "id": "Catatan DNS Yang Memetakan Host Ke Alamat IPv6." },
  { "en": "Apa Itu Pointer (PTR) Record?", "id": "Catatan DNS Untuk Pencarian DNS Terbalik." },
  { "en": "Apa Itu Start of Authority (SOA) Record?", "id": "Berisi Informasi Administratif Tentang Zona DNS." },
  { "en": "Apa Itu Forward Proxy?", "id": "Proxy Atas Nama Klien Yang Meminta." },
  { "en": "Apa Itu Reverse Proxy?", "id": "Proxy Atas Nama Server Yang Merespons." },
  { "en": "Apa Itu Transparent Proxy?", "id": "Proxy Yang Mencegat Koneksi Tanpa Konfigurasi Klien." },
  { "en": "Apa Itu Web Application Firewall (WAF)?", "id": "Firewall Yang Melindungi Aplikasi Web." },
  { "en": "Bagaimana Web Application Firewall Bekerja?", "id": "Menyaring Dan Memantau Lalu Lintas HTTP." },
  { "en": "Apa Itu API (Application Programming Interface)?", "id": "Antarmuka Yang Memungkinkan Aplikasi Berkomunikasi." },
  { "en": "Apa Itu API Gateway?", "id": "Titik Masuk Tunggal Untuk Semua Permintaan API." },
  { "en": "Apa Itu Rate Limiting?", "id": "Membatasi Berapa Kali Sesuatu Dapat Diulang." },
  { "en": "Mengapa Rate Limiting Penting Untuk Keamanan API?", "id": "Mencegah Serangan Denial of Service Dan Brute-Force." },
  { "en": "Apa Itu Service Mesh?", "id": "Lapisan Infrastruktur Khusus Untuk Komunikasi Layanan." },
  { "en": "Apa Itu Sidecar Proxy?", "id": "Proxy Yang Diterapkan Bersama Aplikasi." },
  { "en": "Apa Itu Link Encryption?", "id": "Mengenkripsi Data Antara Dua Titik Di Jaringan." },
  { "en": "Apa Itu End-to-End Encryption?", "id": "Data Dienkripsi Di Pengirim, Didekripsi Di Penerima." },
  { "en": "Apa Perbedaan Antara Link Dan End-to-End Encryption?", "id": "End-to-End Lebih Aman, Data Tetap Terenkripsi." },
  { "en": "Apa Itu Data Diode?", "id": "Perangkat Jaringan Yang Mengizinkan Data Mengalir Satu Arah." },
  { "en": "Apa Itu IEEE 802.3?", "id": "Kumpulan Standar Untuk Teknologi Ethernet." },
  { "en": "Apa Itu Autonegotiation Dalam Ethernet?", "id": "Proses Memilih Parameter Transmisi Secara Otomatis." },
  { "en": "Apa Itu Straight-Through Cable?", "id": "Kabel Jaringan Dengan Pinout Yang Sama." },
  { "en": "Apa Itu Crossover Cable?", "id": "Kabel Jaringan Dengan Pinout Transmit Dan Receive Silang." },
  { "en": "Kapan Crossover Cable Digunakan?", "id": "Menghubungkan Dua Perangkat Sejenis (PC ke PC)." },
  { "en": "Apa Itu Rollover Cable?", "id": "Kabel Untuk Menghubungkan Ke Port Konsol Perangkat." },
  { "en": "Apa Itu Media Converter?", "id": "Mengubah Sinyal Dari Satu Tipe Media Ke Lainnya." },
  { "en": "Apa Itu Small Form-Factor Pluggable (SFP)?", "id": "Transceiver Optik Modular Yang Dapat Diganti." },
  { "en": "Apa Itu Bidirectional (BiDi) Transceiver?", "id": "Transceiver Yang Mengirim Dan Menerima Lewat Satu Serat." },
  { "en": "Apa Itu Passive Optical Network (PON)?", "id": "Teknologi Jaringan Fiber-to-the-Home." },
  { "en": "Apa Itu Multiplexing?", "id": "Menggabungkan Beberapa Sinyal Menjadi Satu Sinyal." },
  { "en": "Apa Itu Demultiplexing?", "id": "Memisahkan Sinyal Gabungan Menjadi Sinyal Asli." },
  { "en": "Apa Itu Time-Division Multiplexing (TDM)?", "id": "Berbagi Saluran Komunikasi Berdasarkan Waktu." },
  { "en": "Apa Itu Frequency-Division Multiplexing (FDM)?", "id": "Berbagi Saluran Komunikasi Berdasarkan Frekuensi." },
  { "en": "Apa Itu Code-Division Multiple Access (CDMA)?", "id": "Teknologi Saluran Akses Yang Menggunakan Kode." },
  { "en": "Apa Itu Post-Quantum Cryptography (PQC)?", "id": "Algoritma Kriptografi Yang Tahan Serangan Kuantum." },
  { "en": "Apa Itu Homomorphic Encryption?", "id": "Memungkinkan Komputasi Pada Data Terenkripsi." },
  { "en": "Apa Itu Differential Privacy?", "id": "Sistem Untuk Berbagi Informasi Tentang Kumpulan Data." },
  { "en": "Apa Itu Compliance Dalam Keamanan?", "id": "Mematuhi Aturan, Standar, Dan Hukum." },
  { "en": "Apa Itu Payment Card Industry Data Security Standard (PCI DSS)?", "id": "Standar Keamanan Untuk Industri Kartu Pembayaran." },
  { "en": "Apa Itu Health Insurance Portability and Accountability Act (HIPAA)?", "id": "Hukum Privasi Dan Keamanan Data Kesehatan AS." },
  { "en": "Apa Itu Sarbanes-Oxley Act (SOX)?", "id": "Hukum AS Yang Mengatur Pelaporan Keuangan." },
  { "en": "Apa Itu Gramm-Leach-Bliley Act (GLBA)?", "id": "Hukum AS Untuk Lembaga Keuangan." },
  { "en": "Apa Itu California Consumer Privacy Act (CCPA)?", "id": "Hukum Privasi Negara Bagian California." },
  { "en": "Apa Itu Framework Keamanan Siber?", "id": "Serangkaian Panduan Untuk Mengelola Risiko Siber." },
  { "en": "Sebutkan Contoh Framework Keamanan Siber?", "id": "NIST Cybersecurity Framework Dan ISO 27001." },
  { "en": "Apa Itu National Institute of Standards and Technology (NIST)?", "id": "Lembaga Standar Teknologi Pemerintah AS." },
  { "en": "Apa Itu Control Objectives for Information and Related Technologies (COBIT)?", "id": "Kerangka Kerja Untuk Tata Kelola Teknologi Informasi." },
  { "en": "Apa Itu Kill Switch?", "id": "Mekanisme Keamanan Untuk Mematikan Perangkat Dari Jauh." },
  { "en": "Apa Itu Geotagging?", "id": "Menambahkan Metadata Geografis Ke Media Digital." },
  { "en": "Apa Risiko Privasi Dari Geotagging?", "id": "Dapat Mengungkapkan Lokasi Pengguna Yang Sensitif." },
  { "en": "Apa Itu Data Minimization?", "id": "Prinsip Mengumpulkan Data Pribadi Sesedikit Mungkin." },
  { "en": "Apa Itu Right to be Forgotten?", "id": "Hak Individu Meminta Penghapusan Data Pribadi." },
  { "en": "Apa Itu Incident Post-Mortem?", "id": "Analisis Setelah Insiden Untuk Belajar Dari Kesalahan." },
  { "en": "Apa Itu Root Cause Analysis (RCA)?", "id": "Metode Pemecahan Masalah Untuk Identifikasi Penyebab." },
  { "en": "Apa Itu Tabletop Exercise?", "id": "Latihan Berbasis Diskusi Untuk Menguji Rencana Respons." },
  { "en": "Apa Itu Live Fire Exercise?", "id": "Latihan Keamanan Siber Dalam Lingkungan Operasional." },
  { "en": "Apa Itu Machine Learning (ML) Dalam Keamanan?", "id": "Menggunakan Algoritma Untuk Mendeteksi Ancaman Secara Otomatis." },
  { "en": "Apa Itu Artificial Intelligence (AI) Dalam Keamanan?", "id": "Kecerdasan Buatan Untuk Menganalisis Dan Merespons Ancaman." },
  { "en": "Apa Itu Supervised Learning?", "id": "Model Belajar Dari Data Yang Sudah Dilabeli." },
  { "en": "Apa Itu Unsupervised Learning?", "id": "Model Belajar Dari Data Yang Tidak Dilabeli." },
  { "en": "Bagaimana Supervised Learning Digunakan Dalam Deteksi Spam?", "id": "Melatih Model Dengan Contoh Email Spam." },
  { "en": "Bagaimana Unsupervised Learning Mendeteksi Anomali Jaringan?", "id": "Menemukan Pola Abnormal Tanpa Pengetahuan Sebelumnya." },
  { "en": "Apa Itu Deep Learning?", "id": "Sub-bidang Machine Learning Menggunakan Jaringan Saraf Tiruan." },
  { "en": "Apa Itu Neural Network?", "id": "Model Komputasi Yang Terinspirasi Oleh Otak Manusia." },
  { "en": "Apa Itu Adversarial Machine Learning?", "id": "Teknik Untuk Menipu Model Machine Learning." },
  { "en": "Apa Itu Data Poisoning?", "id": "Merusak Kumpulan Data Latihan Untuk Memanipulasi Model." },
  { "en": "Apa Itu Model Evasion?", "id": "Membuat Input Jahat Yang Dikelabui Oleh Model." },
  { "en": "Apa Itu Obfuscation Dalam Malware?", "id": "Teknik Untuk Menyembunyikan Kode Malware." },
  { "en": "Apa Itu Packer?", "id": "Alat Yang Mengompresi Dan Mengenkripsi Kode Malware." },
  { "en": "Apa Itu Crypter?", "id": "Alat Yang Mengenkripsi Malware Untuk Hindari Deteksi." },
  { "en": "Apa Itu Dead Code Insertion?", "id": "Menambahkan Kode Tak Berguna Untuk Mengelabui Analisis." },
  { "en": "Apa Itu Anti-Debugging Technique?", "id": "Teknik Malware Untuk Mendeteksi Lingkungan Analisis." },
  { "en": "Apa Itu Anti-Virtualization Technique?", "id": "Teknik Malware Untuk Mendeteksi Mesin Virtual." },
  { "en": "Apa Itu Domain Generation Algorithm (DGA)?", "id": "Membuat Banyak Nama Domain Untuk Server C2." },
  { "en": "Apa Itu Fast-Flux DNS?", "id": "Teknik DNS Untuk Menyembunyikan Lokasi Server Berbahaya." },
  { "en": "Apa Itu Double-Flux DNS?", "id": "Mengubah Alamat IP Dan Server Nama Secara Cepat." },
  { "en": "Apa Itu Sinkholing?", "id": "Mengarahkan Lalu Lintas Dari Botnet Ke Server Analisis." },
  { "en": "Apa Itu Takedown (Dalam Konteks Botnet)?", "id": "Operasi Untuk Menonaktifkan Infrastruktur Botnet." },
  { "en": "Apa Itu Industrial Espionage?", "id": "Spionase Yang Ditujukan Untuk Keuntungan Komersial." },
  { "en": "Apa Itu Hacktivism?", "id": "Peretasan Untuk Tujuan Politik Atau Sosial." },
  { "en": "Apa Itu State-Sponsored Actor?", "id": "Aktor Ancaman Yang Didanai Oleh Pemerintah." },
  { "en": "Apa Itu Insider Threat?", "id": "Ancaman Keamanan Dari Dalam Organisasi." },
  { "en": "Apa Itu Disgruntled Employee?", "id": "Karyawan Tidak Puas Yang Menjadi Ancaman." },
  { "en": "Apa Itu Unintentional Insider Threat?", "id": "Ancaman Tidak Sengaja Dari Karyawan." },
  { "en": "Apa Itu Shadow IT?", "id": "Penggunaan Teknologi Informasi Tanpa Persetujuan Departemen TI." },
  { "en": "Apa Risiko Keamanan Dari Shadow IT?", "id": "Kurangnya Kontrol Dan Visibilitas Keamanan." },
  { "en": "Apa Itu Confidentiality, Integrity, Availability (CIA) Triad?", "id": "Tiga Pilar Utama Keamanan Informasi." },
  { "en": "Apa Itu Parkerian Hexad?", "id": "Perluasan CIA Triad Dengan Tiga Prinsip Tambahan." },
  { "en": "Sebutkan Tiga Prinsip Tambahan Parkerian Hexad?", "id": "Kepemilikan, Keaslian, Dan Utilitas." },
  { "en": "Apa Itu Defense Evasion?", "id": "Taktik Penyerang Untuk Menghindari Deteksi." },
  { "en": "Apa Itu Credential Access?", "id": "Taktik Penyerang Untuk Mencuri Nama Pengguna Dan Sandi." },
  { "en": "Apa Itu Discovery Dalam Serangan?", "id": "Taktik Penyerang Untuk Mempelajari Lingkungan Internal." },
  { "en": "Apa Itu Collection Dalam Serangan?", "id": "Taktik Penyerang Untuk Mengumpulkan Data Yang Ditargetkan." },
  { "en": "Apa Itu Exfiltration Dalam Serangan?", "id": "Taktik Penyerang Untuk Mencuri Data." },
  { "en": "Apa Itu Command and Control (C2)?", "id": "Infrastruktur Penyerang Untuk Mengontrol Sistem Terinfeksi." },
  { "en": "Apa Itu Impact Dalam Serangan?", "id": "Taktik Penyerang Untuk Mengganggu Atau Merusak Sistem." },
  { "en": "Apa Itu MITRE ATT&CK Framework?", "id": "Basis Pengetahuan Taktik Dan Teknik Penyerang." },
  { "en": "Apa Itu Cyber Threat Intelligence (CTI)?", "id": "Informasi Terorganisir Tentang Ancaman Dunia Maya." },
  { "en": "Apa Itu Strategic Threat Intelligence?", "id": "Intelijen Ancaman Tingkat Tinggi Untuk Eksekutif." },
  { "en": "Apa Itu Tactical Threat Intelligence?", "id": "Intelijen Tentang Taktik, Teknik, Prosedur Penyerang." },
  { "en": "Apa Itu Operational Threat Intelligence?", "id": "Intelijen Tentang Serangan Siber Spesifik." },
  { "en": "Apa Itu Technical Threat Intelligence?", "id": "Indikator Kompromi Spesifik (IP, Hash)." },
  { "en": "Apa Itu Open-Source Intelligence (OSINT)?", "id": "Mengumpulkan Informasi Dari Sumber Publik." },
  { "en": "Apa Itu Structured Threat Information eXpression (STIX)?", "id": "Bahasa Standar Untuk Intelijen Ancaman." },
  { "en": "Apa Itu Trusted Automated eXchange of Intelligence Information (TAXII)?", "id": "Protokol Untuk Berbagi Intelijen Ancaman." },
  { "en": "Apa Itu Indicator of Attack (IoA)?", "id": "Serangkaian Tindakan Yang Mengindikasikan Serangan." },
  { "en": "Apa Perbedaan Indicator of Compromise (IoC) dan Indicator of Attack (IoA)?", "id": "IoC Reaktif, IoA Proaktif." },
  { "en": "Apa Itu File Integrity Monitoring (FIM)?", "id": "Memantau Perubahan Pada File Sistem Operasi." },
  { "en": "Apa Itu Host-based Intrusion Detection System (HIDS)?", "id": "IDS Yang Berjalan Di Host Tunggal." },
  { "en": "Apa Itu Network-based Intrusion Detection System (NIDS)?", "id": "IDS Yang Memantau Lalu Lintas Jaringan." },
  { "en": "Apa Itu Promiscuous Mode?", "id": "Mode NIC Yang Menerima Semua Paket Jaringan." },
  { "en": "Apa Itu Egress Filtering?", "id": "Menyaring Lalu Lintas Yang Keluar Dari Jaringan." },
  { "en": "Apa Itu Ingress Filtering?", "id": "Menyaring Lalu Lintas Yang Masuk Ke Jaringan." },
  { "en": "Mengapa Egress Filtering Penting?", "id": "Mencegah Data Exfiltration Dan Serangan Keluar." },
  { "en": "Apa Itu Unicast Reverse Path Forwarding (uRPF)?", "id": "Membantu Mencegah Serangan IP Spoofing." },
  { "en": "Apa Itu BGP Hijacking?", "id": "Pengambilalihan Kelompok Alamat IP Secara Ilegal." },
  { "en": "Apa Itu Resource Public Key Infrastructure (RPKI)?", "id": "Kerangka Keamanan Untuk Memvalidasi Rute BGP." },
  { "en": "Apa Itu Route Flapping?", "id": "Kondisi Dimana Rute Diiklankan Berulang Kali." },
  { "en": "Apa Itu Damping Dalam BGP?", "id": "Mekanisme Untuk Menekan Rute Yang Tidak Stabil." },
  { "en": "Apa Itu MANRS (Mutually Agreed Norms for Routing Security)?", "id": "Inisiatif Global Untuk Keamanan Perutean." },
  { "en": "Apa Itu Autonomous System Number (ASN)?", "id": "Nomor Unik Untuk Mengidentifikasi Autonomous System." },
  { "en": "Apa Itu Interior Gateway Protocol (IGP)?", "id": "Protokol Routing Di Dalam Autonomous System." },
  { "en": "Apa Itu Exterior Gateway Protocol (EGP)?", "id": "Protokol Routing Antar Autonomous System." },
  { "en": "Apakah BGP Termasuk IGP Atau EGP?", "id": "BGP Adalah Contoh Exterior Gateway Protocol." },
  { "en": "Apa Itu IEEE 802.1Q?", "id": "Standar Yang Mendefinisikan Virtual LAN (VLAN)." },
  { "en": "Apa Itu VLAN Tagging?", "id": "Menambahkan Informasi VLAN Ke Frame Ethernet." },
  { "en": "Apa Itu Trunk Port?", "id": "Port Switch Yang Membawa Lalu Lintas Beberapa VLAN." },
  { "en": "Apa Itu Access Port?", "id": "Port Switch Yang Dimiliki Oleh Satu VLAN." },
  { "en": "Apa Itu Native VLAN?", "id": "VLAN Yang Lalu Lintasnya Tidak Ditandai." },
  { "en": "Apa Itu VLAN Hopping Attack?", "id": "Serangan Untuk Mengirim Lalu Lintas Ke VLAN Lain." },
  { "en": "Apa Itu Double Tagging Attack?", "id": "Jenis Serangan VLAN Hopping." },
  { "en": "Apa Itu Private VLAN (PVLAN)?", "id": "Teknik Untuk Mengisolasi Host Dalam VLAN Sama." },
  { "en": "Apa Itu Spanning Tree Protocol (STP) Port States?", "id": "Status Port Seperti Blocking, Listening, Learning." },
  { "en": "Apa Itu Root Guard?", "id": "Fitur STP Untuk Mencegah Switch Menjadi Root." },
  { "en": "Apa Itu BPDU Guard?", "id": "Fitur STP Untuk Menonaktifkan Port Saat Menerima BPDU." },
  { "en": "Apa Itu Bridge Protocol Data Unit (BPDU)?", "id": "Pesan Yang Digunakan Oleh Spanning Tree Protocol." },
  { "en": "Apa Itu EtherChannel?", "id": "Teknologi Agregasi Link Milik Cisco." },
  { "en": "Apa Itu Hot Standby Router Protocol (HSRP)?", "id": "Protokol Redundansi Router Milik Cisco." },
  { "en": "Apa Itu Virtual Router Redundancy Protocol (VRRP)?", "id": "Protokol Redundansi Router Standar Terbuka." },
  { "en": "Apa Itu Gateway Load Balancing Protocol (GLBP)?", "id": "Protokol Redundansi Milik Cisco Yang Mendukung Load Balancing." },
  { "en": "Apa Itu First Hop Redundancy Protocol (FHRP)?", "id": "Kategori Protokol Seperti HSRP Dan VRRP." },
  { "en": "Apa Itu Quality of Service (QoS) Marking?", "id": "Memberi Label Paket Untuk Perlakuan Khusus." },
  { "en": "Apa Itu Differentiated Services Code Point (DSCP)?", "id": "Field Di Header IP Untuk Penandaan QoS." },
  { "en": "Apa Itu Class of Service (CoS)?", "id": "Penandaan QoS Pada Lapisan 2 (Ethernet)." },
  { "en": "Apa Itu Queuing?", "id": "Mengelola Paket Di Antrian Berdasarkan Prioritas." },
  { "en": "Apa Itu First-In, First-Out (FIFO) Queuing?", "id": "Paket Diproses Berdasarkan Urutan Kedatangan." },
  { "en": "Apa Itu Weighted Fair Queuing (WFQ)?", "id": "Memberikan Prioritas Pada Aliran Lalu Lintas." },
  { "en": "Apa Itu Low Latency Queuing (LLQ)?", "id": "Antrian Prioritas Ketat Untuk Lalu Lintas Real-time." },
  { "en": "Apa Itu Traffic Shaping?", "id": "Menunda Paket Berlebih Untuk Mengatur Aliran." },
  { "en": "Apa Itu Traffic Policing?", "id": "Membuang Paket Berlebih Yang Melebihi Batas." },
  { "en": "Apa Perbedaan Shaping Dan Policing?", "id": "Shaping Menunda, Policing Membuang Paket." },
  { "en": "Apa Itu Jitter Buffer?", "id": "Mekanisme Untuk Mengompensasi Variasi Penundaan Jitter." },
  { "en": "Apa Itu Software Defined Perimeter (SDP)?", "id": "Membuat Batas Jaringan Virtual Berbasis Identitas." },
  { "en": "Apa Itu Controller Dalam Software-Defined Networking?", "id": "Otak Terpusat Yang Mengelola Perangkat Jaringan." },
  { "en": "Apa Itu Southbound Interface Dalam Software-Defined Networking?", "id": "Komunikasi Antara Controller Dan Perangkat Jaringan." },
  { "en": "Apa Itu Northbound Interface Dalam Software-Defined Networking?", "id": "Komunikasi Antara Controller Dan Aplikasi." },
  { "en": "Apa Itu OpenFlow?", "id": "Protokol Komunikasi Standar Dalam Software-Defined Networking." },
  { "en": "Apa Itu Service Chain?", "id": "Mengarahkan Lalu Lintas Melalui Serangkaian Layanan Jaringan." },
  { "en": "Apa Itu Network Function Virtualization (NFV)?", "id": "Virtualisasi Fungsi Jaringan Seperti Router Dan Firewall." },
  { "en": "Apa Perbedaan Software-Defined Networking Dan Network Function Virtualization?", "id": "SDN Memisahkan Plane, NFV Memvirtualisasikan Fungsi." },
  { "en": "Apa Itu Virtual Network Function (VNF)?", "id": "Implementasi Perangkat Lunak Dari Fungsi Jaringan." },
  { "en": "Apa Itu Physical Network Function (PNF)?", "id": "Implementasi Perangkat Keras Dari Fungsi Jaringan." },
  { "en": "Apa Itu Customer Premises Equipment (CPE)?", "id": "Peralatan Telekomunikasi Di Lokasi Pelanggan." },
  { "en": "Apa Itu Software-Defined WAN (SD-WAN)?", "id": "Menerapkan Prinsip SDN Ke Jaringan WAN." },
  { "en": "Apa Manfaat Dari Software-Defined WAN (SD-WAN)?", "id": "Manajemen Terpusat, Efisiensi Biaya, Kinerja Aplikasi." },
  { "en": "Apa Itu Underlay Network?", "id": "Infrastruktur Jaringan Fisik Yang Mendasari." },
  { "en": "Apa Itu Overlay Network?", "id": "Jaringan Virtual Yang Dibangun Di Atas Underlay." },
  { "en": "Apa Itu Virtual Extensible LAN (VXLAN)?", "id": "Protokol Enkapsulasi Untuk Membuat Jaringan Overlay." },
  { "en": "Apa Itu Network Virtualization using Generic Routing Encapsulation (NVGRE)?", "id": "Protokol Enkapsulasi Overlay Jaringan Lainnya." },
  { "en": "Apa Itu MAC-in-MAC Encapsulation?", "id": "Membungkus Frame Ethernet Di Dalam Frame Lain." },
  { "en": "Apa Itu Data Sovereignty?", "id": "Data Tunduk Pada Hukum Negara Tempatnya Berada." },
  { "en": "Apa Itu Data Residency?", "id": "Lokasi Geografis Tempat Data Disimpan." },
  { "en": "Apa Itu Full Packet Capture (PCAP)?", "id": "Merekam Semua Data Paket Yang Melewati Jaringan." },
  { "en": "Apa Itu Wireshark?", "id": "Alat Analisis Protokol Jaringan Yang Populer." },
  { "en": "Apa Itu tcpdump?", "id": "Alat Baris Perintah Untuk Menganalisis Paket Jaringan." },
  { "en": "Apa Itu Netcat?", "id": "Utilitas Jaringan Untuk Membaca Atau Menulis Koneksi." },
  { "en": "Apa Itu Nmap (Network Mapper)?", "id": "Alat Untuk Pemindaian Jaringan Dan Audit Keamanan." },
  { "en": "Apa Itu Zenmap?", "id": "Antarmuka Pengguna Grafis Resmi Untuk Nmap." },
  { "en": "Apa Itu Masscan?", "id": "Pemindai Port Internet Yang Sangat Cepat." },
  { "en": "Apa Itu Vulnerability Scanner?", "id": "Alat Untuk Mengidentifikasi Kerentanan Dalam Sistem." },
  { "en": "Sebutkan Contoh Vulnerability Scanner Populer?", "id": "Nessus, OpenVAS, Dan Qualys." },
  { "en": "Apa Itu OpenVAS (Open Vulnerability Assessment System)?", "id": "Kerangka Kerja Pemindai Kerentanan Open-Source." },
  { "en": "Apa Itu Common Weakness Enumeration (CWE)?", "id": "Daftar Kategori Kelemahan Perangkat Lunak." },
  { "en": "Apa Itu Security Content Automation Protocol (SCAP)?", "id": "Standar Untuk Otomatisasi Manajemen Kerentanan." },
  { "en": "Apa Itu Active Scanning?", "id": "Pemindaian Yang Mengirim Probe Aktif Ke Target." },
  { "en": "Apa Itu Passive Scanning?", "id": "Pemindaian Dengan Menganalisis Lalu Lintas Jaringan." },
  { "en": "Apa Itu Credentialed Scan?", "id": "Pemindaian Kerentanan Dengan Kredensial Pengguna." },
  { "en": "Apa Itu Non-Credentialed Scan?", "id": "Pemindaian Kerentanan Dari Perspektif Penyerang Eksternal." },
  { "en": "Apa Manfaat Credentialed Scan?", "id": "Memberikan Hasil Lebih Akurat Dan Mendalam." },
  { "en": "Apa Itu Configuration Drift?", "id": "Perubahan Konfigurasi Sistem Seiring Waktu." },
  { "en": "Apa Itu System Hardening?", "id": "Mengurangi Attack Surface Dengan Mengamankan Konfigurasi." },
  { "en": "Apa Itu Center for Internet Security (CIS) Benchmarks?", "id": "Panduan Praktik Terbaik Untuk Konfigurasi Aman." },
  { "en": "Apa Itu Defense Information Systems Agency (DISA) STIGs?", "id": "Panduan Konfigurasi Keamanan Departemen Pertahanan AS." },
  { "en": "Apa Itu Sandboxing?", "id": "Menjalankan Aplikasi Di Lingkungan Terisolasi." },
  { "en": "Apa Itu Mandatory Access Control (MAC)?", "id": "Model Kontrol Akses Berbasis Label Keamanan." },
  { "en": "Apa Itu Discretionary Access Control (DAC)?", "id": "Model Kontrol Akses Berbasis Identitas Pemilik." },
  { "en": "Apa Itu Role-Based Access Control (RBAC)?", "id": "Model Kontrol Akses Berbasis Peran Pengguna." },
  { "en": "Apa Itu Rule-Based Access Control?", "id": "Model Kontrol Akses Berbasis Aturan Sistem." },
  { "en": "Apa Itu Attribute-Based Access Control (ABAC)?", "id": "Model Kontrol Akses Dinamis Berbasis Atribut." },
  { "en": "Apa Itu Separation of Duties?", "id": "Prinsip Keamanan Membagi Tugas Kritis." },
  { "en": "Apa Itu Job Rotation?", "id": "Kebijakan Memindahkan Karyawan Antar Pekerjaan Berbeda." },
  { "en": "Apa Itu Mandatory Vacations?", "id": "Kebijakan Mengharuskan Karyawan Mengambil Waktu Libur." },
  { "en": "Apa Manfaat Mandatory Vacations Untuk Keamanan?", "id": "Dapat Membantu Mendeteksi Aktivitas Penipuan." },
  { "en": "Apa Itu Clean Desk and Clear Screen Policy?", "id": "Kebijakan Menjaga Ruang Kerja Tetap Bersih." },
  { "en": "Apa Itu Onboarding?", "id": "Proses Mengintegrasikan Karyawan Baru Ke Organisasi." },
  { "en": "Apa Itu Offboarding?", "id": "Proses Saat Karyawan Meninggalkan Organisasi." },
  { "en": "Mengapa Offboarding Penting Untuk Keamanan?", "id": "Untuk Mencabut Semua Hak Akses Karyawan." },
  { "en": "Apa Itu Background Check?", "id": "Proses Verifikasi Latar Belakang Calon Karyawan." },
  { "en": "Apa Itu Non-Disclosure Agreement (NDA)?", "id": "Perjanjian Hukum Untuk Menjaga Kerahasiaan Informasi." },
  { "en": "Apa Itu Gamification Dalam Pelatihan Keamanan?", "id": "Menggunakan Elemen Game Untuk Meningkatkan Keterlibatan." },
  { "en": "Apa Itu Capture The Flag (CTF)?", "id": "Kompetisi Keamanan Siber Berbasis Latihan." },
  { "en": "Apa Itu Metasploit Framework?", "id": "Alat Uji Penetrasi Yang Sangat Populer." },
  { "en": "Apa Itu Payload Dalam Konteks Metasploit?", "id": "Kode Yang Dijalankan Di Target Setelah Eksploitasi." },
  { "en": "Apa Itu Exploit Dalam Konteks Metasploit?", "id": "Kode Yang Memanfaatkan Kerentanan Tertentu." },
  { "en": "Apa Itu Listener Dalam Konteks Metasploit?", "id": "Komponen Yang Menunggu Koneksi Masuk Dari Target." },
  { "en": "Apa Itu Shellcode?", "id": "Payload Kecil Yang Digunakan Dalam Eksploitasi." },
  { "en": "Apa Itu Reverse Shell?", "id": "Shell Dimana Target Terhubung Kembali Ke Penyerang." },
  { "en": "Apa Itu Bind Shell?", "id": "Shell Dimana Penyerang Terhubung Langsung Ke Target." },
  { "en": "Kapan Reverse Shell Berguna?", "id": "Saat Target Berada Di Belakang Firewall NAT." },
  { "en": "Apa Itu John the Ripper?", "id": "Alat Pemecah Kata Sandi Open-Source." },
  { "en": "Apa Itu Hashcat?", "id": "Alat Pemecah Kata Sandi Yang Cepat." },
  { "en": "Apa Itu Cain and Abel?", "id": "Alat Pemulihan Kata Sandi Untuk Windows." },
  { "en": "Apa Itu Mimikatz?", "id": "Alat Untuk Mengekstrak Kata Sandi Dari Memori." },
  { "en": "Apa Itu BloodHound?", "id": "Alat Untuk Menganalisis Hubungan Active Directory." },
  { "en": "Apa Itu Burp Suite?", "id": "Platform Terintegrasi Untuk Pengujian Keamanan Aplikasi Web." },
  { "en": "Apa Itu SQLMap?", "id": "Alat Otomatis Untuk Deteksi Dan Eksploitasi SQL Injection." },
  { "en": "Apa Itu Aircrack-ng?", "id": "Rangkaian Alat Untuk Audit Keamanan Jaringan Nirkabel." },
  { "en": "Apa Itu Reaver?", "id": "Alat Untuk Serangan Brute Force Terhadap WPS." },
  { "en": "Apa Itu Wi-Fi Protected Setup (WPS)?", "id": "Fitur Untuk Memudahkan Koneksi Ke Jaringan Nirkabel." },
  { "en": "Mengapa Wi-Fi Protected Setup (WPS) Dianggap Tidak Aman?", "id": "Karena Rentan Terhadap Serangan Brute Force PIN." },
  { "en": "Apa Itu Kismet?", "id": "Pendeteksi Jaringan Nirkabel, Sniffer, Dan IDS." },
  { "en": "Apa Itu Mobile App Vetting?", "id": "Proses Menganalisis Keamanan Aplikasi Seluler." },
  { "en": "Apa Itu Sideloading?", "id": "Memasang Aplikasi Dari Luar Toko Aplikasi Resmi." },
  { "en": "Apa Risiko Keamanan Dari Sideloading?", "id": "Meningkatkan Risiko Instalasi Aplikasi Berbahaya." },
  { "en": "Apa Itu Jailbreaking (iOS)?", "id": "Menghapus Batasan Perangkat Lunak Pada Perangkat Apple." },
  { "en": "Apa Itu Rooting (Android)?", "id": "Mendapatkan Akses Root Ke Sistem Operasi Android." },
  { "en": "Apa Itu Over-the-Air (OTA) Programming?", "id": "Memperbarui Perangkat Lunak Perangkat Dari Jarak Jauh." },
  { "en": "Apa Itu Subscriber Identity Module (SIM)?", "id": "Kartu Sirkuit Terpadu Untuk Identifikasi Pelanggan." },
  { "en": "Apa Itu SIM Cloning?", "id": "Menyalin Identitas Kartu SIM Ke Kartu Lain." },
  { "en": "Apa Itu International Mobile Equipment Identity (IMEI)?", "id": "Nomor Unik Untuk Mengidentifikasi Perangkat Seluler." },
  { "en": "Apa Itu Femtocell?", "id": "Stasiun Pangkalan Seluler Berdaya Rendah." },
  { "en": "Apa Itu Stingray Atau IMSI-Catcher?", "id": "Perangkat Pengawasan Untuk Menyadap Lalu Lintas Seluler." },
  { "en": "Apa Itu International Mobile Subscriber Identity (IMSI)?", "id": "Nomor Unik Untuk Mengidentifikasi Pelanggan Seluler." },
  { "en": "Apa Itu Baseband Processor?", "id": "Chip Dalam Ponsel Yang Mengelola Komunikasi Radio." },
  { "en": "Apa Itu Embedded System?", "id": "Sistem Komputer Dengan Fungsi Khusus." },
  { "en": "Apa Itu Controller Area Network (CAN) bus?", "id": "Standar Bus Kendaraan Untuk Komunikasi Antar Mikrokontroler." },
  { "en": "Apa Itu Unmanned Aerial Vehicle (UAV) atau Drone?", "id": "Pesawat Terbang Tanpa Awak." },
  { "en": "Apa Itu Global Positioning System (GPS) Spoofing?", "id": "Memancarkan Sinyal GPS Palsu Untuk Mengelabui Penerima." },
  { "en": "Apa Itu Wearable Technology?", "id": "Perangkat Elektronik Yang Dikenakan Sebagai Aksesori." },
  { "en": "Apa Itu Augmented Reality (AR)?", "id": "Menggabungkan Objek Virtual Dengan Dunia Nyata." },
  { "en": "Apa Itu Virtual Reality (VR)?", "id": "Menciptakan Lingkungan Sepenuhnya Virtual Dan Imersif." },
  { "en": "Apa Itu Trusted Execution Environment (TEE)?", "id": "Area Aman Di Dalam Prosesor Utama." },
  { "en": "Apa Itu Secure Enclave?", "id": "Contoh Trusted Execution Environment Dari Apple." },
  { "en": "Apa Itu Side-Loading Dalam Konteks Aplikasi?", "id": "Menginstal Aplikasi Di Luar Toko Aplikasi Resmi." },
  { "en": "Apa Itu Universal Serial Bus (USB) On-The-Go (OTG)?", "id": "Memungkinkan Perangkat Bertindak Sebagai Host USB." },
  { "en": "Apa Itu Juice Jacking?", "id": "Serangan Siber Melalui Port Pengisian Daya USB." },
  { "en": "Apa Itu USB Killer?", "id": "Perangkat USB Yang Merusak Komponen Fisik." },
  { "en": "Apa Itu Card Skimming?", "id": "Mencuri Informasi Kartu Kredit Menggunakan Perangkat Ilegal." },
  { "en": "Apa Itu Point-of-Sale (POS) System?", "id": "Sistem Tempat Transaksi Ritel Diselesaikan." },
  { "en": "Apa Itu POS Malware?", "id": "Malware Yang Dirancang Untuk Mencuri Data Kartu." },
  { "en": "Apa Itu Chip-and-PIN (EMV)?", "id": "Standar Global Untuk Transaksi Kartu Kredit Aman." },
  { "en": "Apa Itu Tamper Resistance?", "id": "Kemampuan Perangkat Untuk Menahan Manipulasi Fisik." },
  { "en": "Apa Itu Ephemeral Key?", "id": "Kunci Kriptografi Yang Digunakan Hanya Untuk Satu Sesi." },
  { "en": "Apa Itu Key Escrow?", "id": "Menyimpan Kunci Kriptografi Dengan Pihak Ketiga." },
  { "en": "Apa Itu Key Recovery Agent?", "id": "Pihak Yang Berwenang Untuk Memulihkan Kunci Hilang." },
  { "en": "Apa Itu Certificate Revocation List (CRL)?", "id": "Daftar Sertifikat Digital Yang Tidak Lagi Valid." },
  { "en": "Apa Itu Online Certificate Status Protocol (OCSP)?", "id": "Protokol Internet Untuk Mendapatkan Status Revokasi." },
  { "en": "Apa Itu OCSP Stapling?", "id": "Meningkatkan Kinerja OCSP Dengan Menggabungkan Respons." },
  { "en": "Apa Itu Certificate Pinning?", "id": "Mengaitkan Host Dengan Otoritas Sertifikat Yang Diharapkan." },
  { "en": "Apa Itu Wildcard Certificate?", "id": "Sertifikat Kunci Publik Untuk Beberapa Sub-domain." },
  { "en": "Apa Itu Subject Alternative Name (SAN) Certificate?", "id": "Sertifikat Untuk Mengamankan Beberapa Nama Host." },
  { "en": "Apa Itu Extended Validation (EV) Certificate?", "id": "Sertifikat SSL Dengan Proses Validasi Paling Ketat." },
  { "en": "Apa Itu Domain Validation (DV) Certificate?", "id": "Sertifikat SSL Dengan Validasi Paling Dasar." },
  { "en": "Apa Itu Organization Validation (OV) Certificate?", "id": "Sertifikat SSL Dengan Validasi Tingkat Organisasi." },
  { "en": "Apa Itu Pretty Good Privacy (PGP)?", "id": "Program Enkripsi Untuk Keamanan Email." },
  { "en": "Apa Itu GNU Privacy Guard (GPG)?", "id": "Implementasi Open-Source Dari Standar OpenPGP." },
  { "en": "Apa Itu Secure/Multipurpose Internet Mail Extensions (S/MIME)?", "id": "Standar Untuk Enkripsi Dan Tanda Tangan Email." },
  { "en": "Apa Itu DomainKeys Identified Mail (DKIM)?", "id": "Metode Otentikasi Email Menggunakan Tanda Tangan Digital." },
  { "en": "Apa Itu Sender Policy Framework (SPF)?", "id": "Sistem Validasi Email Untuk Mencegah Pemalsuan." },
  { "en": "Apa Itu Domain-based Message Authentication, Reporting and Conformance (DMARC)?", "id": "Kebijakan Otentikasi Email Yang Menggunakan SPF/DKIM." },
  { "en": "Apa Itu Open Relay?", "id": "Server SMTP Yang Mengizinkan Siapapun Mengirim Email." },
  { "en": "Mengapa Open Relay Berbahaya?", "id": "Karena Dapat Disalahgunakan Untuk Mengirim Spam." },
  { "en": "Apa Itu Secure Real-time Transport Protocol (SRTP)?", "id": "Profil RTP Yang Memberikan Enkripsi Dan Otentikasi." },
  { "en": "Apa Itu Session Initiation Protocol (SIP)?", "id": "Protokol Sinyal Untuk Komunikasi Multimedia." },
  { "en": "Apa Itu Voice over Internet Protocol (VoIP)?", "id": "Teknologi Komunikasi Suara Melalui Jaringan IP." },
  { "en": "Apa Itu E.164?", "id": "Standar ITU Untuk Rencana Penomoran Telepon Internasional." },
  { "en": "Apa Itu Private Branch Exchange (PBX)?", "id": "Sistem Telepon Pribadi Dalam Sebuah Perusahaan." },
  { "en": "Apa Itu Session Border Controller (SBC)?", "id": "Perangkat Untuk Mengontrol Sinyal Dan Media SIP." },
  { "en": "Apa Itu Denial of Telephony Service (DoTS)?", "id": "Serangan Yang Menargetkan Ketersediaan Layanan Telepon." },
  { "en": "Apa Itu Split-Horizon DNS?", "id": "Menyediakan Informasi DNS Berbeda Berdasarkan Lokasi Klien." },
  { "en": "Apa Itu Typosquatting (URL Hijacking)?", "id": "Mendaftarkan Nama Domain Salah Eja." },
  { "en": "Apa Itu Homograph Attack?", "id": "Menggunakan Karakter Mirip Untuk Memalsukan Nama Domain." },
  { "en": "Apa Itu HTTP Strict Transport Security (HSTS)?", "id": "Mekanisme Kebijakan Keamanan Web." },
  { "en": "Apa Itu Content Security Policy (CSP)?", "id": "Standar Keamanan Komputer Untuk Mencegah Serangan XSS." },
  { "en": "Apa Itu Subresource Integrity (SRI)?", "id": "Memverifikasi File Yang Diambil Dari Sumber Eksternal." },
  { "en": "Apa Itu Same-Origin Policy (SOP)?", "id": "Konsep Keamanan Penting Untuk Bahasa Skrip Web." },
  { "en": "Apa Itu Cross-Origin Resource Sharing (CORS)?", "id": "Mekanisme Yang Mengizinkan Sumber Daya Dari Domain Lain." },
  { "en": "Apa Itu Cross-Site Request Forgery (CSRF)?", "id": "Serangan Yang Memaksa Pengguna Menjalankan Aksi." },
  { "en": "Apa Itu Anti-CSRF Token?", "id": "Mekanisme Pertahanan Terhadap Serangan CSRF." },
  { "en": "Apa Itu Information Leakage?", "id": "Pengungkapan Informasi Sensitif Yang Tidak Disengaja." },
  { "en": "Apa Itu Directory Listing?", "id": "Konfigurasi Server Web Yang Menampilkan Isi Direktori." },
  { "en": "Apa Itu Error Handling?", "id": "Proses Menanggapi Kesalahan Dalam Sebuah Program." },
  { "en": "Mengapa Penanganan Error yang Buruk Berisiko?", "id": "Dapat Mengungkapkan Informasi Internal Yang Sensitif." },
  { "en": "Apa Itu Canary Value?", "id": "Nilai Dikenal Untuk Mendeteksi Buffer Overflow." },
  { "en": "Apa Itu Data Execution Prevention (DEP)?", "id": "Fitur Keamanan Mencegah Eksekusi Kode Dari Memori." },
  { "en": "Apa Itu Address Space Layout Randomization (ASLR)?", "id": "Mengacak Lokasi Memori Untuk Mencegah Eksploitasi." },
  { "en": "Apa Itu Structured Exception Handling (SEH)?", "id": "Mekanisme Penanganan Pengecualian Dalam Windows." },
  { "en": "Apa Itu Access Control Entry (ACE)?", "id": "Entri Dalam Access Control List (ACL)." },
  { "en": "Apa Itu Discretionary Access Control List (DACL)?", "id": "Bagian Dari Objek Keamanan Windows." },
  { "en": "Apa Itu System Access Control List (SACL)?", "id": "Mengontrol Pencatatan Audit Akses Objek." },
  { "en": "Apa Itu Security Identifier (SID)?", "id": "Nilai Unik Untuk Mengidentifikasi Akun Keamanan." },
  { "en": "Apa Itu Globally Unique Identifier (GUID)?", "id": "Nomor Referensi Unik Dalam Komputasi." },
  { "en": "Apa Itu User Account Control (UAC)?", "id": "Fitur Keamanan Dalam Sistem Operasi Windows." },
  { "en": "Apa Itu SELinux (Security-Enhanced Linux)?", "id": "Modul Keamanan Kernel Linux." },
  { "en": "Apa Itu AppArmor?", "id": "Modul Keamanan Kernel Linux Lainnya." },
  { "en": "Apa Itu chroot jail?", "id": "Mengubah Direktori Root Proses." },
  { "en": "Apa Itu Linux Capabilities?", "id": "Membagi Hak Istimewa Root Menjadi Unit Berbeda." },
  { "en": "Apa Itu Internet Group Management Protocol (IGMP)?", "id": "Protokol Komunikasi Untuk Mengelola Keanggotaan Multicast." },
  { "en": "Apa Itu IGMP Snooping?", "id": "Proses Mendengarkan Lalu Lintas IGMP Di Switch." },
  { "en": "Apa Itu Protocol Independent Multicast (PIM)?", "id": "Rangkaian Protokol Routing Multicast." },
  { "en": "Apa Itu PIM Dense Mode?", "id": "Secara Aktif Mendorong Lalu Lintas Ke Seluruh Jaringan." },
  { "en": "Apa Itu PIM Sparse Mode?", "id": "Hanya Meneruskan Lalu Lintas Saat Diminta." },
  { "en": "Apa Itu Rendezvous Point (RP) dalam PIM?", "id": "Router Yang Bertindak Sebagai Titik Temu." },
  { "en": "Apa Itu Multicast Source Discovery Protocol (MSDP)?", "id": "Menghubungkan Beberapa Domain PIM Sparse Mode." },
  { "en": "Apa Itu Multiprotocol Label Switching (MPLS)?", "id": "Teknik Routing Untuk Mempercepat Aliran Lalu Lintas." },
  { "en": "Apa Itu Label Switched Path (LSP)?", "id": "Jalur Melalui Jaringan MPLS." },
  { "en": "Apa Itu Label Edge Router (LER)?", "id": "Router Di Tepi Jaringan MPLS." },
  { "en": "Apa Itu Label Switching Router (LSR)?", "id": "Router Di Inti Jaringan MPLS." },
  { "en": "Apa Itu Forwarding Equivalence Class (FEC)?", "id": "Kelompok Paket Yang Diteruskan Dengan Cara Sama." },
  { "en": "Apa Itu Generalized MPLS (GMPLS)?", "id": "Perluasan MPLS Untuk Mengelola Berbagai Tipe Jaringan." },
  { "en": "Apa Itu Circuit Switching?", "id": "Metode Komunikasi Dengan Jalur Khusus." },
  { "en": "Apa Itu Packet Switching?", "id": "Metode Komunikasi Yang Memecah Data Menjadi Paket." },
  { "en": "Apa Itu Asynchronous Transfer Mode (ATM)?", "id": "Teknologi Jaringan Berbasis Sel Ukuran Tetap." },
  { "en": "Apa Itu Frame Relay?", "id": "Teknologi WAN Lapisan 2 Yang Lebih Lama." },
  { "en": "Apa Itu Permanent Virtual Circuit (PVC)?", "id": "Koneksi Virtual Yang Selalu Aktif." },
  { "en": "Apa Itu Switched Virtual Circuit (SVC)?", "id": "Koneksi Virtual Yang Dibuat Sesuai Permintaan." },
  { "en": "Apa Itu Data-Link Connection Identifier (DLCI)?", "id": "Pengenal Sirkuit Virtual Dalam Frame Relay." },
  { "en": "Apa Itu Synchronous Optical Networking (SONET)?", "id": "Standar Komunikasi Untuk Jaringan Serat Optik." },
  { "en": "Apa Itu Synchronous Digital Hierarchy (SDH)?", "id": "Versi Internasional Dari SONET." },
  { "en": "Apa Itu Dense Wavelength-Division Multiplexing (DWDM)?", "id": "Teknologi Untuk Meningkatkan Kapasitas Serat Optik." },
  { "en": "Apa Itu Demarcation Point?", "id": "Titik Dimana Jaringan Penyedia Berakhir." },
  { "en": "Apa Itu Smart Jack?", "id": "Titik Demarkasi Jaringan Dengan Kemampuan Diagnostik." },
  { "en":'Apa Itu T1 Line?', "id": "Sirkuit Digital Dengan Kecepatan 1.544 Mbps." },
  { "en":'Apa Itu E1 Line?', "id": "Sirkuit Digital Eropa Dengan Kecepatan 2.048 Mbps." },
  { "en": "Apa Itu Channel Service Unit/Data Service Unit (CSU/DSU)?", "id": "Perangkat Yang Menghubungkan Jaringan Lokal Ke WAN." },
  { "en": "Apa Itu Dial-up Modem?", "id": "Perangkat Untuk Mengakses Internet Melalui Jaringan Telepon." },
  { "en": "Apa Itu Integrated Services Digital Network (ISDN)?", "id": "Standar Komunikasi Jaringan Telepon Digital." },
  { "en": "Apa Itu Basic Rate Interface (BRI)?", "id": "Jenis Layanan ISDN Dengan Dua Saluran B." },
  { "en": "Apa Itu Primary Rate Interface (PRI)?", "id": "Jenis Layanan ISDN Dengan Kapasitas Lebih Besar." },
  { "en": "Apa Itu Digital Subscriber Line (DSL)?", "id": "Teknologi Internet Berkecepatan Tinggi Melalui Jalur Telepon." },
  { "en": "Apa Itu Asymmetric Digital Subscriber Line (ADSL)?", "id": "Jenis DSL Dengan Kecepatan Unduh Lebih Tinggi." },
  { "en": "Apa Itu Symmetric Digital Subscriber Line (SDSL)?", "id": "Jenis DSL Dengan Kecepatan Unduh Unggah Sama." },
  { "en": "Apa Itu Satellite Communication?", "id": "Komunikasi Menggunakan Satelit Buatan Di Luar Angkasa." },
  { "en": "Apa Tantangan Utama Komunikasi Satelit?", "id": "Latensi Tinggi Karena Jarak Yang Sangat Jauh." },
  { "en": "Apa Itu Worldwide Interoperability for Microwave Access (WiMAX)?", "id": "Standar Komunikasi Nirkabel Jarak Jauh." },
  { "en": "Apa Itu Long-Term Evolution (LTE)?", "id": "Standar Untuk Komunikasi Nirkabel Berkecepatan Tinggi." },
  { "en": "Apa Itu Metropolitan Area Network (MAN)?", "id": "Jaringan Komputer Yang Mencakup Area Kota." },
  { "en": "Apa Itu Campus Area Network (CAN)?", "id": "Jaringan Yang Menghubungkan Beberapa LAN Di Area Terbatas." },
  { "en": "Apa Itu Personal Area Network (PAN)?", "id": "Jaringan Komputer Untuk Komunikasi Antar Perangkat Pribadi." },
  { "en": "Apa Itu Wireless Personal Area Network (WPAN)?", "id": "Jaringan Area Pribadi Yang Menggunakan Teknologi Nirkabel." },
  { "en": "Apa Itu Independent Computing Architecture (ICA)?", "id": "Protokol Proprietary Citrix Untuk Server Aplikasi." },
  { "en": "Apa Itu Port Address Translation (PAT)?", "id": "Bentuk Network Address Translation Dinamis Menggunakan Port." },
  { "en": "Apa Perbedaan Antara NAT Dan PAT?", "id": "PAT Menggunakan Port, Memetakan Banyak Ke Satu." },
  { "en": "Apa Itu Bastion Host?", "id": "Sistem Yang Dikeraskan Khusus Di Jaringan Publik." },
  { "en": "Apa Itu Screened Host Firewall?", "id": "Firewall Yang Menggabungkan Packet-Filtering Router Dan Bastion." },
  { "en": "Apa Itu Dual-homed Gateway?", "id": "Gateway Dengan Dua Antarmuka Jaringan." },
  { "en": "Apa Itu Information Security Continuous Monitoring (ISCM)?", "id": "Proses Pemantauan Keamanan Secara Berkelanjutan." },
  { "en": "Apa Itu Right-To-Audit Clause?", "id": "Klausul Kontrak Yang Memberikan Hak Untuk Audit." },
  { "en": "Apa Itu Supply Chain Risk Management?", "id": "Mengelola Risiko Dalam Rantai Pasokan Organisasi." },
  { "en": "Apa Itu Third-Party Risk Management?", "id": "Mengelola Risiko Yang Ditimbulkan Oleh Pihak Ketiga." },
  { "en": "Apa Itu Service Organization Control (SOC) 2 Report?", "id": "Laporan Audit Tentang Kontrol Keamanan Internal." },
  { "en": "Apa Itu Memorandum of Understanding (MOU)?", "id": "Dokumen Yang Menjelaskan Kesepakatan Antara Dua Pihak." },
  { "en": "Apa Itu Interconnection Security Agreement (ISA)?", "id": "Perjanjian Untuk Menghubungkan Dua Sistem Teknologi Informasi." },
  { "en": "Apa Itu Business Partnership Agreement (BPA)?", "id": "Perjanjian Hukum Antara Mitra Bisnis." },
  { "en": "Apa Itu Personally Identifiable Information (PII) Masking?", "id": "Menyembunyikan Data PII Untuk Melindungi Privasi." },
  { "en": "Apa Itu Faraday Bag?", "id": "Tas Yang Memblokir Sinyal Elektromagnetik." },
  { "en": "Untuk Apa Faraday Bag Digunakan Dalam Forensik?", "id": "Mengisolasi Perangkat Seluler Dari Jaringan." },
  { "en": "Apa Itu Write Blocker?", "id": "Alat Yang Mencegah Penulisan Ke Drive Bukti." },
  { "en": "Mengapa Write Blocker Penting Dalam Forensik?", "id": "Untuk Menjaga Integritas Bukti Digital Asli." },
  { "en": "Apa Itu Imaging (Forensic Copy)?", "id": "Membuat Salinan Bit-for-Bit Dari Media Penyimpanan." },
  { "en": "Apa Itu Slack Space?", "id": "Ruang Tidak Terpakai Dalam Cluster File." },
  { "en": "Apa Itu Unallocated Space?", "id": "Ruang Di Drive Yang Tidak Dialokasikan." },
  { "en": "Apa Itu File Carving?", "id": "Proses Memulihkan File Dari Unallocated Space." },
  { "en": "Apa Itu Steganalysis?", "id": "Ilmu Mendeteksi Pesan Tersembunyi Dalam Steganografi." },
  { "en": "Apa Itu Disk Degausser?", "id": "Perangkat Yang Menghapus Data Menggunakan Medan Magnet." },
  { "en": "Apa Itu Residual Risk?", "id": "Risiko Yang Tersisa Setelah Kontrol Diterapkan." },
  { "en": "Apa Itu Inherent Risk?", "id": "Risiko Sebelum Adanya Kontrol Keamanan." },
  { "en": "Apa Itu Risk Appetite?", "id": "Tingkat Risiko Yang Bersedia Diterima Organisasi." },
  { "en": "Apa Itu Risk Avoidance?", "id": "Strategi Menghindari Aktivitas Yang Menimbulkan Risiko." },
  { "en": "Apa Itu Risk Transference?", "id": "Strategi Memindahkan Risiko Ke Pihak Ketiga." },
  { "en": "Apa Itu Risk Mitigation?", "id": "Strategi Mengurangi Dampak Atau Kemungkinan Risiko." },
  { "en": "Apa Itu Risk Acceptance?", "id": "Strategi Menerima Risiko Tanpa Tindakan Lanjut." },
  { "en": "Apa Itu Quantitative Risk Analysis?", "id": "Analisis Risiko Menggunakan Nilai Moneter." },
  { "en": "Apa Itu Qualitative Risk Analysis?", "id": "Analisis Risiko Berdasarkan Peringkat Subjektif." },
  { "en": "Apa Itu Single Loss Expectancy (SLE)?", "id": "Kerugian Finansial Dari Satu Peristiwa." },
  { "en": "Apa Itu Annualized Rate of Occurrence (ARO)?", "id": "Perkiraan Frekuensi Terjadinya Ancaman Per Tahun." },
  { "en": "Apa Itu Annualized Loss Expectancy (ALE)?", "id": "Total Kerugian Yang Diharapkan Dalam Setahun." },
  { "en": "Apa Rumus Annualized Loss Expectancy (ALE)?", "id": "SLE Dikali ARO (SLE x ARO)." },
  { "en": "Apa Itu Return on Security Investment (ROSI)?", "id": "Ukuran Kinerja Untuk Mengevaluasi Efisiensi Investasi." },
  { "en": "Apa Itu Logic Bomb?", "id": "Kode Jahat Yang Aktif Saat Kondisi Tertentu." },
  { "en": "Apa Itu Time Bomb?", "id": "Jenis Logic Bomb Yang Dipicu Waktu." },
  { "en": "Apa Itu Watering Hole Attack?", "id": "Menyerang Situs Web Yang Sering Dikunjungi Target." },
  { "en": "Apa Itu Black Hat Hacker?", "id": "Peretas Dengan Niat Jahat Atau Ilegal." },
  { "en": "Apa Itu White Hat Hacker?", "id": "Peretas Etis Yang Bekerja Untuk Melindungi Sistem." },
  { "en": "Apa Itu Gray Hat Hacker?", "id": "Peretas Yang Beroperasi Antara Hitam Dan Putih." },
  { "en": "Apa Itu Script Kiddie?", "id": "Peretas Amatir Yang Menggunakan Alat Buatan Orang." },
  { "en": "Apa Itu Blue Team?", "id": "Tim Pertahanan Dalam Latihan Keamanan Siber." },
  { "en": "Apa Itu Red Team?", "id": "Tim Penyerang Dalam Latihan Keamanan Siber." },
  { "en": "Apa Itu Purple Team?", "id": "Tim Yang Mengintegrasikan Taktik Merah Dan Biru." },
  { "en": "Apa Itu White Team?", "id": "Tim Netral Yang Mengawasi Latihan Keamanan." },
  { "en": "Apa Itu Active Reconnaissance?", "id": "Pengintaian Yang Berinteraksi Langsung Dengan Target." },
  { "en": "Apa Itu Passive Reconnaissance?", "id": "Pengintaian Yang Mengumpulkan Informasi Secara Tidak Langsung." },
  { "en": "Apa Itu Banner Grabbing?", "id": "Teknik Mengumpulkan Informasi Tentang Layanan Jaringan." },
  { "en": "Apa Itu Threat Map?", "id": "Visualisasi Real-time Serangan Siber Global." },
  { "en": "Apa Itu Isolation Mode Dalam Keamanan Browser?", "id": "Menjalankan Konten Web Di Lingkungan Terisolasi." },
  { "en": "Apa Itu DNS over HTTPS (DoH)?", "id": "Mengenkripsi Kueri DNS Melalui Protokol HTTPS." },
  { "en": "Apa Itu DNS over TLS (DoT)?", "id": "Mengenkripsi Kueri DNS Melalui Protokol TLS." },
  { "en": "Apa Itu Server Name Indication (SNI)?", "id": "Ekstensi TLS Yang Memungkinkan Hosting Beberapa Sertifikat." },
  { "en": "Apa Itu Certificate Transparency?", "id": "Sistem Untuk Mencatat Dan Memantau Sertifikat SSL." },
  { "en": "Apa Itu Internet Corporation for Assigned Names and Numbers (ICANN)?", "id": "Organisasi Yang Mengelola Nama Domain Global." },
  { "en": "Apa Itu Regional Internet Registry (RIR)?", "id": "Organisasi Yang Mengelola Alokasi Alamat IP." },
  { "en": "Apa Itu American Registry for Internet Numbers (ARIN)?", "id": "RIR Untuk Amerika Utara." },
  { "en": "Apa Itu RIPE Network Coordination Centre (RIPE NCC)?", "id": "RIR Untuk Eropa, Timur Tengah, Asia Tengah." },
  { "en": "Apa Itu Asia-Pacific Network Information Centre (APNIC)?", "id": "RIR Untuk Wilayah Asia Pasifik." },
  { "en": "Apa Itu Internet Assigned Numbers Authority (IANA)?", "id": "Bertanggung Jawab Atas Alokasi IP Global." },
  { "en": "Apa Itu RFC 1918?", "id": "Dokumen Yang Mendefinisikan Ruang Alamat IP Pribadi." },
  { "en": "Apa Itu Bastion Host?", "id": "Komputer Yang Dikeraskan Dan Terekspos Secara Aman." },
  { "en": "Apa Itu Security Onion?", "id": "Distribusi Linux Untuk Pemantauan Keamanan Jaringan." },
  { "en": "Apa Itu Kali Linux?", "id": "Distribusi Linux Untuk Uji Penetrasi." },
  { "en": "Apa Itu Parrot Security OS?", "id": "Distribusi Linux Lain Untuk Keamanan Dan Forensik." },
  { "en": "Apa Itu Volatility Framework?", "id": "Kerangka Kerja Untuk Analisis Forensik Memori." },
  { "en": "Apa Itu The Sleuth Kit (TSK)?", "id": "Pustaka Dan Alat Untuk Investigasi Forensik Disk." },
  { "en": "Apa Itu Autopsy?", "id": "Antarmuka Grafis Untuk The Sleuth Kit." },
  { "en": "Apa Itu EnCase?", "id": "Perangkat Lunak Forensik Digital Komersial." },
  { "en": "Apa Itu FTK (Forensic Toolkit)?", "id": "Perangkat Lunak Investigasi Forensik Komputer Lainnya." },
  { "en": "Apa Itu WinHex?", "id": "Editor Heksadesimal Universal Dan Editor Disk." },
  { "en": "Apa Itu GDB (GNU Debugger)?", "id": "Debugger Standar Untuk Sistem Operasi Mirip Unix." },
  { "en": "Apa Itu Immunity Debugger?", "id": "Debugger Yang Kuat Untuk Analisis Malware." },
  { "en": "Apa Itu IDA Pro?", "id": "Disassembler Dan Debugger Interaktif." },
  { "en": "Apa Itu Ghidra?", "id": "Kerangka Rekayasa Balik Perangkat Lunak NSA." },
  { "en": "Apa Itu Radare2?", "id": "Kerangka Rekayasa Balik Lengkap." },
  { "en": "Apa Itu Advanced Encryption Standard (AES)?", "id": "Standar Enkripsi Simetris Yang Digunakan Secara Luas." },
  { "en": "Apa Itu Rivest-Shamir-Adleman (RSA)?", "id": "Algoritma Kriptografi Kunci Publik Yang Populer." },
  { "en": "Apa Fungsi Dari Secure Hash Algorithm (SHA)?", "id": "Menghasilkan Nilai Hash Kriptografi Yang Aman." },
  { "en": "Apa Itu SHA-256?", "id": "Varian SHA Yang Menghasilkan Hash 256-bit." },
  { "en": "Apa Itu Diffie-Hellman Key Exchange?", "id": "Metode Untuk Bertukar Kunci Kriptografi Secara Aman." },
  { "en": "Apa Itu Cipher Block Chaining (CBC)?", "id": "Mode Operasi Enkripsi Blok." },
  { "en": "Apa Itu Galois/Counter Mode (GCM)?", "id": "Mode Operasi Enkripsi Terotentikasi." },
  { "en": "Apa Itu X.509?", "id": "Standar Format Untuk Sertifikat Kunci Publik." },
  { "en": "Apa Peran Registration Authority (RA) Dalam PKI?", "id": "Memverifikasi Identitas Entitas Yang Meminta Sertifikat." },
  { "en": "Apa Itu Validation Authority (VA)?", "id": "Memberikan Layanan Validasi Sertifikat Kepada Pengguna." },
  { "en": "Apa Itu Mantrap Dalam Keamanan Fisik?", "id": "Sistem Pintu Ganda Untuk Mengontrol Akses." },
  { "en": "Apa Fungsi Bollard Dalam Keamanan Fisik?", "id": "Penghalang Untuk Mencegah Akses Kendaraan." },
  { "en": "Apa Itu Proximity Card?", "id": "Kartu Akses Nirkontak Untuk Sistem Kontrol Akses." },
  { "en": "Apa Itu Heating, Ventilation, and Air Conditioning (HVAC)?", "id": "Sistem Kontrol Suhu Dan Kelembaban Lingkungan." },
  { "en": "Mengapa Kontrol HVAC Penting Untuk Pusat Data?", "id": "Menjaga Suhu Optimal Untuk Peralatan Elektronik." },
  { "en": "Apa Itu Halon Fire Suppression System?", "id": "Sistem Pemadam Api Berbasis Gas Kimia." },
  { "en": "Apa Itu Digital Rights Management (DRM)?", "id": "Teknologi Untuk Mengontrol Penggunaan Konten Digital." },
  { "en": "Apa Itu Vulnerability Disclosure Program (VDP)?", "id": "Program Untuk Menerima Laporan Kerentanan." },
  { "en": "Apa Itu Bug Bounty Program?", "id": "Menawarkan Hadiah Untuk Penemuan Kerentanan." },
  { "en": "Apa Itu Responsible Disclosure?", "id": "Praktik Mengungkapkan Kerentanan Secara Etis." },
  { "en": "Apa Itu JSON Web Token (JWT)?", "id": "Standar Terbuka Untuk Membuat Token Akses." },
  { "en": "Apa Fungsi Dari Atribut Cookie HttpOnly?", "id": "Mencegah Akses Cookie Melalui Skrip Sisi Klien." },
  { "en": "Apa Fungsi Dari Atribut Cookie Secure?", "id": "Memastikan Cookie Dikirim Hanya Melalui HTTPS." },
  { "en": "Apa Itu Wi-Fi Protected Access 3 (WPA3)?", "id": "Generasi Terbaru Protokol Keamanan Wi-Fi." },
  { "en": "Apa Peningkatan Utama Pada WPA3?", "id": "Keamanan Yang Lebih Kuat Terhadap Serangan Offline." },
  { "en": "Apa Itu Simultaneous Authentication of Equals (SAE)?", "id": "Metode Pertukaran Kunci Aman Dalam WPA3." },
  { "en": "Apa Itu Captive Portal?", "id": "Halaman Web Akses Jaringan Wi-Fi Publik." },
  { "en": "Apa Itu EAP-FAST (Flexible Authentication via Secure Tunneling)?", "id": "Protokol EAP Yang Dikembangkan Oleh Cisco." },
  { "en": "Apa Itu Radio Frequency (RF) Jamming?", "id": "Sengaja Mengganggu Sinyal Komunikasi Nirkabel." },
  { "en": "Apa Itu Secure Boot?", "id": "Fitur Keamanan Untuk Memastikan Bootloader Terpercaya." },
  { "en": "Apa Itu Unified Extensible Firmware Interface (UEFI)?", "id": "Spesifikasi Perangkat Lunak Antara Firmware Dan OS." },
  { "en": "Apa Itu Hardware Trojan?", "id": "Modifikasi Jahat Pada Sirkuit Perangkat Keras." },
  { "en": "Apa Itu Modbus?", "id": "Protokol Komunikasi Untuk Sistem Kontrol Industri." },
  { "en": "Apa Itu Distributed Network Protocol 3 (DNP3)?", "id": "Protokol Komunikasi Untuk Otomasi Sistem Tenaga." },
  { "en": "Apa Itu Safety Instrumented System (SIS)?", "id": "Sistem Otomatis Untuk Menjaga Proses Tetap Aman." },
  { "en": "Apa Itu Level 0 Dari Purdue Model?", "id": "Proses Fisik (Sensor, Aktuator)." },
  { "en": "Apa Itu Level 1 Dari Purdue Model?", "id": "Kontrol Dasar (PLC, RTU)." },
  { "en": "Apa Itu Level 2 Dari Purdue Model?", "id": "Kontrol Pengawasan (HMI, SCADA)." },
  { "en": "Apa Itu Level 3 Dari Purdue Model?", "id": "Operasi Manufaktur (MES)." },
  { "en": "Apa Itu IPv6 Transition Mechanism?", "id": "Teknologi Untuk Memfasilitasi Adopsi IPv6." },
  { "en": "Apa Itu 6to4 Tunneling?", "id": "Mekanisme Transisi IPv6 Melalui Jaringan IPv4." },
  { "en": "Apa Itu Teredo Tunneling?", "id": "Mekanisme Transisi IPv6 Yang Bekerja Dibelakang NAT." },
  { "en": "Apa Itu Intra-Site Automatic Tunnel Addressing Protocol (ISATAP)?", "id": "Mekanisme Transisi IPv6 Lainnya Untuk Jaringan Intranet." },
  { "en": "Apa Itu Port Knocking?", "id": "Metode Membuka Port Dengan Urutan Koneksi Tertentu." },
  { "en": "Apa Itu Single Packet Authorization (SPA)?", "id": "Metode Otentikasi Jaringan Dengan Satu Paket." },
  { "en": "Apa Itu Finite State Machine?", "id": "Model Matematika Komputasi Abstrak." },
  { "en": "Apa Itu Type I Hypervisor?", "id": "Hypervisor Yang Berjalan Langsung Di Perangkat Keras." },
  { "en": "Apa Itu Type II Hypervisor?", "id": "Hypervisor Yang Berjalan Di Atas Sistem Operasi." },
  { "en": "Apa Contoh Type I Hypervisor?", "id": "VMware ESXi, Microsoft Hyper-V." },
  { "en": "Apa Contoh Type II Hypervisor?", "id": "VMware Workstation, Oracle VirtualBox." },
  { "en": "Apa Itu Virtual Machine (VM) Escape?", "id": "Eksploitasi Yang Keluar Dari Mesin Virtual." },
  { "en": "Apa Itu Container Orchestration?", "id": "Otomatisasi Penerapan, Penskalaan, Dan Manajemen Container." },
  { "en": "Apa Itu Server Message Block (SMB)?", "id": "Protokol Jaringan Untuk Berbagi File Dan Printer." },
  { "en": "Apa Itu Network File System (NFS)?", "id": "Protokol Sistem File Terdistribusi." },
  { "en": "Apa Itu Common Internet File System (CIFS)?", "id": "Dialek SMB Yang Lebih Lama." },
  { "en": "Apa Itu iSCSI (Internet Small Computer System Interface)?", "id": "Standar Jaringan Penyimpanan Berbasis IP." },
  { "en": "Apa Itu Fibre Channel (FC)?", "id": "Teknologi Jaringan Berkecepatan Tinggi Untuk SAN." },
  { "en": "Apa Itu Fibre Channel over Ethernet (FCoE)?", "id": "Protokol Untuk Merutekan Lalu Lintas FC." },
  { "en": "Apa Itu Zoning Dalam Storage Area Network?", "id": "Membagi Jaringan SAN Menjadi Grup Logis." },
  { "en": "Apa Itu LUN (Logical Unit Number) Masking?", "id": "Mengontrol Akses Host Ke Unit Penyimpanan Logis." },
  { "en": "Apa Itu Thin Provisioning?", "id": "Mengalokasikan Ruang Penyimpanan Sesuai Kebutuhan." },
  { "en": "Apa Itu Thick Provisioning?", "id": "Mengalokasikan Semua Ruang Penyimpanan Di Muka." },
  { "en": "Apa Itu Deduplication?", "id": "Teknik Menghilangkan Salinan Data Yang Berulang." },
  { "en": "Apa Itu Compression?", "id": "Proses Mengurangi Ukuran Data." },
  { "en": "Apa Itu Object Storage?", "id": "Arsitektur Penyimpanan Data Sebagai Objek." },
  { "en": "Apa Itu Block Storage?", "id": "Penyimpanan Data Dalam Blok Berukuran Tetap." },
  { "en": "Apa Itu File Storage?", "id": "Penyimpanan Data Dalam Hirarki File Dan Folder." },
  { "en": "Apa Itu Cloud Native Storage?", "id": "Penyimpanan Yang Dirancang Untuk Aplikasi Cloud Native." },
  { "en": "Apa Itu Stateful Application?", "id": "Aplikasi Yang Mengingat Data Dari Sesi Sebelumnya." },
  { "en": "Apa Itu Stateless Application?", "id": "Aplikasi Yang Tidak Menyimpan Data Sesi." },
  { "en": "Apa Itu Chaos Engineering?", "id": "Eksperimen Pada Sistem Untuk Membangun Kepercayaan." },
  { "en": "Apa Itu Canary Deployment?", "id": "Merilis Perubahan Ke Sebagian Kecil Pengguna." },
  { "en": "Apa Itu Blue-Green Deployment?", "id": "Strategi Rilis Dengan Dua Lingkungan Produksi." },
  { "en": "Apa Itu A/B Testing?", "id": "Membandingkan Dua Versi Untuk Menentukan Kinerja." },
  { "en": "Apa Itu Feature Flag?", "id": "Teknik Mengaktifkan Atau Menonaktifkan Fitur." },
  { "en": "Apa Itu Continuous Monitoring?", "id": "Proses Pemantauan Berkelanjutan Terhadap Sistem." },
  { "en": "Apa Itu Observability?", "id": "Kemampuan Memahami Keadaan Internal Sistem." },
  { "en": "Apa Tiga Pilar Observability?", "id": "Log, Metrik, Dan Traces." },
  { "en": "Apa Itu Distributed Tracing?", "id": "Melacak Permintaan Saat Melewati Beberapa Layanan." },
  { "en": "Apa Itu Service Level Indicator (SLI)?", "id": "Ukuran Kuantitatif Kinerja Layanan." },
  { "en": "Apa Itu Service Level Objective (SLO)?", "id": "Target Untuk Service Level Indicator." },
  { "en": "Apa Itu Error Budget?", "id": "Tingkat Ketidakandalan Yang Dapat Ditoleransi." },
  { "en": "Apa Itu Site Reliability Engineering (SRE)?", "id": "Disiplin Yang Menerapkan Aspek Rekayasa Perangkat Lunak." },
  { "en": "Apa Itu Blameless Postmortem?", "id": "Analisis Insiden Yang Fokus Pada Perbaikan Proses." },
  { "en": "Apa Itu Generational Fuzzing?", "id": "Fuzzer Yang Membangun Input Berdasarkan Model." },
  { "en": "Apa Itu Mutational Fuzzing?", "id": "Fuzzer Yang Mengubah Input Sampel Yang Ada." },
  { "en": "Apa Itu Symbolic Execution?", "id": "Analisis Program Untuk Menentukan Input Penyebab." },
  { "en": "Apa Itu Concolic Testing?", "id": "Pendekatan Pengujian Hibrida (Concrete + Symbolic)." },
  { "en": "Apa Itu Side-Channel Leakage?", "id": "Bocoran Informasi Melalui Saluran Samping." },
  { "en": "Apa Itu Rowhammer Attack?", "id": "Serangan Yang Menginduksi Bit Flip Di Memori." },
  { "en": "Apa Itu Meltdown Attack?", "id": "Kerentanan Yang Memungkinkan Proses Membaca Semua Memori." },
  { "en": "Apa Itu Spectre Attack?", "id": "Kerentanan Yang Menipu Program Membocorkan Rahasia." },
  { "en": "Apa Itu Transient Execution Attack?", "id": "Kategori Serangan Yang Termasuk Meltdown Dan Spectre." },
  { "en": "Apa Itu Control-Flow Integrity (CFI)?", "id": "Teknik Mitigasi Eksploitasi Perangkat Lunak." },
  { "en": "Apa Itu Code-Pointer Integrity (CPI)?", "id": "Bentuk Kuat Dari Control-Flow Integrity." },
  { "en": "Apa Itu Return-Oriented Programming (ROP)?", "id": "Teknik Eksploitasi Yang Menggunakan Rantai Gadget." },
  { "en": "Apa Itu Jump-Oriented Programming (JOP)?", "id": "Varian Dari Return-Oriented Programming." },
  { "en": "Apa Itu Gadget Dalam Return-Oriented Programming?", "id": "Potongan Kode Yang Diakhiri Dengan Instruksi Kembali." },
  { "en": "Apa Itu Blind ROP (Return-Oriented Programming)?", "id": "Eksploitasi ROP Tanpa Mengetahui Biner Target." },
  { "en": "Apa Itu Data-Oriented Programming (DOP)?", "id": "Teknik Eksploitasi Yang Memanipulasi Data Non-Kontrol." },
  { "en": "Apa Itu Trusted Platform Module (TPM) Attestation?", "id": "Proses Memverifikasi Integritas Platform." },
  { "en": "Apa Itu Platform Configuration Registers (PCR)?", "id": "Register Di TPM Untuk Menyimpan Pengukuran Boot." },
  { "en": "Apa Itu Measured Boot?", "id": "Proses Mengukur Dan Mencatat Setiap Komponen Boot." },
  { "en": "Apa Itu Intel Software Guard Extensions (SGX)?", "id": "Ekstensi Arsitektur Intel Untuk Membuat Enclave Aman." },
  { "en": "Apa Itu Memory Encryption?", "id": "Mengenkripsi Konten RAM Sistem." },
  { "en": "Apa Itu Information Flow Control?", "id": "Mencegah Informasi Mengalir Melanggar Kebijakan Keamanan." },
  { "en": "Apa Itu Bell-LaPadula Model?", "id": "Model Keamanan Yang Berfokus Pada Kerahasiaan (Confidentiality)." },
  { "en": "Apa Itu Biba Integrity Model?", "id": "Model Keamanan Yang Berfokus Pada Integritas (Integrity)." },
  { "en": "Apa Prinsip 'No Read Up' Dari Bell-LaPadula?", "id": "Subjek Tidak Dapat Membaca Objek Level Tinggi." },
  { "en": "Apa Prinsip 'No Write Down' Dari Bell-LaPadula?", "id": "Subjek Tidak Dapat Menulis Ke Objek Level Rendah." },
  { "en": "Apa Prinsip 'No Read Down' Dari Biba?", "id": "Subjek Tidak Dapat Membaca Objek Level Rendah." },
  { "en": "Apa Prinsip 'No Write Up' Dari Biba?", "id": "Subjek Tidak Dapat Menulis Ke Objek Level Tinggi." },
  { "en": "Apa Itu Clark-Wilson Integrity Model?", "id": "Model Integritas Untuk Lingkungan Komersial." },
  { "en": "Apa Itu Chinese Wall Model (Brewer and Nash)?", "id": "Model Untuk Mencegah Konflik Kepentingan." },
  { "en": "Apa Itu Covert Timing Channel?", "id": "Saluran Tersembunyi Yang Membocorkan Informasi Lewat Waktu." },
  { "en": "Apa Itu Covert Storage Channel?", "id": "Saluran Tersembunyi Menggunakan Modifikasi Media Penyimpanan." },
  { "en": "Apa Itu Out-of-Band Authentication?", "id": "Menggunakan Saluran Komunikasi Terpisah Untuk Otentikasi." },
  { "en": "Apa Itu Push Notification Authentication?", "id": "Metode Otentikasi Mengirimkan Notifikasi Ke Perangkat." },
  { "en": "Apa Itu FIDO (Fast Identity Online) Alliance?", "id": "Aliansi Industri Untuk Standar Otentikasi Terbuka." },
  { "en": "Apa Itu FIDO2?", "id": "Proyek Terbaru Dari Aliansi FIDO." },
  { "en": "Apa Itu WebAuthn (Web Authentication)?", "id": "Komponen API Web Dari Proyek FIDO2." },
  { "en": "Apa Itu Client to Authenticator Protocol (CTAP)?", "id": "Protokol Komunikasi FIDO2 Untuk Otentikator Eksternal." },
  { "en": "Apa Itu Passwordless Authentication?", "id": "Otentikasi Tanpa Bergantung Pada Pengetahuan Kata Sandi." },
  { "en": "Apa Itu Password Aging?", "id": "Kebijakan Yang Mengharuskan Penggantian Kata Sandi Berkala." },
  { "en": "Apa Itu Password History?", "id": "Mencegah Penggunaan Kembali Kata Sandi Lama." },
  { "en": "Apa Itu Password Complexity?", "id": "Persyaratan Agar Kata Sandi Sulit Ditebak." },
  { "en": "Apa Itu Account Lockout Policy?", "id": "Mengunci Akun Setelah Beberapa Kali Gagal Login." },
  { "en": "Apa Itu Time-based Access Control?", "id": "Membatasi Akses Pengguna Berdasarkan Waktu." },
  { "en": "Apa Itu Location-based Access Control?", "id": "Membatasi Akses Pengguna Berdasarkan Lokasi Fisik." },
  { "en": "Apa Itu Extranet?", "id": "Intranet Yang Dapat Diakses Oleh Pihak Luar." },
  { "en": "Apa Itu Intranet?", "id": "Jaringan Pribadi Di Dalam Sebuah Organisasi." },
  { "en": "Apa Itu Network Access Control (NAC)?", "id": "Pendekatan Keamanan Jaringan Yang Membatasi Akses." },
  { "en": "Bagaimana Network Access Control (NAC) Bekerja?", "id": "Memeriksa Kepatuhan Perangkat Sebelum Memberi Akses." },
  { "en": "Apa Itu Agent-based NAC?", "id": "NAC Yang Memerlukan Perangkat Lunak Di Klien." },
  { "en": "Apa Itu Agentless NAC?", "id": "NAC Yang Tidak Memerlukan Perangkat Lunak Klien." },
  { "en": "Apa Itu Posture Assessment?", "id": "Proses Pengecekan Status Keamanan Perangkat." },
  { "en": "Apa Itu Remediation Network?", "id": "Jaringan Terisolasi Untuk Perangkat Yang Tidak Patuh." },
  { "en": "Apa Itu Continuous Delivery?", "id": "Praktik Merilis Perangkat Lunak Secara Cepat." },
  { "en": "Apa Itu Immutable Infrastructure?", "id": "Infrastruktur Yang Tidak Diubah Setelah Diterapkan." },
  { "en": "Apa Itu Phoenix Server?", "id": "Server Yang Dibangun Ulang Secara Teratur." },
  { "en": "Apa Itu Golden Image?", "id": "Template Terstandar Untuk Server Atau Desktop." },
  { "en": "Apa Itu BlueKeep?", "id": "Kerentanan Kritis Dalam Remote Desktop Protocol." },
  { "en": "Apa Itu WannaCry?", "id": "Serangan Ransomware Global Yang Terkenal." },
  { "en": "Apa Itu NotPetya?", "id": "Serangan Siber Menyamar Sebagai Ransomware." },
  { "en": "Apa Itu Stuxnet?", "id": "Worm Komputer Yang Menargetkan Sistem Kontrol Industri." },
  { "en": "Apa Itu Flame?", "id": "Malware Spionase Siber Modular Yang Kompleks." },
  { "en": "Apa Itu Duqu?", "id": "Malware Yang Diyakini Terkait Dengan Stuxnet." },
  { "en": "Apa Itu Zero-day Broker?", "id": "Entitas Yang Membeli Dan Menjual Kerentanan." },
  { "en": "Apa Itu Exploit Kit?", "id": "Toolkit Perangkat Lunak Untuk Mengeksploitasi Kerentanan Browser." },
  { "en": "Apa Itu Angler Exploit Kit?", "id": "Salah Satu Exploit Kit Yang Paling Aktif." },
  { "en": "Apa Itu Blackhole Exploit Kit?", "id": "Exploit Kit Yang Terkenal Di Masa Lalu." },
  { "en": "Apa Itu Crimeware?", "id": "Kelas Malware Yang Dirancang Untuk Kejahatan Finansial." },
  { "en": "Apa Itu Zeus (Zbot)?", "id": "Trojan Horse Malware Yang Mencuri Informasi Perbankan." },
  { "en": "Apa Itu SpyEye?", "id": "Trojan Perbankan Yang Mirip Dengan Zeus." },
  { "en": "Apa Itu Emotet?", "id": "Trojan Perbankan Canggih Dan Pengirim Spam." },
  { "en": "Apa Itu TrickBot?", "id": "Trojan Modular Yang Digunakan Untuk Berbagai Tujuan." },
  { "en": "Apa Itu Ryuk?", "id": "Jenis Ransomware Yang Sering Menargetkan Perusahaan." },
  { "en": "Apa Itu Sodinokibi (REvil)?", "id": "Ransomware as a Service (RaaS) Terkemuka." },
  { "en": "Apa Itu Ransomware as a Service (RaaS)?", "id": "Model Bisnis Dimana Operator Menyewakan Ransomware." },
  { "en": "Apa Itu Initial Access Broker (IAB)?", "id": "Aktor Yang Menjual Akses Jaringan Terkompromi." },
  { "en": "Apa Itu Living Off The Land (LOTL)?", "id": "Menggunakan Alat Sah Untuk Tujuan Jahat." },
  { "en": "Apa Itu PowerShell Empire?", "id": "Kerangka Kerja Pasca-Eksploitasi Berbasis PowerShell." },
  { "en": "Apa Itu Cobalt Strike?", "id": "Alat Simulasi Serangan Yang Sering Disalahgunakan." },
  { "en": "Apa Itu Beacon Dalam Cobalt Strike?", "id": "Payload Yang Digunakan Untuk Komunikasi C2." },
  { "en": "Apa Itu Malleable C2?", "id": "Fitur Cobalt Strike Untuk Menyesuaikan Pola C2." },
  { "en": "Apa Itu Domain Fronting?", "id": "Teknik Menyembunyikan Tujuan Lalu Lintas Jaringan." },
  { "en": "Apa Itu Process Hollowing?", "id": "Teknik Injeksi Kode Dengan Membuat Proses Kosong." },
  { "en": "Apa Itu Process Doppelgänging?", "id": "Teknik Injeksi Fileless Menggunakan Transaksi NTFS." },
  { "en": "Apa Itu Diamond Model of Intrusion Analysis?", "id": "Model Untuk Menganalisis Peristiwa Intrusi Siber." },
  { "en": "Apa Empat Fitur Inti Diamond Model?", "id": "Musuh, Kemampuan, Infrastruktur, Dan Korban." },
  { "en": "Apa Itu Trust Boundary?", "id": "Garis Batas Dimana Tingkat Kepercayaan Berubah." },
  { "en": "Apa Itu Attack Tree?", "id": "Diagram Konseptual Yang Menunjukkan Cara Menyerang." },
  { "en": "Apa Itu Fault Tree Analysis?", "id": "Analisis Deduktif Kegagalan Dari Atas Ke Bawah." },
  { "en": "Apa Itu Failure Mode and Effects Analysis (FMEA)?", "id": "Pendekatan Langkah-demi-Langkah Untuk Mengidentifikasi Kegagalan." },
  { "en": "Apa Itu Principle of Open Design?", "id": "Keamanan Sistem Tidak Boleh Bergantung Pada Kerahasiaan." },
  { "en": "Apa Itu Principle of Economy of Mechanism?", "id": "Menjaga Desain Sistem Tetap Sederhana." },
  { "en": "Apa Itu Principle of Complete Mediation?", "id": "Setiap Akses Ke Objek Harus Diperiksa." },
  { "en": "Apa Itu Principle of Fail-Safe Defaults?", "id": "Akses Ditolak Secara Default." },
  { "en": "Apa Itu Principle of Psychological Acceptability?", "id": "Mekanisme Keamanan Harus Mudah Digunakan." },
  { "en": "Apa Itu System Call?", "id": "Cara Program Meminta Layanan Dari Kernel." },
  { "en": "Apa Itu Kernel Mode?", "id": "Mode Eksekusi Istimewa Untuk Kernel." },
  { "en": "Apa Itu User Mode?", "id": "Mode Eksekusi Terbatas Untuk Aplikasi." },
  { "en": "Apa Itu Context Switch?", "id": "Menyimpan Keadaan Proses Untuk Dijalankan Proses Lain." },
  { "en": "Apa Itu Time-of-Check to Time-of-Use (TOCTOU) Bug?", "id": "Celah Keamanan Karena Perubahan Status." },
  { "en": "Apa Itu Deadlock?", "id": "Situasi Dimana Dua Proses Saling Menunggu." },
  { "en": "Apa Itu Thread?", "id": "Unit Eksekusi Terkecil Dalam Sebuah Proses." },
  { "en": "Apa Itu Multithreading?", "id": "Menjalankan Beberapa Thread Dalam Satu Proses." },
  { "en": "Apa Itu Hypervisor?", "id": "Perangkat Lunak Yang Membuat Dan Menjalankan Mesin Virtual." },
  { "en": "Apa Itu Bare-Metal Hypervisor?", "id": "Hypervisor Tipe 1 Yang Berjalan Langsung Di Hardware." },
  { "en": "Apa Itu Hosted Hypervisor?", "id": "Hypervisor Tipe 2 Yang Berjalan Di Atas OS." },
  { "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Tingkat Rendah Yang Mengontrol Hardware." },
  { "en": "Apa Itu Basic Input/Output System (BIOS)?", "id": "Firmware Yang Digunakan Untuk Booting Komputer." },
  { "en": "Apa Itu Master Boot Record (MBR)?", "id": "Sektor Boot Khusus Di Awal Drive." },
  { "en": "Apa Itu GUID Partition Table (GPT)?", "id": "Standar Layout Partisi Yang Lebih Modern." },
  { "en": "Apa Itu Evil Maid Attack?", "id": "Serangan Fisik Pada Perangkat Yang Ditinggalkan." },
  { "en": "Apa Itu Cold Boot Attack?", "id": "Mengekstrak Kunci Enkripsi Dari RAM Dingin." },
  { "en": "Apa Itu Pre-boot Execution Environment (PXE)?", "id": "Lingkungan Untuk Booting Komputer Dari Jaringan." },
  { "en": "Apa Risiko Keamanan Dari PXE Boot?", "id": "Dapat Digunakan Untuk Menginstal Sistem Operasi Jahat." },
  { "en": "Apa Itu Direct Memory Access (DMA) Attack?", "id": "Serangan Yang Memanfaatkan Port DMA Untuk Membaca Memori." },
  { "en": "Apa Itu Thunderbolt?", "id": "Antarmuka Perangkat Keras Yang Mendukung DMA." },
  { "en": "Apa Itu Input/Output Memory Management Unit (IOMMU)?", "id": "Memetakan Alamat Virtual DMA Ke Alamat Fisik." },
  { "en": "Bagaimana IOMMU Meningkatkan Keamanan?", "id": "Mencegah Perangkat DMA Mengakses Memori Yang Tidak Sah." },
  { "en": "Apa Itu System Management Mode (SMM)?", "id": "Mode Eksekusi CPU Paling Istimewa Di x86." },
  { "en": "Apa Risiko Keamanan Dari System Management Mode?", "id": "Dapat Disalahgunakan Untuk Rootkit Yang Sulit Dideteksi." },
  { "en": "Apa Itu BIOS Rootkit?", "id": "Rootkit Yang Menginfeksi Firmware BIOS Atau UEFI." },
  { "en": "Apa Itu Option ROM?", "id": "Firmware Yang Disimpan Di Kartu Ekspansi." },
  { "en": "Apa Itu Peripheral Component Interconnect Express (PCIe)?", "id": "Standar Bus Ekspansi Komputer Berkecepatan Tinggi." },
  { "en": "Apa Itu Address Resolution Protocol (ARP) Flux?", "id": "Masalah Dimana Alamat MAC Berubah-ubah." },
  { "en": "Apa Itu Gratuitous ARP?", "id": "Pesan ARP Yang Dikirim Tanpa Diminta." },
  { "en": "Apa Fungsi Gratuitous ARP Dalam Jaringan?", "id": "Memperbarui Cache ARP Atau Mendeteksi Duplikasi IP." },
  { "en": "Apa Itu Reverse Address Resolution Protocol (RARP)?", "id": "Memetakan Alamat MAC Ke Alamat IP." },
  { "en": "Apa Itu Bootstrap Protocol (BOOTP)?", "id": "Protokol Jaringan Pendahulu DHCP." },
  { "en": "Apa Itu Neighbor Discovery Protocol (NDP)?", "id": "Protokol Di IPv6 Yang Menggantikan ARP." },
  { "en": "Apa Itu Router Advertisement (RA)?", "id": "Pesan NDP Yang Mengumumkan Kehadiran Router." },
  { "en": "Apa Itu Router Solicitation (RS)?", "id": "Pesan NDP Untuk Meminta Router Advertisement." },
  { "en": "Apa Itu Secure Neighbor Discovery (SEND)?", "id": "Ekstensi Keamanan Untuk Protokol Neighbor Discovery." },
  { "en": "Apa Itu Stateless Address Autoconfiguration (SLAAC)?", "id": "Metode Host IPv6 Mengkonfigurasi Alamatnya Sendiri." },
  { "en": "Apa Itu Modified EUI-64?", "id": "Metode Membuat Alamat IPv6 Dari Alamat MAC." },
  { "en": "Apa Itu Privacy Extensions for SLAAC?", "id": "Menghasilkan Alamat IPv6 Acak Untuk Privasi." },
  { "en": "Apa Itu DHCPv6 (Dynamic Host Configuration Protocol for IPv6)?", "id": "Protokol Konfigurasi Host Untuk Jaringan IPv6." },
  { "en": "Apa Itu Unique Local Address (ULA)?", "id": "Alamat Unicast Lokal Unik Di IPv6." },
  { "en": "Apa Itu Link-Local Address?", "id": "Alamat Jaringan Yang Valid Hanya Untuk Komunikasi." },
  { "en": "Apa Itu Global Unicast Address (GUA)?", "id": "Alamat IPv6 Unik Global Yang Dapat Dirutekan." },
  { "en": "Apa Itu Multicast Listener Discovery (MLD)?", "id": "Versi IPv6 Dari IGMP." },
  { "en": "Apa Itu Mobile IP?", "id": "Standar Komunikasi Untuk Pengguna Perangkat Seluler." },
  { "en": "Apa Itu Home Agent Dalam Mobile IP?", "id": "Router Di Jaringan Rumah Yang Meneruskan Paket." },
  { "en": "Apa Itu Foreign Agent Dalam Mobile IP?", "id": "Router Di Jaringan Tamu Yang Membantu Host." },
  { "en": "Apa Itu Care-of Address (CoA)?", "id": "Alamat IP Sementara Saat Jauh Dari Rumah." },
  { "en": "Apa Itu TRILL (Transparent Interconnection of Lots of Links)?", "id": "Protokol Untuk Menggantikan Spanning Tree Protocol." },
  { "en": "Apa Itu Shortest Path Bridging (SPB)?", "id": "Alternatif Lain Untuk Spanning Tree Protocol." },
  { "en": "Apa Itu Data Center Bridging (DCB)?", "id": "Peningkatan Ethernet Untuk Jaringan Pusat Data." },
  { "en": "Apa Itu Priority-based Flow Control (PFC)?", "id": "Mekanisme Kontrol Aliran Tanpa Kehilangan Di Ethernet." },
  { "en": "Apa Itu Enhanced Transmission Selection (ETS)?", "id": "Menyediakan Manajemen Bandwidth Untuk Kelas Lalu Lintas." },
  { "en": "Apa Itu Quantized Congestion Notification (QCN)?", "id": "Mekanisme Manajemen Kemacetan Untuk Jaringan Data Center." },
  { "en": "Apa Itu Type-Length-Value (TLV)?", "id": "Skema Pengkodean Yang Digunakan Dalam Protokol Komunikasi." },
  { "en": "Apa Itu Link Layer Discovery Protocol (LLDP)?", "id": "Protokol Penemuan Lapisan Link Yang Netral." },
  { "en": "Apa Itu Cisco Discovery Protocol (CDP)?", "id": "Protokol Penemuan Perangkat Lapisan 2 Milik Cisco." },
  { "en": "Apa Itu Forward Secrecy?", "id": "Fitur Yang Melindungi Sesi Lampau Dari Kompromi." },
  { "en": "Apa Itu Offline Cracking Attack?", "id": "Serangan Pemecahan Kata Sandi Secara Offline." },
  { "en": "Apa Itu Online Cracking Attack?", "id": "Serangan Pemecahan Kata Sandi Terhadap Sistem Langsung." },
  { "en": "Apa Itu Pass-the-Ticket Attack?", "id": "Serangan Yang Mencuri Dan Menggunakan Tiket Kerberos." },
  { "en": "Apa Itu Silver Ticket Attack?", "id": "Serangan Yang Memalsukan Tiket Layanan Kerberos." },
  { "en": "Apa Itu Kerberoasting?", "id": "Serangan Untuk Mengekstrak Hash Kata Sandi Akun." },
  { "en": "Apa Itu AS-REP Roasting?", "id": "Mengekstrak Hash Dari Akun Tanpa Preautentikasi." },
  { "en": "Apa Itu Protected Users Security Group?", "id": "Grup Di Active Directory Untuk Akun Sensitif." },
  { "en": "Apa Itu Credential Guard?", "id": "Fitur Keamanan Windows Untuk Mengisolasi Rahasia." },
  { "en": "Apa Itu Remote Credential Guard?", "id": "Melindungi Kredensial Selama Sesi Desktop Jarak Jauh." },
  { "en": "Apa Itu Device Guard?", "id": "Fitur Keamanan Windows Yang Mengunci Perangkat." },
  { "en": "Apa Itu AppLocker?", "id": "Fitur Windows Untuk Mengontrol Eksekusi Aplikasi." },
  { "en": "Apa Itu Software Restriction Policies (SRP)?", "id": "Pendahulu AppLocker Untuk Mengontrol Eksekusi Program." },
  { "en": "Apa Itu Enhanced Mitigation Experience Toolkit (EMET)?", "id": "Utilitas Keamanan Yang Mencegah Eksploitasi." },
  { "en": "Apa Itu Windows Defender Exploit Guard?", "id": "Rangkaian Fitur Pencegahan Intrusi Host." },
  { "en": "Apa Itu Attack Surface Reduction (ASR)?", "id": "Fitur Untuk Mencegah Tindakan Yang Sering Disalahgunakan." },
  { "en": "Apa Itu Controlled Folder Access?", "id": "Melindungi Folder Tertentu Dari Perubahan Tidak Sah." },
  { "en": "Apa Itu Network Protection?", "id": "Memblokir Koneksi Keluar Ke Domain Berbahaya." },
  { "en": "Apa Itu Advanced Threat Protection (ATP)?", "id": "Solusi Keamanan Terpadu Untuk Ancaman Tingkat Lanjut." },
  { "en": "Apa Itu Microsoft Defender for Endpoint?", "id": "Platform Keamanan Endpoint Dari Microsoft." },
  { "en": "Apa Itu Playbook Dalam Keamanan Siber?", "id": "Serangkaian Langkah Untuk Merespons Insiden Tertentu." },
  { "en": "Apa Itu Runbook?", "id": "Prosedur Terperinci Untuk Melakukan Tugas Rutin." },
  { "en": "Apa Itu Automation?", "id": "Penggunaan Teknologi Untuk Melakukan Tugas Otomatis." },
  { "en": "Apa Itu Orchestration?", "id": "Mengkoordinasikan Tugas Otomatis Di Berbagai Sistem." },
  { "en": "Apa Perbedaan Antara Otomatisasi Dan Orkestrasi?", "id": "Orkestrasi Adalah Otomatisasi Yang Dikoordinasikan." },
  { "en": "Apa Itu Enterprise Architecture Framework?", "id": "Kerangka Kerja Untuk Mendefinisikan Arsitektur Perusahaan." },
  { "en": "Apa Itu The Open Group Architecture Framework (TOGAF)?", "id": "Kerangka Kerja Arsitektur Perusahaan Yang Populer." },
  { "en": "Apa Itu Zachman Framework?", "id": "Ontologi Arsitektur Perusahaan." },
  { "en": "Apa Itu Sherwood Applied Business Security Architecture (SABSA)?", "id": "Kerangka Kerja Arsitektur Keamanan Berbasis Bisnis." },
  { "en": "Apa Itu Threat Agent?", "id": "Aktor Atau Entitas Yang Dapat Menyebabkan Kerugian." },
  { "en": "Apa Itu Threat Event?", "id": "Peristiwa Dimana Ancaman Berhasil Terjadi." },
  { "en": "Apa Itu Likelihood?", "id": "Probabilitas Terjadinya Suatu Peristiwa Ancaman." },
  { "en": "Apa Itu Impact?", "id": "Besarnya Kerugian Akibat Peristiwa Ancaman." },
  { "en": "Apa Itu Control?", "id": "Tindakan Pencegahan Atau Penanggulangan Risiko." },
  { "en": "Apa Itu Preventive Control?", "id": "Kontrol Yang Dirancang Untuk Mencegah Insiden." },
  { "en": "Apa Itu Detective Control?", "id": "Kontrol Yang Dirancang Untuk Mendeteksi Insiden." },
  { "en": "Apa Itu Corrective Control?", "id": "Kontrol Yang Dirancang Untuk Memperbaiki Kerusakan." },
  { "en": "Apa Itu Deterrent Control?", "id": "Kontrol Yang Dirancang Untuk Mencegah Penyerang." },
  { "en": "Apa Itu Compensating Control?", "id": "Kontrol Alternatif Yang Digunakan Saat Utama Gagal." },
  { "en": "Apa Itu Administrative Control?", "id": "Kontrol Berbasis Kebijakan, Prosedur, Dan Standar." },
  { "en": "Apa Itu Technical Control (Logical Control)?", "id": "Kontrol Yang Diterapkan Melalui Perangkat Keras/Lunak." },
  { "en": "Apa Itu Physical Control?", "id": "Kontrol Untuk Melindungi Lingkungan Fisik." },
  { "en": "Apa Itu Due Diligence?", "id": "Tindakan Investigasi Yang Wajar Sebelum Komitmen." },
  { "en": "Apa Itu Due Care?", "id": "Tindakan Yang Akan Dilakukan Orang Bijaksana." },
  { "en": "Apa Itu Need-to-Know Principle?", "id": "Akses Dibatasi Hanya Untuk Informasi Yang Diperlukan." },
  { "en": "Apa Itu Time-of-Day Restriction?", "id": "Membatasi Akses Berdasarkan Waktu." },
  { "en": "Apa Itu Segregation of Duties?", "id": "Memisahkan Tugas Kritis Antara Beberapa Orang." },
  { "en": "Apa Itu Collusion?", "id": "Kerja Sama Rahasia Untuk Tujuan Ilegal." },
  { "en": "Bagaimana Segregation of Duties Mencegah Collusion?", "id": "Membutuhkan Lebih Banyak Orang Untuk Bekerja Sama." },
  { "en": "Apa Itu Split Knowledge?", "id": "Memisahkan Pengetahuan Kunci Di Antara Beberapa Orang." },
  { "en": "Apa Itu Dual Control?", "id": "Membutuhkan Dua Orang Untuk Menyelesaikan Tugas Kritis." },
  { "en": "Apa Itu M of N Control?", "id": "Membutuhkan M Dari N Orang Untuk Otorisasi." },
  { "en": "Apa Itu Emanation Security (EMSEC)?", "id": "Melindungi Dari Bocoran Sinyal Elektronik." },
  { "en": "Apa Hubungan TEMPEST Dengan Emanation Security?", "id": "TEMPEST Adalah Standar Untuk Melawan Ancaman EMSEC." },
  { "en": "Apa Itu Zone of Control?", "id": "Area Dimana Personel Mengontrol Akses." },
  { "en": "Apa Itu Piggybacking?", "id": "Mendapatkan Akses Tidak Sah Dengan Mengikuti Seseorang." },
  { "en": "Apa Itu Access Control Vestibule?", "id": "Nama Lain Untuk Mantrap Atau Airlock." },
  { "en": "Apa Itu Cipher Lock?", "id": "Kunci Yang Menggunakan Tombol Angka." },
  { "en": "Apa Itu Biometric False Acceptance Rate (FAR)?", "id": "Tingkat Kesalahan Menerima Pengguna Yang Salah." },
  { "en": "Apa Itu Biometric False Rejection Rate (FRR)?", "id": "Tingkat Kesalahan Menolak Pengguna Yang Sah." },
  { "en": "Apa Itu Crossover Error Rate (CER)?", "id": "Titik Dimana FAR Sama Dengan FRR." },
  { "en": "Semakin Rendah Crossover Error Rate (CER), Semakin?", "id": "Akurat Sistem Biometrik Tersebut." },
  { "en": "Apa Itu Biometric Enrollment?", "id": "Proses Mendaftarkan Karakteristik Biometrik Pengguna." },
  { "en": "Apa Itu Biometric Throughput?", "id": "Kecepatan Pemrosesan Pengguna Oleh Sistem Biometrik." },
  { "en": "Apa Itu Smoke Detector Photoelectric?", "id": "Mendeteksi Asap Menggunakan Sinar Cahaya." },
  { "en": "Apa Itu Smoke Detector Ionization?", "id": "Mendeteksi Asap Menggunakan Ruang Terionisasi." },
  { "en": "Apa Itu Fire Suppression Class A?", "id": "Untuk Bahan Mudah Terbakar Biasa." },
  { "en": "Apa Itu Fire Suppression Class B?", "id": "Untuk Cairan Yang Mudah Terbakar." },
  { "en": "Apa Itu Fire Suppression Class C?", "id": "Untuk Kebakaran Peralatan Listrik." },
  { "en": "Apa Itu Fire Suppression Class D?", "id": "Untuk Logam Yang Mudah Terbakar." },
  { "en": "Apa Itu Pre-Action Sprinkler System?", "id": "Membutuhkan Dua Pemicu Sebelum Melepaskan Air." },
  { "en": "Apa Itu uninterruptible Power Supply (UPS)?", "id": "Menyediakan Daya Darurat Jangka Pendek." },
  { "en": "Apa Itu Power Sag?", "id": "Penurunan Tegangan Jangka Pendek." },
  { "en": "Apa Itu Power Spike?", "id": "Kenaikan Tegangan Jangka Sangat Pendek." },
  { "en": "Apa Itu Power Surge?", "id": "Kenaikan Tegangan Jangka Panjang." },
  { "en": "Apa Itu Brownout?", "id": "Penurunan Tegangan Jangka Panjang." },
  { "en": "Apa Itu Blackout?", "id": "Kehilangan Daya Listrik Total." },
  { "en": "Apa Itu Electromagnetic Interference (EMI)?", "id": "Gangguan Elektromagnetik Yang Merusak Sinyal." },
  { "en": "Apa Itu Radio Frequency Interference (RFI)?", "id": "Bentuk EMI Dalam Spektrum Frekuensi Radio." },
  { "en": "Apa Itu Faraday Cage?", "id": "Selungkup Untuk Memblokir Medan Elektromagnetik." },
  { "en": "Apa Itu Federal Information Security Management Act (FISMA)?", "id": "Hukum Keamanan Informasi Federal Amerika Serikat." },
  { "en": "Apa Itu Children's Online Privacy Protection Act (COPPA)?", "id": "Melindungi Privasi Anak-anak Secara Online." },
  { "en": "Apa Itu Open Source Security Testing Methodology Manual (OSSTMM)?", "id": "Metodologi Pengujian Keamanan Sumber Terbuka." },
  { "en": "Apa Itu Trivial File Transfer Protocol (TFTP)?", "id": "Protokol Transfer File Yang Sangat Sederhana." },
  { "en": "Apa Port Yang Digunakan Trivial File Transfer Protocol?", "id": "Port UDP 69." },
  { "en": "Apa Kelemahan Keamanan Trivial File Transfer Protocol?", "id": "Tidak Ada Otentikasi Atau Enkripsi." },
  { "en": "Apa Itu Kerckhoffs's Principle?", "id": "Sistem Kripto Harus Aman Meski Semua Diketahui." },
  { "en": "Apa Itu Security Through Obscurity?", "id": "Mengandalkan Kerahasiaan Desain Untuk Keamanan." },
  { "en": "Apakah Security Through Obscurity Dianggap Praktik Baik?", "id": "Tidak, Itu Bukan Praktik Keamanan Yang Kuat." },
  { "en": "Apa Itu Confusion Dalam Kriptografi?", "id": "Membuat Hubungan Antara Kunci Dan Ciphertext Kompleks." },
  { "en": "Apa Itu Diffusion Dalam Kriptografi?", "id": "Menyebarkan Pengaruh Satu Bit Plaintext." },
  { "en": "Apa Itu Avalanche Effect?", "id": "Perubahan Kecil Input Menghasilkan Output Berbeda." },
  { "en": "Apa Itu Stream Cipher?", "id": "Mengenkripsi Data Satu Bit Atau Byte Sekaligus." },
  { "en": "Apa Itu Block Cipher?", "id": "Mengenkripsi Data Dalam Blok Ukuran Tetap." },
  { "en": "Apa Itu Initialization Vector (IV)?", "id": "Input Acak Untuk Memulai Proses Enkripsi." },
  { "en": "Apa Itu Nonce (Number Used Once)?", "id": "Angka Acak Yang Digunakan Hanya Sekali." },
  { "en": "Apa Itu Replay Attack?", "id": "Mencegat Dan Mengirim Ulang Transmisi Data Valid." },
  { "en": "Bagaimana Nonce Mencegah Replay Attack?", "id": "Membuat Setiap Pesan Unik Dan Tidak Dapat Diulang." },
  { "en": "Apa Itu Cryptographic Salt?", "id": "Data Acak Sebagai Input Tambahan Untuk Hash." },
  { "en": "Apa Fungsi Salt Dalam Hashing Kata Sandi?", "id": "Mencegah Serangan Tabel Pelangi (Rainbow Table)." },
  { "en": "Apa Itu Message Authentication Code (MAC)?", "id": "Tag Kriptografi Untuk Memverifikasi Integritas Pesan." },
  { "en": "Apa Itu Hash-based Message Authentication Code (HMAC)?", "id": "Konstruksi MAC Spesifik Yang Menggunakan Fungsi Hash." },
  { "en": "Apa Itu Digital Signature Algorithm (DSA)?", "id": "Standar Federal AS Untuk Tanda Tangan Digital." },
  { "en": "Apa Itu Elliptic Curve Digital Signature Algorithm (ECDSA)?", "id": "Varian DSA Yang Menggunakan Kriptografi Kurva Eliptik." },
  { "en": "Apa Itu Quantum Computing?", "id": "Komputasi Yang Memanfaatkan Fenomena Mekanika Kuantum." },
  { "en": "Apa Ancaman Quantum Computing Terhadap Kriptografi?", "id": "Dapat Memecahkan Algoritma Kunci Publik Saat Ini." },
  { "en": "Apa Itu Shor's Algorithm?", "id": "Algoritma Kuantum Untuk Memfaktorkan Bilangan Bulat." },
  { "en": "Apa Itu Grover's Algorithm?", "id": "Algoritma Kuantum Untuk Mencari Database Tidak Terstruktur." },
  { "en": "Apa Itu Lattice-based Cryptography?", "id": "Pendekatan Kriptografi Tahan Kuantum." },
  { "en": "Apa Itu Code-based Cryptography?", "id": "Pendekatan Kriptografi Kunci Publik Berbasis Kode." },
  { "en": "Apa Itu Hash-based Cryptography?", "id": "Kriptografi Yang Mengandalkan Keamanan Fungsi Hash." },
  { "en": "Apa Itu Secret Sharing?", "id": "Membagi Rahasia Di Antara Beberapa Peserta." },
  { "en": "Apa Itu Shamir's Secret Sharing?", "id": "Skema Pembagian Rahasia Berbasis Polinomial." },
  { "en": "Apa Itu Visual Cryptography?", "id": "Teknik Kriptografi Yang Mendekripsi Secara Visual." },
  { "en": "Apa Itu Zero-Knowledge Proof?", "id": "Membuktikan Suatu Pernyataan Benar Tanpa Mengungkapkannya." },
  { "en": "Apa Itu Secure Multi-Party Computation (SMPC)?", "id": "Memungkinkan Pihak Berbeda Berkomputasi Bersama." },
  { "en": "Apa Itu Enterprise Information Security Architecture (EISA)?", "id": "Arsitektur Untuk Mendefinisikan Keadaan Keamanan." },
  { "en": "Apa Itu Capability Maturity Model (CMM)?", "id": "Model Untuk Mengukur Kematangan Proses Pengembangan." },
  { "en": "Apa Itu Business Impact Analysis (BIA)?", "id": "Proses Menganalisis Dampak Gangguan Terhadap Bisnis." },
  { "en": "Apa Itu Recovery Time Objective (RTO)?", "id": "Waktu Maksimal Untuk Memulihkan Proses Bisnis." },
  { "en": "Apa Itu Recovery Point Objective (RPO)?", "id": "Jumlah Maksimal Data Yang Bisa Hilang." },
  { "en": "Mana Yang Biasanya Lebih Pendek: RTO Atau RPO?", "id": "Tidak Ada Aturan Pasti, Tergantung Kebutuhan." },
  { "en": "Apa Itu Maximum Tolerable Downtime (MTD)?", "id": "Total Waktu Maksimal Sistem Boleh Mati." },
  { "en": "Apa Itu Work Recovery Time (WRT)?", "id": "Waktu Untuk Memulihkan Data Dan Melanjutkan Proses." },
  { "en": "Bagaimana Hubungan RTO, WRT, dan MTD?", "id": "RTO Ditambah WRT Harus Kurang Dari MTD." },
  { "en": "Apa Itu Full Backup?", "id": "Menyalin Semua Data Yang Dipilih." },
  { "en": "Apa Itu Differential Backup?", "id": "Menyalin File Yang Berubah Sejak Full Backup." },
  { "en": "Apa Itu Incremental Backup?", "id": "Menyalin File Yang Berubah Sejak Backup Terakhir." },
  { "en": "Untuk Restore, Mana Yang Paling Cepat?", "id": "Differential Backup Memerlukan Dua Set Data." },
  { "en": "Apa Itu Snapshot?", "id": "Tampilan Sistem File Pada Waktu Tertentu." },
  { "en": "Apa Itu Electronic Vaulting?", "id": "Transfer Data Backup Ke Lokasi Off-site." },
  { "en": "Apa Itu Remote Journaling?", "id": "Mengirimkan Jurnal Transaksi Ke Lokasi Jarak Jauh." },
  { "en": "Apa Itu Disk Shadowing?", "id": "Duplikasi Data Secara Real-time Ke Disk Terpisah." },
  { "en": "Apa Itu Tautology Attack?", "id": "Serangan Injeksi SQL Menggunakan Kondisi Selalu Benar." },
  { "en": "Apa Itu Inference Attack?", "id": "Menyimpulkan Informasi Sensitif Dari Data Yang Tidak Sensitif." },
  { "en": "Apa Itu Database Aggregation Attack?", "id": "Menggabungkan Informasi Tingkat Rendah Untuk Mendapatkan Informasi Sensitif." },
  { "en": "Apa Itu Polyinstantiation?", "id": "Membuat Beberapa Versi Data Pada Level Keamanan Berbeda." },
  { "en": "Bagaimana Polyinstantiation Mencegah Inference Attack?", "id": "Dengan Membuat Data Yang Kurang Sensitif." },
  { "en": "Apa Itu Referential Integrity?", "id": "Memastikan Hubungan Antar Tabel Tetap Konsisten." },
  { "en": "Apa Itu Entity Integrity?", "id": "Memastikan Setiap Baris Dalam Tabel Adalah Unik." },
  { "en": "Apa Itu Database Normalization?", "id": "Proses Mengorganisir Kolom Dan Tabel Database." },
  { "en": "Apa Itu Data Warehouse?", "id": "Sistem Yang Digunakan Untuk Pelaporan Dan Analisis Data." },
  { "en": "Apa Itu Data Mining?", "id": "Proses Menemukan Pola Dalam Kumpulan Data Besar." },
  { "en": "Apa Itu Data Custodian?", "id": "Bertanggung Jawab Atas Implementasi Teknis Keamanan Data." },
  { "en": "Apa Itu Data Steward?", "id": "Bertanggung Jawab Atas Tata Kelola Dan Kualitas Data." },
  { "en": "Apa Itu Data Controller?", "id": "Menentukan Tujuan Dan Cara Data Pribadi Diproses." },
  { "en": "Apa Itu Data Processor?", "id": "Memproses Data Pribadi Atas Nama Controller." },
  { "en": "Apa Itu Software-Defined Storage (SDS)?", "id": "Penyimpanan Yang Dikelola Oleh Perangkat Lunak." },
  { "en": "Apa Itu Hyper-converged Infrastructure (HCI)?", "id": "Menggabungkan Komputasi, Jaringan, Dan Penyimpanan." },
  { "en": "Apa Itu Agile Methodology?", "id": "Pendekatan Pengembangan Perangkat Lunak Secara Iteratif." },
  { "en": "Apa Itu Scrum?", "id": "Kerangka Kerja Agile Untuk Mengelola Pengembangan Produk." },
  { "en": "Apa Itu Kanban?", "id": "Metode Agile Untuk Memvisualisasikan Alur Kerja." },
  { "en": "Apa Itu Secure Software Development Lifecycle (SSDLC)?", "id": "Mengintegrasikan Keamanan Ke Dalam Siklus Hidup Pengembangan." },
  { "en": "Apa Itu Microsoft Security Development Lifecycle (SDL)?", "id": "Contoh Implementasi Dari Secure Software Development Lifecycle." },
  { "en": "Apa Itu Threat Modeling?", "id": "Proses Mengidentifikasi Dan Menganalisis Potensi Ancaman." },
  { "en": "Apa Itu STRIDE Threat Model?", "id": "Model Ancaman (Spoofing, Tampering, Repudiation, Information Disclosure)." },
  { "en": "Apa Itu DREAD Risk Rating Model?", "id": "Model Peringkat Risiko (Damage, Reproducibility, Exploitability)." },
  { "en": "Apa Itu Software Composition Analysis (SCA)?", "id": "Menganalisis Komponen Pihak Ketiga Dalam Perangkat Lunak." },
  { "en": "Apa Itu Bill of Materials (BOM)?", "id": "Daftar Semua Komponen Dalam Suatu Produk." },
  { "en": "Apa Itu Software Bill of Materials (SBOM)?", "id": "Daftar Semua Komponen Dalam Perangkat Lunak." },
  { "en": "Apa Itu Code Signing?", "id": "Memberi Tanda Tangan Digital Pada Perangkat Lunak." },
  { "en": "Apa Manfaat Dari Code Signing?", "id": "Memverifikasi Integritas Dan Keaslian Perangkat Lunak." },
  { "en": "Apa Itu Dead Code?", "id": "Kode Yang Dieksekusi Tetapi Hasilnya Tidak Digunakan." },
  { "en": "Apa Itu Unreachable Code?", "id": "Kode Yang Tidak Akan Pernah Dieksekusi." },
  { "en": "Apa Itu Static Code Analysis?", "id": "Analisis Kode Sumber Tanpa Menjalankannya." },
  { "en": "Apa Itu Dynamic Code Analysis?", "id": "Analisis Kode Selama Waktu Eksekusi (Runtime)." },
  { "en": "Apa Itu Model Verification and Validation?", "id": "Memastikan Model Perangkat Lunak Akurat Dan Benar." },
  { "en": "Apa Itu Common Criteria (CC)?", "id": "Standar Internasional Untuk Sertifikasi Keamanan Komputer." },
  { "en": "Apa Itu Evaluation Assurance Level (EAL)?", "id": "Peringkat Numerik Yang Menjelaskan Kedalaman Evaluasi CC." },
  { "en": "Apa Itu Target of Evaluation (TOE)?", "id": "Sistem Atau Produk Yang Sedang Dievaluasi." },
  { "en": "Apa Itu Security Target (ST)?", "id": "Dokumen Yang Mendefinisikan Properti Keamanan TOE." },
  { "en": "Apa Itu Protection Profile (PP)?", "id": "Dokumen Persyaratan Keamanan Untuk Suatu Kelas Produk." },
  { "en": "Apa Itu International Organization for Standardization (ISO) 27001?", "id": "Standar Untuk Sistem Manajemen Keamanan Informasi." },
  { "en": "Apa Itu Statement of Applicability (SoA)?", "id": "Dokumen Sentral Dalam ISMS Berbasis ISO 27001." },
  { "en": "Apa Itu ISO 27002?", "id": "Standar Yang Memberikan Panduan Kontrol Keamanan." },
  { "en": "Apa Itu ISO 27005?", "id": "Standar Untuk Manajemen Risiko Keamanan Informasi." },
  { "en": "Apa Itu ISO 15408?", "id": "Nama Lain Untuk Standar Common Criteria." },
  { "en": "Apa Itu Type I Error?", "id": "Nama Lain Untuk Kesalahan False Positive." },
  { "en": "Apa Itu Type II Error?", "id": "Nama Lain Untuk Kesalahan False Negative." },
  { "en": "Apa Itu Air-Gapped Network?", "id": "Jaringan Yang Terisolasi Secara Fisik." },
  { "en": "Bagaimana Malware Dapat Menyeberangi Air Gap?", "id": "Melalui Media Portabel Seperti USB Drive." },
  { "en": "Apa Itu Van Eck Phreaking?", "id": "Bentuk Spionase Dengan Mendeteksi Radiasi Elektromagnetik." },
  { "en": "Apa Itu White Noise Dalam Konteks Keamanan?", "id": "Menghasilkan Suara Untuk Menutupi Percakapan Sensitif." },
  { "en": "Apa Itu Industrial, Scientific, and Medical (ISM) band?", "id": "Pita Spektrum Radio Untuk Tujuan Non-komersial." },
  { "en": "Frekuensi Apa Yang Digunakan Wi-Fi Pada Umumnya?", "id": "2.4 GHz Dan 5 GHz." },
  { "en": "Apa Itu Channel Bonding?", "id": "Menggabungkan Dua Saluran Nirkabel Untuk Bandwidth Lebih." },
  { "en": "Apa Itu Multiple-Input Multiple-Output (MIMO)?", "id": "Menggunakan Beberapa Antena Untuk Meningkatkan Kinerja Nirkabel." },
  { "en": "Apa Itu Multi-User MIMO (MU-MIMO)?", "id": "Memungkinkan Access Point Berkomunikasi Dengan Banyak Klien." },
  { "en": "Apa Itu Orthogonal Frequency-Division Multiple Access (OFDMA)?", "id": "Skema Modulasi Digital Multi-pengguna." },
  { "en": "Apa Itu Quality of Service (QoS) Baseline?", "id": "Tingkat Kinerja Minimum Yang Ditetapkan." },
  { "en": "Apa Itu Service Set?", "id": "Sekelompok Perangkat Nirkabel Yang Terhubung." },
  { "en": "Apa Itu Basic Service Set (BSS)?", "id": "Satu Titik Akses Dengan Klien Terhubung." },
  { "en": "Apa Itu Extended Service Set (ESS)?", "id": "Dua Atau Lebih BSS Yang Terhubung." },
  { "en": "Apa Itu Independent Basic Service Set (IBSS)?", "id": "Jaringan Ad-Hoc Tanpa Titik Akses." },
  { "en": "Apa Itu Basic Service Set Identifier (BSSID)?", "id": "Alamat MAC Dari Titik Akses Nirkabel." },
  { "en": "Apa Itu Roaming Dalam Jaringan Nirkabel?", "id": "Perpindahan Klien Antara Titik Akses." },
  { "en": "Apa Itu Wireless Site Survey?", "id": "Proses Merencanakan Dan Merancang Jaringan Nirkabel." },
  { "en": "Apa Itu Heat Map Dalam Site Survey?", "id": "Visualisasi Kekuatan Sinyal Nirkabel." },
  { "en": "Apa Itu Wireless Controller?", "id": "Perangkat Terpusat Untuk Mengelola Titik Akses." },
  { "en": "Apa Itu Lightweight Access Point (LWAP)?", "id": "Titik Akses Yang Dikelola Oleh Controller." },
  { "en": "Apa Itu Control and Provisioning of Wireless Access Points (CAPWAP)?", "id": "Protokol Untuk Mengelola Titik Akses." },
  { "en": "Apa Itu Omnidirectional Antenna?", "id": "Antena Yang Memancarkan Sinyal Sama Ke Segala Arah." },
  { "en": "Apa Itu Directional Antenna?", "id": "Antena Yang Memfokuskan Sinyal Ke Arah Tertentu." },
  { "en": "Apa Itu Yagi Antenna?", "id": "Jenis Antena Directional Yang Umum." },
  { "en": "Apa Itu Parabolic Antenna?", "id": "Antena Directional Dengan Penguatan Sangat Tinggi." },
  { "en": "Apa Itu Antenna Polarization?", "id": "Orientasi Medan Listrik Gelombang Radio." },
  { "en": "Apa Itu Received Signal Strength Indicator (RSSI)?", "id": "Ukuran Daya Sinyal Yang Diterima." },
  { "en": "Apa Itu Signal-to-Noise Ratio (SNR)?", "id": "Perbandingan Antara Kekuatan Sinyal Dan Noise." },
  { "en": "Apa Itu Trusted Foundry?", "id": "Pabrik Semikonduktor Yang Terjamin Keamanannya." },
  { "en": "Apa Itu Anti-tamper?", "id": "Mekanisme Untuk Mendeteksi Manipulasi Fisik." },
  { "en": "Apa Itu Security-by-Design?", "id": "Membangun Keamanan Sejak Awal Proses Desain." },
  { "en": "Apa Itu Fail-Secure?", "id": "Sistem Gagal Dalam Keadaan Tertutup/Aman." },
  { "en": "Apa Itu Fail-Open?", "id": "Sistem Gagal Dalam Keadaan Terbuka/Tidak Aman." },
  { "en": "Kapan Fail-Open Mungkin Diinginkan?", "id": "Untuk Sistem Keselamatan Jiwa Seperti Pintu Darurat." },
  { "en": "Apa Itu Master Service Agreement (MSA)?", "id": "Kontrak Yang Mengatur Persyaratan Hubungan Bisnis." },
  { "en": "Apa Itu Master Boot Record (MBR) Virus?", "id": "Virus Yang Menginfeksi Sektor Boot Utama." },
  { "en": "Apa Itu Cluster Virus?", "id": "Virus Yang Memodifikasi Entri Tabel Direktori." },
  { "en": "Apa Itu Stealth Virus?", "id": "Virus Yang Secara Aktif Menyembunyikan Keberadaannya." },
  { "en": "Apa Itu Cavity Virus (Spacefiller)?", "id": "Virus Yang Menulis Dirinya Di Ruang Kosong." },
  { "en": "Apa Itu Armored Virus?", "id": "Virus Yang Menggunakan Teknik Untuk Menyulitkan Analisis." },
  { "en": "Apa Itu Companion Virus?", "id": "Membuat File Berbahaya Dengan Nama Mirip." },
  { "en": "Apa Itu Macro Virus?", "id": "Virus Yang Menggunakan Bahasa Makro Aplikasi." },
  { "en": "Apa Itu Incident Response Lifecycle?", "id": "Tahapan Dalam Menanggapi Insiden Keamanan." },
  { "en": "Sebutkan Tahap Dalam NIST Incident Response?", "id": "Preparation, Detection, Containment, Eradication, Recovery." },
  { "en": "Apa Itu Chain of Custody?", "id": "Dokumentasi Kronologis Penanganan Bukti." },
  { "en": "Apa Itu Legal Hold?", "id": "Proses Menyimpan Informasi Relevan Untuk Tuntutan." },
  { "en": "Apa Itu E-Discovery?", "id": "Proses Penemuan Bukti Dalam Format Elektronik." },
  { "en": "Apa Itu Alternate Processing Site?", "id": "Situs Cadangan Untuk Melanjutkan Operasi." },
  { "en": "Apa Itu Reciprocal Agreement?", "id": "Perjanjian Antara Dua Organisasi Untuk Saling Membantu." },
  { "en": "Apa Itu Read-after-Write Verification?", "id": "Memverifikasi Data Setelah Ditulis Ke Media Backup." },
  { "en": "Apa Itu Hierarchical Storage Management (HSM)?", "id": "Memindahkan Data Secara Otomatis Antar Media Penyimpanan." },
  { "en": "Apa Itu Software Escrow?", "id": "Menyimpan Kode Sumber Dengan Pihak Ketiga." },
  { "en": "Apa Itu Dead Man's Switch?", "id": "Saklar Yang Aktif Jika Operator Tidak Aktif." },
  { "en": "Apa Itu Security Information and Event Management (SIEM) Correlation?", "id": "Menghubungkan Log Dari Sumber Berbeda." },
  { "en": "Apa Itu Log Aggregation?", "id": "Mengumpulkan Log Dari Berbagai Sumber." },
  { "en": "Apa Itu Log Normalization?", "id": "Mengubah Log Menjadi Format Standar." },
  { "en": "Apa Itu Geolocation?", "id": "Identifikasi Lokasi Geografis Objek." },
  { "en": "Apa Itu Internet Header (IP Header)?", "id": "Informasi Kontrol Di Awal Paket IP." },
  { "en": "Apa Itu TCP Header?", "id": "Informasi Kontrol Di Awal Segmen TCP." },
  { "en": "Apa Itu UDP Header?", "id": "Informasi Kontrol Di Awal Datagram UDP." },
  { "en": "Apa Itu TCP Flags?", "id": "Bit Kontrol Dalam Header TCP." },
  { "en": "Sebutkan Contoh TCP Flag?", "id": "SYN, ACK, FIN, RST." },
  { "en": "Apa Itu SYN Flood Attack?", "id": "Serangan Denial-of-Service Menggunakan Permintaan SYN." },
  { "en": "Apa Itu Christmas Tree Attack?", "id": "Mengirim Paket Dengan Semua Flag TCP Aktif." },
  { "en": "Apa Itu Land Attack?", "id": "Mengirim Paket Dengan Alamat Sumber Dan Tujuan Sama." },
  { "en": "Apa Itu Fraggle Attack?", "id": "Serangan Mirip Smurf Menggunakan Port UDP." },
  { "en": "Apa Itu DNS Amplification Attack?", "id": "Serangan Refleksi Yang Memanfaatkan Server DNS." },
  { "en": "Apa Itu NTP Amplification Attack?", "id": "Serangan Refleksi Menggunakan Network Time Protocol." },
  { "en": "Apa Itu Certificate Authority (CA) Trust Model?", "id": "Model Kepercayaan Untuk Validasi Sertifikat Digital." },
  { "en": "Apa Itu Hierarchical Trust Model?", "id": "Struktur Kepercayaan Seperti Pohon Dengan Root CA." },
  { "en": "Apa Itu Bridge Trust Model?", "id": "Menghubungkan Dua Hierarki Kepercayaan Yang Berbeda." }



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
