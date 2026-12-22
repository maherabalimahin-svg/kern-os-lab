# KERN — Operating Systems Laboratory

An interactive visualizer for four core OS topics. It runs entirely in the browser, with no backend.

| Module | Algorithms |
| --- | --- |
| CPU Scheduling | FCFS, SJF, SRTF, Round Robin (time quantum), Priority (non-preemptive) |
| Page Replacement | FIFO, LRU, Clock (second chance), Optimal — frame grid, hit/fault marks, Belady's anomaly check |
| Disk Scheduling | FCFS, SSTF, SCAN, LOOK, C-SCAN, C-LOOK — seek-path chart (Recharts) |
| Banker's Algorithm | Avoidance: safety proof, safe sequence, resource-request test. Detection: which processes are deadlocked, and why |

Built with React 19, Vite 7, Tailwind CSS 4, and Recharts 3.

## Run locally

Requires **Node.js 20.19+ or 22.12+** (Vite 7 requirement).

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # production build -> dist/index.html
npm run preview   # serve the production build
```

The build is a single `dist/index.html`. Images, CSS, and JS are inlined by `vite-plugin-singlefile`. Fonts load from Google Fonts at runtime; offline, the page falls back to system fonts.

## Share a problem

Every tab has a **Copy link** button. The link opens the same tab, policy, and numbers for whoever clicks it:

```text
https://your-site/#tab=cpu&policy=rr&quantum=2&jobs=0-5-2-P1_1-3-1-P2&end
```

- The problem is stored in the link itself, after the `#`. Browsers never send that part to a server, and nothing is saved anywhere.
- Numbers in a row are joined with `-` and rows with `_`. A job is arrival-burst-priority-name, so links can also be written by hand.
- A link that was cut short is refused with a message, not opened as a different problem.
- Links point at the site they were copied from. Copy them from your permanent address, because links to a temporary deployment stop working when it expires.

## Deploy to Vercel

The repo includes `vercel.json`. It pins the framework (Vite), the install command (`npm ci`), the build command (`npm run build`), and the output directory (`dist`).

### Option A — GitHub + Vercel dashboard

1. Create an empty repository on GitHub, then push this folder to it. `.gitignore` already excludes `node_modules/` and `dist/`.

   ```bash
   git init
   git add .
   git commit -m "KERN OS visualizer"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```

2. On vercel.com choose **Add New → Project** and import the repository.
3. Leave the detected settings as they are and click **Deploy**. Every later push to the main branch redeploys. Pull requests get preview URLs.

### Option B — Vercel CLI

```bash
npx vercel          # logs in, links the project and deploys it
npx vercel --prod   # deploys to production
```

### Option C — A quick public link, no account

- **Browser:** run `npm run build`, then drag `dist/index.html` onto [vercel.com/drop](https://vercel.com/drop).
- **Terminal:** `npx vercel deploy --temporary`

These links are public and expire unless you claim them (after 60 minutes, when this was written). The claim link controls the project, so don't share it.

The Vercel CLI in options B and C needs Node.js 22 or newer.

No environment variables are required, and Vercel's default Node.js version works. After deploying, you can run the smoke test below against the live URL.

## Verification scripts (optional, not used by the build)

- `scripts/verify.ts` checks the algorithms against textbook answers (Galvin page string, disk queue, banker's example, RR/SRTF traces).

  ```bash
  npx esbuild scripts/verify.ts --bundle --platform=node --format=esm --outfile=/tmp/verify.mjs && node /tmp/verify.mjs
  ```

- `scripts/smoke.mjs` uses a headless browser to exercise every tab and its controls, in both themes, at desktop and phone widths.

  ```bash
  npm install --no-save playwright && npx playwright install chromium
  npm run build
  node scripts/smoke.mjs                               # tests dist/index.html
  node scripts/smoke.mjs https://your-app.vercel.app   # tests the live site
  ```

## Modelling assumptions

- CPU: single processor, CPU-bound jobs, no context-switch cost. In Round Robin, arrivals during a quantum are enqueued before the preempted process.
- Paging: frames start empty, so the first loads are compulsory faults. Optimal is a lower bound, not a real policy.
- Disk: cost is cylinder distance only. Edge travel (SCAN) and return jumps (C-SCAN, C-LOOK) are counted.
- Banker's: always picks the lowest-index process that can finish. Other safe orders may exist. An unsafe state is not proof of deadlock.
- Deadlock detection: uses current requests, not maximum claims. A process that holds nothing is never counted as deadlocked.
