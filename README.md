# FiBucks

A personal finance tracker. You sign up, confirm your email, enter your income and spending, and see where the money goes on a dashboard with charts.

Live at [fibucks.com](https://fibucks.com).

Group project, Fall 2024. Four contributors; I wrote 64 of the 82 commits.

## What it does

- Sign up and log in with hashed passwords (bcrypt) and JWT access and refresh tokens (jose)
- Email verification sent with Nodemailer
- Add, edit and delete transactions; enter monthly finance details
- Dashboard charts of income, expenses and trends (Chart.js and Recharts)
- Light and dark themes

## Stack

Next.js 14 (App Router, API routes), TypeScript, MongoDB with Mongoose, Tailwind CSS with Radix UI, react-hook-form with Zod. Tests use Mocha and Chai.

## Run it

```bash
npm install
cp .env.sample .env   # DB_URL, ACCESS_TOKEN_SECRET, REFRESH_TOKEN_SECRET, MAILER_USER, MAILER_PASS, NEXT_PUBLIC_FRONTEND_URL
npm run dev
npm test
```
