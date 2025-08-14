# DOGDAY Landing

Proyecto listo para desplegar en **Vercel** (Vite + React + Tailwind).

## Correr localmente
```bash
npm i
npm run dev
```

## Build de producción
```bash
npm run build
npm run preview
```

## Deploy en Vercel (sin Git, por arrastrar y soltar)
1. Ve a https://vercel.com/new
2. Click en **'Deploy Project'** > **'Import...'** > **'Select a Project'** > **'Add New...'** y elegí **'Drag & Drop'**.
3. Arrastrá el ZIP de este proyecto.
4. En **Build Command**: `npm run build`
5. En **Output Directory**: `dist`
6. Deploy y listo.

> Si preferís con GitHub, subí este repo y en Vercel elegí **'Import Git Repository'**.
