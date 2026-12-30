# Pung

[简体中文](../README.md) · [繁體中文](../guide/zh-Hant.md) · [English](../guide/en.md) · [Français](../guide/fr.md) · [Español](../guide/es.md) · [Tiếng Việt](../guide/vi.md) · **Bahasa Indonesia** · [ภาษาไทย](../guide/th.md)

<p align="center"><img width="760" src="../docs/assets/voice-to-page.jpg" alt="Anda bicara, teks muncul di posisi kursor"></p>

## Anda bicara, teks muncul di posisi kursor

Pung mengubah ucapan menjadi tulisan yang bisa Anda sunting. Anda bebas memilih layanan pengenalan suara dan penyuntingan teks.

**[Panduan pengaturan ↗](https://iameteor.github.io/Pung/id.html#setup)** · [Pratinjau antarmuka](https://iameteor.github.io/Pung/id.html#features) · [MIT](../LICENSE)

> Fitur berbeda di setiap platform. Gambar menampilkan antarmuka berbahasa Mandarin dari versi macOS yang didistribusikan langsung. Tangkapan layar menggunakan data contoh.

### Contoh

| Yang Anda ucapkan | Hasil suntingan |
| --- | --- |
| Hmm, kita rapat hari Rabu, eh bukan, Kamis jam tiga sore. Jangan lupa bawa dokumentasi API, ya. | Kita rapat hari Kamis pukul 15.00. Jangan lupa bawa dokumentasi API. |

## Mulai di Mac

### 1. Saat pertama kali membuka Pung

Jika Pung sudah terpasang, buka aplikasi dan izinkan akses mikrofon saat diminta. Berikan izin Aksesibilitas kepada Pung agar Anda bisa memakai pintasan satu tombol dan menempelkan teks secara otomatis di aplikasi lain.

### 2. Pilih layanan pengenalan suara

Di Pengaturan, buka Pengenalan suara dan model (识别与模型). Pengenalan suara bawaan sistem bisa digunakan tanpa kunci API. Jika memilih pengenalan suara real-time Alibaba Cloud Bailian, masukkan kunci API DashScope Anda, izinkan pengiriman audio, lalu uji koneksi.

**ASR kustom** — ASR kustom mendukung layanan transkripsi yang kompatibel dengan OpenAI dan tidak memerlukan autentikasi. Masukkan URL dan nama model, lalu uji dengan sampel audio. Gunakan HTTPS untuk koneksi melalui internet.

### 3. Hubungkan model bahasa

Aktifkan “整理与翻译”, pilih penyedia, lalu buka “连接设置”. Masukkan nama model dan kunci API Anda. Periksa penerima, izinkan pengiriman teks dan kosakata, lalu simpan dan uji koneksi. Lewati langkah ini jika Anda hanya memerlukan transkripsi.

<p align="center"><img width="680" src="../docs/assets/connect.png" alt="Apa yang perlu diisi untuk tiap layanan?"></p>

### 4. Coba ucapkan satu kalimat

<kbd>Ctrl</kbd> → <img src="../docs/assets/listening.png" height="24" alt="Dikte"> → <kbd>Ctrl</kbd>

Klik kolom teks kosong, tekan Ctrl kiri, ucapkan satu kalimat, lalu tekan lagi dan periksa hasilnya. Tutup dulu aplikasi dikte lain yang memakai pintasan yang sama.

<p align="center"><img width="680" src="../docs/assets/shortcuts.png" alt="Pintasan"></p>

## Fitur utama

### Dikte

Di Mac, tekan Ctrl kiri sekali untuk mulai dan sekali lagi untuk berhenti. Pung otomatis menempelkan hasil suntingan di posisi kursor. Jika tidak bisa ditempelkan, Anda bisa menyalinnya.

<p align="center"><img width="700" src="../docs/assets/result.png" alt="Hasil suntingan"></p>

### Terjemahan

Di Mac, klik tombol Terjemahkan untuk memilih satu dari 16 bahasa tujuan. Untuk menerjemahkan sekali saja, gunakan pintasan bawaan Option + Shift + E.

<p align="center"><img width="680" src="../docs/assets/translate.png" alt="Terjemahan"></p>

<details><summary>Bahasa keluaran</summary>

<p align="center"><img width="680" src="../docs/assets/preferences.png" alt="Bahasa keluaran"></p>

</details>

### Tanya jawab lewat suara

Klik “百科问答” untuk membaca jawaban di jendela utama. Jika menggunakan pintasan tanya jawab, Anda akan melihat jawaban di jendela mengambang. Anda bisa menyalinnya. Pung tidak menempelkan jawaban secara otomatis atau menelusuri web.

<p align="center"><img width="420" src="../docs/assets/ask.png" alt="Tanya jawab lewat suara"></p>

## Privasi dan data

Pung hanya merekam saat Anda memulainya. Sesuai pengaturan Anda, audio atau teks dikirim ke layanan pilihan Anda. Penyedia bisa mengenakan biaya atau menyimpan data. Jaga kerahasiaan kunci API Anda. Setelah teks berhasil disimpan, versi rilis menghapus rekaman. Jika pemrosesan gagal, rekaman tetap tersimpan di perangkat agar Anda bisa mencoba lagi.

## Jika terjadi masalah

Jika teks tidak muncul secara otomatis, periksa izin Aksesibilitas dan jangan berpindah jendela. Bila perlu, salin teks dari riwayat. Periksa kolom teks sebelum menempelkan agar isinya tidak muncul dua kali.

Saat mengirim masukan, sebutkan sistem operasi, versi aplikasi, dan langkah untuk memunculkan kembali masalah. Jangan sertakan kunci API, rekaman pribadi, alamat lengkap layanan, atau tangkapan layar yang memuat informasi pribadi.

---

Repositori ini hanya berisi pengenalan dan panduan penggunaan Pung. Aplikasi dan kode sumber Pung tidak disertakan. Lisensi MIT hanya berlaku untuk dokumentasi publik dan tidak mencakup aplikasi Pung.

[简体中文](../README.md) · [繁體中文](../guide/zh-Hant.md) · [English](../guide/en.md) · [Français](../guide/fr.md) · [Español](../guide/es.md) · [Tiếng Việt](../guide/vi.md) · **Bahasa Indonesia** · [ภาษาไทย](../guide/th.md)
