# Account Payable (AP) Invoice-Management-System
Project ini merupakan bagian dari Capstone Project Modul 1 untuk pembuatan aplikasi CRUD berbasis Python berupa Accounts Payable (AP) Invoice Management System. Melalui program ini, pengguna dapat melihat daftar invoice, menambahkan invoice baru, mengubah data invoice, menghapus data invoice yang ada, serta membuat aging report. 

## Data
Berikut deskripsi kolom pada tabel: 
| No | Nama Kolom | Type | Range / Constraint | Deskripsi |
| :---: | :--- | :---: | :--- | :--- |
| 1 | `Vendor Name` | `str` | Minimal mengandung 1 huruf (`isalpha`) | Nama vendor atau pemasok |
| 2 | `Invoice No.` | `str` | Minimal mengandung 1 angka (`isnumeric`) | Nomor referensi invoice |
| 3 | `Date` | `date` | Format `DD-MM-YYYY` (`<= Due Date`) | Tanggal penerbitan invoice |
| 4 | `Due Date` | `date` | Format `DD-MM-YYYY` (`>= Date`) | Tanggal jatuh tempo pembayaran invoice |
| 5 | `Total` | `float` | `> 0` | Total tagihan invoice |
| 6 | `Paid` | `float` | `0 <= Paid <= Total` | Jumlah tagihan yang sudah dibayarkan |
| 7 | `Outstanding` | `float` | `Total - Paid` (otomatis) | Sisa tagihan yang belum dibayarkan |
| 8 | `Status` | `str` | `Fully Paid` / `Partially Paid` / `Not Paid` (otomatis) | Status pembayaran invoice |

## Fitur Utama
### 1. Show Invoice List (show_invoice): 
Menampilkan seluruh data invoice dalam tabel yang rapi beserta nomor Index sebagai acuan untuk proses update atau delete.
### 2. Add Invoice (add_invoice): 
Menambahkan data invoice baru dengan validasi format tanggal, nama vendor, nomor invoice, nominal pembayaran, serta perhitungan otomatis Outstanding dan Status.
### 3. Update Invoice Information (update_invoice): 
Memperbarui kolom tertentu (1–6) pada invoice yang dipilih dan otomatis memperbarui Outstanding serta Status.
### 4. Delete Vendor Invoice (delete_invoice): 
Menghapus data invoice berdasarkan nomor Index dengan konfirmasi Yes/No.
### 5. AP Aging Report (aging_report): 
Menampilkan ringkasan saldo terutang per vendor berdasarkan kelompok umur piutang/utang (Current, 1-30 Days, 31-60 Days, 61-90 Days, Over 90 Days). 
### 6. Exit Program (exit_program): 
Keluar dari aplikasi dengan konfirmasi pengguna.
