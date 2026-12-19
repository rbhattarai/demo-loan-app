# Loan lending apps: industry feature and process reference

Background domain knowledge from a vendor guide (Nimble AppGenie blog, "How to Build a Loan
Lending App? Cost, Features & Process", updated September 17, 2026). It is a **marketing article**:
treat market figures and cost ranges as the vendor's claims, not verified data. Useful for
deciding what demo-loan-app does **not** do yet.

## Types of lending apps (pp. 5–8)
| Type | Typical features |
|---|---|
| Personal loan | Easy application, flexible repayment, credit score monitoring, personalized offers |
| Payday / cash advance | Quick funds, no credit check, direct deposit; high rates and fees |
| P2P lending | Direct borrower–lender matching, competitive rates, automated investing for lenders |
| Business loan | Credit lines, term loans, invoice financing, business-account integration |
| Student loan | Custom terms, in-school repayment, calculators |
| Mortgage | Digital application, document upload and tracking, calculators, real-time status |

## Essential features (pp. 9–10)
1. User registration and profile management, including identity verification with ID documents
2. Loan application: amount, purpose, repayment period, required documents
3. Credit scoring and risk assessment, with a transparent score
4. Loan approval and disbursement to a bank account
5. Repayment scheduling and notifications/reminders
6. Customer support (chat, email, phone)

Advanced features (pp. 11–12): AI recommendations, blockchain records, gamification,
multi-language support, analytics dashboard, integration with other financial services.

## Development process (pp. 13–16)
Market research → UI/UX → technical requirements (stack table: Node.js/Express is listed as a
backend option; PostgreSQL/MySQL/MongoDB; OAuth/JWT/TLS for auth; Stripe/PayPal for payments;
Docker/Kubernetes/GitHub Actions for DevOps) → frontend → backend → database → core features →
advanced features → QA (unit, integration, UAT) → deployment.

## Cost and monetization (pp. 17–20, vendor estimates)
- Total build: **$25k–$250k+**. Ranges per item: UI/UX $5–15k, frontend $10–30k, backend $15–40k,
  database $5–10k, advanced features $15–40k, QA $5–15k, deployment $3–8k,
  maintenance $5–12k per year.
- Revenue: interest (primary), origination fees (example: 1–6%), service fees/tips,
  subscriptions, late-payment fees, penalty fees (such as prepayment), cross-selling.

## Relevance to demo-loan-app
Of the essential features, the demo covers **application** (in a minimal form: name and amount) and
**approval** (approve/reject by an assigned approver). It has no user registration or
authentication, no credit scoring, no disbursement, no repayment schedule and no notifications
beyond SSE page reloads. Any of these would be a new REQ (design-principles rule 3: no new layers
without an approved REQ).

## Not covered
Pages 21–35 were not read: the run rendered only the first 20 pages. They likely continue the
monetization section and add an FAQ. Re-run with a higher `--max-images` to cover them.

## Sources
- `\\ROHAN\NAS.DEMO-LOAN-APP\docs\HowToBuildLoanApp.pdf`: image-only PDF, pages 1–20 rendered
  with `pdftoppm` and read as pictures (extractor `doc-extract --images`), 2026-12-19
