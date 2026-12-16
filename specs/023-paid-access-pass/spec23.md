# 023 — Paid Access Pass (one-time ETH, Telegram identity)

> **Status: Parked 2026-12-16.** Drafted, not scheduled. The decisions marked
> "decided" below are settled. The open ones (price, current members, refund
> and notice terms, name) block any build.
>
> Anyone can buy lifetime access to the terminal with a one-time ETH payment
> on Arbitrum One. Access belongs to a Telegram account, and any wallet can
> pay for it. One server-side check decides access on every surface where
> BrokerForce data is read: the Telegram group and bot, a Tools tab on
> timbswap.xyz, and TimbSwap's swap assistant once that exists.
>
> **This changes approved decisions.** It replaces spec 022's membership gate
> with an entitlement check. It stores the first user records (one row per
> buyer). It limits paid views to one network and a fixed asset list. See
> "Changes to approved decisions" below.

## Why it exists (the one sentence)
To let the people who find BrokerForce useful pay once for it, so the
terminal can keep running, without accounts, subscriptions or wallet
signatures.

## Purpose
Turn spec 022's private group into something anyone can join by paying,
while keeping the gate as simple as it is now. Payment is on-chain and
verified by the server. Identity stays Telegram. The group becomes a place to
read the daily print, not the thing that grants access.

## User stories
- As a visitor, I tap "Get access", pay once in ETH from any wallet, and the
  bot signs me in. I never sign a message, and no wallet is linked to my
  Telegram account by my say-so alone.
- As a buyer, I can leave and rejoin the group, or lose my session, and still
  have access, because I paid for the service, not for group membership.
- As a buyer, I read the same data in Telegram, on the TimbSwap Tools tab or
  through the swap assistant, and each one checks my access the same way.
- As someone who hasn't paid, I see no data anywhere and I'm shown how to get
  access. Editing a URL or asking the assistant nicely doesn't change that.
- As the operator, I can refund or revoke a buyer, and their access ends on
  every surface.

## What exists
- **Spec 022's gate.** Telegram Login or a bot DM link creates a signed
  `bf_session` cookie (`tgId`, `name`, `iat`, `memberCheckedAt`). The cookie
  is issued only to members of the private group. `requireMember` re-checks
  membership hourly through `getChatMember`. Nothing is stored server-side.
- **The bot** handles `/start` in private chats and sends five-minute sign-in
  links (`/auth/bot/link`).
- **Network filters already in the API:** `network=` on `/pairs/ort` and
  `chain=` on `/pairs/:a/:b/pools`, keyed on `pools.chain` (Arbitrum is
  `arbitrum`).
- **No hosting yet** for the terminal (022 Phase 0 is not done).

## Changes to approved decisions (proposed)

**`docs/Architecture.md` §5.** Add the following. Nothing else changes.

> **Paid access (spec 023).** The access gate checks an entitlement, not
> group membership. One `entitlements` row per buyer (Telegram id, paying
> wallet, transaction, status) is the only user record kept. There are still
> no accounts, profiles or server-side watchlists, and wallet sign-in stays
> deferred.

**`docs/Product_Principles.md` §5 ("single-chain lock-in") and DNA check
#3.** Paid views are limited to Arbitrum One and the asset list below (see
"Scope"). The engine, ingestion and data model stay multi-chain and
protocol-agnostic, and the limit is one config file. This is a narrowing
of what is *sold*, not of what BrokerForce *is*. Widening it is a config
change plus a note in this spec, not a redesign.

## Decided
1. **Identity is a Telegram account** (decided 2026-12-16). Purchases are
   public on-chain, so a gate keyed to a wallet address would let anyone
   copy a paid address. Keying to a wallet would mean proving control with a
   signature, and TimbSwap's published rule is that it never asks anyone for
   one. Telegram is already the gate's identity and reaches every surface.
2. **The price is fixed in the contract** (decided 2026-12-16). It's set at
   deployment and can't be changed afterwards. A new price means a new
   contract, and the server accepts purchases from every contract listed in
   config.
3. **Scope is Arbitrum One and TimbSwap's whitelisted assets** (decided
   2026-12-16). See "Scope".
4. **Proceeds go to the TimbSwap team treasury Safe.** The pass is a service
   sale. It is unrelated to any TimbSwap game, round or prize, and its copy
   never borrows that vocabulary.

## Design

### Buying

1. **Reference.** The member opens the bot (from a "Get access" button or
   `/start access`). The bot creates a purchase reference:
   `ref = HMAC-SHA256(REF_SECRET, tgId ‖ nonce)`, 32 bytes. It stores
   `{ref, tgId, expiresAt}` for one hour and replies with a pay link that
   carries only `ref`. The Telegram id never goes on-chain.
2. **Pay page.** It shows the price, the terms, the destination (the treasury
   Safe, named) and a line saying the purchase is public on-chain from the
   paying wallet. It then asks the wallet to call `BrokerForcePass.buy(ref)`
   with exactly `price` wei on Arbitrum One. The contract address comes from
   the page's config, copied from the deployment record, and never from the
   link or a chat message. Wrong network: the page asks to switch and won't
   send otherwise.
3. **Confirmation.** The page posts the transaction hash to
   `POST /access/confirm`. The server reads the receipt itself and checks:
   status 1, `to` is a listed pass contract, a `Purchased` log from that
   contract, `ref` known and unexpired, `amount == price` for that contract,
   and at least `ACCESS_CONFIRMATIONS` blocks (default 3). The client's
   claim counts for nothing beyond the hash. A periodic sweep
   (`eth_getLogs` over `Purchased` since the last checked block) catches
   buyers who closed the page early.
4. **Grant.** Insert the entitlement, mark `ref` used, DM the member a
   sign-in link and approve their join request to the group
   (`approveChatJoinRequest`). A `ref` paid twice grants once; the second
   payment is flagged for a manual refund.

### The contract: `BrokerForcePass`

```solidity
constructor(address payable treasury, uint256 price)   // both immutable, non-zero
function buy(bytes32 ref) external payable              // ref != 0, msg.value == price
event Purchased(address indexed payer, bytes32 indexed ref, uint256 amount);
```

`buy` forwards `msg.value` to `treasury` in the same call and reverts if the
forward fails, so the contract never holds a balance. That keeps it within
§5's "no custody of user funds". It has no owner, no withdraw, no refund
and no receive or fallback, so a plain send reverts. Refunds are paid
manually from the Safe. It lives in a separate repo or folder from the
terminal, gets its own tests (exact-price, zero-ref, forward-failure and
balance-stays-zero cases, plus a fuzz on value), and is reviewed before it
goes to mainnet.

A plain ETH send to the Safe with `ref` as calldata was considered and
dropped. Most wallets can't attach data to a send, and a Safe's fallback
handler may reject it.

### The gate: `requireAccess`

`requireAccess` replaces `requireMember` in front of every data route. A
valid `bf_session` whose `tgId` has an `active` entitlement passes, and so
does a `tgId` on the grandfather list if that decision goes that way. The
entitlement is cached per function instance for 60 seconds, as membership is
today. Group membership no longer matters for access: leaving the group
doesn't lock out a buyer, and the bot re-approves them if they ask to rejoin.
Refunding or revoking sets `status` and removes the member from the group
(`banChatMember` then `unbanChatMember`).

Sign-in changes accordingly. `/auth/telegram` and `/auth/bot/link` issue a
session to anyone with a valid Telegram login. The data routes do the
deciding. `GET /auth/me` adds `{access: "active" | "none" | "refunded" |
"revoked"}` so the UI can show the right state.

### Scope

Every route behind `requireAccess` filters to one allow-list
(`config/paid-scope.ts`):

- **Network:** `arbitrum` only.
- **Assets:** TimbSwap's swap whitelist, the default token list of the
  network it serves. It is not TimbSwap's game-eligibility registry. Each
  asset is matched by BrokerForce symbol **and** Arbitrum contract address,
  because symbols collide. WETH maps to BrokerForce's `ETH`. Addresses are
  copied from official sources and change only when TimbSwap's list does. An
  asset whose TimbSwap address is unset (zero) is out of scope.
- **Pairs:** both sides in the asset list. The existing active-tier rules
  still apply, so stable–stable pairs never show.

Anything outside scope answers 404 `{reason: "not_covered"}`, the same for a
hand-edited URL and for the assistant's tool. Today that leaves ETH/USDC,
ETH/USDT, ETH/LINK, LINK/USDC and LINK/USDT on Arbitrum, each only if it
clears the active tier.

TIMBS isn't in the asset set, and TimbSwap's own constant-product pools
aren't a pool source. So at launch the pass covers TimbSwap's assets on
Arbitrum's concentrated-liquidity venues. Copy says "Arbitrum data on the
assets TimbSwap supports", not broad coverage.

### Surfaces

**Telegram.** The daily print (022 Phase 3) keeps going to the group,
filtered to scope. A paid member can DM the bot `/pair ETH-USDC [window]`
or `/top [window]`. The bot runs the same entitlement and scope check
before replying. A non-buyer gets the "Get access" reply and no data.

**TimbSwap Tools tab.** A new tab on timbswap.xyz shows the top list, the
pair view and the pool view from this API. The API is served at
`bf.timbswap.xyz`, the same site as timbswap.xyz, so the `bf_session`
cookie (SameSite=Lax) goes with credentialed fetches. CORS allows only
`https://timbswap.xyz`, with credentials. Sign-in uses the bot link or
the Telegram Login widget, set to that domain with `/setdomain`. No wallet
signature is involved. An iframe of the terminal on another domain was
dropped because third-party cookie blocking breaks it. TimbSwap's CSP adds
`bf.timbswap.xyz` to `connect-src`. The disclaimer link shows on every view.

**Swap assistant.** This waits until TimbSwap's swap assistant exists. It
then gets one read-only tool, `brokerforce_lookup(pair, window)`, which
calls this API with the user's session. The server decides access and scope.
The model never sees data the server hasn't released. It can't be talked
into "I already paid", because the data isn't there to give. If the answer
is not entitled, the assistant renders TimbSwap's fixed "Get access"
component. It never writes a price, address or payment link in its own
words. Its answers follow §5 and this repo's no-signals rule: no entries,
exits, forecasts, or claims of gain or profit.

## Data requirements

New table (`packages/db/migrations`):

```sql
entitlements (
  tg_id        bigint primary key,
  payer        text   not null,          -- lowercase 0x address
  tx_hash      text   not null unique,
  contract     text   not null,
  amount_wei   numeric not null,
  granted_at   timestamptz not null default now(),
  status       text   not null check (status in ('active','refunded','revoked')),
  status_note  text
)
purchase_refs (ref bytea primary key, tg_id bigint not null,
               expires_at timestamptz not null, used_at timestamptz)
access_sweep (id int primary key default 1, last_block bigint not null)
```

`purchase_refs` rows are deleted 7 days after expiry or use. The data
inventory and privacy text gain one entry: the link between a Telegram
account and a paying wallet, kept while access exists plus whatever records
period counsel sets.

## API requirements

| Endpoint | |
|---|---|
| `POST /access/ref` | Bot-internal (webhook context), not public. Creates a `ref` for a `tgId`. |
| `GET /access/quote?ref=` | `{price, chainId, contract, treasury, expiresAt}` for the pay page, or 404 for an unknown or expired ref. |
| `POST /access/confirm` | Body `{ref, txHash}`. Verifies on-chain as above. Returns `{status: "granted" \| "pending" \| "invalid"}` with `pending` while confirmations build. |
| `GET /auth/me` | Adds `access`. |
| Data routes | `requireAccess` plus the scope filter; 401 signed out, 402 `{reason: "no_access"}`, 404 `{reason: "not_covered"}`. |

## Non-goals
- Subscriptions, renewals, tiers or per-feature pricing.
- Wallet sign-in, or any message signing.
- Accounts, profiles or server-side watchlists.
- Any link to a TimbSwap game, round, prize or token reward.
- Networks or assets outside "Scope".
- Trading signals or forecasts, per `Product_Principles.md` §5.

## Terms (before any ETH is taken)
"Lifetime" means for as long as BrokerForce runs, and this is stated before
payment. The terms give a notice period before any shutdown (30 days
proposed) and a refund rule for an early shutdown (open decision). Counsel
reads the purchase terms and `docs/legal/DISCLAIMER.md`, which is still a
template, before launch. Paid analytics raises the bar on "not financial
advice".

## Acceptance criteria
- [ ] **Contract:** exact price only; zero ref reverts; ETH reaches the
      treasury in the same transaction; contract balance is zero after every
      test; a plain send reverts; reviewed before mainnet.
- [ ] **Confirm is trustless:** a hash for a different contract, the wrong
      amount, an unknown, expired or used ref, a failed transaction, or too
      few confirmations is refused. Every check has a unit test against
      recorded receipts.
- [ ] **The sweep** grants a purchase whose page was closed, exactly once.
- [ ] **The gate holds:** no cookie gives 401; a session without an
      entitlement gives 402; a refunded or revoked buyer loses access within
      60 seconds on the API and is removed from the group; leaving the group
      doesn't remove access.
- [ ] **Scope holds:** every data route and the assistant tool return 404
      `not_covered` for a non-Arbitrum chain, a non-whitelisted asset or a
      pair with one side out of scope. Tested per route.
- [ ] **No signatures anywhere** in the buy or sign-in flows.
- [ ] **The Tools tab** reads data from `bf.timbswap.xyz` with the cookie; a
      request from any other origin is refused by CORS.
- [ ] **Copy:** no "entry", "ticket", round, season or prize wording; the
      disclaimer link is on every paid view.

## Verification
- **Unit:** ref creation and expiry; receipt checks against saved receipts
  (good, wrong contract, wrong amount, failed, under-confirmed); the scope
  filter per route; the `requireAccess` status mapping.
- **Contract:** Foundry tests as listed above, with fuzzing on `msg.value`.
- **Fork test:** deploy the pass on an Arbitrum One fork. Buy with a test
  wallet, then confirm, sweep and check access.
- **Live, in order:** deploy at a test price to a test treasury. Run a full
  purchase against the private test group. Refund and revoke. Only then
  deploy at the real price to the real Safe.

## Decisions for the person
1. **Price** in ETH. It's fixed per contract, so choose it once.
2. **Current group members:** grandfathered (free access) or asked to buy.
3. **Refund rule** for an early shutdown, and the notice period (30 days
   proposed).
4. **Name** on the button and pay page ("BrokerForce access" proposed).
5. **Treasury address,** copied from the Safe's own record into config at
   deployment.

## Future enhancements
- **TimbSwap pools as a pool source,** so TIMBS pairs and TimbSwap's own
  pools enter scope.
- **Wallet sign-in** as a second way in, only if TimbSwap's signature rule is
  ever narrowed for it.
- **Telegram Mini App** (from 022), which would make the pay page and
  sign-in one in-Telegram flow.
