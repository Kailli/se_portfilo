# Eaint Thwin Kyaw | Software Engineer Portfolio

A static portfolio highlighting software engineering experience in Python backend development, enterprise applications, API integration, and production support, alongside independent engineering demo projects.

## Personal engineering demos

The portfolio presents each demo with its flow diagram and source repository:

- **Deliver Order Robot System** — restaurant ordering and simulated robotic delivery. [GitHub](https://github.com/Kailli/deliver_order_robot_system)
- **CloudSentinel** — cloud monitoring and incident visibility. [GitHub](https://github.com/Kailli/cloudSentinel)
- **LedgerSync** — financial data import and reconciliation workflows. [GitHub](https://github.com/Kailli/ledgersync)

These are independent demos, separate from the professional enterprise case studies. The diagrams illustrate project flows and do not imply that every component is implemented or deployed.

## Local preview

```bash
python3 -m http.server 8097 --bind 127.0.0.1
```

Open [http://localhost:8097/](http://localhost:8097/). This static site has no build step and is configured for GitHub Pages at `/se_portfilo/`.

## Files

- `index.html` contains portfolio content and metadata.
- `styles.css` contains the visual theme and responsive layout.
- `script.js` enhances mobile navigation and the introduction video dialog.
- `deliver-order-diagram.png`, `cloudSentinel-diagram.png`, and `LedgerSync-diagram.png` are the demo flow diagrams.
- The portrait, favicon, and licensed local fonts are included in the repository.

## Checks

There is no framework build or automated test command. Run `node --check script.js` for a JavaScript syntax check and review navigation, project links and diagrams, case studies, and the introduction modal in a browser.
