# Davin Simamora — Portofolio

Portofolio pribadi statis: HTML, CSS, dan JavaScript vanilla. Tanpa proses build.

## Struktur

```
index.html      — halaman utama
styles.css      — gaya (tema gelap/terang)
script.js       — interaksi (menu, tema, animasi reveal, counter)
assets/         — foto & aset gambar
```

## Jalankan lokal

Buka `index.html` langsung di browser, atau jalankan server statis:

```bash
npx serve .
```

## Deploy ke Vercel

1. Push repository ini ke GitHub.
2. Buka [vercel.com/new](https://vercel.com/new) → import repository.
3. Framework: **Other** (otomatis terdeteksi), tanpa build command, output directory `.`.
4. Deploy.
