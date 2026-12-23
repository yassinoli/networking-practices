# LinkedIn post — 01Blog (ready to copy-paste)

⚠️ BEFORE POSTING: the repo README still publishes the default admin credentials in plain text (verified 2026-12-16). Remove them first — exact replacement text and commands are in workspace/proactivity/2026-12-15-01blog-readme/README-admin-fix.md — then post this with the repo link.

Attach the 3 images in order: 01blog-post-1.png, 01blog-post-2.png, 01blog-post-3.png
Tag Zone01 Oujda when posting. No teammate tag needed — solo project.

---

Building a social app is only half the work. Securing it and moderating it is the other half.

As part of my learning journey at Zone01 Oujda, I built 01Blog — a full-stack student social blogging platform where learners document their progress, share posts, follow each other and join discussions.

The stack: Spring Boot (Java 17) with Spring Security and Spring Data JPA, an Angular frontend, and PostgreSQL — built solo, end to end.

Some of the key features I built:

• Real JWT authentication: register, login and logout, with USER and ADMIN roles and banned-user handling
• Profiles with avatars and a follow system, feeding a subscribed home feed — plus an Explore view of all posts, with pagination
• Posts with image and video media, likes and comments
• Reports and a full admin dashboard: stats, user management, ban and role changes, hiding posts, resolving reports
• Real-time notifications over a native WebSocket endpoint
• Ownership checks throughout: only a post's owner (or an admin) can edit or delete it

The hardest bug taught me the most: a 403 that wasn't a bug at all. Registering doesn't return a token — only login does — and tokens expire. Debugging that forced me to understand how authentication really flows between Angular and Spring Security, instead of just wiring it up.

Auth is a system, moderation is a feature, and neither can be bolted on at the end.

🔗 GitHub: https://github.com/yassinoli/01blog

#Java #SpringBoot #Angular #PostgreSQL #JWT #FullStack #SoftwareDevelopment #Zone01Oujda

---
Published: 2026-12-16 — https://www.linkedin.com/feed/update/urn:li:ugcPost:7538898501775183872/
