# VR storefront

An electronics store built with Vite, React, TypeScript, Three.js (React Three Fiber and drei), GSAP ScrollTrigger, and Lenis.

## Install

    npm install

## Run locally

    npm run dev

Open http://localhost:5173.

## Build and preview

    npm run build
    npm run preview

The static output goes to `dist/`.

## Deploy to GitHub Pages

The workflow in `.github/workflows/deploy.yml` builds the site and publishes it on every push to `main`.

1. Use the repository `https://github.com/rajamalla1912-lang/vr-wed`. It must be empty, with no README, .gitignore, or license.
2. From this folder, push the project as the repository root:

       git init -b main
       git add .
       git commit -m "Initial commit: VR storefront"
       git remote add origin https://github.com/rajamalla1912-lang/vr-wed.git
       git push -u origin main

3. On GitHub, open Settings → Pages and set Build and deployment → Source to **GitHub Actions**.
4. Watch the Actions tab. When the deploy job finishes, the site is live at `https://rajamalla1912-lang.github.io/vr-wed/`.

The base path is set automatically in `vite.config.ts` when the workflow runs. If you rename the repository, update the site URLs listed under Where to edit.

## Other hosts

Any static host works: Netlify, Vercel, Cloudflare Pages, or S3 with CloudFront.

- Build command: `npm run build`
- Output directory: `dist`
- The site URLs in `index.html`, `public/robots.txt`, and `public/sitemap.xml` already point to `https://rajamalla1912-lang.github.io/vr-wed/`. If you add a custom domain, update them. Before launch, also replace `hello@example.com` and add `public/og.png`.

## Where to edit

- **Products, prices, categories:** `src/data.ts`. To show a photo, add the file to `public/products/` and set `image: '/products/<id>.webp'`.
- **Colors and type:** the `@theme` block in `src/index.css`.
- **3D model:** `Headset` in `src/Scene.tsx`. To use a GLB, load it with `useGLTF` from drei. Compress it first, for example with `npx @gltf-transform/cli optimize in.glb out.glb --compress meshopt`.
- **Checkout:** the demo handler in the cart drawer in `src/App.tsx`, marked INTEGRATION SLOT. Connect a payment provider there before taking real orders.

## Behavior notes

- **Reduced motion:** the headset holds one pose. Smooth scrolling, scroll scrubbing, and the intro animation are turned off.
- **Touch devices:** the page scrolls natively and the headset does not respond to drag, so the page never fights the finger.
- **Static fallback:** without WebGL, or on devices with fewer than 4 cores or less than 4 GB of memory, a static illustration replaces the 3D scene.
- **Performance:** the 3D scene is lazy-loaded and stops rendering when the hero is off-screen or the tab is hidden.
