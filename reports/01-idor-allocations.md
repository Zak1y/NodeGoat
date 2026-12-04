# Laporan Temuan #1: IDOR pada Endpoint /allocations/:userId

**Severity:** Medium (CVSS 6.5)
**Lokasi:** `app/routes/allocations.js`, fungsi `displayAllocations`

## CVSS v3.1
| Metrik | Nilai |
|---|---|
| Attack Vector (AV) | Network |
| Attack Complexity (AC) | Low |
| Privileges Required (PR) | Low |
| User Interaction (UI) | None |
| Scope (S) | Unchanged |
| Confidentiality (C) | High |
| Integrity (I) | None |
| Availability (A) | None |

**Vector string:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N`
**Skor: 6.5 (Medium)**

## Deskripsi
Endpoint `/allocations/:userId` mengambil `userId` langsung dari parameter URL (`req.params`) tanpa memverifikasi apakah user yang login berhak mengakses data tersebut. Akibatnya, user yang login bisa melihat data alokasi aset finansial milik user lain, termasuk akun admin, hanya dengan mengganti angka ID di URL.

## Langkah Reproduksi
1. Login sebagai `user1` / `User1_123`
2. Buka `http://localhost:4000/allocations/1` → menampilkan data **Node Goat Admin**
3. Buka `http://localhost:4000/allocations/2` → menampilkan data **John Doe** (user1 sendiri)
4. Tidak ada validasi yang mencegah user1 mengakses ID lain

## Bukti (PoC)
Mengakses `/allocations/1` menampilkan data milik user lain (Node Goat Admin), padahal yang login adalah user1. Panel Network menunjukkan Request URL `/allocations/1` dengan Status Code 304:

![Sebelum patch - data admin bocor](screenshots/before-idor-admin-data.png)

Mengakses `/allocations/2` menampilkan data John Doe:

![Sebelum patch - allocations 2](screenshots/before-allocations-2.png)

## Dampak
Kebocoran data finansial sensitif (persentase alokasi saham, dana, obligasi) milik seluruh karyawan, termasuk admin, ke user biasa mana pun yang login.

## Perbaikan
Mengambil `userId` dari sesi login (`req.session`) alih-alih dari parameter URL, sehingga data yang ditampilkan selalu sesuai pemilik sesi.

```diff
- const { userId } = req.params;
+ const { userId } = req.session;
```

## Verifikasi
Setelah patch diterapkan, mengakses `/allocations/1` (ID yang sama persis seperti temuan awal) tetap menampilkan data user yang login (John Doe), bukan lagi data admin:

![Sesudah patch - allocations 1](screenshots/after-allocations-1.png)

Begitu juga `/allocations/2` tetap konsisten menampilkan John Doe:

![Sesudah patch - allocations 2](screenshots/after-allocations-2.png)

IDOR pada endpoint ini terbukti sudah tertutup.

**Commit:** `b9df993` pada branch `patching`, fork https://github.com/Zak1y/NodeGoat