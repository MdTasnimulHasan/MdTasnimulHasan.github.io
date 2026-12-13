# Md Tasnimul Hasan: Portfolio

This is my personal portfolio site for Computer Vision, Perception and AI Engineer roles. It's a single static page with no build step.

## Publish on GitHub Pages

1. Create a repository named **`<your-github-username>.github.io`**. The site will then live at `https://<your-github-username>.github.io`.
2. Upload the contents of this folder (`index.html`, `assets/`, `.nojekyll`) to the root of the repository:
   ```bash
   cd portfolio-site
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-github-username>/<your-github-username>.github.io.git
   git push -u origin main
   ```
3. Go to **Settings → Pages** and set **Source** to *Deploy from a branch*, with **Branch** `main` and folder `/ (root)`. The site goes live within a minute or two.

## Edit

- All content is in `index.html`. Each project is an `<article class="proj" data-cat="...">` block.
- `data-cat` sets which filter buttons show a project: `perception`, `vlm`, `research`, `3d` or `classic`.
- Images are in `assets/img/`, and the downloadable CV is `assets/CV_Md_Tasnimul_Hasan.pdf`.
