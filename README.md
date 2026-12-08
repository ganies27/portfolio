# Ganesh Chavan — Digital Portfolio

Live site: **https://ganies27.github.io/portfolio/**

Portfolio of a BIM Engineer who automates BIM work with **AI, APIs and code**: Revit API, C# and pyRevit tools, MCP-driven AI modeling in Revit, validation of AI output, and the Python/Dynamo automations behind an Intel semiconductor fab project.

## What's on the site
- **3D hero** — a WebGL building that assembles floor by floor while an AI scan plane checks it (drag to orbit)
- **AI × BIM pipeline** — an interactive walkthrough of the brief → LLM + MCP → Revit model → BOM → engineer validation loop
- **Live AI plan review** — visitors run a review on an AI-generated pod plan, see the clash marked with a revision cloud, and apply the fix
- **Experience** — Modulus Housing, Genesis Tech Engineers (Intel), Indovance
- **Projects** — animated filters, each project opens a case-study panel (problem, what I built, result, stack)
- **Skills** and a current learning roadmap
- Quick navigation with `Ctrl K` / `⌘ K`

## Tech
A single `index.html` — plain HTML, CSS and JavaScript, no build step. The 3D hero uses [three.js](https://threejs.org) loaded from a CDN, with a 2D canvas fallback when WebGL isn't available. Reduced-motion settings are respected throughout.

To run locally, open `index.html` in a browser.

## Contact
ganeshchavan27@outlook.com · [LinkedIn](https://www.linkedin.com/in/ganesh-chavan-580704262)
