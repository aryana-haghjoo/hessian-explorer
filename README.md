<div align="center">

# The Hessian, interactive

**Drag a patch over a surface and watch its curvature: the Hessian, its eigenvalues and eigenvectors, live**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24800237.svg)](https://doi.org/10.5281/zenodo.24800237)
[![Release](https://img.shields.io/github/v/release/aryana-haghjoo/hessian-explorer)](https://github.com/aryana-haghjoo/hessian-explorer/releases)
[![Demo](https://img.shields.io/badge/demo-live-3b8a55.svg)](https://aryana-haghjoo.github.io/hessian/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-f7df1e.svg?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-single%20file-e34f26.svg?logo=html5&logoColor=white)](https://github.com/aryana-haghjoo/hessian-explorer/blob/main/hessian_explorer.html)
[![MathML](https://img.shields.io/badge/math-MathML-8a2be2.svg)](https://developer.mozilla.org/docs/Web/MathML)
[![Install](https://img.shields.io/badge/install-none%2C%20runs%20in%20the%20browser-brightgreen.svg)](https://aryana-haghjoo.github.io/hessian/)
[![Python](https://img.shields.io/badge/python-GIF%20script-3776ab.svg?logo=python&logoColor=white)](https://github.com/aryana-haghjoo/hessian-explorer/blob/main/hessian_movie.py)
[![Last commit](https://img.shields.io/github/last-commit/aryana-haghjoo/hessian-explorer)](https://github.com/aryana-haghjoo/hessian-explorer/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/aryana-haghjoo/hessian-explorer/blob/main/LICENSE)

</div>

---

An interactive explorer for the Hessian matrix, H = J(∇f). Drag a patch over a surface and watch the Hessian, its eigenvalues, the eigenvector arrows, and the bowl / dome / saddle label update live.

**Live demo:** https://aryana-haghjoo.github.io/hessian/

## Credit

This is an interactive version of an animation by **Basem Rajjoub**:

> Basem Rajjoub, "The Hessian" (animation), LinkedIn post, 2026.
> https://www.linkedin.com/posts/rajjoub_math-optimization-fem-share-7519720158731571200-tjM1/
> Profile: https://www.linkedin.com/in/rajjoub/

The layout, colors and wording (orange for curving up and blue for curving down, the "SADDLE: up one way, down the other" label) follow that original. The original was a fixed animation. This version lets you move the point yourself and adds the following features.

## What you can do

- **Drag the green patch** over the 3D surface, or click and drag on the contour map. Arrow keys nudge the point (hold Shift for bigger steps).
- **Turn the 3D view** by dragging empty space.
- **Pick a surface**: the original two hills, a mountain range, hills and pits, or a random landscape (**Shuffle** makes a new one). Contours below ground level are dashed.
- **Change the patch size** with the slider.
- **Overlay the quadratic model** f + ∇f·d + ½dᵀHd, to see where the second-order approximation stops matching the real surface.

Every surface is a sum of Gaussian bumps (a negative bump is a pit), so the Hessian is computed analytically, not by finite differences.

## Files

| File | Purpose |
|---|---|
| `hessian_explorer.html` | The page source (body only) |
| `build_site.sh` | Wraps the source into a standalone `index.html` |
| `index.html` | Generated; open it in a browser or serve it with GitHub Pages |
| `hessian_movie.py` | Script that renders a non-interactive GIF version (`python3 hessian_movie.py out.gif`) |

The page has no build dependencies. Fonts load from Google Fonts, and the math is native MathML.

After editing `hessian_explorer.html`, run `./build_site.sh` to regenerate `index.html`.

## Hosting on GitHub Pages

Push the repository, then go to **Settings → Pages** and set the source to the `main` branch, root folder. The page is then served at `https://<user>.github.io/<repo>/`.

## Citation

If you use this in teaching or a talk, please cite it (GitHub's "Cite this repository" button gives BibTeX):

> Haghjoo, A. 2026, *The Hessian, interactive*, Zenodo, https://doi.org/10.5281/zenodo.24800237

## License

Code released under the [MIT License](LICENSE). The visual design and the original animation are by Basem Rajjoub; see [Credit](#credit).
