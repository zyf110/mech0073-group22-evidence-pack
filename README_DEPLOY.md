# Prototype Evidence Pack — Deployment Guide
**MECH0073 Group 22 · Portable Ultraclean Airflow Canopy**

---

## 中文速读（给部署的人）

- 这是一个**纯静态网站**（只有 HTML/CSS/JS + 图片/视频/模型文件），没有后端、没有数据库。
- **所有图片/视频/模型的引用都是相对路径**（例如 `img/...`、`media/...`、`models/...`）。**没有任何绝对路径、电脑用户名或机器名**，所以换任何电脑、任何系统、任何服务器都能正常显示——前提是**保持文件夹结构不变**（不要把 `index.html` 移出这个文件夹，也不要重命名里面的子文件夹）。
- **必须通过 HTTP(S) 访问**（用服务器打开），不要直接双击 `index.html`。原因：3D 零件查看器会去读取 `.stl` 文件，浏览器在 `file://` 下会拦截这种读取。其它内容双击也能看，但 3D 查看器需要服务器。
- 本地快速预览：在本文件夹里运行 `python3 -m http.server`，然后浏览器打开 `http://localhost:8000`。

---

## What this is

A single-page static website (`index.html`) plus its asset folders. No server-side code,
no build step, no dependencies to install — everything (including the three.js library used
by the 3D viewer) is bundled locally inside this folder.

## How to deploy

Pick any **static** host and upload the **entire folder** (keep the structure intact):

| Host | How |
|------|-----|
| GitHub Pages | push this folder to a repo, enable Pages on the branch/root |
| Netlify / Vercel / Cloudflare Pages | drag-and-drop this folder, or point it at the repo. No build command. Publish directory = this folder |
| Nginx / Apache | copy this folder into the web root; serve `index.html` |
| Amazon S3 (static website) | upload the folder, enable static website hosting |

**Local preview / quick test:**

```bash
# run inside this folder (the one containing index.html)
python3 -m http.server 8000
# then open http://localhost:8000  in a browser
```

> ⚠️ **Serve over HTTP(S), do not open `index.html` by double-click (`file://`).**
> Everything works over `file://` **except** the interactive 3D model viewer, because browsers
> block the local `.stl` file requests it makes. Over a real server (or the QR link) it works fully.
> If opened locally, the viewer shows a short note and the STL **download** links still work.

## Image & asset references — IMPORTANT

**Every reference in `index.html` is a relative path from the site root** (this folder).
There are **no absolute paths, no usernames, no machine names** anywhere. This makes the site
portable across any computer / OS / host **as long as the folder layout is preserved.**

**Do NOT** move `index.html` out of this folder, and **do NOT** rename the subfolders below.

### Folder manifest (what each folder holds)

| Folder | Contents | Referenced files |
|--------|----------|------------------|
| `index.html` | the whole site (HTML + inline CSS + inline JS) | — |
| `img/prototypes/` | P1/P2/P3 device photos, test-setup photos | 12 |
| `img/build/` | P3 build-evidence photos + instruments | 5 |
| `img/cad/` | CAD views (P1/P2/P3) | 13 |
| `img/p2_heatmaps/`, `img/p3_heatmaps/` | velocity heatmaps | 10 |
| `img/p2_analysis/`, `img/p3_analysis/` | per-distance & composite plots | 50 |
| `img/comparison/` | P2-vs-P3 comparison figures | 17 |
| `img/particles/`, `img/noise/` | particle + acoustic plots | 7 |
| `img/poster/` | exhibition poster (`poster_final.jpg`) | 1 |
| `img/ucl_logo.png` | UCL logo (nav + footer) | 1 |
| `media/` | P3 device pan video + P2 build timelapse (+ poster frames) | 2 videos |
| `models/` | 7 P3 part STLs loaded by the 3D viewer | 7 |
| `vendor/` | bundled three.js + STLLoader + OrbitControls (the 3D viewer libs) | 3 |
| `tools/` | `data_collector.html` — the standalone test-data tool (linked from Handover) | 1 |
| `downloads/` | BoM (.xlsx), Risk Assessment (.pdf), P2 Fusion source (.f3d) | 3 |

All 132 referenced assets are present in this package (verified).

### If you ever add/replace an image
Use a **relative path** that points inside this folder, e.g.
`<img src="img/prototypes/your_photo.png">` — never an absolute path like
`/Users/<name>/...` or `C:\Users\<name>\...`. The 3D-viewer model files are listed in the
`PARTS` array inside the `<script>` near the bottom of `index.html` (paths like `models/xxx.stl`).

## Browser support
Any modern browser (Chrome, Edge, Safari, Firefox). The 3D viewer needs WebGL (on by default
in all current browsers).
