# NewsPro — News, Jobs & Advertising Platform

**A connected digital publishing and recruitment experience, engineered by Ebeneza Tech Solutions Ltd.**

NewsPro is a responsive web application concept that brings news publishing, career opportunities and advertising enquiries into one platform. It combines a public-facing news and jobs portal with an administrative workspace for managing editorial content, recruitment records, advertiser leads, website presentation and local demo data.

> **Built for publishers, media organisations and businesses that want to bring content, opportunities and commercial enquiries together in one digital experience.**

**Product:** NewsPro  
**Software development company:** Ebeneza Tech Solutions Ltd  
**Location:** Kampala, Uganda  
**Project technical contact:** Kisakye Paul — Software Developer

---

## At a glance

| Area | Included in this project |
|---|---|
| Public experience | News homepage, breaking-news area, categories, article pages and search |
| Jobs portal | Job listings, job details and a demo application workflow |
| Advertising | Advertising packages, campaign presentation and advertiser enquiry form |
| Editorial administration | Article management, publishing states, categories, tags and comment moderation |
| Recruitment administration | Jobs, applications, employers and candidate records |
| Business enquiries | Advertiser enquiries, contact messages and newsletter subscribers |
| Website configuration | Branding, theme colours, homepage sections, SEO and general settings |
| Data tools | Local persistence, CSV exports, JSON backup and restore |

## Product experience

### Public website

The public portal is designed to help visitors discover timely information and relevant opportunities through a clear, editorial-style interface.

- Breaking-news ticker and featured lead story.
- Latest news, featured articles and trending topics.
- News categories and article detail pages.
- Related stories, bookmarks and reader comments submitted for moderation.
- Jobs portal with search, job details and demo applications.
- Advertise With Us page with configurable packages and an enquiry form.
- About, Contact and newsletter subscription experiences.
- Responsive layouts for desktop, tablet and mobile screens.

### Administration workspace

The admin area brings the main management workflows together in one place.

- Dashboard overview and recent activity.
- Article create, read, update and delete workflows.
- Draft, published and scheduled article states.
- Category, tag and comment management.
- Job, application, employer and candidate records.
- Advertising campaigns, advertiser enquiries and packages.
- Contact messages and newsletter subscribers.
- Branding and theme colour settings.
- Homepage section visibility and hero content controls.
- SEO and general website settings.
- Media URL library and data exports.
- JSON backup, restore and browser-side health information.

The interface is intended as a working frontend prototype. Sample records are provided so the experience can be explored immediately.

---

## Technology

This version intentionally uses a lightweight browser-based stack:

- **HTML5** for page structure.
- **Tailwind CSS** via its browser CDN for utility styling.
- **Custom CSS** for application-specific components and responsive behaviour.
- **Vanilla JavaScript** for routing, rendering, interactions and data operations.
- **Browser Local Storage** for persistence in the current browser profile.
- **Lucide icons, Google Fonts and Unsplash demo imagery** loaded from external CDNs/services.

No React, PHP, application server or database is required to run this prototype.

## Run locally

### Option 1 — Windows shortcut

1. Download and extract the project.
2. Open the `newspro-portal` directory.
3. Double-click `open-newspro.bat`.

The batch file opens `index.html` in the default browser.

### Option 2 — Python static server

Open PowerShell in the project directory and run:

```powershell
py -m http.server 8080
```

Then visit:

```text
http://localhost:8080
```

### Open the administration area

- Open the public website from `index.html`.
- Use the dashboard icon in the public header to enter the admin workspace.
- Or open the admin route directly: `http://localhost:8080/#/admin/dashboard`.
- Use **View website** in the admin profile menu to return to the public portal.

An internet connection is required for the Tailwind browser CDN, Lucide icons, Google Fonts and remote demo images. The application files and core JavaScript are stored locally.

---

## Data and persistence

Application records and editable website settings are stored under this browser Local Storage key:

```text
newspro-portal-v1
```

Changes remain available after refresh when the same browser profile and origin are used. Local data is not automatically shared with another browser, computer or administrator.

Use **Admin → Backup & Restore** to download a JSON backup. A previously exported NewsPro JSON backup can be selected for restoration. Restoring a backup replaces the current local demo dataset. The **Reset demo data** action also replaces current local changes with the original sample data.

**Export backups regularly during testing.** Clearing browser data or changing the browser profile can remove locally stored records.

---

## Project structure

```text
newspro-portal/
├── index.html              # Application entry point
├── README.md               # Project overview and setup guide
├── open-newspro.bat        # Windows launch shortcut
└── src/
    ├── css/
    │   └── styles.css      # Custom application styles
    └── js/
        └── app.js          # Routing, UI, demo data and interactions
```

## Important scope and production-readiness notice

This repository contains a **browser-only functional prototype**. It demonstrates the product experience and local management workflows; it is not yet a secure, multi-user production publishing or recruitment service.

Local Storage is controlled by the browser user. It is not a secure database, does not provide server-side access control, and must not be used to store real passwords, private CVs, confidential applicant information, payment information or production credentials.

Before public production deployment, the platform should be extended and independently tested with the following capabilities:

1. **Backend and PostgreSQL:** API services, PostgreSQL schema, versioned migrations, indexes, foreign keys, backups and transaction handling.
2. **Authentication and permissions:** server-side authentication, secure password hashing, session management, role-based authorization and administrative audit logs.
3. **Secure media and documents:** validated uploads, private storage for candidate documents, access controls and production object storage where appropriate.
4. **Operational protections:** server-side validation, output sanitization, rate limiting, spam prevention, secure headers and suitable CSRF protections.
5. **Real communications:** configured email delivery, password-reset workflows, job notifications, newsletter consent and unsubscribe handling.
6. **Verified analytics:** an analytics provider and server-side monitoring. Dashboard traffic charts and category distribution visuals in this prototype are illustrative; they are not verified audience measurements.
7. **Production infrastructure:** HTTPS, hosting, monitoring, error reporting, database backup and restore drills, deployment procedures and rollback documentation.
8. **Publisher information and compliance:** confirm the legal publisher/operator identity, official contact channels, social profiles and jurisdiction-appropriate privacy, editorial, advertising and recruitment policies.

The current health panel reports browser-side application and Local Storage checks only. It does not indicate that a production server, PostgreSQL database, email provider or analytics service is connected.

---

## About the software development company

### Ebeneza Tech Solutions Ltd

**Ebeneza Tech Solutions Ltd** is the software development company responsible for the design and development of this NewsPro implementation. Based in **Kampala, Uganda**, the company focuses on building practical digital products and business technology solutions.

The NewsPro project demonstrates how a publishing and recruitment platform can bring together public content, job opportunities, advertising enquiries and operational management in one cohesive application.

### Technology and project services

For organisations considering a similar platform or a tailored digital solution, the project showcases capabilities in:

- Website design and development.
- Custom web application development.
- Business management systems and workflow automation.
- Frontend and backend application engineering.
- Database design and integration planning.
- API development and third-party service integration.
- Responsive user interfaces and administration dashboards.
- Existing application improvement, maintenance and technical support.

**Project enquiries:** Contact the development team using the details below to discuss customization, deployment planning, a similar platform or another software project.

---

## Project technical contact

**Kisakye Paul — Software Developer**  
Project portfolio and further development work:

- **Portfolio:** [Explore the development portfolio](https://pauldeveloper73.github.io/Kisakye-Paul-Elite-Portifolio/)
- **Email:** [kisakyepaul73@gmail.com](mailto:kisakyepaul73@gmail.com)
- **GitHub:** [github.com/pauldeveloper73](https://github.com/pauldeveloper73)
- **WhatsApp:** [Start a project conversation](https://wa.me/256774185964)

For website development, custom software, business applications, web or mobile application projects, and opportunities to collaborate, use the contact links above.

---

## Credits and attribution

**Designed and developed by Ebeneza Tech Solutions Ltd — Kampala, Uganda.**  
**Project developer:** Kisakye Paul.

This project is presented as a NewsPro platform implementation and frontend prototype. The website publisher or operating organisation should be configured separately in the application and verified before production launch; software development attribution does not by itself establish publisher ownership.

**ENGINEERED FOR PURPOSE. BUILT FOR BUSINESS. DESIGNED FOR REAL-WORLD IMPACT.**

© Ebeneza Tech Solutions Ltd. All rights reserved.
