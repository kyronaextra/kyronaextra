# Kyleigh May / @Kyronaextra on instagram

**creator of [JANA X402](https://janax402.onrender.com/).**
JANA X402 is a payment rail built around the open x402 protocol. It is designed for high-risk or thin-margin businesses that traditional payment processors often charge high fees, impose reserves, or deplatform. ￼
x402 is an open standard that activates the almost dead & abandoned HTTP 402 “Payment Required” status code. 
A server can reply to a request with a price (usually in stablecoins such as USDC).
The client (human app or AI agent) “signs” a payment authorization and retries the request; 
a “facilitator” then verifies and settles it onchain. No accounts, API keys, or traditional checkout flows are required.
JANA is a concrete implementation focused on sovereignty and accessibility. It targets operators who face 8–12%+ fees, rolling reserves, and account freezes (examples cited include vape/cannabis retail, adult creators, and side-income businesses), while grocery stores or lower-risk merchants pay ~2%. ￼
principles from the project:
•  Self custody first: Keys stay in a local signer. I built mine with rust. you can do what you want. 
A stateless facilitator (Go) only verifies signatures & settles on chain (using EIP-3009). The facilitator can stall.. or fail but CAN NOT move funds beyond what the keyholder authorized.

 “Hold your keys. Hold your obligations. Nobody can freeze what’s yours.”
 
Payment as a PROTOCOL, NOT a vendor relationship. 
 
 Settlement finality is intended to reduce the “risk pricing” that justifies high interchange/processor fees. I’m sure you’ve had enough of those stacking up. 
 
•  Local control for anything touching secrets (signing, inference, ledger state).


Architecture…(simplified)
• optional Local Rust signer (keys never leave the process) + Go facilitator (verification/nonce checks/settlement) + Python intent/brain layer + custom wallet UX.
•  Jana Settles primarily on Ethereum L1 (USDC); and also targets Arbitrum Sepolia-style x402 exchanges with a three-tier design
(JANA “the Will” for intent, HERMES for negotiation, JANUS for independent verification). ￼
The name comes from the my mother, Johna (a data programmer/analyst).

There is also a related “brother-concept” called JanusX402. Status is closed beta / working prototype that has been tested with real money; public repos and a Telegram beta group exist, with more components still in progress

(multi asset, merchant dashboard, etc.).
It is not audited and carries the usual crypto caveats.
so what? I’m researching. fuck off. Just give Uncle Sam what he’s owed and there’s no issue. 
you can hook up your own time stamped ledger too.

i like financial freedom, unrestricted computation, and the rest of the US to burn into decentralization (it’s for the better)

I am enthusiastic and horny for dismantling unhelpful centralized infrastructure; HOWEVER, I am not decentralizing “money” in itself, it was already instead proving it’s not worth shit anyways. 

—-
this is me challenging the relationship between “intelligence”, decision making and financial authority. this is a example of how it could be used. 
Your money can be frozen. Your assets are held by intermediaries. Your business pays a toll to exist online. Even your supposedly decentralized currency leaves a trail.

At what point do you question whether you actually own anything?

My motivation for building JANA is deeply personal.

I despise the idea that I can work for something, earn it, build it, and legally own it, yet somebody else can decide whether I’m allowed to access it.

I don’t want to spend my life accumulating wealth inside systems that can exploit that. 

I don’t want to build a businesses on infrastructure that I have no authority over.

I don’t want to outsource my intelligence to corporations that monetize my dependency.
I want ordinary people to have the technical ability to do the same.

I dream of making gatekeepers increasingly unnecessary. this isn't simply to become wealthy within the existing system. It's to become “wealthy” without becoming dependent on it.
That’s why my ~rebellious~ other projects turned from using stripe, to doing ZP2P, to X402. 
Not because I’m doing anything illegal but was frustrated with my bank closing my accounts // or having bad logs after implementing a new cryptocurrency feature. 
(maybe don’t invite unstable environments into banking? wtf?)!

why do we get punished while the rest of the oligarchs and soulless npcs adapt to the new era? 
JANA is my safety. 

x402 is the open HTTP-native payment standard (especially useful for agents and micropayments). JANA X402 founded by @kyronaextra is an individual-built, self-custodial rail on that idea, aimed at giving high-fee or marginalized businesses direct, non custodial settlement without relying on traditional processors that can freeze accounts or take large cuts. It prioritizes key control and protocol-level payments over convenience features like chargebacks.

Originally wanted to submit this for Arbitrum / Robinhood’s hackathon but Robinhood pissed me off recently. arbitrum I still luv u.

## Selected projects being refined

| Project | Focus | Stack |
| --- | --- | --- |
| [Sov Nexus](https://github.com/kyronaextra/sovereign-nexus) | Three-tier agent payment verification engine | Rust, Go, Python, Protobuf |
| [JANA App](https://github.com/kyronaextra/jana-app) | Telegram interface for agent payment workflows | JavaScript, HTML, CSS |
| [NS Collective](https://github.com/kyronaextra/nightshift-collective) | Test-mode payment integration and quote infrastructure | Node.js, Express, Stripe |

## JANA X402

**Verification before payment.**

JANA compiles a bounded authorization. HERMES negotiates with the seller. JANUS independently verifies the proposal. 
JANA/HERMES/JANUS are software components with distinct responsibilities, not AI personalities or LLMs.
AI agents can interact with the infrastructure, but the infrastructure itself does not need to be AI. EVER, actually.”They” are trying to do so to get rid of middlemen clearing houses but it’s us that get ripped for that. 
financial authority should be governed by verifiable code, not probabilistic intelligence.
Probabilistic intelligence is why my goddamn bank got me fucked up. I had to correct 2 months worth of logs because of their fuckery after introducing cryptocurrency features. I couldn’t pay rent and I wondered why I was so broke lately and looked. 

The current engine is experimental on Arbitrum Sepolia, with settlement disabled... for now. 


Current engineering focus: authenticated service identity, durable ledger state and one reproducible end-to-end seller workflow.
(tested tried and true by just me, I’m needing some real wallets that my little AI family in my computer doesn’t have.) 

[Project website](https://janax402.onrender.com/) · [Telegram](https://t.me/JANAX402_bot) · [Research notes](https://github.com/kyronaextra/keeping-up-with-tech)

