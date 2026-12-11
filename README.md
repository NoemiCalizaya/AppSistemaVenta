# AppSistemaVenta — Sales System front end (Angular)

Angular front end for a point-of-sale system. It consumes the REST API in [SistemaVenta.API](https://github.com/NoemiCalizaya/SistemaVenta.API) (ASP.NET Core 8).

> **Status: in progress.** The project setup and the data model interfaces are done. Screens are being built.

**Stack:** Angular 21 · TypeScript · Angular Material · Tailwind CSS 4 · Server-side rendering (Angular SSR + Express) · Chart.js · Vitest

## What is ready

- Angular 21 project with SSR (`src/server.ts`, `app.config.server.ts`).
- Angular Material theme (`src/material-theme.scss`) and Tailwind CSS through PostCSS.
- TypeScript interfaces that mirror the API's DTOs, in `src/app/interfaces/`: `usuario`, `rol`, `menu`, `login`, `sesion`, `producto`, `categoria`, `venta`, `detalle-venta`, `reporte`, `response-api`.
- Libraries for the planned features: Chart.js (dashboard charts), SheetJS `xlsx` (export reports to Excel), Moment (dates), SweetAlert2 (dialogs).
- Angular CLI MCP server configured for AI-assisted development (`.vscode/mcp.json`).

## Planned screens

Login · Dashboard · Users · Products · New sale · Sales history · Reports (Excel export)

## Run locally

Requirements: Node.js 20+ and npm.

```bash
npm install
npm start          # dev server at http://localhost:4200
npm test           # unit tests with Vitest
npm run build      # production build (with SSR)
```

Run [SistemaVenta.API](https://github.com/NoemiCalizaya/SistemaVenta.API) at the same time to work with real data.

## Author

Noemi Isabel Calizaya Uño — [GitHub](https://github.com/NoemiCalizaya) · [LinkedIn](https://www.linkedin.com/in/noemi-calizaya-642098406)
