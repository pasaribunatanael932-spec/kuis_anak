# Kuis Tata Surya (versi web)

Buka `index.html` (atau link GitHub Pages) lalu klik **Klik untuk mulai**.

## Cara upload ke GitHub Pages
1. Buat repository baru di GitHub (Public).
2. Upload **seluruh isi folder ini** ke root repository:
   `index.html`, `style.css`, `main.js`, `project.js`, `.nojekyll`, dan folder `assets/`.
   - Upload lewat browser dibatasi 100 file per sekali upload. Folder `assets/` berisi 116 file,
     jadi upload dua kali (mis. 60 file, lalu sisanya), atau pakai GitHub Desktop / git:
     ```
     git init && git add . && git commit -m "kuis tata surya"
     git branch -M main
     git remote add origin https://github.com/USERNAME/NAMA-REPO.git
     git push -u origin main
     ```
3. Buka **Settings → Pages → Build and deployment**, pilih *Deploy from a branch*, branch `main`, folder `/ (root)`, lalu Save.
4. Tunggu 1–2 menit, lalu buka `https://USERNAME.github.io/NAMA-REPO/`.

Pastikan `index.html` berada langsung di root repository (bukan di dalam subfolder).
