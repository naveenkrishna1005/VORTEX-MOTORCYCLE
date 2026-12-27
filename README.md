# VORTEX Motoworks — 3D Motorcycle Showroom

Interactive Next.js 16 + Three.js / React Three Fiber superbike showroom with a Draco-compressed CAD-grade 3D configurator, scroll-driven GSAP + Lenis transitions, 3D showcase tunnel, rider reels lightbox, and functional cart/test-ride/trade-in flows.

## Local Development

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Production Build

```bash
npm run build
npm start
```

## Deploy to Vercel

### Option 1 — Vercel Dashboard (via GitHub)
1. Push this folder to a new GitHub repository (`git init && git add . && git commit -m "Initial commit"` then push).
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Keep the default Next.js preset (`Build Command: npm run build`, `Output Directory: .next`) and click **Deploy**.

### Option 2 — Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

`vercel.json` is pre-configured with `model/gltf-binary` and `application/wasm` headers plus immutable long-term caching for `/models`, `/draco`, and `/images`.

## Attribution

- Base 3D superbike geometry (`public/models/vortex-superbike.glb`, Draco-compressed, third-party brand logo decals stripped) adapted under **CC-BY-4.0** (`http://creativecommons.org/licenses/by/4.0/`) from ROY (`https://sketchfab.com/roy.gearloft.in`).
