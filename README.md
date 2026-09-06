# Raynhardt van Zyl — website moved

My current website, projects, writing, and CV are at **[raynhardt.van-zyl.cc](https://raynhardt.van-zyl.cc/)**.

This repository keeps old GitHub Pages links working. It publishes only the
static redirect pages in `site/`; the former website, CV, reference details,
email-signature files, images, and scripts are no longer published. The previous
version remains available in Git history.

| Old address | Current destination |
| --- | --- |
| `/` and `/index.html` | `/` |
| `/experience.html` | `/experience/` |
| `/projects.html` | `/projects/` |
| `/personal.html` | `/personal/` |
| `/references.html` | `/contact/` |
| `/Raynhardt%20van%20Zyl.pdf` | `/raynhardt-vanZyl.pdf` |

GitHub Pages serves static files. Each known page uses an immediate HTML refresh
and the current destination as its canonical URL. These are browser redirects,
not configurable HTTP 301 responses. The old CV path is a directory redirect
page so the obsolete PDF is no longer served. Unknown URLs return a 404 page
linking to the current website.

The sitemap lists the former main URLs so crawlers can discover their moves.
Crawling remains allowed. The GitHub Actions workflow uploads `site/` directly;
there is no Jekyll, package installation, JavaScript redirect, or tracking code.

Google documents immediate HTML refresh as a permanent redirect signal:
https://developers.google.com/search/docs/crawling-indexing/301-redirects
