# epignostichealth.com

Source of the Epignostic website: one page of plain HTML and CSS, no build step. GitHub Pages serves the `main` branch from the root.

- `index.html`: the page in English. All text is in this file.
- `fr/index.html`: the same page in French. When the wording of one changes, change the other too.
- `css/site.css`: styles. Colours and fonts are the variables at the top.
- `assets/img/`: images. `share.jpg` is the picture shown when the link is shared. `heatmap-fr.png` is the heat map with French labels.
- `404.html`, `robots.txt`, `sitemap.xml`, `favicon.svg`: housekeeping.
- `CNAME`: the custom domain. Do not delete it.

To change the site, edit a file and commit to `main`; the live site updates within a few minutes.
