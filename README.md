# Percobaan 2 – Jaringan Komputer

Dokumen ini berisi penjelasan singkat mengenai Percobaan 2 serta kelengkapan pengumpulan tugas sesuai instruksi:  
- Video penjelasan Percobaan 2 yang diunggah ke YouTube  
- File Packet Tracer  
- Dua screenshot (ping belum berhasil & ping berhasil)

---

##  Video Penjelasan
Video penjelasan Percobaan 2 dapat dilihat pada link berikut:

**YouTube:** https://youtu.be/pKsbTTQ5imo

---

## Penjelasan Singkat
Pada percobaan ini dilakukan pembuatan jaringan dasar menggunakan 1 router, 1 switch, dan 2 PC sesuai topologi pada modul. Setiap perangkat dikonfigurasi berdasarkan addressing table yang diberikan. Percobaan dimulai dengan menghubungkan perangkat dan memberikan alamat IP statis pada PC-A dan PC-B. Pada tahap awal, ping belum berhasil karena router belum dikonfigurasi, sehingga traffic antar-subnet belum dapat dirutekan.

Setelah itu router R1 dikonfigurasi dengan:

- Hostname, password, dan banner
- Menonaktifkan DNS lookup
- Mengaktifkan IPv4 dan IPv6
- Memberikan IPv4 & IPv6 pada interface G0/0/0 dan G0/0/1
- Mengaktifkan interface (no shutdown)
- Mengaktifkan IPv6 routing

Switch S1 juga dikonfigurasi dengan hostname, IP pada VLAN 1, dan default gateway.

Setelah seluruh konfigurasi selesai, konektivitas diuji kembali. Ping berhasil dilakukan antara PC-A dan PC-B, menandakan konfigurasi router dan switch sudah benar serta seluruh perangkat berada dalam satu jaringan yang terhubung melalui routing.

---

