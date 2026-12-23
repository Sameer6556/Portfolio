# Portfolio

My personal site: https://portfolio-gilt-six-zu8mij8a3g.vercel.app

Plain HTML, CSS and JavaScript with no build step. three.js draws the animated background and GSAP runs the scroll
effects. Both load from a CDN.

| File | What it holds |
|---|---|
| `index.html` | all the text: about, experience, projects, skills |
| `styles.css` | the styles |
| `app.js` | background, scroll effects, menu |

## Run it

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Vercel publishes every push to `main`.
