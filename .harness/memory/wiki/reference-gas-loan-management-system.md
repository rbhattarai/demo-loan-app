# Reference: loan management system built on Google Apps Script and Sheets (video)

A walkthrough video of a third-party loan management web app that uses Google Sheets as its
database and Google Apps Script as its backend. It is **not** demo-loan-app. It is a feature
reference for what a fuller lending system includes: customers, EMI collection, overdue fees and
roles. The transcript was machine-made (faster-whisper base); misheard words are marked
`[unclear: "..."]`.

## Key Takeaways
- Three roles with a permission matrix: **admin**, **manager** and **user**. Users only record
  payments for the loans assigned to them. Managers add, edit and delete customers, approve or
  reject loans, collect EMIs, manage groups, and view transactions, reports and email logs
  (12:59–13:38).
- Loan statuses go beyond approve/reject: the edit screen offers **Rejected** (with rejection
  details) and **On hold** (08:18–08:36). This is a precedent for SCRUM-27, "reject with reason".
- Repayment is modeled as **EMI installments** on a schedule (weekly or monthly), with a
  payment calendar (green = paid, red = unpaid) and an overdue view (09:00–09:44).
- Collection is done by **groups/teams**: a loan is assigned to a repayment group, and that team
  records EMI payments in the field (05:42–06:54, 08:36–08:52).

## Important Points
- Loan application (00:38–04:52): pick an existing customer or enter a new one, in a multi-step
  form: personal details → email OTP verification → address → KYC documents (uploaded to Google
  Drive) → reference person → loan details (type fresh or top-up, amount, tenure in months, payment
  frequency, disbursed amount [unclear: "this this bus amount"], total payable). The monthly and
  weekly EMI amounts are shown before submit.
- Customers have a document view and a transaction history (05:03–05:20; heard as
  [unclear: "larger"], most likely "ledger").
- Paid-off loans can be **renewed**, and receipts can be printed as PDF (07:29–07:45).
- **Late fees**: applied from the overdue view, once per day per loan, as a configurable
  percentage (2% shown, changed to 30% in the demo) (09:44–11:06). Fees appear as transactions
  next to manual entries (EMI payments, daily savings) (11:06–11:35).
- Settings hold the business rules: renewal discount 0.5%, insurance fee 1%, minimum and maximum
  loan amount (11:54–12:17).
- Other modules: reports (collection, loans, performance), email logs, user management,
  dark mode, and an AI assistant that answers questions over the sheet data (11:35–12:46).

## Do's and Don'ts
- **Do** record who rejected a loan and why, and allow an intermediate *on hold* state, rather
  than a bare status flip (08:18–08:36).
- **Do** show the borrower the repayment amount per installment before submitting (04:29–04:42).
- **Do** keep fee rules (late fee %, limits) as settings, not constants (10:40–10:53, 12:06–12:17).
- **Don't** apply a late fee more than once per day for the same loan; the reference system
  enforces this (10:32–10:40).

## Relevance to demo-loan-app
The demo has none of: customers as separate records, KYC, tenure/EMI, collection groups,
overdue/fees, roles or authentication. The closest current need is **SCRUM-27** (reject with
reason). This video shows a "rejection details" field plus an "on hold" status as one way to model
it. Adopting either would change the shared `Loan` shape in both units.

## Sources
- `\\ROHAN\NAS.DEMO-LOAN-APP\vids\How to Build a Loan Management System with Google Apps Script & Google Sheets  E43-1920x1080-avc1-mp4a.mp4`
  (13:47); timestamps above are from it. Transcript: `.harness/memory/wiki/transcripts/loan-management-system-google-apps-script-E43.txt`
  (committed; faster-whisper base, cpu/int8), 2026-12-19
