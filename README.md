# UI5con 2026 — Accessibility Hands-On

Sample UI5 application for the **UI5con 2026 accessibility hands-on workshop**. The app is a small IT-equipment product catalog that **intentionally contains a range of common accessibility defects** — missing headings, unlabelled form controls, missing dialog labels, orphan content with no landmarks, and more. In the workshop we identify and fix them together, one exercise at a time.

## Before the workshop

📄 **Read [prerequisites.md](prerequisites.md).** It walks through everything you need installed on your laptop *before* you arrive at the conference — Node.js, Git, the axe DevTools + HeadingsMap browser extensions, and Claude Code. The conference Wi-Fi is slow; do this at home.

## Run the app locally

Once you've followed the prerequisites and cloned this repo:

```bash
npm install
npm start
```

The UI5 dev server starts on <http://localhost:8080/index.html>. Leave it running for the whole workshop — every exercise scans the live app.

## About this project

> ⚠️ This project **intentionally contains accessibility issues** for educational purposes. Do not use it as a reference for how a Fiori app *should* be built.

## License

Apache License 2.0 (see [LICENSE](LICENSE)).
