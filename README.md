# Lipeng Zhuang — Academic Homepage

A static, responsive academic homepage adapted from Yingdong Ru's academic homepage package. It uses the same independently implemented HTML/CSS/JavaScript layout inspired by al-folio. No build tooling or package installation is required.

## Preview

Open `index.html` in a web browser after extracting the ZIP. For a local HTTP preview, run `python -m http.server 8000` from this directory and open `http://localhost:8000/`.

## GitHub Pages

1. Sign in to GitHub using Lipeng's account. Create a public repository named `YOUR_GITHUB_USERNAME.github.io`, replacing the placeholder with her actual account name (do not assume an unverified username).
2. Extract the ZIP. Upload the contents directly into the repository root, including `index.html`, `cv.html`, `.nojekyll`, and the entire `assets/` directory.
3. Commit to `main`.
4. In the repository settings, go to **Pages → Build and deployment → Deploy from a branch**, select `main` and `/(root)`, and save.
5. After deployment, visit `https://YOUR_GITHUB_USERNAME.github.io/`.

## Before publishing

- Academic biography and nine paper records are based on Lipeng's November 2026 CV and public publication information. Confirm current academic status, email, profile links, equal-contribution statements and publication status before making the site public.
- The site uses an LZ initials placeholder, not a private headshot. With Lipeng's approval, add `assets/img/profile.jpg` and change the portrait image `src` in `index.html` to `assets/img/profile.jpg`.
- The CV's private telephone number and peer-review scores are intentionally not included. MGMP is marked accepted at ICLR 2027; the remaining three 2026 preprints are not presented as conference acceptances. The MGMP BibTeX remains the arXiv citation pending final proceedings.
- The paper summaries are short original paraphrases, not full abstracts. Shared research thumbnails are illustrative diagrams inherited from the template, not official paper figures; the two added 2024 papers use descriptive title cards. Replace thumbnails with approved paper artwork if desired.
- The HTML CV is a public-facing summary, not a literal copy of the source CV. If wanted, add a privacy-reviewed PDF to `assets/` and link it from the CV page.
- Paper and CV content is already included in HTML for accessibility and offline viewing. `publication-data.json` is a convenient reference; editing it alone does not update the pages.

## Files

- `index.html` — homepage, news, selected publications, academic activities and contact.
- `cv.html` — academic CV.
- `404.html` — GitHub Pages error page.
- `assets/css/style.css` — layout and light/dark responsive theme.
- `assets/js/site.js` — mobile menu, dark mode, publication details and BibTeX copy.
- `assets/img/` — inherited individual paper illustrations, LZ initials and favicon.
- `publication-data.json` — nine publication records; the source CV is not bundled.
- `.nojekyll` — static Pages configuration.

## Sources used for public records

- University of Glasgow researcher profile: https://www.gla.ac.uk/pgrs/lipengzhuang/
- MGP (ICLR 2026): https://openreview.net/forum?id=KFu4p3pd11
- Flat’n’Fold (ICRA 2025): https://doi.org/10.1109/ICRA55743.2025.11127794
- Real-to-Sim (IROS 2025): https://doi.org/10.1109/IROS60139.2025.11245811
- ECCV and ECAI records: https://eprints.gla.ac.uk/330107/ and https://eprints.gla.ac.uk/330428/
- MGMP (accepted ICLR 2027): https://openreview.net/forum?id=aL9J4dXkWG; arXiv 2610.10646.
- Preprints: arXiv 2610.10462, 2610.14200, 2610.14342.

The ZIP is prepared for GitHub Pages, but is not itself published. External links are provided from the CV, prior template, and public records; not every external destination has been end-to-end browser tested.


### Figure sources (Selected Research)
MGMP: author-supplied teaser. MGP, Flat’n’Fold, FoldBack, ClothCode and ContinuousCloth: Figure 1 crops from author-supplied manuscript PDFs. ClothCode figure checked against public arXiv Figure 1. Real-to-Sim: official arXiv HTML Figure 1 (remote image; requires internet), with a text fallback if unavailable. Independent project websites verified for MGP, Flat’n’Fold and Real-to-Sim only.
