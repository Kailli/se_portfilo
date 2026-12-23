# Eaint Thwin Kyaw | Software Engineer Portfolio

A static portfolio highlighting software engineering experience in Python backend development, enterprise applications, API integration, and production support, alongside independent engineering demo projects.

## Personal engineering demos

The portfolio presents each demo with an app screenshot or dashboard illustration, a flow diagram, and a source repository:

- **CloudSentinel** uses scheduled health checks, incident tracking, and alert retries. [GitHub](https://github.com/Kailli/cloudSentinel)
- **LedgerSync** validates statement imports and records reviewed reconciliation decisions. [GitHub](https://github.com/Kailli/ledgersync)
- **Deliver Order Robot System** includes staff access, a rules-based menu assistant, and an Expo prototype. [GitHub](https://github.com/Kailli/deliver_order_robot_system)

These are independent demos, separate from the professional enterprise case studies. The diagrams illustrate project flows and do not imply that every component is implemented or deployed.

## Local preview

```bash
python3 -m http.server 8097 --bind 127.0.0.1
```

Open [http://localhost:8097/](http://localhost:8097/). This static site has no build step and is configured for GitHub Pages at `/se_portfolio/`.

## Files

- `index.html` contains portfolio content and metadata.
- `styles.css` contains the visual theme and responsive layout.
- `script.js` enhances mobile navigation.
- `output/pdf/EaintThwinKyaw_SoftwareEngineerCV.pdf` is the CV linked by both portfolio buttons.
- `output/docx/EaintThwinKyawSoftwareEngineerCV.docx` is the editable CV.
- `deliver-order-diagram.png`, `cloudSentinel-diagram.png`, and `LedgerSync-diagram.png` are the demo flow diagrams.
- The portrait, favicon, and licensed local fonts are included in the repository.

## Checks

Run `node --check script.js` for a JavaScript syntax check and review navigation, project links and diagrams, case studies, and both CV links in a browser.
