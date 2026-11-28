# Manual Pengguna: Rekod Lewat SEMARAK

Untuk pengawas, guru disiplin dan admin SMK Mengkarak.

Manual ni ikut sistem di branch `main` selepas PR #16. Kalau sistem berubah, kemas kini manual ni.

---

## 1. Sebelum mula

- Buka URL web app yang admin beri. Boleh guna telefon, tablet atau PC.
- Log masuk dengan **ID** dan **PIN 6 digit**. Contoh ID: `PGW001` (pengawas), `GRU001` (guru disiplin), `ADM001` (admin).
- Login pertama: sistem minta tukar PIN sementara. PIN mudah seperti `111111` atau `123456` ditolak.
- Jangan kongsi PIN. Kalau peranti dikongsi, tekan ikon **log keluar** selepas guna.
- Refresh halaman akan minta log masuk semula.

## 2. Siapa boleh buat apa

| Tindakan | Pengawas | Guru disiplin | Admin |
|---|---|---|---|
| Rekod pelajar lewat | Ya | Ya | Ya |
| Tukar masa tiba | Ya | Ya | Ya |
| Lihat tab Hari ini | Rekod sendiri sahaja | Semua | Semua |
| Batal rekod | Rekod sendiri, hari yang sama | Rekod sendiri, hari yang sama | Mana-mana, wajib catatan |
| Naikkan atau tarik balik kes | Tidak | Ya | Ya |
| Laporan | Tidak | Ya | Ya |
| Urus pelajar | Tidak | Tidak | Ya |
| Urus pengguna, tetapan, log | Tidak | Tidak | Ya |

Pengawas hanya boleh log masuk dalam **waktu bertugas** yang admin tetapkan.

---

## 3. Pengawas: rekod pelajar lewat

### Rekod biasa

1. Buka tab **Rekod**.
2. Cari murid dengan nama atau ID, atau tatal senarai.
3. Ketik nama murid. Skrin tunjuk waktu sekarang.
4. Pilih sebab lewat jika ada. Boleh dibiarkan kosong.
5. Tekan **Rekod jam HH:MM**.

Selepas berjaya, mesej keluar dengan nama murid, masa, dan jika lewat, kali ke berapa dalam bulan ini.

### Pelajar sampai lebih awal, tetapi direkod lewat

Contoh: pelajar sampai 07:50, tetapi awak baru boleh rekod pada 08:30.

1. Ketik nama murid.
2. Tekan **Pelajar sampai lebih awal? Tukar masa tiba**.
3. Isi **masa sebenar pelajar sampai**. Butang akan tukar kepada *Rekod jam 07:50*.
4. Tekan butang tu.

Peraturan masa tiba:

- Tidak boleh selepas waktu sekarang.
- Tidak boleh sebelum 06:00.
- Hanya untuk hari ini.

Masa butang ditekan tetap disimpan dalam Sheet (lajur `Masa_Rekod`). Rekod yang masa tibanya diubah akan tunjuk "direkod HH:MM", supaya guru disiplin boleh semak.

### Peraturan lewat

- Rekod selepas **had lewat** (asal 07:20) dikira lewat.
- Tepat pada had, tidak lewat.
- Rekod sebelum had tetap disimpan, tetapi ditanda tidak lewat dan tidak masuk laporan.
- Seorang murid hanya boleh direkod sekali sehari. Kalau cuba lagi, sistem tunjuk masa rekod yang sedia ada.

---

## 4. Guru disiplin: tab Hari ini, naikkan kes, batal rekod

### Tab Hari ini

Senarai rekod hari ini. Pengawas nampak rekod sendiri sahaja. Tekan **Muat semula** untuk kemas kini senarai.

Ketik mana-mana rekod untuk buka tindakan.

### Naikkan kes

Setiap rekod lewat ialah **kes biasa**. Naikkan hanya kes yang perlu tindakan lanjut.

1. Ketik rekod, dari **Hari ini** atau dari **Laporan > Senarai rekod**.
2. Isi catatan disiplin jika perlu.
3. Tekan **Naikkan kes**.

Kes yang dinaikkan dipaparkan dengan tulisan merah **dinaikkan**. Kalau tersilap, buka rekod yang sama dan tekan **Tarik balik (jadi kes biasa)**.

Catatan kosong tidak menggantikan catatan lama.

### Naikkan beberapa kes sekali gus

1. Jana laporan dalam tab **Laporan**.
2. Tanda kotak di sebelah kes yang nak dinaikkan, atau tekan **Pilih semua**.
3. Bar hitam di bawah skrin tunjuk bilangan kes dipilih. Tekan **Naikkan**.
4. Isi catatan (pilihan). Catatan ini digunakan untuk semua kes dipilih.
5. Tekan **Naikkan N kes**.

Had ialah 200 kes sekali gus. Kes yang sudah dinaikkan atau dibatalkan akan dilangkau. Mesej selepas simpan akan beritahu bilangan kes yang dilangkau.

### Batal rekod

Rekod tidak dipadam. Ia ditanda **dibatalkan** dan tidak dikira dalam laporan.

- Pengawas dan guru disiplin: boleh batal rekod sendiri pada hari yang sama.
- Admin: boleh batal mana-mana rekod, dengan catatan wajib.

Cara: ketik rekod, kemudian tekan **Batalkan rekod**.

Rekod yang dibatalkan tidak boleh dinaikkan.

---

## 5. Laporan (guru disiplin dan admin)

1. Pilih **Dari** dan **Hingga**. Pilih kelas, atau biarkan *Semua kelas*.
2. Tekan **Jana laporan**. Tempoh maksimum ialah 366 hari.

Laporan mengandungi:

- **Kes kelewatan** dan **pelajar terlibat**.
- **Ikut sebab**: bilangan dan peratus setiap sebab. Rekod tanpa sebab dipaparkan sebagai *Tiada sebab*.
- **Paling kerap lewat**: 20 pelajar teratas. Jika sebab paling kerap muncul dua kali atau lebih dan lebih kerap daripada sebab lain, sebab itu dipaparkan.
- **Capai had tindakan**: pelajar yang lewat sekurang-kurangnya had tindakan dalam bulan semasa. Nilai had ditetapkan dalam Tetapan.
- **Senarai rekod**: 200 rekod pertama. Ketik rekod untuk buka tindakan.
- **Eksport CSV**: senarai penuh dalam tempoh yang dipilih.

Rekod lama mungkin bersebab *Lain-lain* kerana dimasukkan sebelum senarai sebab dikemas kini.

---

## 6. Admin

### Pelajar

**Tambah pelajar.** Isi nama, tingkatan dan kelas. Sistem beri ID automatik (`MUR0001`, `MUR0002`, ...). ID tidak pernah digunakan semula.

**Edit pelajar.** Ketik nama dalam senarai untuk tukar nama, tingkatan, kelas atau status.

**Pelajar berpindah atau berhenti.** Tukar status kepada tidak aktif. Rekod lama kekal dalam laporan.

**Import dari CSV:**
1. Tekan **Muat turun template**, isi dalam Excel.
2. Save As **CSV UTF-8**.
3. Tekan **Pilih fail CSV** dan pilih fail.
4. Semak ringkasan: berapa baharu, dikemas kini, dan tidak aktif.
5. Tekan **Simpan import**.

Kalau ada satu baris bermasalah, **tiada apa disimpan** dan senarai ralat dipaparkan. Sebelum import, tab `Murid` dibackup automatik.

Pelajar yang tiada dalam fail akan ditanda tidak aktif. Jadi fail mesti senarai penuh semua kelas.

**Awal tahun.** Eksport senarai pelajar, tukar tingkatan dan kelas dalam Excel, padam pelajar Tingkatan 5 yang tamat, kemudian import semula. Jangan ubah lajur `ID_Murid` untuk pelajar sedia ada.

### Pengguna (Tetapan > Pengguna)

- **Tambah pengguna.** Isi nama dan peranan. ID dan PIN sementara dipaparkan sekali sahaja. Beri PIN secara peribadi.
- **Reset PIN.** Ketik nama, tekan **Reset PIN**. PIN sementara baharu dipaparkan sekali. Sesi lama terus tamat dan kunci akaun dibuka.
- **Aktif atau tidak aktif.** Pengguna tidak aktif terus log keluar dan tidak boleh log masuk. Akaun tidak dipadam.

Admin tidak boleh ubah akaun sendiri dalam web app. Untuk reset PIN admin, guna menu **3. Reset PIN pengguna** dalam Google Sheet, atau minta admin lain.

### Sistem (Tetapan > Sistem)

| Tetapan | Nilai asal | Kesan |
|---|---|---|
| Waktu bertugas pengawas | 07:00 hingga 09:00 | Pengawas hanya boleh log masuk dalam tempoh ini |
| Had lewat | 07:20 | Rekod selepas masa ini dikira lewat |
| Had tindakan sebulan | 3 | Bilangan lewat untuk senarai *Capai had tindakan* |
| Sebab lewat | 5 pilihan | Maksimum 15 sebab |

Aturan sebab lewat: maksimum 40 aksara setiap sebab, tiada koma, dan tidak bermula dengan `=`, `+`, `-` atau `@`. Menukar sebab tidak mengubah rekod lama.

Semua nilai disemak sebelum disimpan. Kalau satu nilai tidak sah, tiada apa disimpan.

### Log (Tetapan > Log)

- Tapis mengikut tarikh, pengguna atau jenis tindakan.
- Paparan menunjukkan 500 entri terbaharu.
- Tindakan penting ditanda merah: log masuk gagal, batal rekod, reset PIN, tukar tetapan, dan import.
- **Eksport CSV** untuk simpanan.

Log tidak boleh dipadam atau diubah dari web app.

---

## 7. Masalah lazim

| Mesej | Maksudnya | Apa nak buat |
|---|---|---|
| Sesi tamat. Sila log masuk semula. | Tiada aktiviti untuk tempoh tertentu. Pengawas 3 minit, guru disiplin 30 minit, admin 15 minit | Log masuk semula |
| Di luar waktu bertugas | Pengawas cuba log masuk di luar waktu bertugas | Tunggu waktu bertugas, atau minta admin semak Tetapan > Sistem |
| Sudah direkod hari ini | Murid sudah ada rekod hari ini | Tidak boleh rekod dua kali. Kalau rekod asal salah, batal rekod itu dahulu |
| Akaun dikunci | 5 PIN salah berturut-turut. Kunci 15 minit | Tunggu 15 minit, atau minta admin reset PIN |
| Tiada sebab yang sesuai | Senarai sebab tidak menampung kes | Minta admin tambah sebab dalam Tetapan > Sistem |
| Murid tidak dijumpai | Murid belum ditambah, atau sudah tidak aktif | Minta admin tambah atau aktifkan semula |
| Masa tiba tidak boleh selepas masa sekarang | Masa yang diisi lebih lewat daripada jam | Isi masa yang betul |

---

## 8. Peringatan PDPA

- Jangan tulis PIN di atas kertas di pagar atau di mana-mana tempat yang orang lain boleh nampak.
- Sistem tidak menyimpan nombor IC, alamat atau nombor telefon. Jangan taip maklumat tersebut dalam sebab atau catatan.
- Catatan disiplin hendaklah berdasarkan fakta sahaja.
- Fail CSV yang dieksport mengandungi data pelajar. Simpan di tempat yang selamat dan kongsi hanya dengan pihak yang berkenaan.
- Ibu bapa tidak menggunakan sistem ini, dan tiada notifikasi dihantar kepada mereka.
