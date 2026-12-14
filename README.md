# Personal Website

Repository untuk website pribadi menggunakan GitHub Pages.

## Status setup

- [x] File `index.html` sebagai halaman awal.
- [ ] Aktifkan GitHub Pages dari branch `main`, folder `/(root)`.
- [ ] Siapkan domain kustom.
- [ ] Tambahkan domain kustom di GitHub Pages.
- [ ] Arahkan DNS domain ke GitHub Pages melalui Cloudflare.
- [ ] Aktifkan HTTPS setelah DNS tervalidasi.

## Aktifkan GitHub Pages

1. Buka **Settings → Pages** pada repository ini.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
4. Tunggu deployment selesai di tab **Actions**.
5. Situs user dapat diakses melalui `https://adrnhvis.github.io/`.

## Hubungkan domain melalui Cloudflare

Lakukan setelah memiliki domain sendiri dan domain tersebut berhasil ditambahkan ke akun Cloudflare.

Di **GitHub → Settings → Pages → Custom domain**, masukkan domain yang akan digunakan. Setelah itu, buat DNS record berikut di Cloudflare.

### Jika menggunakan domain utama (apex), misalnya `example.com`

| Type | Name | Target |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |

### Jika menggunakan www

| Type | Name | Target |
|---|---|---|
| CNAME | www | adrnhvis.github.io |

Untuk verifikasi dan penerbitan sertifikat awal, atur record GitHub Pages menjadi **DNS only** (awan abu-abu) di Cloudflare. Jangan aktifkan proxy oranye sebelum konfigurasi domain dan HTTPS GitHub Pages tervalidasi.

Setelah DNS check berhasil di GitHub Pages, aktifkan **Enforce HTTPS**. Propagasi DNS dan penerbitan sertifikat bisa membutuhkan waktu.

> Jangan membuat file `CNAME` atau mengisi Custom domain dengan domain contoh. Lakukan setelah domain final benar-benar kamu miliki. Nama domain yang dipilih harus sama persis di GitHub Pages dan DNS.

## Referensi resmi

- [GitHub Pages](https://docs.github.com/en/pages)
- [Mengatur custom domain GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
- [Memverifikasi domain GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain)
- [Cloudflare DNS](https://developers.cloudflare.com/dns/)
