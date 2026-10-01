# Early-Risk-Prediction-of-Loan-Default-Using-Initial-Repayment-Behavior


# 📖 Panduan Pengisian Form & Interpretasi Data

Proyek ini menggunakan beberapa variabel keuangan dan demografi untuk analisis kredit. Panduan ini menjelaskan arti dari setiap variabel serta kriteria penilaian yang digunakan.

---

## 👤 Data Diri

* **LIMIT BALANCE**: Plafon kredit yang diberikan kepada nasabah (semakin tinggi semakin baik).
* **JENIS KELAMIN**:
  * `1` = Laki-laki
  * `2` = Perempuan
* **PENDIDIKAN**:
  * `1` = S2/S3
  * `2` = S1
  * `3` = SMA
  * `4` = Lainnya
* **STATUS PERNIKAHAN**:
  * `1` = Menikah
  * `2` = Single
  * `3` = Lainnya
* **USIA**: Usia nasabah (dalam tahun).

---

## 📆 Status Pembayaran

Menunjukkan status riwayat pembayaran nasabah selama 6 bulan terakhir:

* **September**: Status pembayaran bulan terbaru.
* **Agustus**: Status pembayaran bulan Agustus.
* **Juli**: Status pembayaran bulan Juli.
* **Juni**: Status pembayaran bulan Juni.
* **Mei**: Status pembayaran bulan Mei.
* **April**: Status pembayaran bulan terlama.

### 🎯 Arti Nilai Status Pembayaran

| Nilai | Status | Keterangan |
| :---: | :--- | :--- |
| **-2** | ✅ Sangat Baik | Bayar lebih |
| **-1** | ✅ Baik | Bayar tepat waktu |
| **0** | ⚠️ Cukup | Telat 1 bulan |
| **1** | ⚠️ Buruk | Telat 2 bulan |
| **2 s/d 8** | ❌ Sangat Buruk | Telat 3 s/d 9 bulan |

---

## 💰 Tagihan & Pembayaran

* **TAGIHAN**: Jumlah tagihan yang **HARUS** dibayar (dalam mata uang Dolar).
* **PEMBAYARAN**: Jumlah uang yang **BENAR-BENAR** dibayar oleh nasabah (dalam mata uang Dolar).

---

## 💡 Tips & Kesimpulan

> **Tips 1:** Bandingkan nilai **PEMBAYARAN** dengan **TAGIHAN**. Semakin mendekati atau melampaui jumlah tagihan, semakin baik performa nasabah.

> **Tips 2:** Nilai **STATUS PEMBAYARAN** positif (`0` hingga `8`) menandakan adanya keterlambatan. Semakin besar angkanya, semakin tinggi risiko keterlambatan.

> 📌 **Kesimpulan:** 
> Semakin kecil/negatif nilai **STATUS PEMBAYARAN** dan semakin besar rasio **PEMBAYARAN** terhadap **TAGIHAN**, maka profil kredit nasabah dinilai semakin **BAIK**.

---

📝 *Catatan: Seluruh nilai tagihan dan pembayaran dicatat dalam kurs Dolar (USD). Contoh: `1000` = $1,000 USD.*
