# MedGraph X-Ray

Responsive, touch-friendly medical study dashboard for MDS210 Cell Biology and BCH212 Medical Biochemistry.

## Run locally
```bash
npm install
npm run dev
```
Open the Vite URL shown in your terminal. Build for production with `npm run build`.

## Deploy to Vercel
1. Push this folder to a GitHub repository.
2. Import the repository in Vercel.
3. Framework preset: **Vite**. Build command: `npm run build`; output directory: `dist`.
4. Deploy.

## Features
- Cytoscape.js graph: drag nodes, pinch/scroll zoom, tap a node to open it.
- `[[node-id]]` references create graph edges and clickable note links.
- Subject filter, add node, CSV export.
- Comparison workspace, Three.js interactive DNA fallback viewer.
- Image occlusion: upload an image and drag to create answer masks; save the set in localStorage.
- Typing recall and flashcard flip; recall attempts update node mastery progress.
- Topic notes and progress are stored locally in the browser.

## Notes
- The included `public/data.json` is a starter data file for editing/exporting your curriculum. The app ships with an embedded fallback dataset so it works immediately without a fetch step.
- All localStorage data is device/browser-specific. Export CSV regularly for backups.
- For production image occlusion, consider storing uploaded images in IndexedDB rather than localStorage; large image data URLs may exceed browser storage limits.
- Three.js viewer renders a stylized DNA fallback and supports local `.glb` / `.gltf` uploads through Three.js `GLTFLoader`.
