# Olabobola Omofolawe Isaac — Portfolio

- **Owner:** Olabobola Omofolawe Isaac
- **Live website:** [Open the portfolio](https://olabobola-omofolawe-portfolio.netlify.app/)
- **GitHub repository:** [olabobola-omofolawe-portfolio](https://github.com/Omofolawe20/olabobola-omofolawe-portfolio)
- **Status:** Public static website deployed on Netlify; deploys from `main` when GitHub changes are pushed
- **Access model:** Public portfolio content and links; no sign-in or visitor database

This portfolio presents my software engineering work and practical automation demos in e-commerce, real estate and service bookings. It links to the live project websites and selected GitHub repositories.

---

## Contents

1. [What the portfolio includes](#1-what-the-portfolio-includes)
2. [How it works](#2-how-it-works)
3. [Featured projects](#3-featured-projects)
4. [How it was built](#4-how-it-was-built)
5. [Run it locally](#5-run-it-locally)
6. [Deployment and updates](#6-deployment-and-updates)
7. [Files](#7-files)
8. [Boundaries and next steps](#8-boundaries-and-next-steps)

---

## 1. What the portfolio includes

- A responsive introduction to my software engineering and automation interests.
- Selected project cards linking directly to the live demos.
- A short biography and areas I am building experience in.
- Links to other projects hosted on GitHub.
- A contact section linking to my GitHub profile.

## 2. How it works

```mermaid
flowchart LR
  Visitor[Portfolio visitor] --> Site[Static HTML, CSS and JavaScript]
  Site --> Projects[Three live Netlify demos]
  Site --> GitHub[Selected GitHub repositories]
```

The browser loads the static files from Netlify. JavaScript handles the small-screen navigation menu and current year in the footer. Project cards are ordinary links to the separately hosted apps; the portfolio itself has no API or database.

## 3. Featured projects

| Project | What it demonstrates | Live website | Source code |
|---|---|---|---|
| VoltEdge | E-commerce checkout, inventory reservation, order review and workflow events | [Open VoltEdge](https://voltedge-ecommerce-automation.netlify.app/) | [GitHub](https://github.com/Omofolawe20/voltedge-ecommerce-automation) |
| Terrace & Co. | Property enquiry scoring, listing match, assignment and human-reviewed handoff | [Open Terrace & Co.](https://real-estate-ai-automation-pt22.netlify.app/) | [GitHub](https://github.com/Omofolawe20/real-estate-ai-automation) |
| Good Hours | Appointment scheduling for an esthetician or decorator, with conflict checks and reminder events | [Open Good Hours](https://service-booking-automation.netlify.app/) | [GitHub](https://github.com/Omofolawe20/service-booking-automation) |

The GitHub section also links to my task manager, job tracker and Dia prototype.

## 4. How it was built

1. Wrote the page structure in semantic HTML, including the navigation, hero, work, about and contact sections.
2. Built the visual layout, typography, colour system, responsive breakpoints and project-card artwork in CSS.
3. Added JavaScript for the mobile menu and footer year.
4. Linked the project cards to the deployed demo websites and selected source repositories.
5. Configured Netlify to publish this folder directly, with no build command.

**Stack:** HTML, CSS, vanilla JavaScript, GitHub and Netlify.

## 5. Run it locally

No build tools or package installation are needed.

1. Clone or download the repository.
2. Open `index.html` in a browser, or serve the folder with any static web server.
3. Use the project cards to visit the online demos. The demo apps are hosted separately and do not need to be running locally.

## 6. Deployment and updates

Netlify publishes the repository root (`publish = "."`). The production site is connected to the GitHub `main` branch. Pushing a README, content, CSS or JavaScript change starts a new Netlify deployment.

## 7. Files

| File | Purpose |
|---|---|
| `index.html` | Portfolio content, page structure and project links |
| `styles.css` | Responsive page layout and visual design |
| `repo-cards.css` | Styles for the GitHub project cards |
| `script.js` | Mobile navigation and footer year |
| `netlify.toml` | Static publish directory and security/cache headers |

## 8. Boundaries and next steps

- The portfolio is informational; it does not accept messages or collect visitor data.
- The three linked apps are independent public demo websites. Their data behaviour and limitations are described in each project's README.
- A custom domain, contact email or LinkedIn profile can be added when preferred.
