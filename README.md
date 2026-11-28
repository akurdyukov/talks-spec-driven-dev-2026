# Spec-Driven Development

Slides for a talk on spec-driven development with AI coding agents: why vibe coding drifts away from your intent, how specs fix that, which toolkits exist, and a step-by-step walkthrough of GitHub Spec Kit.

By **Alik Kurdyukov**: [GitHub](https://github.com/akurdyukov) · [Telegram](https://t.me/AlikKurdyukov) · [alik@kurdyukov.com](mailto:alik@kurdyukov.com)

Built with [Slidev](https://sli.dev).

## What the talk covers

1. Vibe coding and its problem: context rot and result deviation
2. Spec-driven development as the remedy
3. Toolkits: OpenSpec, Amazon Kiro, BMAD, GSD, Superpowers, GitHub Spec Kit
4. GitHub Spec Kit, step by step: constitution, specify, clarify, plan, tasks, implement, converge
5. A practical example: jira-mirror
6. Making Spec Kit your own: extensions, presets, workflows

## Running the slides

You need Node.js (the deploy configs use Node 24).

```bash
npm install
npm run dev      # opens the slides at http://localhost:3030
```

Other commands:

```bash
npm run build    # static site in dist/
npm run export   # PDF export, needs playwright-chromium: npm i -D playwright-chromium
```

## Project layout

| Path | What it is |
| --- | --- |
| `slides.md` | The whole deck |
| `global-bottom.vue` | Slide number shown on every slide |
| `diagrams/` | SVG diagrams used in the slides |
| `picture.jpg` | Speaker photo |
| `netlify.toml`, `vercel.json` | Deploy configs for Netlify and Vercel (both build to `dist/`) |
| `.github/workflows/deploy.yml` | Publishes the slides to GitHub Pages on every push to `main` |

Slide backgrounds are drawn in CSS inside `slides.md`, so there are no extra image assets.
