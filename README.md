# AdPay (Mobile-First Online Income Platform)

AdPay is a **mobile-first** PHP + MySQL web application blueprint for building a real-user earning platform.

## Tech Stack
- PHP 8+
- MySQL / MariaDB
- phpMyAdmin
- InfinityFree-compatible deployment structure
- HTML/CSS/Vanilla JS (mobile-first UI)

## Project Goals
- Real user registration, authentication, and wallet tracking
- Ad-watch earning flow with timer and anti-abuse checks
- Plan purchase, deposit, withdrawal, and referral commission
- Admin approval pipeline for finance operations
- Security-first implementation (password hash, session lock, IP logging)

## Directory Structure
- `public/` — web root (deploy this folder to hosting)
- `public/assets/` — CSS/JS/static assets
- `database/schema.sql` — initial database schema
- `docs/IMPLEMENTATION_PLAN_BN.md` — detailed Bengali implementation plan

## Quick Start (Local)
1. Create database and import `database/schema.sql`.
2. Run a local server from repo root:
   ```bash
   php -S 0.0.0.0:8080 -t public
   ```
3. Open `http://localhost:8080`.

## Delivery Roadmap
1. Foundation setup (config, DB, reusable layout)
2. Auth (register/login/logout/forgot)
3. User dashboard and wallet
4. Earn workflow (ads + timer + caps)
5. Deposit/withdraw workflow
6. Referral + notification + support
7. Admin panel
8. Security hardening + launch checklist
