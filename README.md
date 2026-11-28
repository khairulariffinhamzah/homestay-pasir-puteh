# 🏠 Rumah Sewa Pasir Puteh

Landing page homestay / rumah sewa di Pasir Puteh, Kelantan — 3 bilik tidur, 2 bilik air, parking 5 kereta, RM200/malam.

Static site satu fail: `index.html` (tiada build diperlukan).

## Butiran

| Item | Value |
|------|-------|
| Harga | RM200 / malam |
| Bilik | 3 bilik tidur, 2 bilik air |
| Parking | 5 kereta |
| Lokasi | 3km dari Bandar Baru Pasir Puteh |
| Check-in | 3:00 PM |
| Check-out | 12:00 PM |
| WhatsApp | 60123415332 |

---

## Deploy ke Cloudflare Pages

### Kaedah 1 — Git integration (disyorkan)

1. Pergi ke https://dash.cloudflare.com → **Workers & Pages**.
2. **Create application** → tab **Pages** → **Import an existing Git repository**.
3. Pilih repo `homestay-pasir-puteh` → **Begin setup**.
4. Set:

   | Setting | Value |
   |---------|-------|
   | Production branch | `main` |
   | Framework preset | *None* |
   | Build command | `exit 0` |
   | Build output directory | `/` (root) |

5. **Save and Deploy**.

Laman akan live di `https://homestay-pasir-puteh.pages.dev`.
Setiap push ke `main` akan auto-deploy semula.

### Kaedah 2 — Direct Upload guna Wrangler

```bash
git clone https://github.com/khairulariffinhamzah/homestay-pasir-puteh.git
cd homestay-pasir-puteh

npx wrangler login
npx wrangler pages project create homestay-pasir-puteh --production-branch main
npx wrangler pages deploy . --project-name=homestay-pasir-puteh
```

> Nota: projek Direct Upload **tidak boleh** ditukar ke Git integration kemudian. Guna Kaedah 1 jika mahu auto-deploy dari GitHub.

### Custom domain

Selepas deploy: **Pages project → Settings → Domains → Add custom domain**.

---

## Deploy ke GitHub Pages (alternatif)

Repo ini juga ada branch `gh-pages` untuk GitHub Pages:

`https://khairulariffinhamzah.github.io/homestay-pasir-puteh/`
