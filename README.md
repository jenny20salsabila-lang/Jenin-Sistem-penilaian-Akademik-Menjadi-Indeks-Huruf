#  Sistem Penilaian Akademik Otomatis (A–E Grading)

Aplikasi berbasis konsol (*Command Line Interface*) yang ditulis menggunakan bahasa pemrograman **Go (Golang)** untuk menghitung nilai akhir mahasiswa berdasarkan bobot komponen (Tugas, UTS, dan UAS), mengonversinya menjadi indeks huruf (`A` hingga `E`), serta menentukan status kelulusan secara otomatis.

**Nama Kelompok**
1. Jenny Salsabila - 103032500122 (IT 49-01)
2. Ranindya Amalia Syahira - 103032500020 (IT 49-01)

---

## Fitur Utama

### 1. Input Data & Komponen Nilai
* Mencatat identitas **Nama Pelajar** dan **Nama Mata Kuliah**.
* Menerima input nilai mentah (`0.0 - 100.0`) dan persentase bobot (`0 - 100%`) untuk tiga komponen penilaian: **Tugas**, **UTS**, dan **UAS**.
* Mendukung input data berulang dalam satu sesi program (`y/n`).

### 2. Validasi Bobot Otomatis
* Memastikan total persentase bobot (`Bobot Tugas + Bobot UTS + Bobot UAS`) tepat bernilai **100%**.
* Jika total bobot tidak sama dengan `100%`, program menampilkan pesan error dan berhenti otomatis (`os.Exit(1)`).

### 3. Kalkulasi Nilai Akhir & Konversi Indeks Huruf
Menghitung nilai akhir menggunakan rumus pembobotan:
`Nilai Akhir = (Nilai Tugas × Bobot Tugas%) + (Nilai UTS × Bobot UTS%) + (Nilai UAS × Bobot UAS%)`

Konversi nilai akhir ke indeks huruf dan status kelulusan mengikuti aturan berikut:

| Rentang Nilai Akhir | Indeks Huruf (Grade) | Status Kelulusan |
| :--- | :---: | :--- |
| `>= 85.0` | **A** | LULUS |
| `80.0 - 84.99` | **A-** | LULUS |
| `75.0 - 79.99` | **B+** | LULUS |
| `70.0 - 74.99` | **B** | LULUS |
| `55.0 - 69.99` | **C** | LULUS |
| `40.0 - 54.99` | **D** | TIDAK LULUS / REMEDIAL |
| `< 40.0` | **E** | TIDAK LULUS / REMEDIAL |

---

##  Teknologi & Struktur Data
* **Bahasa:** Go (Standard Library: `fmt`, `os`)
* **Struktur Data:** `struct` (`Penilaian`) dan `map[string]float64` (`BatasGrade`) untuk menyimpan ambang batas nilai indeks huruf.

---

##  Cara Menjalankan Program

1. **Pastikan Go sudah terinstal** di perangkat Anda:
   ```bash
   go version
