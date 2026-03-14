# Cyber Defense Grid (Next.js)

Frontend-ul din `High-Fidelity Web App Design` a fost migrat și integrat în aplicația principală Next.js (`App Router`) într-o structură modulară, curată și gata de rulare.

## Ready To Run

```bash
npm install
npm run dev
```

Aplicația pornește pe `http://localhost:3000`.

Verificări folosite pentru stabilitate:

```bash
npm run lint
npm run build
```

Ambele trec cu succes în starea curentă.

## Arhitectură

### 1) App Router (entry points)

- `app/page.tsx` -> landing page (`/`)
- `app/loading/page.tsx` -> analiză intermediară (`/loading`)
- `app/dashboard/page.tsx` -> dashboard final (`/dashboard`)
- `app/layout.tsx` -> metadata + shell comun
- `app/globals.css` -> tema globală, tokeni, fonturi, stiluri base

### 2) Feature module (modular frontend)

Toată logica de UI pentru produs este izolată în:

- `src/features/cyber-defense/pages/`
  - `LandingPage.tsx`
  - `LoadingState.tsx`
  - `Dashboard.tsx`
- `src/features/cyber-defense/components/`
  - `RecentThreats.tsx`
  - `ToxicityMeter.tsx`
  - `SitrepPanel.tsx`
  - `NetworkGraph.tsx`
  - `ChatPanel.tsx`

Acest design permite extindere simplă pe verticală (feature-based), fără să amesteci codul de prezentare cu infrastructura de routing.

### 3) Assets

- `public/assets/cyber-grid-bg.png` -> fundalul comun pentru ecrane.

Importurile Figma de tip `figma:asset/...` au fost înlocuite cu asset static din `public` pentru compatibilitate totală cu Next.js.

## Decizii Tehnice Importante

- S-a înlocuit `react-router` cu navigare nativă Next (`useRouter` din `next/navigation`).
- Componenta de graph (`react-force-graph-2d`) este încărcată dinamic cu `ssr: false` pentru a evita problemele de server rendering.
- Componentele interactive folosesc `"use client"` explicit.
- Folderul legacy `High-Fidelity Web App Design` este exclus din lint/typecheck pentru a păstra pipeline-ul aplicației principale curat.

## Dependințe Frontend Noi

- `lucide-react`
- `motion`
- `react-force-graph-2d`

Acestea sunt deja incluse în `package.json`.
