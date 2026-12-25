# InteriorSpaceCo React prototype

Requires Node.js 20.19+ or 22.12+ (or compatible newer LTS).

```
npm install
npm run dev
```
Open the local URL printed by Vite. `npm run build` creates dist; `npm run preview` serves it locally.

React + Vite + React Three Fiber / Three.js. The house is a procedural four-room cutaway, not a photorealistic architectural asset. Drag to orbit, scroll to zoom, click room labels or floor to focus the camera, and use Full house to return. Project detail opens the same sample house focused on its room. Logo files are in public; dark/light toggle switches branding.

All profiles, projects and opportunities are sample data. Forms are front-end demonstrations only; no authentication, persistence, booking, uploads, payments or certificates are implemented. Add a backend and storage before production. 3D assets and room layout are in src/House.jsx; navigation and sample data in src/main.jsx; styles in src/style.css.
