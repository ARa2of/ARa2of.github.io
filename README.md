# Ahmed A.Raouf Mohamed — Personal Website

Personal website of **Ahmed A.Raouf Mohamed** (PhD, CEng, PMP®, MSc, BSc(Hons), MIET):
electrical distribution networks, renewable energy and energy-storage integration.
Live at <https://www.aaraoufm.com/> (GitHub Pages, served from the `master` branch; see `CNAME`).

## Structure

| File | Purpose |
|---|---|
| `index.html` | The whole homepage — About, Tools, Projects, Publications, Presentations, Awards, Industrial Engagement, Contact. |
| `style.css` | Twilight Volt design system (Ahmed A.Raouf Mohamed template V2.0) + site-specific styles. |
| `img/` | Profile photo and contact icons referenced by the homepage. |
| `raouf-4-week-program.html` | Unlinked personal page — intentionally **not** linked from the homepage. |
| `img/CV.pdf`, `img/List of courses_AM.pdf`, `img/CPD-Activity-Log_AM.pdf` | Unlinked documents — intentionally **not** linked from the homepage. |

## Tools featured

- **PV-BESS Analysis & Sizing Tool (PVBT) V2.0 (Beta)** — web tool:
  <https://ara2of.github.io/PV-BESS-Analysis-Tool/> · source/Python package:
  <https://github.com/ARa2of/PV-BESS-Analysis-Tool> (`pip install --pre pvbess`).
  Please cite Mohamed et al., *IEEE Transactions on Energy Conversion*, 2021,
  doi:10.1109/TEC.2021.3107103.
- **Residential Battery Management Tool (RBMT)** —
  <https://github.com/ARa2of/Behind-the-Meter-BESS-Management-Strategies->
- **London household profiles dataset** (IEEE DataPort) — linked from the homepage.

## Local preview

```powershell
python -m http.server 8000
# then open http://127.0.0.1:8000/
```

## Editing notes

- Restyle only via `style.css` tokens from the Ahmed design template
  (dark charcoal canvas `#12151A`, volt-green primary actions, solar-orange signature,
  Manrope/Inter, mono labels, white working surfaces).
- Wordmark is **Ahmed A.Raouf Mohamed** (no space in “A.Raouf”, solar-orange dot).
- Keep section anchors lowercase-hyphen (`#about`, `#tools`, `#publications`, …).
- Before pushing, check internal links and that unlinked files above stay unlinked.
