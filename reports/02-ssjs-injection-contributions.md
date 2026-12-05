# Laporan Temuan #2: Server-Side JS Injection via eval() pada Endpoint Contributions

**Severity:** High (CVSS 8.8)
**Lokasi:** `app/routes/contributions.js`, fungsi `handleContributionsUpdate`

## CVSS v3.1
| Metrik | Nilai |
|---|---|
| Attack Vector (AV) | Network |
| Attack Complexity (AC) | Low |
| Privileges Required (PR) | Low |
| User Interaction (UI) | None |
| Scope (S) | Unchanged |
| Confidentiality (C) | High |
| Integrity (I) | High |
| Availability (A) | High |

**Vector string:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`
**Skor: 8.8 (High)**

## Deskripsi
Fungsi `handleContributionsUpdate()` menggunakan `eval()` untuk mengonversi input kontribusi dari user menjadi angka, tanpa validasi tipe data. Akibatnya, server mengeksekusi ekspresi JavaScript apa pun yang dikirim user, bukan hanya membaca angka biasa.

## Langkah Reproduksi
1. Login sebagai `user1`
2. Buka menu **Contributions**
3. Di kolom **New Payroll Contribution Percent**, masukkan ekspresi matematika, misalnya `7*4`
4. Klik **Submit**
5. Nilai yang tersimpan menjadi **28%** — hasil perhitungan `eval("7*4")`, bukan error input tidak valid

## Bukti (PoC)
Sebelum patch, memasukkan `7*4` menghasilkan **28%**, membuktikan server mengeksekusi ekspresi JavaScript:

![Sebelum patch - eval menghasilkan 28](screenshots/before-ssjs-eval-28.png)

## Dampak
Server mengeksekusi kode JavaScript arbitrer yang dikirim user. Berpotensi disalahgunakan untuk denial-of-service (`while(1)`), membaca file sistem, atau mengeksekusi perintah lain di server.

## Perbaikan
Mengganti `eval()` dengan `parseInt()` agar input hanya diperlakukan sebagai angka, bukan dieksekusi sebagai kode.

```diff
- var preTax = eval(req.body.preTax);
- var afterTax = eval(req.body.afterTax);
- var roth = eval(req.body.roth);
+ var preTax = parseInt(req.body.preTax);
+ var afterTax = parseInt(req.body.afterTax);
+ var roth = parseInt(req.body.roth);
```

## Verifikasi
Setelah patch, memasukkan `7*3` di kolom Employee Pre-Tax menghasilkan **7%** — `parseInt` hanya membaca angka `7` di awal string dan berhenti pada karakter `*`, bukan menghitung hasil perkalian (`21`). Ini membuktikan `eval()` sudah tidak lagi digunakan:

![Sesudah patch - parseInt menghasilkan 7](screenshots/after-ssjs-parseint-7.png)

Server kini memperlakukan input sebagai angka saja, bukan ekspresi yang dieksekusi.