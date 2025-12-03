# Website Gunner Heat PC

Website panduan lengkap untuk game Gunner Heat PC, mencakup gameplay basics, sistem kendaraan, dan strategi untuk mengalahkan tim lawan.

## Teknologi

- **Framework**: SvelteKit 2.49.1 (versi terbaru)
- **Language**: TypeScript
- **Deployment**: Vercel
- **Styling**: Custom CSS dengan dark theme

## Fitur Website

- **Home**: Pengenalan game dan fitur utama
- **Gameplay**: Panduan gameplay basics, mekanik inti, dan tips pemula
- **Vehicles**: Sistem kendaraan lengkap (MBT, IFV, Light Tanks) dan cara mengoperasikannya
- **Strategies**: Taktik dan strategi untuk memenangkan pertempuran

## Development

Install dependencies:

```bash
npm install
```

Jalankan development server:

```bash
npm run dev
```

Atau buka langsung di browser:

```bash
npm run dev -- --open
```

## Building

Untuk membuat production build:

```bash
npm run build
```

Preview production build:

```bash
npm run preview
```

## Deployment ke Vercel

Website ini sudah dikonfigurasi dengan `@sveltejs/adapter-vercel` untuk deployment di Vercel.

### Cara Deploy:

1. Push repository ke GitHub
2. Import project di [Vercel](https://vercel.com)
3. Vercel akan otomatis detect SvelteKit dan deploy

Atau gunakan Vercel CLI:

```bash
npm i -g vercel
vercel
```

### Konfigurasi

- `svelte.config.js` - Configured dengan Vercel adapter (runtime: nodejs20.x)
- `vercel.json` - Konfigurasi deployment Vercel

## Struktur Project

```
src/
├── routes/
│   ├── +layout.svelte          # Layout utama dengan navigasi
│   ├── +page.svelte             # Halaman home
│   ├── gameplay/
│   │   └── +page.svelte         # Halaman gameplay
│   ├── vehicles/
│   │   └── +page.svelte         # Halaman sistem kendaraan
│   └── strategies/
│       └── +page.svelte         # Halaman strategi
└── lib/
    └── assets/
```

## Catatan

Website ini adalah panduan tidak resmi untuk game Gunner Heat PC. Konten dibuat untuk membantu pemain memahami mekanik game dan meningkatkan skill mereka.

