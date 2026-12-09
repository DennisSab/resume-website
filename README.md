# Resume Website

My online CV as a static web page: **Ntenis Sampani, Backend & Cloud Engineer**. Plain HTML and CSS, no framework, no build step. It works on phones and prints cleanly to A4.

![Screenshot of the resume page](docs/screenshot.png)

## What's inside

| File | Purpose |
|---|---|
| [`index.html`](index.html) | The resume: profile, education, AWS certification, experience, skills, projects, links |
| [`style.css`](style.css) | Two-column layout, mobile breakpoint at 768 px, `@media print` styles |
| [`Ntenis_Sampani_-_Resume.pdf`](Ntenis_Sampani_-_Resume.pdf) | Downloadable PDF version |
| [`img/`](img) | Photo and logos |

## View it locally

```bash
git clone https://github.com/DennisSab/resume-website.git
cd resume-website
python3 -m http.server 8000   # then open http://localhost:8000
```

Or just open `index.html` in a browser.

## Deploy

It is a static site, so it can be served by GitHub Pages (*Settings → Pages → Deploy from branch → `main` / root*), Amazon S3 + CloudFront, or any web server.

## Contact

[LinkedIn](https://www.linkedin.com/in/ntenis-sampani-5b1516293/) · [GitHub](https://github.com/DennisSab)
