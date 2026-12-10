# byte.burger — E-Commerce, Custom Design System & Kitchen Operations SPA

> **Full-featured gastronomic e-commerce and delivery platform built with React 18, TypeScript, and Tailwind CSS — featuring RPG-gamified XP loyalty, burger customization, Kitchen Display System (KDS), and Courier tracking.**

![React 18](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-62%2F62_Vitest-22C55E?style=flat-square)

---

## The Problem & Scope

Most frontend e-commerce demos stop at a static product grid. **byte.burger** models the full operational loop of a food delivery storefront inside a cohesive, 60 FPS local-first React + TypeScript architecture:
- **Customer Storefront:** Dynamic category filtering, real-time search, deep burger customization modal, reactive cart, checkout simulation, and RPG XP progression.
- **Operations Surfaces:** Kitchen Display System (KDS) ticket queue with grill customization notes and Courier dispatch flow.

---

## System Architecture & Data Flow

```mermaid
flowchart LR
    Customer["Storefront SPA<br/>Menu · Customization Modal · Cart"] --> Store["Typed React Context Stores<br/>Cart · Orders · User XP (Local-First)"]
    Store --> KDS["Kitchen Display System (KDS)<br/>Prep Queue & Status Transitions"]
    KDS --> Courier["Courier Dispatch View<br/>Delivery Lifecycle & Financial Close"]
```

---

## Key Engineering Decisions & Trade-offs

Architecture Decision Record: [`docs/adr/ADR-004-pwa-local-first-engine.md`](docs/adr/ADR-004-pwa-local-first-engine.md)

- **Typed Context + Local-First Persistence over Heavy Global State Libraries:** Chose modular domain Context stores (`Cart`, `User`, `Orders`) with strict TypeScript contracts over Redux boilerplate to keep bundle overhead minimal and state transitions easy to unit test. *Trade-off:* Requires disciplined provider boundaries to avoid unnecessary re-renders.
- **Custom Token-Driven Design System:** Built reusable UI primitives with Tailwind CSS targeting smooth 60 FPS micro-interactions and responsive mobile/desktop ergonomics.
- **Component + Store TDD:** Uses `Vitest` + `@testing-library/react` across 12 test suites verifying happy paths, edge cases (empty filters, invalid quantities), and controlled error boundaries.

---

## Quality & Testing

- **62/62 tests passing across 12 test suites** (`npm test -- --run`), plus strict TypeScript typechecking (`npm run typecheck`) and ESLint (`npm run lint`).

---

## Quickstart (3 Commands)

```bash
git clone https://github.com/kazuhirokamim/byte.burger.git
cd byte.burger
npm install && npm test -- --run && npm run dev
```

---

## Author

**Philip Kazuhiro Kamimura** — Full Stack Software Engineer  
[Portfolio](https://portfoliokazuhiro.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/philip-kazuhiro-k-023225333/) · [GitHub](https://github.com/kazuhirokamim)
