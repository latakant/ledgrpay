# LEDGRPAY — Hard Invariants (HALT on violation)

1. Ledger entries NEVER updated or deleted — reversal = new entry only (Law 3)
2. Balance check MUST be inside $transaction — never check-then-write
3. Every transfer MUST have idempotency key — duplicate = return original, no double debit
4. Withdrawal requires fresh OTP — cached auth token NOT sufficient
5. FROZEN wallet: block ALL outgoing transactions — no exceptions
6. Money stored as Decimal(10,2) INR in DB — paise only for Razorpay API
