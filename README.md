# Ward V3 — Outpatient Manual BP Assessment Suite (Static WebGL2 Release)

This folder (`dist/`) is a **self-contained, zero-backend static bundle** built for free hosting on **GitHub Pages** (single-threaded WebGL2 — no custom `COOP`/`COEP` headers or server required).

Keep your main source repository **private**, and publish **only** the contents of this `dist/` folder to a separate free **public** GitHub repository so clinicians, students, and OSCE examiners can launch both the 3D simulator and the instructor dashboard directly in any modern browser.

---

## Publish to GitHub Pages in 30 Seconds

### 1. Create an empty public repository on GitHub
Create a new **Public** repository on GitHub (for example, `ward-v3-opd-bp-demo`) — leave it empty (do **not** initialize with a README or `.gitignore`).

### 2. Push this `dist/` directory to `main`
From inside this `dist/` folder, run:

```bash
git init -b main
git add .
git commit -m "Publish Ward V3 Outpatient Manual BP WebGL2 release"
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

> Replace `<user>` with your GitHub username/organization and `<repo>` with your public repository name.  
> Every file in this bundle is under GitHub's 100 MiB file limit (`index.wasm` ≈ 37.7 MiB, `index.pck` ≈ 28.6 MiB), and `.nojekyll` is already included.

### 3. Enable GitHub Pages
1. Open your repository on GitHub and go to **Settings → Pages**.
2. Under **Build and deployment → Source**, select **Deploy from a branch**.
3. Set **Branch** to `main` and folder to `/ (root)`, then click **Save**.
4. Wait ~60 seconds for GitHub Pages to finish deploying.

---

## Live URLs

- **3D WebGL2 Clinical Simulator:**  
  `https://<user>.github.io/<repo>/`
- **Zero-Backend OSCE Instructor Dashboard:**  
  `https://<user>.github.io/<repo>/dashboard/`

---

## Notes
- **Browser requirements:** Desktop Chrome, Edge, Firefox, or Safari with WebGL2 enabled.
- **Audio & Pointer Lock:** Click **`Begin Shift ->`** inside the simulator to unlock WebAudio (5-phase Korotkoff sounds) and first-person mouse look.
- **Zero backend:** No API server, database, or custom HTTP headers are needed; all clinical simulation and OSCE dashboard tools run 100% client-side.
