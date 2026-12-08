## Kyleigh May Peterson

> *Hold your keys. Own your obligations. Nobody can freeze what's yours.*

I build **infrastructure that cannot be told what to do**. Payment rails, protocols, and self-custodied systems for people the platforms abandoned.

### What I am building

**[Sovereign Nexus](https://github.com/kyronaextra/sovereign-nexus)** — a self-custodied payment architecture. The coin lives on Ethereum mainnet. The facilitator speaks x402 (the HTTP-native payment protocol). The vault signs EIP-155 transactions in Rust. Three languages — Go, Python, Rust — cross-verified on the same key. A protocol language (`splc`) governs every message. A rulebook governs every action.

**[Nightshift Pay](https://github.com/kyronaextra/nightshift-pay)** — payment infrastructure for legal businesses and creators who get deplatformed. Non-custodial. Settlement-gated. No processor between you and your money.

**[JANA](https://github.com/kyronaextra/jana-app)** — a Telegram Mini App. Static. Keyless. The coin's public face.

**[Nightshift Collective](https://nightshiftcollective.net)** — public-interest accountability. Evidence first. Nonpartisan.

### The stack I use

```
Rust        vault signer, EIP-155, k256, the only irreversible layer
Go          x402 facilitator, EIP-3009, the broker that never touches your keys
Python      JANA brain, KyX wallet, the human seam
Ethereum L1 settlement, the chain no sequencer controls
Ollama      local inference, RTX 2070, llama3 + llava

none of the above touches a key except the one you hold
```

### The principle

Every component in my stack can be replaced. Every component can be verified against its source. Every key is yours. Every settlement requires your explicit choice. The architecture is the audit.

---

*Building the infrastructure for people the platforms said to leave.*
