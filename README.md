# DLSTORY Digital Video Studio AI Pro

Skill DLstory untuk memproduksi cerita dan video AI berbahasa Indonesia, dari ide sampai paket produksi siap pakai.

**Edisi:** Ultimate Auto Production — Professional Master Character & Voice Lock

## Fitur Utama

- **Dashboard dan perintah** (`/start`, `/fullproduction`, `/continue`, dan lainnya).
- **Dynamic Category Engine** untuk kombinasi genre, tema, latar, dan konflik.
- **Character Reference Engine:** unggah beberapa foto referensi per karakter, dengan pelabelan (REF-001-A, dst.), analisis hanya pada ciri yang terlihat, dan paket referensi ringkas per adegan.
- **Master Character Bible, Character Sheet, dan Character Lock** untuk konsistensi visual.
- **Voice Lock Engine:** kunci suara Narator (NAR-001) dan Dialog per karakter (VOICE-CHAR-001). Identitas suara terkunci, sedangkan emosi, tempo, dan volume menyesuaikan cerita lewat Voice Adaptation Map.
- **Storyboard, Location Sheet, prompt gambar, dan prompt video** per adegan.
- **Musik, efek suara, dan panduan editing** (CapCut, VN, Alight Motion, Premiere Pro, DaVinci Resolve).
- **Quality Control dan Project Continuity** untuk menjaga konsistensi sepanjang proyek.

> Skill ini menghasilkan **prompt dan paket produksi**. Skill tidak merender gambar, video, atau audio, dan Character Lock serta Voice Lock adalah panduan konsistensi, bukan jaminan hasil identik di setiap aplikasi AI.

## Struktur Repositori

```text
dlstory-video-studio-skill/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── dlstory-video-studio/
        ├── SKILL.md                      # identitas, dashboard, alur, perintah, aturan
        └── references/
            ├── kategori-dan-konfigurasi.md
            ├── referensi-karakter.md
            ├── karakter-bible-sheet-lock.md
            ├── lokasi-storyboard.md
            ├── prompt-gambar-video.md
            ├── voice-lock.md
            ├── audio-editing.md
            └── qc-kontinuitas.md
```

`SKILL.md` dibuat ringkas, sedangkan detail tiap tahap dimuat dari folder `references/` hanya saat diperlukan.

## Instalasi

**Claude Code**

Salin folder skill ke direktori skill pribadi atau proyek:

```bash
# Pribadi (semua proyek)
cp -r skills/dlstory-video-studio ~/.claude/skills/

# Khusus satu proyek
mkdir -p .claude/skills && cp -r skills/dlstory-video-studio .claude/skills/
```

**Claude.ai**

Kompres folder `dlstory-video-studio` menjadi ZIP (folder skill berada di akar ZIP), lalu unggah melalui pengaturan Skills. Lokasi menu dapat berbeda antarversi aplikasi.

## Cara Pakai

1. Ketik `/start` untuk membuka dashboard.
2. Ketik `/fullproduction` untuk menjalankan seluruh tahap produksi.
3. Unggah foto referensi lalu ketik `/reference`, atau pilih menu **Referensi Karakter**.
4. Ketik `/voicelock` untuk mengatur kunci suara Narator dan Dialog.
5. Jika output terpotong, ketik `/continue`.

Daftar lengkap perintah ada di `skills/dlstory-video-studio/SKILL.md`.

## Publikasi ke GitHub

```bash
cd dlstory-video-studio-skill
git init
git add .
git commit -m "Rilis awal: DLSTORY Digital Video Studio AI Pro"
git branch -M main
git remote add origin https://github.com/USERNAME/dlstory-video-studio-skill.git
git push -u origin main
```

Ganti `mamatreborn` dengan nama akun GitHub Anda, dan buat repositori kosong bernama `dlstory-video-studio-skill` terlebih dahulu di GitHub.

## Privasi dan Etika

- Gunakan hanya foto yang Anda miliki atau yang Anda punya izin untuk memakainya.
- Skill tidak mengidentifikasi orang dari wajah pada foto.
- Deskripsi suara bersifat orisinal. Jangan meniru suara orang nyata atau tokoh publik tanpa izin.

## Lisensi

MIT. Lihat berkas `LICENSE`.
