# Tom Sportsbook

Tom is an original, mobile-first sportsbook interface foundation.

## Current status

The first deployment is a **non-wagering product preview**. It includes a responsive sports navigation, illustrative fixtures and odds, a working client-side bet slip, stake/return calculations, and account/wallet preview dialogs.

It does not accept deposits, withdrawals, real stakes, or bets. The sample fixtures and prices are not live data and must never be represented as live odds.

## Before real-money launch

A production sportsbook requires a properly verified licence and legal review for each operating jurisdiction, an approved odds/data contract, a compliant payment provider, secure authentication and KYC/age verification, a server-side betting engine, an immutable wallet ledger, bet settlement and reconciliation, fraud/AML controls, responsible-gambling limits and self-exclusion, admin audit trails, monitoring, backups, and security testing.

Never put provider secrets or payment secret keys in browser code or commit them to Git. Configure secrets as server-side environment variables in the hosting platform.

## Deploy

This repository currently contains a static `index.html` and can be deployed as a static site on Vercel by importing the repository. No build command is required.

## Next engineering phase

Replace the illustrative data with a contracted odds provider via a server-side adapter. Implement backend APIs and database transactions before enabling any stake placement. Payment and betting operations must be idempotent and verified server-side.
