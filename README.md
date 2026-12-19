# Demo VSP Hitachi Storage: Provisioning LUN ke Host VMware

Demo interaktif berbasis web untuk simulasi provisioning LUN pada **Hitachi VSP Storage** menggunakan **Hitachi Storage Navigator**.

**Jalankan demo langsung di browser:** https://andreassandhi.github.io/hitachi-vsp-lun-lab/

Atau buka `index.html` secara lokal (dapat berjalan offline tanpa internet). Demo terdiri dari **27 langkah** yang mencakup:
1. **Login** ke Hitachi Storage Navigator
2. **Host Group** — pembuatan Host Group, pemilihan Host Mode (`21 [VMware Extension]`), Host Mode Options, pendaftaran HBA WWN, serta pemilihan port multipath (`CL3-E` & `CL4-E`)
3. **Verifikasi** — pengecekan status task pembuatan Host Group
4. **LDEV** — pembuatan Virtual Volume (Dynamic Provisioning) dari pool `HDT_Pool0`
5. **LUN Path** — pemetaan 2 LDEV ke 2 port Host Group (4 path) dan pemeriksaan LUN ID
6. **Selesai** — pemantauan task `Create LDEVs` hingga LUN siap digunakan di host VMware

## Panduan Navigasi

| Tombol | Fungsi |
|---|---|
| Panah kanan / Spasi / Enter / klik kotak kuning | Langkah berikutnya (mendukung presenter remote) |
| Panah kiri / Backspace | Kembali ke langkah sebelumnya |
| `F` | Layar penuh (hanya menampilkan layar console; tekan `F` atau `Esc` untuk keluar) |
| `H` | Sembunyikan/tampilkan penanda (console tampil polos) |
| `Z` | Zoom 2x ke area yang diklik |
| `N` | Tampilkan/sembunyikan catatan presenter |
