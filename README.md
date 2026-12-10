# Best Health Chile — Website Case Study

> 🇬🇧 Case study of the website I designed, built and run for **Best Health Chile**, the home healthcare company I founded in Santiago, Chile.
> 🇨🇱 Caso de estudio del sitio web que diseñé, construí y administro para **Best Health Chile**, la empresa de salud domiciliaria que fundé en Santiago. Resumen en español al final.

**Live site:** https://besthealth.cl · **Role:** founder, designer and site owner · **Tools:** Sitejet (no-code website builder), cPanel, Appointy, Adobe Illustrator, Photoshop, Canva · **Period:** 2022 – present

![Home page, desktop](screenshots/home-desktop.png)

## The company

I founded Best Health Chile in 2022 to provide home care, outpatient nursing procedures and hospital-at-home services for older adults and people with chronic conditions in the Santiago Metropolitan Region.

- **Impulso Chileno 2026** award winner (Fundación Luksic)
- Exhibition stand and business matchmaking at **Expo InnovaSalud 2025** (Universidad de Chile)
- Certified **Empresa Mujer** (women-led business, ChileCompra)

## The problem

Families looking for home care in Chile usually find a phone number and little else. They need to understand quickly which services exist, what equipment they can rent, and how to book an assessment, often while dealing with a hospital discharge.

The site had to:

1. explain six service lines in plain language;
2. let families book a home assessment without a phone call;
3. present the company's move toward **smart home care** (IoT sensors monitored by nurses);
4. be easy for me to update without a developer.

## What I did

- **Domain, hosting and email:** bought the domain, set up hosting on cPanel and the business email.
- **Information architecture:** one long landing page with anchored sections (Home, Services, Equipment rental, Contact), plus FAQ, legal notice and privacy pages.
- **Brand and visual design:** created the logo system and colour palette, and designed every section and icon set.
- **Content:** wrote all copy in Spanish and published English, French and German versions.
- **Booking and leads:** embedded Appointy for online appointments (`agenda.besthealth.cl`) and added a contact form with captcha and a privacy-policy consent checkbox.
- **Trust signals:** patient and procedure counters (350 patients, 1,800 procedures) and partner logos.

| Services | Equipment rental |
|---|---|
| ![Services section](screenshots/services.png) | ![Equipment rental section](screenshots/equipment.png) |

<img src="screenshots/mobile-hero.png" alt="Home page on a mobile phone" width="280">

## Design system

Documented in [docs/design-system.md](docs/design-system.md).

| Token | Value |
|---|---|
| Primary | `#007BFF` |
| Primary strong | `#1775FF` |
| Accent (lavender) | `#AA9DF5` |
| Warm accent | `#F58220` |
| Headings / body | Roboto / Open Sans |

## Self-review: what I would improve

I audited my own site the way I would test a product as a QA analyst.

| Finding | Why it matters | Fix |
|---|---|---|
| White text on the lavender buttons has a contrast ratio of 2.4:1 | WCAG 2.1 AA requires 4.5:1 for normal text | Use the primary blue for buttons, or darken the lavender |
| Lavender service titles on light grey: 2.1:1 | Hard to read for older users, the main audience | Use dark blue or near-black titles |
| Builder template pages were still published in the sitemap | Hurts SEO and credibility | Unpublish unused template pages and check the sitemap after each release |
| Language links render without spacing ("EspañolEnglish…") | Looks broken and is hard to tap on mobile | Add spacing and a proper language menu |
| Builder output loads jQuery, icon fonts and large CSS bundles | Slower first load on mobile networks | A hand-coded rebuild would remove most of this |

## What I learned

- How to turn a care service that families find confusing into a short, scannable page with one clear call to action.
- The limits of no-code tools: fast to launch, but harder to control accessibility, performance and clean markup. This is what motivated me to study front end development.
- Why testing matters: small issues like contrast, leftover pages or a broken menu reach real users if nobody checks.

## Next step

Rebuild the site in hand-written HTML, CSS and JavaScript, with automated tests (Playwright) and accessibility checks (axe, Lighthouse).

---

## Resumen en español

Fundé Best Health Chile en 2022 y armé su sitio web completo: compré el dominio, configuré el hosting y el correo, diseñé la marca, escribí los contenidos en cuatro idiomas e integré la agenda en línea y el formulario de contacto. Lo construí con Sitejet, un constructor visual. Este repositorio documenta el proceso, el sistema de diseño y una autoevaluación de calidad con las mejoras que haría.

---

Brand, logo, screenshots and content © Best Health Chile SpA. All rights reserved.

**Loreto Huerta** · Front End / QA, health tech · [github.com/pacilhh](https://github.com/pacilhh)
