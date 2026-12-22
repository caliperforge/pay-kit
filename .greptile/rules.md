# Review rules for solana-foundation/pay-kit, from its own Greptile reviews

## Browser playground

- Overlapping runs lose session state (P2, 1×): Enrollment overwrites the customer's ledger and vault and deletes their saved merchant, even when a channel is still open. A user can start a run, navigate away, return, and start another run because the first run continues after the page unmounts. Its next voucher or close then reaches a replacement merchant whose store does not contain the first channel.

## Go SDK

- Concurrent requests lose earlier deadlines (P1, 1×): `touch` reads the channel before replacing its timer, so concurrent requests can install deadlines out of order. Request A can read a one-day deadline and pause. Request B then accepts a higher voucher that expires in 16 minutes and arms its one-minute deadline. When A resumes, `Touch` cancels B's timer and restores the one-day deadline.

## MPP protocol

- Startup adopts other sessions' channels (P1, 1×): If USDC and USDT sessions share a durable store, `restoreIdleTimers` arms both sets of channels with whichever session starts first. It does not check whether their settlement settings match.
- Settings changes break existing channels (P1, 1×): Top-ups and settlement use the current `config.channel_version` and `config.channel_hooks`, but opening a channel never saves either value in `ChannelState`. If the server restarts with a different hook policy, later actions use accounts that differ from what existing channels committed at open. Enabling V2 also makes old V1 channels use hooked instructions. These channels can no longer top up or settle through the server.
- Accepted vouchers cannot settle (P1, 1×): The new `ed25519.verify(..., { zip215: false })` call still checks a cofactored equation. The added `isSmallOrder()` check does not reject a mixed-order `R`.

## Payment channels

- Default authorization uses different splits (P1, 1×): When `distributionSplits` is absent, the open derivation uses an empty recipient list, but `creditAuthorizationInstructions` hashes a sole-recipient list. The Rust server checks the hash of the open's exact list, so it rejects this authorization for a normal no-splits challenge. Default to the same empty list used by the open derivation.

## SDK implementations

- Recovered sessions still fail closing (P1, 1×): If the server accepts 25 with expiry E1, its response is lost, and the client changes to E2 before reconciling to 25, this fallback signs 25 with E2. The server rejects that close because the same amount must repeat the accepted signature. The client still cannot close without spending more.

## Other findings

- Authorization uses the wrong nonce (P1, 2×): The example always sends `nonce: 0n`, but the provider requires the ledger's consumed nonce plus one. Even a fresh ledger needs `1`; later runs need the current value plus one. Read the ledger and derive the next nonce before building this transaction. Otherwise, authorization fails before the channel opens.
- Example authorizes different payouts (P1, 2×): The new empty-list default fixes normal SDK callers, but breaks the subscription example. It supplies neither `recipients` nor `distributionSplits`, so its authorization now hashes `[]`. Its hand-built open still encodes the merchant at 10,000 bps. The provider rejects the open because those payout lists differ.
- Later sponsored top-ups are skipped (P1, 1×): Sponsored top-ups reach `ProcessTopUp` with the sponsor’s first signature slot empty. `topUpTransactionSignature` uses that slot as the saved replay key before the server signs it. After the first top-up, a different sponsored top-up matches the same key and returns success before verification, broadcast, or credit.
- Hooked sessions cannot close (P1, 1×): The Go server accepts V2 channels, but `settlementInstructionsForState` always builds plain `Distribute`. V2 channels require `distributeWithHooks` and the accounts for their committed distribution hooks, as the TypeScript and Python builders already implement. Closing a hooked Go session therefore builds the wrong instruction and cannot complete its payout.
- Unapproved channel hooks are accepted (P1, 1×): The new Go V2 account check verifies the account’s length, then decodes only its V1 prefix. It never checks the stored hook policy. Because hooks are not part of the channel address, a client can pre-open the same address with different hooks. The challenged open then fails, but `NewOpenTxVerifier` accepts the existing account when its prefix matches and ignores the broadcast failure.
- Go lint fails (P1, 1×): The new map values have inconsistent column spacing. `v1Fixture` in `go/protocols/x402/verify_v1_test.go` has the same problem. The Go lint job runs `gofmt -l` on every Go file and fails when any file differs. Run `gofmt` on the added tests so CI can pass.
- Broken refund hooks pass (P1, 1×): The `x402wtf` check compares the programs and entrypoints, but not the accounts, writable flags, or static data. A correct `preFund` with an empty `postDistribute.accounts` passes construction. Opening can succeed, but closing then fails because the provider lacks the accounts needed to return unused credits.
- Ledger helpers cannot be imported (P2, 1×): No published entry point exports `x402wtfInitializeInstruction`, `x402wtfDepositInstruction`, `x402wtfCancelUnfundedInstruction`, or `x402wtfLedgerNextNonce`. The package also blocks direct imports from `shared/x402wtf`.
- Credit numbers silently wrap (P2, 1×): `writeU64` accepts numbers outside the unsigned 64-bit range. For example, `cap: -1n` becomes `18446744073709551615` in both `Approve` and `authorize`, rather than being rejected.
- Missing signatures pass verification (P1, 1×): Both `TypedTransaction` fields are public, so callers can construct a transaction with a nonzero `num_required_signatures` and an empty or shortened `signatures` vector. `verify(&[])` checks only the supplied slots and returns `Ok(())` for missing ones. Applications can therefore mistake an incompletely signed transaction for a fully verified one, even though it remains invalid on-chain.
- CI skips the new tests (P2, 1×): The new unit tests require `pq`, but CI never runs tests with that feature. The coverage job uses default features, and the all-feature job runs only Clippy. Changes can therefore break these tests without failing CI.
- Valid Token-2022 payments fail (P1, 1×): `verify_ata` assumes SPL Token when the offer omits `extra.tokenProgram`. That hint is optional: both clients can read a Token-2022 mint and build its authorized ATA creation without it. The verifier then derives the wrong ATA and rejects the payment with `split_ata_creation_not_authorized`. Rust makes the same assumption in its `verify_ata`.
- Extra transfers escape receipt checks (P2, 1×): `receipt_transfer_identity` ignores ordinary SPL `Transfer` instructions. A confirmed transaction containing every required split leg plus an undeclared unchecked transfer therefore passes `verify_split_receipt_coverage`. This leaves the new promise to reject undeclared asset transfers incomplete.
- Exit lines lack test coverage (P2, 1×): The log-filter test checks only an invocation line. Dropping compute, success, or failure lines would leave these tests green, even though keeping those lines is a main purpose of this change. Add `consumed`, `success`, and `failed:` lines and assert that they survive in order while program log/data lines stay excluded.
- Temporary keys are exposed (P2, 1×): If this test runs on a shared machine with a common `022` umask, another local user can read `issuer.json` while deployment runs. The directory name is predictable, `create_dir_all` accepts an existing directory, and `std::fs::write` follows existing symlinks. The issuer receives 1.5 devnet SOL and becomes the program's upgrade authority.
- Unused devnet SOL is abandoned (P2, 1×): Each devnet run transfers 1.8 SOL from the funder into fresh accounts, but never returns their remaining SOL. The issuer's files are deleted after deployment, and all remaining signers are dropped after the flow. This abandons unused balances and the deployed program's recoverable rent, so repeated runs needlessly exhaust the funder.
- Optional files stop API startup (P2, 1×): If either artifact environment variable points to an unreadable file, `artifact()` throws before the network check and outside the setup error handler. The API awaits `registerCredits()`, so every playground endpoint fails to start—even on devnet or mainnet, where this demo should be disabled.
- Settled wallets stay blocked (P2, 1×): The new `openChannels` guard never clears when the server closes an idle channel. If a browser run stops after opening, the session can settle after its 600-second idle timeout, but enrollment still returns 409 because only a client-sent `close` removes the entry. The user must reset the wallet or restart the API to run the demo again.
- Python session imports fail (P1, 1×): `solders.account_meta` does not exist; `AccountMeta` lives in `solders.instruction`. The session client, server, and intent types import this module unconditionally, so they now raise `ModuleNotFoundError` even when credit payments are not configured. Import `AccountMeta` from `solders.instruction`.
- Client matrix fails before running (P1, 1×): `musebook_config()` inherits an empty `recipient` from `SessionConfig::default()`. The server copies it into the challenge, and `derive_payment_channel_open()` then tries to parse it as a public key. The happy-path `derive(&request).unwrap()` therefore panics before the refusal matrix runs. Set a valid `recipient` in this fixture.
- Servers reject credit opens (P1, 1×): The TypeScript and Python servers now advertise credit sessions, but their open verifiers still require V1 instructions. A correct `OpenWithHooks` uses discriminator `10`; TypeScript's `verifyOpenTx()` requires `1`, and Python compares against its V1 instruction builder. Clients that build V2 transactions themselves therefore cannot open these sessions either. Add V2 hook checks to the server paths, or reject credit configuration until those paths support it.
- The deposit step is missing (P1, 1×): The run instructions require only a payer with SOL and tokens, but the example goes straight to authorization without creating or funding the provider ledger. A new payer has no ledger to authorize and no deposited credits to fund the channel. Add those setup steps, or explicitly require and check a funded ledger before sending transactions.
- Authorization and open recipients differ (P1, 1×): `creditAuthorizationInstructions()` now hashes an empty recipient list when the challenge has no `distributionSplits`. The subscription example takes that path, but its open instruction still encodes the merchant as one recipient at 10,000 bps. The authorization therefore binds a different distribution from the channel, so the provider refuses the hooked open.
- Funded credit sessions are rejected (P1, 1×): `validateOpen()` puts the derived hooks in `creditHooks` but leaves `channelHooks` empty. After broadcasting a valid open, `submitOpenTx()` compares the confirmed account against `expected.channelHooks` and rejects the successfully funded channel.
- Python rejects the credit budget (P1, 1×): The new credit-open path still applies the fixed 200,000-unit budget cap. Musebook opens request 400,000 units, so correctly built transactions are rejected before the new hook checks run.
- Python credit sessions cannot settle (P1, 1×): Python now accepts hooked credit opens, but later operations still build plain instructions. `prepare_topup_transaction()` expects `build_top_up_instruction()` without provider callbacks, and settlement calls `build_distribute_instruction()` without them.
- Python sessions cannot load (P1, 1×): `AccountMeta` is exposed through `solders.instruction`, not `solders.account_meta`, in the locked Solders package. This unconditional import raises `ModuleNotFoundError` when the session modules load, even when credits are disabled. Import `AccountMeta` from `solders.instruction` instead.
- Servers reject valid credit opens (P1, 1×): The Python and TypeScript servers advertise `channelVersion: 2`, but both still check incoming opens against the V1 instruction. A correct `OpenWithHooks` uses tag `10`, so both reject it before broadcast. Their later byte comparisons also expect an unhooked instruction.
- Example skips the credit deposit (P1, 1×): The example goes straight to `authorize` without creating or funding the provider ledger. A new payer following the README has SOL and USDC in their wallet, but no ledger or credits for the `preFund` hook to spend. Add ledger setup and a deposit before authorization, or explicitly require and check a funded ledger before proceeding.
- Example uses the wrong nonce (P1, 1×): `nonce: 0n` does not meet the provider's requirement to use the ledger's consumed nonce plus one. Even after ledger setup is fixed, this authorization uses the wrong value. Read the ledger and derive its next nonce, as the Rust session test does, so first runs and later runs both work.
- Price checks allow one source (P2, 1×): `clawdUsdPrice` returns the surviving quote when either source fails. That bypasses the cross-check promised by the plan and README when one source is unavailable or returns an invalid quote. Require both valid quotes before comparing them; otherwise refuse the charge.
- Guide recommends a rejected configuration (P2, 1×): The guide says selecting Musebook through `PayKitConfig.credit_providers` passes on devnet, but `PayKit::new` rejects every nonempty provider list, including on devnet. Clarify that only the network-aware policy helper passes, and direct users to `SessionConfig::credit_provider` for credit sessions. Otherwise, following this setup leads to a startup error.
- Session opener drops credit hooks (P1, 1×): `create_payment_channel_session_opener` bypasses the credit refusal in `build_open_payment_channel_transaction`. It derives a credit open, then calls `_build_open_payment_channel_tx`, which signs a plain tag-1 instruction without the derived hooks. The credit server rejects that transaction. Reject credit challenges in this path too, before calling the signer.
- Credit opens exceed server limit (P1, 1×): Credit opens still pass through the fixed 200,000-unit limit in `check_session_transaction_policy`. A client using the provider's 400,000-unit setting is rejected before the new hooked-open checks run. Pass a credit-specific limit into both version-0 and version-1 budget checks.
- Saved credit hooks disappear (P1, 1×): Credit sessions clear `config.channelHooks`, and `handleOpen` saves that empty value in `ChannelState`. Top-up checks and close settlement later use the saved hooks, so they omit the Musebook callback accounts. Credit top-ups fail the server's account checks, and distribution cannot run with the required callbacks. Save the derived per-payer hooks and use them for replay checks, top-ups, and distribution.
- Credit channels cannot finish (P1, 1×): Python now accepts credit-session configurations, but only the open verifier uses hooked instructions. `prepare_topup_transaction` still expects a plain top-up, and `settle_and_seal_channel` builds a plain distribution. Those V1 instruction tags cannot operate on V2 channels, so credit sessions cannot top up or finish the built-in close flow. Add the hooked paths and their callback accounts before enabling these sessions.
- Issuer step is missing (P1, 1×): The Python server exposes `credit_issuer_signer` and `credit_max_cap`, but never co-signs an authorization or checks its cap. It only requires the signer at startup and advertises its address; the cap is only passed into the config. A merchant cannot complete the issuer step through the SDK. Add the policy-checked issuer step provided by Rust and TypeScript, or refuse credit configuration until it exists.
- Fresh payers cannot authorize (P1, 1×): The example reaches `authorize` without creating the payer's provider ledger, creating its token account, or depositing backing tokens. A payer with only the SOL and USDC listed in the README cannot complete this flow. Authorization needs existing provider accounts, and the hooked open needs funded credits.
- Server rejects credit opens (P1, 1×): The server advertises credit sessions with `channelVersion: 2`, but its open handler still calls `verifyOpenTx`, which accepts only discriminator `1`. A valid `OpenWithHooks` uses discriminator `10` and is rejected as an unexpected instruction before the session opens.
- Charges skip the price cross-check (P2, 1×): If either price request fails, `clawdUsdPrice` returns the other quote without the promised cross-check. An HTTP error or missing quote silently removes the 5% safeguard. The remaining price directly sets the deposit, authorization cap, and monthly voucher, so an unchecked quote can produce the wrong charge.
- Credit channels lose their hooks (P1, 1×): Credit sessions set `config.channelHooks` to `undefined`, and `handleOpen` saves that value instead of the per-payer hooks derived for the open. Top-ups and settlement later use the saved hooks. Valid credit top-ups are therefore rejected, and distribution is built without the required provider callbacks.
- Old prices set the charge (P1, 1×): Neither price reader checks how old its quote is. If both sources return old prices that agree within 5%, `clawdUsdPrice` accepts them and sets the deposit, authorization cap, and voucher amount. Subscribers can be charged the wrong token amount despite the plan’s promise to refuse stale prices.

## Contributing

# Contributing

## Correctness by construction

Payment code fails open in subtle ways: a check at one call site gets skipped by a sibling path, a second replica, a later refactor, or another SDK. Fix the class, not the instance:

- **Make invalid states unrepresentable.** Validate once at the boundary into a newtype with a private constructor (parse, don't validate). Prefer enums to bool/`Option` flags. No `Default` for security-relevant config.
- **Make required steps unskippable.** If B must follow check A, have A return a value (guard, token, proof) that B takes as an argument: a lock guard to write a journal, a reservation token to commit, a "not landed" proof to replace a transaction.
- **Put atomicity in the contract.** Check-and-reserve belongs inside one storage operation, not in callers. Every implementation of a storage trait runs the same shared test suite.
- **Cover every exit path.** Metering, settlement and cleanup that must happen run from a guard/`Drop` or a spawned task that a cancelled request cannot drop.
- **Enforce, don't document.** Prefer a compile error, then a test that fails in default CI, then a comment.
- **Keep SDKs in lockstep.** A wire or security invariant fixed in one language is a bug in every other until ported. Add it as a shared vector in [`harness/`](harness/README.md) that runs for every SDK in default CI, not behind an opt-in matrix.

## Fixing a bug in one SDK

A bug found in one language is a conformance gap until every SDK is checked. Work spec first, test second, fix last.

1. **Find the normative text.** Quote the sentence in [mpp-specs](https://github.com/tempoxyz/mpp-specs) or [x402](https://github.com/x402-foundation/x402/tree/main/specs) the code violates. If the spec is silent or ambiguous, add or extend an entry in [`harness/expectations/RULINGS.md`](harness/expectations/RULINGS.md) with the quote and the reading, and propose a spec change upstream. Another SDK's behaviour, including Rust's, is not a ruling.
2. **Reproduce it as a shared case before touching the SDK.**
   - Single-shot input and output (wire bytes, build, verify): add a case to the registry in [`rust/crates/conformance/src/cases/`](rust/crates/conformance/src/cases/) and run `pkc fill`. The files under `harness/vectors/` are filled from the registry by the Rust kit and are never edited by hand; `pkc fill --check` fails CI on any byte difference.
   - Every case carries a `spec` reference: the pinned document, its section and a verbatim quote, plus the ids of the normative sentences it covers from `harness/requirements/{mpp,x402}.toml` (`pkc req-lint --list mpp|x402` prints them). `pkc req-lint` fails when a quote is no longer in the pinned text.
   - Expected values are generated by the Rust kit. When the spec and Rust disagree, author the case from the spec text and record the Rust divergence on the case (`authored(Some(reason))`); its test then fails as soon as Rust is fixed, so the entry cannot go stale.
   - Reject cases are mostly a valid input plus a mutation operator (`mutate.rs`); the operator table pairs each operator with the reject code it must produce per suite. Pair every reject case with an accept case that differs only in the field under test, so a vector that rejects for the wrong reason is caught.
   - Chain state goes in `rpcFixtures` and is served by the fixture RPC. Never put a precomputed answer in the input, and never pin a placeholder transaction. Verify vectors always pin a real transaction built by the filler.
   - Multi-step behaviour (replay, retries, concurrency, lifecycles): add an interop scenario under `harness/src/intents/` until the sequence suite exists, and say in the PR that a vector could not express it.
   - If a vector already covers the bug and passes, the vector or the runner is wrong. Fix that first.
3. **Run the new case against every SDK.**
   ```sh
   cd rust
   cargo run -q -p paykit-conformance --bin pkc -- run --sdk all --tier offline --discover
   ```
   Read `harness/results/<language>.json` (and `<language>.failures.json`, which explains every failure). Every SDK that fails has the same bug. `pkc case run --sdk <language> <id>` replays one case; [`harness/AGENTS.md`](harness/AGENTS.md) describes the loop. Fix it in this PR, or list it in that SDK's `harness/expectations/<language>.toml` under `[[known_failing]]` with a reason and `tracking` pointing at an issue.
4. **Fix the SDK, never the runner.** Runners pass the vector's input to the SDK unchanged, including `input.rpcUrl`. They never fill defaults, resolve token programs, apply field precedence or build envelopes themselves. If a runner needs logic to pass a vector, that logic belongs in the SDK. Validate at the SDK boundary, and add a unit test in the SDK that fails before the fix.
5. **Reconcile and regenerate.** Remove the entries your fix makes stale. The run fails if a listed known failure passes or an unsupported entry is handled. Then regenerate:
   ```sh
   cd rust
   cargo test -p paykit-conformance && cargo run -p paykit-conformance --bin pkc -- fill && cargo run -p paykit-conformance --bin pkc -- req-lint
   cargo run -q -p paykit-conformance --bin pkc -- run --sdk <languages you touched> --tier offline --require
   cargo run -q -p paykit-conformance --bin pkc -- run --sdk all --tier offline --cross   # README cross-verification table
   cd ../harness
   pnpm coverage && pnpm interop
   HARNESS_REQUIRE=1 MPP_CONFORMANCE_LANGUAGES=<languages you touched> \
     pnpm exec vitest run test/protocol-conformance.test.ts test/expectations.test.ts
   ```

### Adding an SDK capability

- **Claim it** in `harness/expectations/<language>.toml`. An unclaimed suite shows as `—` in the README table, never as a pass.
- **Make sure CI runs it.** Vectors: a CI step running `pkc run --sdk <language> --tier offline --require`; protocol and flow suites: a vitest step with `HARNESS_REQUIRE=1`. `test/ci-coverage.test.ts` fails otherwise.
- **Declare what the runner cannot express.** List it under `[[unsupported]]` with a precise reason, for example "server-only SDK, no client builder". The driver still executes those cases and fails if the runner starts handling them.
- **Declare the testee's clock.** `capabilities.honours_clock` says whether the testee drives the SDK at the clock a vector pins; `pkc` checks it against the testee's `capabilities` answer.

### Reviewing a conformance change

- **Removed or relaxed cases** need a reason in the PR description; grep the diff for deleted vector ids and expectations entries.
- **New `known_failing` and `unsupported` entries** are the review surface: each needs a reason, and known failures need a tracking reference.
- **Generated files** (`harness/README.md` tables, `harness/vectors/*.json`, `harness/vectors/annotated/`) are never edited by hand; CI checks them for staleness. Review the annotated view to see which instruction or field a vector change touched.

## Before submitting

- Run the formatter, linter and tests for every language you touched.
- Use [conventional commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`, ...).
- Behavioural fixes ship with a regression test that fails before the change, plus a positive control.
- Wire or verification fixes also ship with a shared conformance case (see [Fixing a bug in one SDK](#fixing-a-bug-in-one-sdk)).
