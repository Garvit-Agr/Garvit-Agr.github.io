# Garvit-Agr.github.io

My personal website. Started life as an ISS course assignment in Spring 2026, but I liked how it turned out enough to keep building on it. It is now my actual portfolio.

Live at [Garvit-Agr.github.io](https://Garvit-Agr.github.io)

---

### What it is

Four pages: home, about, projects, contact. Static HTML/CSS/JS, no frameworks, no build step. Hosted on GitHub Pages.

The projects page now covers systems work in C (a distributed scheduler, xv6 kernel changes, a shell, networking), an edge ML project, and a few web and IoT builds. It has a tag-based filter that uses AND logic and syncs with the URL, so filtered views survive a page refresh. The about page has a collapsible timeline that uses event delegation and CSS max-height transitions.

---

### Stack

- HTML, CSS, vanilla JS
- Cormorant Garamond + Figtree (Google Fonts)
- Dark/light theme toggle with localStorage persistence
- Intersection Observer for scroll-triggered animations
- GitHub Pages for hosting

---

### Structure

```
.
├── index.html          Home
├── about.html          About + timeline
├── projects.html       Projects + tag filter
├── contact.html        Contact
├── CSS/
│   ├── base.css        Design tokens, reset, shared styles
│   ├── index.css       Home page
│   ├── about.css       About page
│   ├── projects.css    Projects page
│   └── contact.css     Contact page
└── JS/
    ├── theme.js        Dark/light toggle
    ├── filter.js       Tag filter + URL sync
    ├── timeline.js     Collapsible timeline
    └── scroll.js       Scroll-triggered fade-in
```

---

### Running locally

Open `index.html` in a browser. There is no build step.

---
