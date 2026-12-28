# Digit Portrait -> Lilyum Buketi (GitHub Pages)

This repository sequences the digit-portrait zoom (`index.html`) followed by the **Lilyum Buketi** scene (`lily_bouquet.py` ported to Three.js for the browser).

## GitHub Pages Setup
1. Upload `index.html`, `lily_bouquet.py`, `.nojekyll`, and your `face.png` image to the root of your GitHub repository.
2. Go to **Settings -> Pages**, set **Source** to **Deploy from a branch**, select your branch (`main` / `master`) and `/ (root)`, then save.
3. Open your Pages URL: the digit portrait runs first (`30s`), then crossfades into the Lilyum Buketi scene.

## Local Python Render (Original `lily_bouquet.py`)
```bash
pip install numpy pygame-ce
python lily_bouquet.py
```
