# Harga BrowserAct: Berapa Biaya per Bulan, Apakah Paket Gratisnya Bisa Dipakai, dan Lebih Untung Bayar Tahunan atau Bulanan? (Dilengkapi Cara Menghitung Pemakaian Credits)

Harga BrowserAct mulai dari **$0 (paket Free)** untuk versi gratis, dan paket berbayar berkisar **$23–$96 per bulan jika dibayar tahunan**, atau **$29–$120 per bulan jika dibayar bulanan**. BrowserAct sendiri adalah platform otomasi browser yang menggabungkan dua produk: bot cloud tanpa kode yang dibangun AI untuk mengambil data web, dan Agent CLI open-source yang memberi browser lokal sungguhan ke Claude Code, Cursor, atau agen AI lainnya. Kabar baiknya, Anda bisa menguji semuanya tanpa bayar: pendaftar baru mendapat 200 credits gratis, dan pengguna baru yang memenuhi syarat bisa mencoba paket berbayar gratis selama 7 hari.

> **Panduan singkat memilih paket:** mulai dari paket Free (200 credits + 2 free Agent Builds) untuk memverifikasi skenario Anda dulu. Kalau terbukti cocok, **Basic $29/bulan** (atau $23/bulan bila tahunan) sudah cukup untuk kebanyakan pemakaian tunggal. Bayar tahunan hemat 20%. Cek sendiri angkanya di halaman resmi: 👉 [Lihat semua paket dan harga BrowserAct saat ini](https://browseract.com/pricing?fpr=li-b77c3d)

## Daftar lengkap harga semua paket

Berikut seluruh paket yang ditampilkan di halaman harga resmi BrowserAct (per Desember 2026, dalam USD):

| Paket | Bayar bulanan | Bayar tahunan | Credits/bulan | Tugas simultan | Tautan |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0 | — | 200 credits (sekali saat daftar) | 2 | [Mulai gratis dengan 200 credits](https://browseract.com/pricing?fpr=li-b77c3d) |
| **Basic** | $29/bulan | $23/bulan (ditagih $276/tahun) | 20.000 | 10 | [Cek harga Basic di halaman resmi](https://browseract.com/pricing?fpr=li-b77c3d) |
| **Essential** (paling populer) | $70/bulan | $56/bulan (ditagih $672/tahun) | 50.000 | 20 | [Lihat detail Essential](https://browseract.com/pricing?fpr=li-b77c3d) |
| **Advanced** | $120/bulan | $96/bulan (ditagih $1.152/tahun) | 100.000 | 40 | [Lihat detail Advanced](https://browseract.com/pricing?fpr=li-b77c3d) |
| **Custom** | Harga via sales | Harga via sales | Paket credits kustom | Bisa diskalakan | Lewat halaman harga, hubungi sales |

Selain itu, dashboard juga menampilkan paket **Premium $200/bulan** dan **Ultra $400/bulan** (Ultra 500.000 credits), tapi keduanya tidak dipajang di halaman harga publik. Kalau kebutuhan Anda sebesar itu, anggap saja angkanya indikatif dan konfirmasi langsung lewat sales.

Paket paid semuanya menyertakan MCP Server tak terbatas, dan jumlah "free local browsers" naik sesuai tier (Basic 10, Essential 50, Advanced 100). Perbedaan inti antara Basic dan Essential ada di dua hal: volume credits (20.000 vs 50.000) dan jumlah tugas simultan (10 vs 20). Kalau bot Anda tidak perlu berjalan paralel lebih dari 10 sekaligus, selisih $41/bulan itu biasanya belum perlu Anda keluarkan.

## Cara menghitung credits: bagian yang lebih penting daripada harga paketnya

Credits adalah satu-satunya satuan pemakaian di BrowserAct, dan semuanya ditarik dari saldo yang sama: membangun dan menjalankan bot, menjalankan langkah workflow, sampai layanan tambahan seperti proxy. Ini angka-angka resminya:

- **Bot-Agent (dibangun AI):** tugas sederhana butuh 300–500 credits untuk dibangun, lalu hanya 10–20 credits per eksekusi. Tugas kompleks: 800–1.500 untuk dibangun, 20–30 per eksekusi. Jadi biaya berulang jauh lebih kecil daripada biaya pembangunannya.
- **Bot Workflow (proses terstruktur):** 3 credits per langkah yang dieksekusi. Cocok untuk proses yang polanya tetap.
- **Proxy residensial dinamis:** 5.000 credits per GB. Pada paket Basic itu setara sekitar $7,25/GB; di Ultra turun ke $4,00/GB, dan dengan penagihan tahunan bisa serendah $3,2/GB.
- **Fingerprint browser lokal:** 100 credits per browser (sekitar $0,064 per browser).
- **Static IP AS:** 4.000 credits per bulan per IP, ditagih flat; harga pastinya baru muncul di halaman checkout. Traffic lewat static IP tidak dihitung.

Contoh anggaran nyata di paket Basic ($29/bulan, 20.000 credits): Anda membangun dua bot sederhana (sekitar 800 credits), menjalankan masing-masing 30 kali sebulan (sekitar 900 credits), menjalankan workflow 500 langkah (1.500 credits), dan menarik 1,5 GB data lewat proxy residensial (7.500 credits). Total sekitar 10.700 credits — masih sisa di Basic. Masalah baru muncul kalau volume traffic Anda besar: proxy residensial adalah penyedot credits terbesar, jadi hitung dulu kebutuhan GB/bulan Anda sebelum memilih paket.

Dua aturan billing yang sering bikin kaget tapi tertulis jelas di dokumen resmi:

- **Credits tidak di-roll over.** Credits bulanan ditambahkan di awal siklus tagihan dan hangus di akhir siklus yang sama. Kalau Anda berlangganan tanggal 15, credits baru keluar tanggal 15 berikutnya.
- **Semua pembayaran langganan tidak bisa direfund**, termasuk Credit Packs. Jangan langsung ambil paket tahunan sebelum yakin pemakaian Anda cocok — pakailah dulu periode Free atau trial 7 hari paket berbayar untuk pengguna baru yang memenuhi syarat.

👉 [Cek paket, harga tahunan, dan syarat trial 7 hari di halaman resmi](https://browseract.com/pricing?fpr=li-b77c3d)

## Jalan hemat: Local CLI yang gratis dijalankan

Kalau Anda punya mesin sendiri (atau server), ini jalur paling ramah anggaran. **Agent CLI lokal tidak kena runtime fee sama sekali** — otomasi browser, reuse profil Chrome, hingga 5 sesi stealth browser bersamaan, penyelesaian CAPTCHA, dan remote-assist (tangan manusia mengambil alih) semuanya gratis dengan sekadar login. Credits baru ditarik kalau Anda memakai layanan tambahan BrowserAct: fingerprint browser (100 credits), atau proxy managed mereka.

Dan ada celah yang legal: Anda bisa menyambungkan proxy pihak ketiga sendiri ke profil browser lokal tanpa menggerus Dynamic Proxy Credits BrowserAct. Eksekusi tetap gratis; credits hanya habis untuk add-on yang Anda pilih sendiri. Untuk pengguna yang sudah punya langganan proxy sendiri, ini berarti biaya BrowserAct bisa ditekan ke nol di sisi eksekusi.

Perlu dicatat juga dari pengujian pihak ketiga (November 2026, CLI versi 1.6.4): browser lokal mulai dari perintah hingga halaman pertama termuat butuh median 6,34 detik, dan 8 browser lokal paralel memakan sekitar 6,8 GB RAM. Artinya batas sebenarnya di jalur lokal adalah spek mesin Anda, bukan paket yang Anda beli.

## Batasan dan hal yang sebaiknya Anda tahu sebelum bayar

Tidak semua hal ini muncul di halaman pemasaran, tapi semuanya memengaruhi keputusan:

- **Sesi lokal tidak berpindah mesin.** Sesi, cookie, dan fingerprint perangkat hanya tersimpan di mesin tempat browser itu dibuat. Pindah ke kontainer atau mesin baru berarti sesi hilang dan fingerprint berubah.
- **Cloud Bot default-nya membuang cookie.** Bot cloud hanya menyimpan cookie kalau setting "Parallel multitasking" dimatikan. Dengan setting bawaan, sesi login hilang antar-run.
- **Cakupan geografis proxy terbatas.** IP rotasi mencakup 37 negara (targeting per negara), sedangkan static IP hanya 6 negara (targeting per kota). Tidak ada targeting level ZIP.
- **Tugas cloud maksimal 7 jam per eksekusi**, sesuai dokumentasi API resmi.
- **Badan hukumnya berkedudukan di Hong Kong** (Hongkong Ziniao Technology Co., Limited, sesuai kebijakan privasi). Belum ada halaman trust/security publik, status page, atau daftar SOC 2/DPA yang bisa diunduh — kalau Anda perlu ini untuk review pengadaan, minta langsung ke sales.
- **Soal reputasi:** di AppSumo, produk ini memegang 4,4/5 dari 57 ulasan pembelian terverifikasi, dan founder-nya membalas keluhan spesifik. Skor G2 4,6 yang beredar adalah klaim dari sisi vendor sendiri, belum bisa diverifikasi independen. AppSumo juga pernah menjual lisensi seumur hidup $69–$579, tapi program itu saat ini berstatus sold out — satu-satunya jalur pembelian yang aktif adalah langganan credits di situs resmi.

## Bandingkan sebentar dengan alternatifnya

Sebagai gambaran pasar (angka dari masing-masing halaman harga vendor, murni informasi):

| Produk | Harga mulai | Model biaya |
| --- | --- | --- |
| Browserbase | $20/bulan | Browser cloud untuk agen, tagihan berlangganan |
| Skyvern | $29/bulan | Langganan otomasi browser |
| Hyperbrowser | $30/bulan | Browser cloud untuk agen |
| Gologin Cloud Browser | $4,50/bulan | Browser anti-detect cloud |

Posisi BrowserAct berbeda: tidak ada biaya per jam browser, dan Anda bayar berdasarkan credits pemakaian. Untuk pekerjaan yang butuh login, CAPTCHA, dan data terstruktur berulang (misalnya pantau harga produk, kumpulkan ulasan, ambil daftar bisnis), model ini sering lebih murah daripada sewa browser cloud per jam. Tapi kalau traffic proxy Anda puluhan GB per bulan, hitung ulang dengan teliti — biaya residensial per GB di BrowserAct lebih tinggi daripada memakai penyedia proxy sendiri via CLI lokal.

## Paket mana yang cocok untuk Anda

Aturan praktisnya begini:

- **Baru mulai, belum tahu volume:** paket Free. 200 credits dan 2 free Agent Builds cukup untuk membangun dan menguji bot pertama.
- **Individu atau tim kecil, satu pipeline data rutin:** Basic $23/bulan (tahunan). 20.000 credits dan 10 tugas simultan menutup mayoritas pemakaian.
- **Beberapa bot paralel atau tim yang lebih sibuk:** Essential $56/bulan (tahunan). Lompatan utamanya ke 50.000 credits dan 20 tugas simultan.
- **Volume besar, banyak static proxy:** Advanced $96/bulan (tahunan), atau langsung tawarkan paket Custom ke sales.
- **Anda pengembang dengan proxy sendiri:** cukup pakai CLI lokal gratis; beli paket hanya kalau butuh bot cloud atau proxy managed.

Sebelum checkout, pastikan tiga hal: perkiraan credits bulanan Anda (terutama GB proxy), pilihan tagihan bulanan vs tahunan (tahunan hemat 20% tapi tidak bisa direfund, jadi hanya untuk yang sudah yakin), dan kelayakan Anda untuk trial 7 hari paket berbayar. Harga di artikel ini mengikuti halaman resmi per Desember 2026 — angka final selalu yang muncul di halaman checkout.

👉 [Buka halaman harga BrowserAct dan mulai dari paket Free](https://browseract.com/pricing?fpr=li-b77c3d)
