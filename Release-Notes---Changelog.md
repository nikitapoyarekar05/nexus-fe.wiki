# 📦 Release Notes – Neighbourly MVP

## 🚀 Version 1.0 – MVP Launch (June 10, 2025)

### ✅ Features Completed

#### Frontend
- Landing Page with header, footer, and content sections
- Browse Listings Page (with Search)
- Listing Details Page
- About Us Page
- Favorites Page (View and search saved listings)

#### Backend
- API Endpoints:
  - `GET /listings`
  - `GET /listing/:id`
  - `GET /listings`
  - `GET /listings`
  - `GET /listings`
- PostgreSQL database setup via TypeORM
- Integration with Strapi for dynamic content

#### CMS (Strapi)
- Setup local instance
- Defined content types for site content management

#### CI/CD & Hosting
- Frontend hosted on Vercel with CI/CD triggered on push to `main`
- Backend deployed to AWS EC2 with GitHub Actions for automatic deployment
- Database hosted on AWS RDS

---

### 🐞 Fixes & Improvements
- Addressed review feedback on UI responsiveness
- Refactored backend code for cleaner API handling
- Implemented initial unit tests for BE and FE

---

### 📌 Known Issues
- Strapi not deployed; currently only used locally
- No authentication layer implemented
- Preview listings sorting still under development

---

Let me know if you'd like a **markdown file download**, or to split the documents into Wiki pages directly.
