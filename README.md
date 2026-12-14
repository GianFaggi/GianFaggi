# Gianfranco Faggi

**Backend-focused full stack developer** · C# / .NET · SQL Server · React + TypeScript

Santa Rosa, La Pampa, Argentina · [LinkedIn](https://www.linkedin.com/in/gian-faggi) · English B2

I build and run production software for hotels at **Arion Hospitality Solution**, where I make the technical and architecture decisions across 5+ systems (web, desktop and mobile). That code is private, so this profile shows how I work on my own projects.

## Featured projects

### Cal By Zynis · live at [cal.zynis.com.ar](https://cal.zynis.com.ar)

A personal expense tracker: one-off expenses, monthly services and installment plans, each month tracked as pending or paid, with a 6-month projection of what is already committed. Budgets per category, credit card statements, four currencies (ARS, USD, EUR, BRL), Spanish and English.

- **Stack:** .NET 10 Web API, EF Core, PostgreSQL 17, Docker; React 19, TypeScript, Vite, Tailwind CSS v4. API on Render + Neon, web on Vercel, with its own domain
- **Auth built in-house:** email verification, password reset, Google sign-in with PKCE, refresh sessions in an HttpOnly cookie, login attempt limiting, bcrypt
- **Tested:** 400+ xUnit tests, unit and integration against a real Postgres (Testcontainers), with layering rules enforced by architecture tests (NetArchTest); 28 frontend test files (Vitest + Testing Library)
- **CI:** GitHub Actions runs backend and frontend tests on every pull request, plus a Docker smoke test that boots the production image and waits for its health check
- **Process:** 100+ merged pull requests since April 2026, 6 architecture decision records, and a spec for every change before it is built (issue → spec → implementation → PR)
- The code is private; I'm happy to walk through it on request.

### [MTF By Zynis](https://github.com/GianFaggi/Zynis-MTF) · live at [mtf.zynis.com.ar](https://mtf.zynis.com.ar)

A notepad shaped like a desk: you write cards, leave them wherever you want, and drop finished ones into a jar that fills up with what you got done. Installable PWA, works offline, Spanish and English.

- **Stack:** React, TypeScript, Vite, Zustand, Tailwind CSS v4, vite-plugin-pwa, deployed on Vercel with its own domain
- **Tested:** 50+ unit test files (Vitest + Testing Library) and 12 end-to-end suites on phone and desktop (Playwright)
- **CI:** GitHub Actions runs lint, unit tests, build and e2e on every pull request
- **Documented decisions:** 9 architecture decision records, plus a spec for every change before it is built (issue → spec → implementation → PR)
- **Backend:** .NET 10 API for optional accounts (email and password or Google) and background sync between phone and PC; EF Core + Postgres 17, tested with xUnit + Testcontainers, on Render + Neon

## What I do at work

- REST APIs in ASP.NET consumed by web and mobile clients, deployed as Windows services
- Hotel Web Check-in integrated with the property management system (PMS)
- Migration of two Xamarin.Forms apps to .NET MAUI, in production
- SQL Server performance work: as a database administrator for the La Pampa provincial court system, I took a nightly batch process from 5 hours to 10 seconds by rewriting queries and tuning indexes

## Tech

| Area | Tools |
|---|---|
| Backend | C#, .NET, ASP.NET Core, REST APIs, Entity Framework Core |
| Databases | SQL Server, PostgreSQL, MySQL |
| Frontend | React, TypeScript, JavaScript, Vite, Tailwind CSS, PWA |
| Mobile and desktop | .NET MAUI, Xamarin.Forms, Windows Forms |
| Testing | Vitest, Playwright, xUnit, Testcontainers, unit and integration testing in .NET |
| DevOps | Docker, Git, GitHub Actions, Azure DevOps, CI/CD, Render, Vercel |

## Other repos

- [ProyectoToken](https://github.com/GianFaggi/ProyectoToken): JWT authentication in an ASP.NET Core API with Entity Framework Core and SQL Server
- Repos from 2022 are study projects from when I was training as a software developer (Android in Java, an ESP32 automatic pill dispenser, a gym management web app)
