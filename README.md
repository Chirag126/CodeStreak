# CodeStreak

**Stake on your coding streak.** Players put SOL or USDC into a shared escrow, code every day (GitHub pushes or LeetCode solves, checked automatically), and the ones who keep their streak split the stakes of the ones who don't. Sponsors can add to the pot. Every deposit, day result, payout and badge is on Solana.

- **Live app (devnet):** https://codestreak-k0uv.onrender.com
- **Program (devnet):** [`A4ohMziwegRbnV2DFHKW1YkNoVNeeiWuCJS5MjWeJT7J`](https://explorer.solana.com/address/A4ohMziwegRbnV2DFHKW1YkNoVNeeiWuCJS5MjWeJT7J?cluster=devnet) — reproducible build that matches this repository, on-chain IDL and `security.txt`; [check it yourself](docs/verify.md)
- **Network:** Solana devnet only. No real money.

## Why this project

Most developers know that coding a little every day beats a weekend binge, and most of us still drop the habit within a week. Streak counters and to-do apps don't help much because missing a day costs nothing. Behavioural research keeps finding the same thing: a commitment works when something real is on the line and other people can see it.

CodeStreak turns that into a game you play with friends, classmates or a team:

- **Skin in the game.** You put a stake on your streak. Miss a day and you lose it; keep going and you win back your stake plus a share of what the others lost.
- **Proof instead of honesty.** Days are checked automatically from GitHub pushes or LeetCode solves, with rules against padding (whitespace changes, moved lines, forks, re-pushed commits don't count).
- **Nobody holds the money.** This is why it's on Solana: the pot sits in an escrow owned by a program, not by us. The rules are fingerprinted on-chain when the challenge is created, every day result is recorded on-chain, and payouts can only go to the wallets that earned them. Players don't have to trust the organiser, the other players or CodeStreak.
- **Cheap enough for small stakes.** A 0.02 SOL challenge only makes sense when fees are a fraction of a cent and results land in seconds. Solana makes daily, per-player on-chain records affordable.

## How it uses Solana

- **Anchor program in Rust** (`programs/codestreak`): challenge pools with a program-owned token vault, joins, sponsorships, Shields (pay to cover a missed day), day results recorded by a verifier key, finalization, settlement and pull-based claims. Funds leave the vault only through a claim, only to the wallet that is owed them, once.
- **SOL and USDC** through the SPL Token program; SOL payouts arrive as wrapped SOL and can be unwrapped in the app.
- **Soulbound survivor badges**: Token-2022 NFTs (non-transferable, on-mint metadata) minted by the program into each survivor's wallet.
- **Gasless for players**: a relayer pays fees and co-signs; the program checks who may approve what (entry gate for private groups).
- **Blinks / Solana Actions**: a challenge link unfurls as a join or sponsor button.
- **Fast, cheap transactions**: compute limits from simulation, priority fees from the network, resend until confirmed or expired; the worker packs many players into versioned transactions with an address lookup table.
- **Trust**: reproducible build (anyone can rebuild it and compare hashes; the verification record is on-chain), IDL on-chain (Program Metadata), `security.txt` in the binary.

### Faster transactions and 50 players at once

- **One approval per action.** Joining, sponsoring or buying a Shield is one transaction the player approves once; the relayer pays the network fee, and SOL is wrapped inside that same transaction.
- **Right-sized compute.** Each transaction is simulated first and given a compute-unit limit of what it used plus about 15%, instead of the 200k-per-instruction default. Smaller limits make transactions cheaper and easier for the scheduler to fit into a block.
- **Priority fees from the network.** The fee is the 75th percentile of recent prioritisation fees on the accounts the transaction writes to, so it pays what's needed to land quickly when devnet is busy, and nothing extra when it isn't.
- **Resend until confirmed or expired.** A signed transaction is re-sent at short intervals until it confirms or its blockhash expires, then the app reports clearly whether it landed, failed (with the program's error) or expired (safe to retry, it never ran).
- **Batching for settlement.** The worker records day results, finalizes, pays out, refunds sponsors and mints badges for many players per transaction. It packs steps into **versioned (v0) transactions** within Solana's limits (1,232 bytes, 64 accounts, 1.2M compute units per batch) and uses an **address lookup table** so the shared accounts (program, config, vault, mints) cost 1 byte each instead of 32.
- **Measured, not guessed.** A LiteSVM test runs a full **50-player challenge** (join, three days of results, finalize, payouts, badges) and settles it in **37 transactions instead of 281**. If a batch ever fails for a non-network reason, the worker falls back to sending those steps one by one, and every step is checked against the chain first so nothing is paid twice.

## Deployed addresses (devnet)

| What | Address |
|---|---|
| CodeStreak program | [`A4ohMziwegRbnV2DFHKW1YkNoVNeeiWuCJS5MjWeJT7J`](https://explorer.solana.com/address/A4ohMziwegRbnV2DFHKW1YkNoVNeeiWuCJS5MjWeJT7J?cluster=devnet) |
| Program upgrade authority | [`4SD31MJpMDf9GpVoLCB4AtgPndTyV9jk2X4yBPeRZXQR`](https://explorer.solana.com/address/4SD31MJpMDf9GpVoLCB4AtgPndTyV9jk2X4yBPeRZXQR?cluster=devnet) |
| Deployed program hash | `eb040b3be830d9e7b19874c742d54bc2f9b1ed927f553b491a9d2260e0022686` (matches a rebuild of this repository; see [docs/verify.md](docs/verify.md)) |
| USDC (Circle devnet) | [`4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`](https://explorer.solana.com/address/4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU?cluster=devnet) |
| Wrapped SOL | `So11111111111111111111111111111111111111112` |
| Live app | https://codestreak-k0uv.onrender.com |

## Original code with substantial Solana SDK integration

All of the Solana code below was written for CodeStreak. It uses the official Solana libraries throughout, in Rust on-chain and in TypeScript in the web app, the relayer and the worker.

**On-chain program (Rust: `anchor-lang` 1.1.2, `anchor-spl`, `solana-security-txt`)** — about 2,200 lines across 15 instructions.

| What | File | Solana libraries used |
|---|---|---|
| Challenge creation: pool PDA, program-owned token vault, on-chain rules fingerprint | [`initialize_pool.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/instructions/initialize_pool.rs) | Anchor accounts and PDAs, `anchor_spl::token_interface` |
| Joining with SOL or USDC, private-group entry gate | [`join_pool.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/instructions/join_pool.rs), [`set_entry_gate.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/instructions/set_entry_gate.rs) | `anchor_spl::token_interface` CPIs (`transfer_checked`), works with SPL Token and Token-2022 |
| Day results recorded on-chain by the verifier | [`record_verification.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/instructions/record_verification.rs) | Anchor constraints, events |
| Settlement and pull-based payouts from the vault | [`settle_challenge.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/instructions/settle_challenge.rs), [`claims.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/instructions/claims.rs) | PDA-signed token CPIs |
| Sponsorships and Streak Shields | [`sponsor_pool.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/instructions/sponsor_pool.rs), [`activate_shield.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/instructions/activate_shield.rs) | SPL Token CPIs, receipt PDAs |
| Soulbound badges | [`mint_badge.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/instructions/mint_badge.rs), [`seal_badge.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/instructions/seal_badge.rs) | Token-2022 with the NonTransferable and on-mint metadata extensions |
| Embedded security contact | [`lib.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/src/lib.rs) | `solana-security-txt` |

**Program tests (Rust: `litesvm`, `litesvm-token`, `solana-transaction`, `solana-message`, `solana-keypair`)** — [`programs/codestreak/tests`](https://github.com/Chirag126/CodeStreak/tree/main/programs/codestreak/tests) run every instruction in a local SVM. They cover settlement, Shields, entry gates, badges, security.txt, and a 50-player batching test that settles in 37 transactions instead of 281 ([`batching.rs`](https://github.com/Chirag126/CodeStreak/blob/main/programs/codestreak/tests/batching.rs)).

**TypeScript client and infrastructure (`@solana/web3.js`, `@anchor-lang/core`, Wallet Standard)**

| What | File | Solana libraries used |
|---|---|---|
| Typed Anchor client from the program's IDL, PDA derivation, error decoding | [`packages/shared/src/program`](https://github.com/Chirag126/CodeStreak/tree/main/packages/shared/src/program) | `@anchor-lang/core` `Program`, `PublicKey.findProgramAddressSync` |
| Fast sending: simulated compute limits, priority fees from `getRecentPrioritizationFees`, resend until confirmed or expired | [`fast.ts`](https://github.com/Chirag126/CodeStreak/blob/main/packages/shared/src/relayer/fast.ts) | `ComputeBudgetProgram`, `Connection`, blockhash expiry |
| Batching into versioned (v0) transactions with an address lookup table | [`batch.ts`](https://github.com/Chirag126/CodeStreak/blob/main/packages/shared/src/relayer/batch.ts), [`apps/worker/src/verify/chain.ts`](https://github.com/Chirag126/CodeStreak/blob/main/apps/worker/src/verify/chain.ts) | `TransactionMessage`, `VersionedTransaction`, `AddressLookupTableProgram` |
| Gasless relayer: policy checks, fee payer co-signing, wrapping SOL inside the join transaction | [`relayer/index.ts`](https://github.com/Chirag126/CodeStreak/blob/main/packages/shared/src/relayer/index.ts), [`apps/web/src/lib/relayer/service.ts`](https://github.com/Chirag126/CodeStreak/blob/main/apps/web/src/lib/relayer/service.ts) | `SystemProgram`, SPL Token instructions built by hand, partial signing |
| Wallet sign-in and linking by signed message | [`packages/shared/src/wallet`](https://github.com/Chirag126/CodeStreak/tree/main/packages/shared/src/wallet), [`use-wallets.ts`](https://github.com/Chirag126/CodeStreak/blob/main/apps/web/src/components/wallet/use-wallets.ts) | Wallet Standard `solana:signMessage`, `solana:signTransaction`, ed25519 verification |
| Blinks (Solana Actions) for joining and sponsoring | [`apps/web/src/app/api/actions`](https://github.com/Chirag126/CodeStreak/tree/main/apps/web/src/app/api/actions) | Actions spec, server-built transactions |
| Reading claims, payouts and wrapped SOL from the chain | [`apps/web/src/lib/claims/service.ts`](https://github.com/Chirag126/CodeStreak/blob/main/apps/web/src/lib/claims/service.ts) | Anchor `account.fetchMultiple`, `getTokenAccountBalance` |

## Why suitable for the Bridge Accelerator Program

**The problem lasts, and so does the use.** Developers want to code consistently all year, not just during one event: students preparing for interviews, bootcamp cohorts, open-source contributors, hackathon teams. A challenge runs for days or weeks and people start the next one, so use repeats naturally instead of spiking once.

**It already works end to end.** CodeStreak runs live on devnet: creating and joining challenges, daily GitHub and LeetCode checks, disputes, batched settlement, payouts, badges, Blinks, an admin Control Center and voice briefings. It is a working product, not a mock-up, so accelerator time goes into growth and hardening rather than rebuilding.

**Built to be maintained.**
- *Verifiable on-chain code:* the program is a reproducible build whose deployed hash is checked against the source by a public GitHub Action ([docs/verify.md](docs/verify.md)), with its IDL and security contact on-chain and a [SECURITY.md](SECURITY.md) policy.
- *Safety by design:* the program holds the money and pays only by its own rules, the backend can never withdraw escrow funds, user private keys are never stored, and an outage can never turn into a missed day.
- *Tests and CI on every change:* LiteSVM program tests, unit tests for the shared library, worker and web app, and database tests for row-level security and constraints. Every pull request also runs typecheck, lint, a secret scan and a Cargo.lock check.
- *Clear structure:* one monorepo with a shared TypeScript package used by the web app and the worker, migrations as versioned SQL, and step-by-step deployment and operations docs (`render.md`, `docs/`).
- *Low running cost:* Solana's fees make 0.01 SOL stakes practical, and the stack runs on Supabase and Render free/low tiers. Voice and scraping have budgets and kill switches in the admin settings.
- *Operable:* a Control Center for users, challenges, disputes and moderation, plus an append-only, hash-chained audit log.

**Clear path forward.** Plans the program would help with:
- An independent security audit and a mainnet launch.
- More proof sources beyond GitHub and LeetCode, such as GitLab and other coding platforms.
- Team and community features for bootcamps, companies and DAOs that sponsor challenges for their members.
- A mobile-friendly PWA with push reminders.
- A sustainable model, such as an optional small platform fee or paid sponsored challenges, designed so the escrow rules stay transparent on-chain.

## How real people use it

1. **Sign in** with an email code or a Solana wallet (Phantom, MetaMask's Solana account and other Wallet Standard wallets). Link GitHub and/or LeetCode in settings, and link a wallet by signing a message.
2. **Create a challenge**: stake (SOL or USDC), length, daily minimum, which repositories count, Shields, and who can join: **public** (listed for anyone) or a **private group** (invite link only).
3. **Invite people.** Share the challenge or invite link; in Blink-aware wallets and sites it unfolds into a join or sponsor button.
4. **Join with one approval.** Each player reads the rules (their fingerprint is on-chain), picks their repository and approves one transaction. CodeStreak pays the fee.
5. **Code every day.** Pushes and solves are checked automatically; a **live group board** shows who's verified, missed or covered today. Deadline alerts and an optional voice briefing say how much time is left.
6. **Help each other stay in.** Players can buy a **Shield** to cover one missed day. Friends, companies or communities can **sponsor** a challenge through a sponsor link to grow the pot for whoever finishes.
7. **Disagree fairly.** After the last day there's a check window, then a dispute window; a player who thinks a day was judged wrongly can open a dispute, reviewed by the admin.
8. **Get paid.** When the challenge settles, rewards and refunds are sent to each wallet automatically (or claimed with one click), every amount links to its transaction, and survivors get a **soulbound badge** on their profile.

**Working together.** In *shared repository* mode the creator picks up to five team repositories and every player's own pushes there count, so a team or a hackathon group can keep each other shipping on the same project. Profiles, leaderboards and embeddable streak widgets make progress public.

## How it connects to the real world

CodeStreak links what people already do online (writing code, solving problems, encouraging each other) to money and records that nobody can quietly change.

**Interact**
- **Real work counts as proof.** A day is earned by real pushes to GitHub or accepted solutions on LeetCode, the same places developers already work. Nobody self-reports.
- **Everyone in a group sees the same live picture.** The group board updates as days are checked, deadline alerts arrive in each player's own time zone, and the voice briefing tells each player where they stand and what to do next.
- **Shareable from anywhere.** A challenge link works as a normal web page, a Blink (a join or sponsor button inside Blink-aware wallets and sites) and an invite. Profiles, leaderboards and an embeddable streak widget show progress on a portfolio or a README.

**Transact**
- **Strangers can put money on the line without trusting each other.** Stakes go into an escrow the program controls, the rules are fixed on-chain at creation, and payouts can only go to the wallets that earned them, by the program's rules. There's no organiser who could keep the pot.
- **Small amounts are practical.** Stakes start at 0.01 SOL or 1 USDC. Players approve one transaction and CodeStreak pays the network fee, so people new to crypto don't need to understand fees to take part.
- **Every amount has a receipt.** Each join, sponsorship, Shield, reward and refund links to its transaction on Solana Explorer, so anyone can check where money came from and where it went.
- **Results that last.** Survivors receive a non-transferable badge NFT in their own wallet. It can't be bought or faked, so it says something real about the person who holds it.

**Collaborate**
- **Accountability groups.** Friends, classmates or a bootcamp cohort create a private group with an invite link and keep each other coding daily. Everyone can see who's in, who's verified today and who needs a nudge.
- **Teams and hackathons.** In shared-repository mode the creator picks the team's repositories; each member's own pushes there count, and nobody gets credit for someone else's commits.
- **Communities and sponsors.** A company, a club or a DAO can sponsor a challenge through a link to reward the people who finish. That's a transparent way to fund learning, with every sponsorship visible on-chain.
- **Fair when people disagree.** If a player thinks a day was judged wrongly, they open a dispute during the dispute window; it's reviewed before results are final, and the outcome is recorded.

## Setup

**You need:** Node.js 22+, pnpm 10, a Supabase project, and (only to build or deploy the program) WSL Ubuntu with Rust, the Solana CLI, Anchor 1.1.2 and Docker. `bash scripts/wsl/doctor.sh` checks the WSL toolchain and says what's missing.

```bash
git clone https://github.com/Chirag126/CodeStreak.git
cd CodeStreak
pnpm install
cp .env.example .env.local      # fill in your values; secrets never go in .env.example
pnpm check:env                  # says exactly which values are missing or wrong
```

1. **Database.** Apply `supabase/migrations` to your Supabase project, in order (for example `supabase link --project-ref <ref>` then `supabase db push`). Turn on the GitHub provider in Supabase Auth (used to link GitHub accounts); `render.md` lists the one-time dashboard steps.
2. **Operator keys** (WSL, stored outside the repository): `bash scripts/wsl/generate-keys.sh`, then `bash scripts/wsl/fund-devnet.sh` for devnet SOL. Copy the public keys into `.env.local`.
3. **Program.** Use the deployed program above (its ID is already in `.env.example`), or deploy your own with `bash scripts/wsl/deploy-devnet.sh` and update `NEXT_PUBLIC_CODESTREAK_PROGRAM_ID`. Then run `pnpm devnet:init-config` once.
4. **Run it:** `pnpm dev:web` (http://localhost:3000) and, in another terminal, `pnpm dev:worker`. `pnpm devnet:seed-demo` creates a short demo challenge to try.
5. **Before a pull request:** `pnpm check` (secret scan, typecheck, lint, tests, build).

Hosting on Render (web service + worker, Supabase pg_cron calling the worker) is described in `render.md`.

## Repository

| Path | What |
|---|---|
| `programs/codestreak` | The Solana program (Anchor 1.x) and its LiteSVM tests |
| `apps/web` | Next.js app: challenges, wallet sign-in, relayer, Blinks, voice briefings |
| `apps/worker` | Background jobs: verify GitHub/LeetCode days, settle, pay out, mint badges, reconcile with the chain |
| `packages/shared` | Typed program client (from the IDL), rules engine, relayer policy, transaction helpers |
| `supabase` | Database schema, row-level security and tests |
| `scripts/wsl` | Devnet deploy (verifiable build), verification, environment checks |

`phase.md` records every phase of the build; `render.md` the hosting setup; `SECURITY.md` how to report a vulnerability.

## Checks

Every pull request runs the TypeScript checks and tests, the database migrations with their RLS and constraint tests, `anchor build` with the program's LiteSVM tests (including a 50-player challenge in versioned transactions), a secret scan of the whole history, and a check that `Cargo.lock` is complete for the reproducible build.

## License

MIT; see [LICENSE](LICENSE). The on-chain program crate is also offered under Apache-2.0 (`MIT OR Apache-2.0` in `programs/codestreak/Cargo.toml`).
