# H15WA Manager

Private single-owner capital and staking dashboard.

## Stack
- Static frontend hosted on Vercel
- Supabase Auth (email magic link) and PostgreSQL
- Supabase publishable key only in browser; row-level security protects user data

## Features
- Independent RWF, KWD, USD ledgers and formatting (RWF 0 decimals, KWD/USD 2 decimals)
- Verified opening balance entry per currency
- Active / Reserve / Locked / Committed balances
- Stake sizing: max(5% of Overall Balance, currency minimum)
- Active-only stake commitment and actual-return settlement
- Ledger and capital-rule visibility

The backend owner-email restriction and database triggers remain authoritative. Do not add service-role credentials to the frontend.
