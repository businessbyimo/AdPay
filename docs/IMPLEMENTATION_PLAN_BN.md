# AdPay ওয়েবসাইট: শুরু থেকে শেষ পর্যন্ত বাস্তবায়ন পরিকল্পনা

এই ডকুমেন্টটি আপনার দেওয়া ফিচার লিস্টকে **ডেভেলপমেন্ট-রেডি একশন প্ল্যানে** রূপান্তর করে।

## ১) ভিশন ও UX প্রিন্সিপল
- Mobile-first: 360px–480px স্ক্রিনকে baseline ধরে UI ডিজাইন করা হবে।
- App-like feel: card UI, smooth transition, thumb-friendly buttons (min 44px touch target)।
- Color system:
  - Primary: Blue + Purple gradient
  - Secondary: Light sky blue
  - Success: Green
  - Error: Red
  - Background: Off-white / light gray
- Typography: পরিষ্কার ও মোটা বাংলা-সহায়ক ফন্ট (fallback stack সহ)

## ২) ফিচার ম্যাপ (User Side)
- Public: Home, Terms, Privacy, Risk
- Auth: Register, Login, Forgot Password
- Private: Dashboard, Earn, Plans, Deposit, Wallet, Withdraw, Referral, Support, Profile, Notifications

## ৩) ফিচার ম্যাপ (Admin Side)
- Admin Dashboard
- User Management
- Deposit Approval
- Withdraw Approval
- Plan Management
- Site Settings / Limits Control

## ৪) ডাটাবেস ডিজাইন (Core Tables)
- `users`: নাম, ইমেইল/মোবাইল, পাসওয়ার্ড hash, রেফার তথ্য, স্ট্যাটাস
- `plans`: প্ল্যান মূল্য, দৈনিক ads limit, দৈনিক earning, duration
- `user_plans`: কোন ইউজার কোন প্ল্যান active
- `ad_tasks`: ad view session log, timer validation
- `wallets`: main/pending/referral balance summary
- `wallet_transactions`: credit/debit ledger
- `deposits`: payment proof + approval status
- `withdraw_requests`: pending/approved/paid flow
- `referral_commissions`: কে কাকে রেফার করে কত কমিশন পেল
- `notifications`: user notifications
- `support_tickets` ও `support_messages`: chat support
- `login_logs`: IP + device + login history
- `admin_users`: admin authentication

## ৫) আয়ের লজিক (Business Rules)
- Timer complete না হলে ad earning credit হবে না।
- Daily ad limit plan অনুযায়ী enforce হবে।
- Suspicious behavior (rapid repeat, same IP multi-account) flag করা হবে।
- Deposit/Withdraw সরাসরি ব্যালেন্সে যাবে না; admin approval লাগবে।
- Wallet ledger immutable রাখা হবে (audit-friendly)।

## ৬) সিকিউরিটি নীতিমালা
- Password hashing: `password_hash()` / `password_verify()`
- Session hardening: session ID regenerate, inactivity timeout
- CSRF token forms-এ যুক্ত করা
- Input validation + prepared statements (SQL injection protection)
- Upload validation (deposit screenshot MIME + size limit)
- IP/device logging + brute-force attempt throttling

## ৭) UI পেজ-বাই-পেজ চেকলিস্ট
1. Home: hero, CTA, how-it-works, plan preview, stats, legal links
2. Register: realtime validation, password strength, terms সম্মতি
3. Login: clean card UI, forgot link
4. Dashboard: balance card, today earning, ads watched, plan days left
5. Earn: remaining ads, watch button, timer, rule notice
6. Plans: highlighted best plan, buy now
7. Deposit: method, amount, txn id, screenshot upload
8. Wallet: balance বিভাজন + transaction history
9. Withdraw: method, amount, minimum limit notice
10. Referral: link + copy, total refs, commission
11. Support: chat-style ticket messages
12. Profile: basic info + password change + login history
13. Notifications: system/user alerts timeline
14. Legal: terms/privacy/risk

## ৮) ডেভেলপমেন্ট ফেজ
- Phase 1: Core setup + DB + auth
- Phase 2: Dashboard + wallet + plan engine
- Phase 3: Earn module + anti-abuse controls
- Phase 4: Deposit/withdraw + approval workflow
- Phase 5: Referral + notifications + support
- Phase 6: Admin panel + settings + reports
- Phase 7: QA, security audit, launch

## ৯) InfinityFree Deployment Notes
- `public/` কে web root হিসেবে deploy করতে হবে।
- `.env` ব্যবহার সম্ভব না হলে config ফাইলে server-specific values রাখতে হবে।
- Upload folder writable permissions নিশ্চিত করতে হবে।
- Cron না থাকলে pseudo-cron strategy (on-request scheduler) ব্যবহার করা যায়।

## ১০) Launch Checklist
- সকল critical flow end-to-end test করা
- ডুপ্লিকেট transaction protection
- Payment approval trail যাচাই
- Backup policy set
- Admin account 2-layer protection (strong password + IP restriction if possible)
