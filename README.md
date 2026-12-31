# PARKIR LANGGANAN
Chaerul Azriel Ardiansyah - 1124160129

## Business Rules

* **BR-01:** Kendaraan dengan status member bulanan gratis biaya parkir.
* **BR-02:** Kendaraan non-member dikenakan tarif parkir progresif (Rp5.000 jam pertama, Rp2.000 jam berikutnya).
* **BR-03:** Durasi parkir dihitung dalam satuan jam, di mana jika masih ada sisa menit dibulatkan ke atas menjadi 1 jam penuh.
* **BR-04:** Jika tiket parkir hilang, maka dikenakan denda sebesar Rp20.000.
* **BR-05:** Denda tiket hilang berlaku untuk semua jenis pelanggan (member maupun non-member) dan ditambahkan ke total akhir pembayaran.

Jenis member yang diterima adalah `member` dan `non-member`. Status tiket yang diterima adalah `ada` dan `hilang`. Huruf besar dan spasi di tepi dibersihkan dulu. Nilai lain ditolak dengan `ArgumentError`. Menit, durasi, tarif, dan denda negatif juga ditolak.

## Cara menjalankan

Perlu Dart SDK. Jalankan perintah ini dari folder repo:

```bash
dart run latihan003.dart
```

## Contoh output

```text
Chaerul Azriel Ardinsyah
TI24PSE1

Skenario 1
Status: Member
Durasi: 120 menit
Tiket: Ada
Total Bayar: Rp0

Skenario 2
Status: Non-Member
Durasi: 45 menit
Tiket: Ada
Total Bayar: Rp5.000

Skenario 3
Status: Non-Member
Durasi: 180 menit
Tiket: Ada
Total Bayar: Rp9.000

Skenario 4
Status: Member
Durasi: 60 menit
Tiket: Hilang
Total Bayar: Rp20.000

Skenario 5
Status: Non-Member
Durasi: 60 menit
Tiket: Hilang
Total Bayar: Rp25.000
```
