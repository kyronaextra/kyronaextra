# JANAx402 by @kyronaextra on instagram

**x402 payments for the people the processors priced out.**

> Hold your keys. Hold your obligations. Nobody can freeze what's yours.

![Rust](https://img.shields.io/badge/signer-rust-CE422B?style=flat-square)
![Go](https://img.shields.io/badge/facilitator-go-00ADD8?style=flat-square)
![Python](https://img.shields.io/badge/brain-python-3776AB?style=flat-square)
![Settlement](https://img.shields.io/badge/settlement-ethereum%20L1-3C3C3D?style=flat-square)
![Status](https://img.shields.io/badge/status-live%20in%20closed%20beta-2EA043?style=flat-square)

JANA is a self-custodial payment rail for high-risk, thin-margin hustles...really anything but that's what i made it for. vape and cannabis retail, adult creators, side-income operators. The people who get quoted 12% to accept a card while a grocery store pays 1.9%.

Keys stay in a local signer. A stateless facilitator relays signed authorizations. Nothing in the pipeline can move funds except the person holding the key.

Named after my mother. Runs on a desktop with a 2070 in it.

---

## Why this exists

Accepting payment is a stack of parties taking a slice before you get yours: issuer, acquirer, processor, gateway, facilitator, platform, bank, broker, POS. Every layer adds margin and calls it risk pricing.

For a "high-risk" MCC the quote isn't 3%. It's 8–12% per transaction, plus a 5–10% rolling reserve held 90–180 days, plus ~$25 per chargeback against a $12 sale. Then the same institutions that priced you as a liability decide they'd rather be fintechs..banks ship brokerage tabs, venues settle you a percentage instead of the position you held, logs disagree with ledgers, and one account closure costs a rent cycle. That's happened to me twice, both times over rent money.

Fee layers are a tax on velocity, and a tax on velocity is a tax on the economy. We keep adding layers and then act confused that the number on the price tag stopped meaning anything.

JANA is the short version: a payer signs an authorization, a facilitator verifies and settles it on L1, the resource unlocks. No account to be closed. No reserve held against you. No party in the middle holding a key.

## Thesis

1. **Interchange is a function of perceived risk, not actual cost.** Settlement finality removes most of the risk that justifies the markup, so it should remove most of the markup.
2. **The only durable boundary is the key.** Any rail where a third party can unilaterally freeze, reverse, or withhold your balance is a rail where your balance is a promise, not a position.
3. **Payment should be a protocol, not a vendor relationship.** HTTP `402 Payment Required` has been reserved since 1996 and never implemented. x402 implements it. That's why the name.
4. **Local beats hosted for the parts that touch secrets.** Inference, signing, and ledger state run on hardware you own.
5. **What you give up:** chargebacks. See [What this does not fix](#what-this-does-not-fix).

## Architecture

```
┌──────────────┐   402 + price    ┌───────────────┐    verify/settle   ┌─────────────┐
│  KyX wallet  │ ◄─────────────── │ Go facilitator│ ─────────────────► │ Ethereum L1 │
│   (client)   │ ───────────────► │  (stateless)  │                    │ USDC/EIP-3009│
└──────┬───────┘  signed auth     └───────────────┘                    └─────────────┘
       │
       ▼
  Rust signer (k256, EIP-155)  ── keys never leave this process
```

| Layer | Language | Responsibility | Trust required |
|---|---|---|---|
| Vault signer | Rust | Key custody, `k256` signing, EIP-155 tx encoding | None — it's yours |
| Facilitator | Go | EIP-3009 verification, nonce/window checks, settlement broadcast | Can stall, cannot steal |
| JANA brain | Python | Intent parsing, price quoting, ledger reconciliation | Can misquote, cannot move funds |
| KyX wallet | Python | The human seam — my customized UX, session state, auth headers | my crypto wallet i built |
| Inference | Ollama (`llama3`, `llava`) | Offline reasoning + receipt vision, RTX 2070 | None — no egress |
| Settlement | Ethereum L1 | Finality, no sequencer to bribe or pause | Base-layer consensus |

The facilitator never touches a private key. It sees a signature and a validity window, and either it verifies or it doesn't. Swap it out and your keys don't move.

### Request lifecycle

1. Client `GET`s a gated resource.
2. Server returns `402` with price, `payTo`, nonce, and a validity window.
3. Signer builds an EIP-3009 `transferWithAuthorization`, signs locally with `x`.
4. Client retries with the `X-PAYMENT` header.
5. Facilitator verifies signature, nonce uniqueness, window, and balance.
6. Facilitator settles; resource unlocks on confirmation.

The payer signs off-chain, so the payer needs no gas. The facilitator pays it — fund the facilitator, not the wallet.

## What this does not fix

Being honest up front is cheaper than being wrong in production.

- **No chargebacks.** You trade dispute resolution for cost. A fraudulent card payment can be clawed back; a settled L1 transfer like JANA can't. Price accordingly and keep your own refund policy. Mk?
- **Stablecoin issuer risk.** USDC is frozen at the contract level by Centre. "Nobody can freeze what's yours" is true of your *keys*, not automatically of a dollar stablecoin you hold in them. ETH-denominated pricing is the stronger version of the claim; USDC is the convenient one. Most people find anything else too complicated i guess. 
- **L1 costs real money and real minutes.** Batch, or move to an L2 and accept a sequencer  with the tradeoff in the table above.
- **Replay surface.** Nonce uniqueness and validity windows are the whole security model for EIP-3009. The facilitator's nonce store is a hard dependency; if it's lossy, authorizations replay.
- **UX is still crypto UX.** Seed phrases, gas, address formats. KyX (my own sht)  hides some of it. Not all.
- **Books are your problem.** No processor means no monthly statement. Reconciliation is manual and the tax assholes still expect one. 

## Security model

- Keys generated and held in the Rust signer; never serialized to the Python layer, never transmitted.
- Facilitator is stateless apart from the nonce store — restart it and you lose replay protection, so it's backed by durable storage.
- Validity windows default short; anything outside the window is rejected at verification.
- Ollama runs with egress disabled for inference calls, so a receipt image can't exfiltrate. 
- Everything on the signing host is treated as hostile until proven otherwise. No browser extensions, no shared clipboard.

Found something? Open an issue or mail me. No bounty yet...I'm a student, but I'll credit you.

## Status

Closed beta, live, working. Tested against real money over two days of prediction-market runs, and the debugging, cloud, and model burn to get here cost about $3,000 — Grok and OpenAI both fumbled the integration, Venice had the code. I quit being lazy, added the missing pieces, and it holds.

- [x] Vault signer + EIP-155 encoding
- [x] Facilitator with EIP-3009 verification and nonce store
- [x] KyX wallet loop end to end on L1
- [x] Local inference, offline
- [ ] Public repo (soon)
- [ ] Multi-asset beyond USDC
- [ ] Merchant-side dashboard and export for books
- [ ] Reserve/reconciliation reporting for tax

## Try it

- Telegram: **JANA** — join the beta test group
- Research + philosophy: **[site]**
- Repo: **coming soon**

```


## Background

I'm a business administration–finance student researching payment infrastructure and settlement protocols, working through MIT and other online program certifications in parallel. Most of what's in here came out of that research plus a math model small enough to run locally, because my own calculus and stats are still catching up to my ambitions. I'm sovereign by heritage and self-custodial by necessity: I make under $80k, so a frozen account or a surprise bill is not an inconvenience, it's a month.

This project made me broke. It works now, so it was worth it.

## Why the name

JANA is for my mother, **Johna** — data programmer, analyst, developer, and a badass nerd. She inspected things until they were correct, and then she inspected them again. Verification is the whole job. `x402` is the protocol; JANA is the standard it has to meet.

## License

TBD — landing on MIT or Apache-2.0 before the public push.

*Not financial advice. Not audited. Don't put rent money in it until you've read the signer.*
