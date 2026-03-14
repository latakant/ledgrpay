# fintech-ledger — Financial Ledger & Money Movement Standards
> Load this before working on: wallets, accounts, transfers, transactions, balances, payouts, reconciliation.
> Applies to: BACKEND_DEV, SENIOR_FULLSTACK, PRINCIPAL_ARCHITECT
> App type: FinTech / Wallet / Lending / Payments Platform

---

## The Foundational Law: Double-Entry Bookkeeping

**Every money movement creates exactly TWO ledger entries — a debit and a credit.**
They must always sum to zero. Money is never created or destroyed — only moved.

```
Debit account A  + $100   →  account A balance decreases (for asset accounts)
Credit account B + $100   →  account B balance increases

Sum of all entries = 0  ← always, forever, no exceptions
```

If you have a single ledger entry for a transfer, your architecture is wrong. Stop and fix it.

---

## Account Types — Know These

```
ASSET      — money the platform/user owns (wallets, bank accounts, cash)
LIABILITY  — money the platform owes (user deposits held, pending payouts)
REVENUE    — income earned (fees, commissions, interest)
EXPENSE    — money spent (refunds, operational costs)
EQUITY     — net worth (Assets - Liabilities)
```

### Balance direction by account type

| Account Type | Debit effect | Credit effect | Normal balance |
|--------------|-------------|---------------|----------------|
| ASSET | Increases (+) | Decreases (−) | Debit |
| LIABILITY | Decreases (−) | Increases (+) | Credit |
| REVENUE | Decreases (−) | Increases (+) | Credit |
| EXPENSE | Increases (+) | Decreases (−) | Debit |

This is not optional knowledge. Get it wrong and your balances will be backwards.

---

## Transaction State Machine

```
INITIATED → PROCESSING → COMPLETED
                ↓              ↓
             FAILED        REVERSED  (via new reversal transaction — never edit)
```

**Terminal states:** COMPLETED, FAILED, REVERSED — no further transitions.
Reversals create a new transaction record — they never modify the original. (Law 3)

---

## Core Rules

### 1. Money is ALWAYS stored in smallest denomination — never floating point

```typescript
// WRONG — floating point math loses money
const fee = amount * 0.025  // 0.025 * 100 = 2.5000000000000001 in JS

// CORRECT — all amounts in paise/cents as integers or Decimal
import Decimal from 'decimal.js'
const amount = new Decimal('10000')  // 10000 paise = ₹100
const fee = amount.mul('0.025').toDecimalPlaces(0, Decimal.ROUND_DOWN)  // 250 paise

// In Prisma schema: Decimal(19,0) for integer paise/cents
// Or: Decimal(19,4) for amounts with sub-cent precision (forex, crypto)
```

Never use JavaScript `number` for money. Use `Decimal` (decimal.js) or store as integer paise/cents.

### 2. Transfer = two ledger entries in one $transaction — both or neither

```typescript
async function transfer(
  fromAccountId: string,
  toAccountId: string,
  amount: Decimal,
  description: string,
  idempotencyKey: string,
): Promise<Transaction> {
  // Idempotency check first — outside transaction
  const existing = await prisma.transaction.findUnique({ where: { idempotencyKey } })
  if (existing) return existing  // already processed — return same result

  return await prisma.$transaction(async (tx) => {
    // 1. Lock both accounts (prevent concurrent modification)
    const [from, to] = await Promise.all([
      tx.account.findUniqueOrThrow({ where: { id: fromAccountId } }),
      tx.account.findUniqueOrThrow({ where: { id: toAccountId } }),
    ])

    // 2. Check sufficient balance (for asset accounts)
    if (from.type === 'ASSET' && from.balance.lt(amount)) {
      throw new ConflictException('Insufficient balance')
    }

    // 3. Create the transaction record
    const transaction = await tx.transaction.create({
      data: {
        idempotencyKey, description, amount,
        status: 'COMPLETED', completedAt: new Date()
      }
    })

    // 4. Create TWO ledger entries (double-entry)
    await tx.ledgerEntry.createMany({
      data: [
        { transactionId: transaction.id, accountId: fromAccountId, type: 'DEBIT',  amount },
        { transactionId: transaction.id, accountId: toAccountId,   type: 'CREDIT', amount },
      ]
    })

    // 5. Update running balances atomically
    await tx.account.update({
      where: { id: fromAccountId },
      data: { balance: { decrement: amount } }
    })
    await tx.account.update({
      where: { id: toAccountId },
      data: { balance: { increment: amount } }
    })

    return transaction
  })
}
```

### 3. Balance is derived from ledger — stored balance is a cache, not the truth

```typescript
// The ledger is the source of truth (Law 1)
// stored balance = optimization cache

// Reconciliation: periodically verify stored balance matches ledger sum
async function reconcileAccount(accountId: string): Promise<boolean> {
  const [account, ledgerSum] = await Promise.all([
    prisma.account.findUniqueOrThrow({ where: { id: accountId } }),
    prisma.ledgerEntry.aggregate({
      where: { accountId },
      _sum: {
        // Debits increase ASSET balance, decrease LIABILITY
        // Formula depends on account type
      }
    })
  ])
  const match = account.balance.equals(computedBalance(ledgerSum, account.type))
  if (!match) {
    // ALERT — balance mismatch detected
    monitoringLogger.financial({ event: 'BALANCE_MISMATCH', accountId, stored: account.balance, computed: computedBalance })
  }
  return match
}
```

### 4. Reversals — never edit a completed transaction, create a new one

```typescript
async function reverseTransaction(originalId: string, reason: string): Promise<Transaction> {
  const original = await prisma.transaction.findUniqueOrThrow({
    where: { id: originalId },
    include: { ledgerEntries: true }
  })
  if (original.status !== 'COMPLETED') {
    throw new ConflictException('Only completed transactions can be reversed')
  }
  if (original.reversedById) {
    throw new ConflictException('Transaction already reversed')
  }

  return await prisma.$transaction(async (tx) => {
    // 1. Create reversal transaction
    const reversal = await tx.transaction.create({
      data: {
        idempotencyKey: `reversal-${originalId}`,
        description: `REVERSAL: ${original.description} — ${reason}`,
        amount: original.amount,
        status: 'COMPLETED',
        isReversal: true,
        reversesTransactionId: originalId,
        completedAt: new Date()
      }
    })

    // 2. Mirror the original entries with swapped debit/credit
    await tx.ledgerEntry.createMany({
      data: original.ledgerEntries.map(e => ({
        transactionId: reversal.id,
        accountId: e.accountId,
        type: e.type === 'DEBIT' ? 'CREDIT' : 'DEBIT',  // swap
        amount: e.amount
      }))
    })

    // 3. Update balances (opposite direction)
    for (const entry of original.ledgerEntries) {
      await tx.account.update({
        where: { id: entry.accountId },
        data: {
          balance: entry.type === 'DEBIT'
            ? { increment: entry.amount }   // undo the debit
            : { decrement: entry.amount }   // undo the credit
        }
      })
    }

    // 4. Mark original as reversed
    await tx.transaction.update({
      where: { id: originalId },
      data: { status: 'REVERSED', reversedById: reversal.id }
    })

    return reversal
  })
}
```

### 5. Every transaction must have an idempotency key

```typescript
// Idempotency key = caller-supplied unique ID
// If same key submitted twice → return first result, don't double-charge

// Format: `${source}-${externalId}-${action}`
// Examples:
//   "razorpay-pay_MXabc123-deposit"
//   "withdrawal-user_123-2026-03-10-001"
//   "refund-order_456"

// ALWAYS check before processing:
const existing = await prisma.transaction.findUnique({ where: { idempotencyKey } })
if (existing) return existing
```

### 6. KYC state machine — no money movement until verified

```
UNVERIFIED → PENDING_REVIEW → VERIFIED | REJECTED | SUSPENDED
```

```typescript
// Check before any withdrawal or large transfer
async function requireKYC(userId: string): Promise<void> {
  const user = await prisma.user.findUniqueOrThrow({ where: { id: userId } })
  if (user.kycStatus !== 'VERIFIED') {
    throw new ForbiddenException('KYC verification required before this action')
  }
}

// Thresholds (customize per regulations):
// Deposit > ₹10,000 → require KYC
// Withdrawal > ₹5,000 → require KYC
// Any international transfer → require KYC
```

---

## Data Model

```prisma
model Account {
  id           String      @id @default(cuid())
  userId       String?     // null for platform accounts (fees, revenue)
  name         String      // "Main Wallet" | "Fee Account" | "Escrow"
  type         AccountType
  currency     String      @default("INR")
  balance      Decimal     @db.Decimal(19,0)  // in paise — CHECK: >= 0 for ASSET
  isActive     Boolean     @default(true)
  createdAt    DateTime    @default(now())
  updatedAt    DateTime    @updatedAt

  ledgerEntries LedgerEntry[]

  @@index([userId])
  @@index([type])
}

model Transaction {
  id                    String            @id @default(cuid())
  idempotencyKey        String            @unique
  description           String
  amount                Decimal           @db.Decimal(19,0)  // in paise
  currency              String            @default("INR")
  status                TransactionStatus
  type                  TransactionType   // TRANSFER | DEPOSIT | WITHDRAWAL | FEE | REVERSAL
  isReversal            Boolean           @default(false)
  reversesTransactionId String?           // FK → Transaction (self-reference)
  reversedById          String?           // FK → Transaction
  metadata              Json?             // reference IDs, external payment provider data
  completedAt           DateTime?
  createdAt             DateTime          @default(now())
  // no updatedAt — transactions are immutable (Law 3)

  ledgerEntries         LedgerEntry[]

  @@index([status])
  @@index([createdAt])
}

model LedgerEntry {
  id            String      @id @default(cuid())
  transactionId String
  accountId     String
  type          EntryType   // DEBIT | CREDIT
  amount        Decimal     @db.Decimal(19,0)  // always positive — direction = type
  createdAt     DateTime    @default(now())
  // append-only — never modified (Law 3)

  transaction   Transaction @relation(fields: [transactionId], references: [id])
  account       Account     @relation(fields: [accountId], references: [id])

  @@index([transactionId])
  @@index([accountId])
  @@index([createdAt])
}

enum AccountType       { ASSET LIABILITY REVENUE EXPENSE EQUITY }
enum TransactionStatus { INITIATED PROCESSING COMPLETED FAILED REVERSED }
enum TransactionType   { TRANSFER DEPOSIT WITHDRAWAL FEE REVERSAL ADJUSTMENT }
enum EntryType         { DEBIT CREDIT }
```

---

## Common Mistakes — FinTech is unforgiving

| Mistake | Impact | Correct pattern |
|---------|--------|----------------|
| Float arithmetic for money | Silent money loss | Decimal or integer paise/cents |
| Single ledger entry per transfer | Unbalanced books, audit failure | Always two entries — debit + credit |
| Editing a completed transaction | Breaks audit trail, illegal | Create reversal transaction |
| No idempotency key | Double charges | Always check idempotencyKey first |
| Storing balance only (no ledger) | Can't reconcile or audit | Ledger is truth, balance is cache |
| Allow withdrawal without KYC | Regulatory violation | requireKYC() before every withdrawal |
| Running balance in application code | Race condition under load | Update balance inside $transaction |
| Soft-delete financial records | Regulatory violation | Never delete — mark inactive only |
| Transfer without balance check | Negative balance | CHECK constraint + application guard |
