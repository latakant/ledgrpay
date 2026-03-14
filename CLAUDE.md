# LEDGRPAY — Principal Architect Context Brief
# CORTEX v11.0 · FinTech Digital Wallet
# Last verified: 2026-03-14

## 0. SNAPSHOT

Digital wallet · Top-up · Transfer · Withdraw · Immutable ledger · Every rupee tracked
Stack: NestJS 10 · Prisma · TypeScript · BullMQ · Next.js 15 · React 19 · Tailwind 4
Status: Pre-build · Score: N/A → ALLOW · Cortex governed

---

## 1. ACTORS

```
User               → top-up · transfer · withdraw · view history
Admin              → freeze wallet · flag suspicious · view all transactions
ComplianceOfficer  → export reports · review flagged accounts · KYC approval
```

---

## 2. CORE MODULES

```
auth            JWT + OTP (2FA mandatory for withdrawals)
wallets         one per user · INR balance as Decimal(10,2) · status (ACTIVE/FROZEN)
ledger          append-only entries · DEBIT/CREDIT type · never UPDATE · reversal only
topup           Razorpay payment → credit wallet (idempotent via webhookId)
transfer        debit sender + credit receiver in $transaction · idempotency key
withdrawal      bank account verify → payout API · T+1 settlement · OTP gate
limits          daily transfer cap · per-transaction cap · KYC tier multipliers
kyc             TIER_0 (no KYC) · TIER_1 (PAN) · TIER_2 (Aadhaar+PAN) · limits per tier
compliance      freeze wallet · flag transaction · export JSONL report · audit log
notifications   every credit/debit → push + email · withdrawal status updates
```

---

## 3. CRITICAL BUSINESS RULES

**Wallet lifecycle:** ACTIVE → FROZEN (admin action) → CLOSED
**KYC tiers:**
- TIER_0: top-up ₹10k/day · transfer ₹5k/day · no withdrawal
- TIER_1: top-up ₹50k/day · transfer ₹25k/day · withdrawal ₹10k/day
- TIER_2: top-up ₹2L/day · transfer ₹1L/day · withdrawal ₹50k/day

**Transfer:** `$transaction(debit sender + credit receiver)` — atomic, no partial writes
- Check balance inside transaction — not before
- Idempotency key (UUID from client) — same key = return original result, no double debit
- Frozen wallet: reject all outgoing ops immediately

**Withdrawal:** OTP verification required · Bank account must be verified first
T+1 settlement via payout API · on failure → reverse credit back to wallet (new ledger entry)

**Razorpay topup:** HMAC webhook → idempotent credit (ProcessedWebhookEvent table)

---

## 4. CODING STANDARDS

Follow `ai/core/SYSTEM_LAWS.md` — ALL 7 laws · Law 3 is CRITICAL here.
TypeScript: no `any` · explicit return types · interface for shapes
NestJS: Controller → Service → Prisma · DTOs with class-validator
Money: Decimal(10,2) in DB · paise only for Razorpay API calls
Multi-table ops: ALWAYS `$transaction` · Errors: P2002→409 · P2025→404

---

## 5. INVARIANTS (HARD HALTS — STRICTEST OF ALL APPS)

- Ledger entries are NEVER updated or deleted — reversal = new entry only (Law 3)
- Balance check MUST be inside `$transaction` — never check then write separately
- Every transfer MUST have an idempotency key — reject duplicates silently (return original)
- Withdrawal requires fresh OTP — cached auth token is NOT sufficient
- FROZEN wallet: block ALL outgoing transactions immediately · no exceptions

---

## 6. GOVERNANCE

CORTEX v11.0 governs all AI work.
Every session: `/cert-session` · Every commit: `/cert-commit`
Score: N/A → ALLOW (run `/cert-verify` after first code)
Domain adapter: `fintech-ledger`
Law 3 (Immutable Transactions) fires on every ledger operation — hard halt on violation.
