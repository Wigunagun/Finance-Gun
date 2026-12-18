# Keuangan

Aplikasi keuangan pribadi (PWA) untuk iPhone yang mengikuti Investment Policy Statement (IPS 25 Nov 2026): dashboard aset, alokasi vs target 55/22/15/8, aturan pemicu, fase setoran, tujuan, dan riwayat. Data utama disimpan di perangkat, lalu salinannya otomatis dikirim ke Google Sheets, sama seperti Gym Log.

## 1. Siapkan Google Sheets (±10 menit)
1. Buat spreadsheet baru di Google Sheets, beri nama "Keuangan".
2. Buka menu **Extensions → Apps Script**. Hapus isi file, lalu tempel seluruh isi `Code.gs`.
3. Ganti `GANTI-DENGAN-TOKEN-RAHASIA` dengan kata sandi acak panjang buatanmu. Pakai token yang **berbeda** dari Gym Log.
4. Pilih fungsi **seedAwal** di toolbar, lalu klik **Run** dan izinkan akses. Langkah ini mengisi posisi per 17 Des 2026 plus titik riwayat 22 Sep, 13 Nov dan 25 Nov dari IPS. Cukup sekali.
5. Klik **Deploy → New deployment → Web app**. Execute as: **Me**. Who has access: **Anyone**. Deploy lalu salin **Web app URL** yang berakhiran `/exec`.

`Code.gs` berisi token dan data awal keuanganmu, jadi **jangan diunggah ke GitHub**.

## 2. Taruh di GitHub Pages
1. Buat repository baru, misalnya `keuangan` (public agar Pages gratis). Repo ini hanya berisi kode, tanpa data keuangan.
2. Unggah `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `README.md`.
3. Buka **Settings → Pages → Branch: main, folder: / (root) → Save**.
4. Alamat app: `https://NAMAKAMU.github.io/keuangan/`.

## 3. Pasang di iPhone
1. Buka alamatnya di **Safari**, lalu tekan Share → **Add to Home Screen**.
2. Buka app, ketuk ikon **roda gigi**, isi URL `/exec` dan token, lalu tekan **Simpan dan sinkron**.
3. Data 17 Des akan ditarik, dan sheet Aset, Riwayat, Snapshot, Tujuan, Kewajiban terisi otomatis.

## Isi Google Sheets
- **Aset**: posisi terkini, satu baris per aset (nilai asli, nilai Rp, untung/rugi, porsi). Isinya ditulis ulang setiap sinkron.
- **Riwayat**: satu baris untuk setiap perubahan (tambah, ubah nilai, ubah info, hapus, kurs), berisi nilai lama, nilai baru dan selisihnya. Barisnya hanya bertambah, tidak pernah ditimpa.
- **Snapshot**: satu baris per tanggal berisi total kekayaan, untung/rugi, kurs, nilai per kelas aset dan porsi rupiah/USD. Kalau kamu update beberapa kali di hari yang sama, baris tanggal itu diperbarui. Data ini dipakai untuk grafik "Riwayat kekayaan".
- **Tujuan**: tujuan beserta progresnya.
- **Kewajiban**: utang (cicilan) dan piutang, di luar alokasi aset.
- **State**: data yang dipakai app. Jangan diubah manual.

## Cara update rutin
Tab **Aset → Update nilai** → pilih platform → salin nilai dan untung/rugi dari aplikasi platformnya → Simpan. Ulangi untuk setiap platform. Setiap simpan langsung tercatat di Riwayat dan Snapshot.

## Harga otomatis
Apps Script mengambil harga dua kali sehari (06:00 setelah pasar AS tutup dan 16:30 setelah BEI tutup), juga setiap kali kamu menekan **Harga** di app.
- Saham IDX, ETF/saham AS, kurs USD/IDR: GOOGLEFINANCE, dengan Yahoo Finance sebagai cadangan.
- Kripto: Indodax.
- Emas: harga spot (PAXG/IDR di Indodax) dikalibrasi ke harga buyback yang kamu isi.
- Reksa dana, SBR, robo advisor, staking, dan kas tetap manual (RDPU bertambah lewat tombol **Setoran**).

Nilai = jumlah unit × harga; untung/rugi = nilai − jumlah × harga rata-rata. Saat beli/jual, buka **Ubah jumlah** dan isi lot/unit serta rata-rata baru. Setiap perubahan jumlah tercatat di Riwayat, dan setiap update harga menambah/memperbarui baris hari itu di Snapshot.

Simbol yang dipakai: `IDX:BBRI`, `NASDAQ:NVDA`, `NYSEARCA:VOO`, `INDODAX:btcidr`, `GOLD:IDRG`. Aset tanpa simbol dihitung manual.

### Mengaktifkan (sekali saja)
1. Ganti seluruh isi Code.gs dengan versi baru, lalu isi lagi token yang sama seperti sebelumnya.
2. Kalau seedAwal sudah pernah dijalankan: jalankan **migrasiHarga**. Kalau belum: jalankan **seedAwal**.
3. Jalankan **pasangJadwal** dan izinkan akses baru (layanan eksternal dan pemicu terjadwal).
4. Deploy → Manage deployments → Edit → Version: New version → Deploy.

## Menyesuaikan dengan IPS versi baru
Tab **Strategi → Atur** berisi batas pemicu (saham 65%, bank IDX 30%, pendapatan tetap 15%, emas 20%, kripto 5%, saham individu 6%/30%, pita USD+emas 50–65%, floor RDPU, lapisan likuid) dan nominal tiap fase setoran. Target alokasi diubah langsung di kartu Target alokasi.

## Memperbarui app
Ganti `index.html` di GitHub, lalu buka app dua kali (versi baru dimuat pada pembukaan kedua). Kalau `Code.gs` berubah: **Deploy → Manage deployments → Edit → Version: New version → Deploy**.
