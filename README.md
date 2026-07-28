# 📊 Is Data Analytics Worth It in 2026? — Landing Page

A fast, responsive landing page for **JustAcademy's Data Analytics Bootcamp**, built around a live-dashboard visual theme instead of the usual template look. Includes an animated hero panel, Mumbai salary breakdown, a step-by-step career roadmap, and direct links to the bootcamp and career-guide blogs.

🔗 **Live demo:** _add your GitHub Pages link here after deploying_

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![No Frameworks](https://img.shields.io/badge/Frameworks-None-00E6A8?style=flat)

---

## ✨ Features

- **Live "analytics dashboard" hero** — animated line chart, growing bar chart, and a counting metric, built in pure SVG/CSS/JS (no chart libraries).
- **Scroll-triggered reveals** — sections and salary bars animate in via `IntersectionObserver`.
- **Rotating insight ticker** — a small dashboard-style message rotator for extra personality.
- **Fully responsive** — mobile nav with hamburger menu, fluid type scale, and a stacked layout under 760px.
- **Real, clickable outbound links** — every CTA points to the actual bootcamp and blog pages (`target="_blank"`, `rel="noopener"`).
- **Zero dependencies** — plain HTML/CSS/JS, no build step, deploys straight to GitHub Pages.

## 🔗 Linked pages

| Section | Destination |
|---|---|
| Book Free Demo / Course CTAs | [Data Analytics Bootcamp](https://www.justacademy.co/job-bootcamp-detail/data-analytics-bootcamp-online-live-training-with-real-world-projects) |
| Career Guide reads | [Is Data Analytics a Good Career in 2026?](https://www.justacademy.co/blog-detail/is-data-analytics-a-good-career-in-2026-salary-job-opportunities-in-mumbai) |
| Roadmap reads | [How to Become a Data Analyst in Mumbai](https://www.justacademy.co/blog-detail/how-to-become-a-data-analyst-in-mumbai-step-by-step-career-guide) |

## 📁 Project structure

```
data-analytics-landing/
├── index.html          # All page markup and sections
├── css/
│   └── style.css        # Design tokens, layout, animations, responsive rules
├── js/
│   └── script.js         # Nav toggle, scroll reveal, counters, ticker
└── README.md
```

## 🚀 Run locally

No build tools needed — just open the file or serve it statically:

```bash
git clone https://github.com/<your-username>/data-analytics-landing.git
cd data-analytics-landing
# then just open index.html in a browser, or:
python3 -m http.server 8000
```

## 🌐 Deploy on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, select the `main` branch and `/ (root)` folder.
4. Save — your page will be live at `https://<your-username>.github.io/data-analytics-landing/`.

## 🎨 Design notes

The visual direction intentionally avoids a generic dark-mode template: a navy background paired with a teal/violet data-viz palette, `Space Grotesk` for display type, `Inter` for body copy, and `JetBrains Mono` for stats and labels — echoing the feel of a real analytics dashboard rather than a marketing template.

## 📝 License

Free to use and adapt for your own bootcamp or course landing page.
