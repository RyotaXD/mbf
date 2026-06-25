# Multi brute force facebook

Skrip ini adalah alat otomatisasi untuk melakukan pengujian keamanan akun Facebook (Brute Force). Alat ini dibuat untuk tujuan edukasi dan pemahaman mengenai bagaimana mekanisme login dan autentikasi pada platform media sosial bekerja.

## Fitur
* Mendukung metode crack dari ID Publik.
* Mendukung crack secara massal.
* Pengecekan otomatis hasil (OK/CP).
* Menggunakan User-Agent random.

## Menggunakan
* Menggunakan module
* requests
* mechanize
* studiomask
* futures
* bs4

```bash
git clone https://github.com/RyotaXD/mbf
cd mbf
pip install requests mechanize bs4 futures studiomask
chmod +x mbf
./mbf
