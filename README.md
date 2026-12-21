# Pimcora — Design Engineering Case Study

**A handmade notebook atelier where the storefront, the configurator, the
checkout, and the back office are one designed system.**

![Pimcora Bancada — 3D notebook configurator](images/bancada-3d-configurator.jpg)

![Pimcora store home](images/store-home.jpg)

| | |
|---|---|
| ![Two handbound notebooks](images/dois-cadernos-1600.webp) | ![Notebook from the atelier collection](images/a5-caju-frente.webp) |

Pimcora is my own brand of handbound notebooks and paper goods. I designed and
built the whole digital operation around it: the public store, the
personalization workbench (*Bancada*), 3D product visualization, checkout,
shipping, order management, and the internal tools that run the atelier.

**Live store:** https://pimcora.com.br
**Author:** [João de Almeida](https://dealmeida.me) — Design Engineer
**Role:** Founder, product designer, and engineer — brand, product, frontend,
backend, and operations tooling.

> This is a public case study. Business data — pricing, costs, suppliers, and
> margins — is intentionally not included, and the production source is not
> published here.

## The idea

A handbound notebook is a configurable physical product: cover material, paper,
grammage, binding, size, extras. Most small ateliers sell that conversation
over chat messages. Pimcora turns it into an interface: the customer builds the
notebook on a digital workbench, sees it in 3D, gets a real price and shipping
quote, and checks out — while the atelier receives a production-ready order.

## What was built

- **Bancada (the workbench).** The heart of the store: a configurator where
  materials, papers, and options are picked from a living library, with stock
  awareness and instant quoting. The interface is designed like a craftsperson's
  bench, not a generic product form.
- **3D notebook visualization.** The configured notebook is rendered in 3D so
  material, color, and proportions can be judged before ordering — closing the
  gap between a handmade object and a screen.
- **Ready collection.** A curated line of finished notebooks alongside the
  made-to-order workbench, sharing catalog, stock, and checkout.
- **Checkout that respects Brazil.** Pix and cards through Mercado Pago
  Payment Brick in the store's own checkout, with inventory reservation so a
  one-of-one material is never sold twice.
- **Shipping as part of the product.** Real freight quotes via Melhor Envio,
  order tracking entered by the atelier, and transactional e-mail at each step:
  confirmation, atelier alert, and tracking — with retry queues so a failed
  e-mail never undoes an approved payment.
- **The manager.** An internal panel for catalog, materials library, stock,
  orders, coupons, and production state — the operational half of the design.
- **AI/MCP operations.** Management capabilities exposed as MCP tools, so the
  atelier's catalog and workbench can be operated with an AI assistant under
  human direction.

## Design

Brand, photography direction, interface, and motion were designed as one
system: a paper-goods identity that carries from the physical object (cover,
label, packaging) to the store, the workbench, and the order e-mails. Product
photography is shot and treated in-house; the 3D view complements it where
configuration makes photography impossible.

## Engineering

- **Frontend:** Next.js (static export) for the store, React and TypeScript
  throughout, hand-built design system.
- **Platform:** Cloudflare Workers and D1 for API, catalog, quoting, checkout
  state, and order data; the public store and the protected manager are
  separate surfaces.
- **Commerce:** Mercado Pago (Pix/cards), Melhor Envio freight, Resend
  transactional e-mail with a persistent retry queue.
- **Quality:** type checking, lint, tests, accessibility checks on public
  surfaces, and end-to-end tests for the manager and checkout in CI.

## What this project demonstrates

End-to-end design engineering on a real business: brand identity, physical
product thinking, configurator UX, 3D visualization, commerce engineering,
operations tooling, and AI-assisted management — designed and built by the
same person who binds the notebooks.

## Elsewhere

- Portfolio: https://dealmeida.me
- LinkedIn: https://www.linkedin.com/in/jojoao/
- GitHub: https://github.com/xiskg
