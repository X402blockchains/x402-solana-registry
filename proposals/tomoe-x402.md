# Tomoe x402

## Project and Solana scope
- Project name: Tomoe x402
- Category: API
- Short factual description: Pay-per-call Solana token-risk and utility endpoints for autonomous agents, settled over x402 with USDC and returning offline-verifiable ed25519 receipts.
- What functionality actually uses Solana: settlement is x402 exact-scheme USDC on Solana mainnet; the token-risk engine reads SPL mint account, mint/freeze authority, supply, holder concentration and Token-2022 extensions from Solana RPC and scores them.
- Environment: mainnet
- Current production status and limitations: live and gating (all paid routes return 402 with a bazaar-enabled challenge). One settled third-party sale to date. Public-RPC rate limits can leave `top_holders` briefly `unknown` under burst; short-TTL response caching mitigates. No custom logo yet (pending).

## Public identity
- Official HTTPS website: https://x402.streetsmartnyc.cloud
- Official HTTPS logo image: pending (see Additional / limitations)
- Documentation / getting started: https://x402.streetsmartnyc.cloud/openapi.json and https://x402.streetsmartnyc.cloud/llms.txt
- Public support URL: https://x402.streetsmartnyc.cloud/llms.txt
- Public ownership reference connecting this GitHub account to the project: https://gist.github.com/realstreetsmartnyc/442d93ba47c9640ab84cdea1022bce23
- Official X profile, or state none: none

## Solana details
- Public program IDs and their roles, if applicable: Not applicable (no custom program).
- Token mint(s), decimals and environment, if applicable: settlement asset USDC mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`, 6 decimals, mainnet.
- Public addresses and their roles: seller recipient `DuEnWpUXVsXGQK6Ti1dXJYbF5KnoayokTe74r1pMebWz`; facilitator fee payer `CjNFTjvBhbJJd2B5ePPMHRLx1ELZpa8dwQgGL727eKww` (distinct from the seller recipient).
- Explorer links: first settlement https://solscan.io/tx/7zZPX1fa11BSPuU49ora9UoLx8UcoMEcQMAC4cq5pT1QwL37pkxq7PmXz2Z5hAR8ueK5sjYDhZn9jxcm4GYaC29

## Payments
- Paid resource URL and HTTP method: GET `/v1/token-risk`, POST `/v1/token-risk/batch`, GET `/v1/recon`, GET `/v1/digest`, GET `/v1/cron/next`, POST `/v1/credits/buy` on https://x402.streetsmartnyc.cloud
- Price and any transaction fees: token-risk 0.02 USDC, batch 0.05, recon 0.25, digest 0.01, cron 0.005, credit pack 5.00; facilitator pays the network fee.
- Protocol version and scheme: x402 v2, scheme `exact`.
- Exact Solana cluster / chain identifier: mainnet-beta, genesis `5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`.
- Token mint and decimals: `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`, 6.
- Seller payment recipient: `DuEnWpUXVsXGQK6Ti1dXJYbF5KnoayokTe74r1pMebWz`
- Actual facilitator and public documentation: PayAI (primary), Dexter (fallback). https://facilitator.payai.network
- Successful settlement signature / transaction link: https://solscan.io/tx/7zZPX1fa11BSPuU49ora9UoLx8UcoMEcQMAC4cq5pT1QwL37pkxq7PmXz2Z5hAR8ueK5sjYDhZn9jxcm4GYaC29 (0.02 USDC, payer distinct from seller and fee payer)
- Matching retained redacted delivered result and decoded receipt/correlation: receipt verifies offline against keys at https://x402.streetsmartnyc.cloud/v1/keys
- Evidence label: third-party payer, single settled sale, operator-collected; not an independent audit.
- Buyer payment and receipt instructions: https://x402.streetsmartnyc.cloud/llms.txt (402 → pay → resend with X-PAYMENT).
- Uncertain-settlement and lost-result recovery, authentication and retention limits: prepaid credit packs debited per call, idempotency on payment id, offline receipt verification; no refunds (micro-payments).

## Facilitator scope, only if applicable
Not applicable (merchant, not a facilitator).

## Existing records and activity
- Previous application / approval URLs: none
- Exact x402scan project profile, if available: none yet
- Activity source, environment, UTC period and measurement definition for any figures: private settlement ledger; external sales counted by payer ≠ seller wallet. 1 external settled sale recorded on mainnet on 2026-12-05.
- Shared recipient or attribution limitations: internal smoke tests use the same seller wallet and are excluded from the external count.
- Additional access, availability or development limitations: logo/branding pending; public-RPC dependency at current scale.
