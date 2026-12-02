# VISHNU — Personal Portfolio

**Live site:** [vishnu-tharan.github.io/PortfolioVishnu](https://vishnu-tharan.github.io/PortfolioVishnu/) · **Web CV:** [View CV](https://vishnu-tharan.github.io/PortfolioVishnu/cv.html) · **PDF CV:** [Download PDF](dist/assets/Vishnutharan-Bavachelvan-CV.pdf)

![Vishnutharan Bavachelvan — IT Undergraduate Portfolio](dist/assets/social-preview.png)

Personal portfolio of **Vishnutharan Bavachelvan**, B.Sc. (Hons) in Information Technology undergraduate at the University of Vavuniya. Open to internships in the software industry remotely worldwide and on-site in Sri Lanka.

## Featured Projects

| Project | Stack | Links |
| --- | --- | --- |
| **Buyora** | JavaScript, React, Express, Node.js, MongoDB | [Live store](https://buyoraa.onrender.com) · [GitHub](https://github.com/vishnu-tharan/Buyoraa) |
| **SecondCircuit** | Java, Spring Boot, Spring Security, React, MongoDB | [Live demo](https://secondcircuit.onrender.com) · [GitHub](https://github.com/vishnu-tharan/SecondCircuit) |
| **Labriqo** | PHP, MySQL / MariaDB, HTML, CSS | [Live demo](https://labriqo.freepage.cc) · [GitHub](https://github.com/vishnu-tharan/Labriqo) |
| **EventSphere** | Python, FastAPI, SQLAlchemy, PostgreSQL | [Live demo](https://eventsphere-ica02.onrender.com) · [GitHub](https://github.com/vishnu-tharan/EventSphere) |
| **Serviqo** | Java, Swing, SQLite, JDBC | [GitHub](https://github.com/vishnu-tharan/Serviqo) |

- **Other project:** [Pinglora](https://github.com/vishnu-tharan/Pinglora) (Python, Tkinter, SQLite)
- **Coursework:** [Adult Income and Feature Importance](https://github.com/vishnu-tharan/Data_Science_2021ICT106) (`EL4122 Data Science`, Python) · [Glioma Grade Classification](https://github.com/vishnu-tharan/2021ICT106) (`IT4133 (P) Bioinformatics`, R)

## Highlights

- **Zero-framework static site:** Built with semantic HTML, modular CSS, and ES modules in vanilla JavaScript — no frontend bundler or runtime dependencies.
- **Project screenshot galleries:** Dedicated gallery pages for Buyora (13), SecondCircuit (26), Labriqo (15), EventSphere (15), Serviqo (9), and Pinglora (6) with lazy loading and full-size views.
- **Accessible & responsive:** Dark and light themes with saved preference, keyboard-navigable education timeline, skip links, and mobile-first touch targets.
- **Synced web & PDF CV:** Single-page ATS-friendly [PDF CV](dist/assets/Vishnutharan-Bavachelvan-CV.pdf) and matching printable [web CV](dist/cv.html) generated from `tools/cv-data.json`, with legacy URL compatibility.
- **Verified evidence:** Certificate gallery (7 documents) and signed AIESEC membership & leadership verification letter under `dist/assets/`.
- **Security & CI:** Per-page Content Security Policy with inline JSON-LD SHA-256 hash verification, FormSubmit contact form with honeypot, and automated checks before GitHub Pages deployment (see [SECURITY-AUDIT.md](SECURITY-AUDIT.md)).

## Project Structure

```text
dist/
  index.html                     Main portfolio page
  cv.html, cv-general.html       Printable web CV (plus legacy redirects)
  *-screenshots.html             Project screenshot gallery pages
  contact-sent.html              Contact form confirmation page
  *.css                          Modular theme, layout, CV, and gallery styles
  src/                           Vanilla JS modules (timeline, theme, scroll, contact)
  assets/                        Profile image, social card, CV PDFs, screenshots, certificates & letters
tools/
  serve.py                       Local static preview server
  cv-data.json, cv-source.pdf    Shared CV metadata and master PDF
  certificate-data.json          Shared certificate gallery metadata
  build_cv.py                    Publish master PDF and rebuild web CV pages
  build_certificates.py          Rebuild certificate gallery cards with real image dimensions
  build_skills.py                Rebuild technical skills badge grid
  version_assets.py              Sync ?v= cache-busting parameters and reapply CSP
  secure_pages.py                Generate per-page CSP and referrer meta tags
  portfolio.test.mjs             Automated link, module, and CSP hash tests
  check_cv.py                    Validate PDF/web CV parity, links, and formatting
  check_certificates.py          Validate certificate metadata and gallery links
```

See [CODE-GUIDE.md](CODE-GUIDE.md) for coding conventions and editing tips.

## Run Locally

```sh
git clone https://github.com/vishnu-tharan/PortfolioVishnu.git
cd PortfolioVishnu
python tools/serve.py 5173
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Maintenance & Verification

After updating content or assets:

```sh
# Rebuild generated sections as needed
python tools/build_skills.py
python tools/build_certificates.py
python tools/build_cv.py --pdf path/to/updated-cv.pdf

# Sync asset versions and reapply CSP headers (required before publishing)
python tools/version_assets.py <release-name>

# Run automated verification checks
node --test tools/portfolio.test.mjs
python tools/check_certificates.py
python tools/check_cv.py
```

Pushes to `main` automatically run `node --test tools/portfolio.test.mjs` and deploy `dist/` via GitHub Pages.

## Contact

- **Portfolio:** [vishnu-tharan.github.io/PortfolioVishnu](https://vishnu-tharan.github.io/PortfolioVishnu/)
- **Email:** [vtharan.b@gmail.com](mailto:vtharan.b@gmail.com)
- **GitHub:** [vishnu-tharan](https://github.com/vishnu-tharan)
- **LinkedIn:** [Vishnutharan Bavachelvan](https://www.linkedin.com/in/vishnutharan)
