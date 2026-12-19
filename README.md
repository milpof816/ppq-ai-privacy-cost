# Is PPQ.AI legit? What its privacy promise covers, what 7 uncensored models cost, and who should think twice before topping up

Is PPQ.AI (PPQ) legit? By the available evidence, yes: it's a real, working service, its billing has been checked against upstream prices line by line, and no security incidents are on record at the trackers that log them. It's a pay-per-prompt AI chat app and OpenAI-compatible API gateway founded in 2024 by Matt Ahlborg, with 382 models including Claude, GPT, Gemini, Grok, and a set of uncensored fine-tunes. But "legit" comes with three caveats you should know before adding money: its own terms name no legal entity, your prompts are readable by the model provider on most models, and deposits are non-withdrawable.

> **Quick verdict:** No account, no email, no subscription. Top up from **$0.10**, pay per message, and the average chat user spends about **$4/month**. Best if you want to pay crypto for uncensored models without signing up anywhere. If you need end-to-end encryption through to the model provider, or a named company behind the service, look elsewhere (suggestions below). 👉 [start a no-account balance in PayPerQ](https://ppq.ai/invite/febae3ed)

## Why the trust signals check out

PayPerQ has been independently picked over by several specialized review sites in late 2026, and the details they verified are the kind a scam can't fake.

**The pricing math is public and it adds up.** A review published by ModelRanker (October 27, 2026, with prices checked October 11) found that PayPerQ charges about a 5.5% markup over upstream rates, and that "the numbers line up exactly" for every model listed. Venice-family models cost 1.055 times Venice's own prices; Hermes, Cydonia, and Magnum cost 1.055 times OpenRouter's listed prices. A scam has no reason to publish prices that reconcile to the penny against two separate upstream providers.

**The domain and founder are traceable.** The ppq.ai domain was registered in February 2024 and renewed through February 2028. Its FAQ names the founder, Matt Ahlborg, previously Head of Research at Bitrefill and a Bitcoiner since 2013. Third-party company databases place the startup in Dover, Delaware and record a $500K early-stage round in August 2025 from Fulgur Ventures and Initial Capital. Note the gap: PayPerQ's own terms of service still name no legal entity and carry no date. The identity exists, but the contract doesn't point at it.

**ScamAdviser's written conclusion is positive, and its number isn't worth panicking over.** The site concludes "we think ppq.ai is legit and safe for consumers to access." It also displays a Trust Score of 22, which looks alarming until you see that the page is auto-generated and hadn't been rescanned for over 30 days at the time of the review. Its positive signals (valid SSL, domain registered to 2028, fast site) and its watchpoints (WHOIS privacy protection, low traffic rank, a generic "this site mentions crypto" flag) are routine for a young, low-traffic crypto-friendly service.

**The privacy claim is built so you can verify it yourself.** Text chats are decrypted inside an AWS Nitro Enclave that neither PayPerQ staff nor AWS can log into. The code running there is open source and reproducibly built, and the web app checks the enclave's AWS-signed attestation against the published code fingerprint before sending anything. On your own machine, you can run a local verification proxy: set `PPQ_API_KEY` and run `npx ppq-private-mode`, then point OpenAI SDKs at `http://127.0.0.1:8787/v1` (or Claude Code at `http://127.0.0.1:8787`). No other provider in this niche makes "we can't read your prompts" independently checkable.

## What "we can't see your chats" actually covers

This is where the marketing and the fine print diverge, and it matters more than anything else in this review. The enclave protects you from PayPerQ itself. It does not protect you from everyone.

- **Most model providers can read your prompt.** The model runs on their hardware, so they receive your prompt in readable form, just without your identity attached. Only models labeled E2EE (running on confidential-computing GPUs) hide the prompt from the provider too, and none of the seven uncensored models below are E2EE.
- **Images, video, and audio don't go through the enclave.** Only text chats do, on both web and API.
- **Your IP address is logged.** PayPerQ says processing leaves no prompt or reply record on its systems, but its privacy policy states each request is logged with the IP it came from and the country, region, and city derived from it.
- **Billing metadata is visible to PayPerQ:** your credit ID, the model, token counts, timestamps, and (on the web app) your user agent.
- **Chat history depends on how you log in.** No account: history lives only in your browser, gone if you clear its data. Passkey: history is encrypted with AES-256-GCM on your device before syncing, so PayPerQ stores only ciphertext. Email, Google, or GitHub login: a plaintext copy sits on PayPerQ's servers (hosted on Supabase) and is readable by PayPerQ.
- **Zero retention is opt-in on the API.** You have to enable it per request. The web app turns it on automatically. Requests to OpenAI models also carry a pseudonymous per-user safety identifier, because OpenAI requires one.
- **The policy says nothing about training.** Whether prompts are used for model training is simply not addressed, which cost it points in every scoring rubric that checks.

None of this makes PPQ a scam. It means the honest description is "private from PayPerQ, pseudonymous toward the AI providers," not "nobody can see anything." If that trade-off works for you, 👉 [set up a balance and add a passkey so you can always get back in](https://ppq.ai/invite/febae3ed).

## What it actually costs

There are no plans to compare, because there are no plans. Everything is pay per message by token count, from a prepaid balance you can start at $0.10. There's a Free Model in the menu that costs nothing at all, so you can test the interface before spending a cent.

Payments: Bitcoin (on-chain, Lightning, and Liquid), Litecoin, Dogecoin, Monero, credit cards via Stripe, and other tokens or stablecoins through MixPay. PayPerQ runs its own Lightning node. Two payment caveats: a card payment gets tied to your credit ID inside PayPerQ (though never at the model provider), and MixPay may freeze a flagged deposit and ask for identity verification. If anonymity is the point, use Bitcoin, Lightning, or Monero.

The seven uncensored models, priced per 1M tokens (checked October 11, 2026):

| Model | Input / output | Context | Start |
| --- | --- | --- | --- |
| GLM 4.7 Flash Heretic | $0.0739 / $0.422 | 200K | [top up from $0.10](https://ppq.ai/invite/febae3ed) |
| Gemma 4 Uncensored | $0.1714 / $0.5275 | 256K | [top up from $0.10](https://ppq.ai/invite/febae3ed) |
| Venice: Uncensored | $0.211 / $0.9495 | 128K | [top up from $0.10](https://ppq.ai/invite/febae3ed) |
| Cydonia 24B V4.1 | $0.3165 / $0.5275 | — | [top up from $0.10](https://ppq.ai/invite/febae3ed) |
| Venice Role Play Uncensored | $0.5275 / $2.11 | — | [top up from $0.10](https://ppq.ai/invite/febae3ed) |
| Hermes 4 405B | $1.055 / $3.165 | — | [top up from $0.10](https://ppq.ai/invite/febae3ed) |
| Magnum v4 72B | $2.6375 / $5.275 | — | [top up from $0.10](https://ppq.ai/invite/febae3ed) |

In practice, a short chat of about 1,000 input and 500 output tokens costs roughly **$0.28 per 1,000 chats** on GLM 4.7 Flash Heretic, **$0.69 per 1,000** on Venice: Uncensored (Venice direct: $0.65), and **$2.64 per 1,000** on Hermes 4 405B (OpenRouter: $2.50). The 5.5% markup is the whole premium, and it's the price of no account and crypto payment.

For API use: point OpenAI SDKs at `https://api.ppq.ai/v1`, or run Claude Code with `ANTHROPIC_BASE_URL=https://api.ppq.ai`. It works with Cursor and agent tools unchanged. PayPerQ imposes no account-level rate limits, though individual models can still return HTTP 429.

## Where it falls short, and who should use something else

Honest list, because these are the things that will annoy you if you hit them:

- **No named legal entity or jurisdiction in the terms.** If you need contractual recourse, there's nothing in the contract to attach it to. Third-party databases fill in Delaware and a funding round, but that's not the same as a terms page naming the counterparty.
- **Deposits are non-withdrawable.** You can't cash out an unused balance, except for mistaken transactions, service problems, or rejecting a price change. Treat every top-up as money already spent.
- **The terms reserve the right to suspend your account**, and the service runs entirely on rented third-party infrastructure.
- **Training use is unstated**, and several rubric items (Tor access, independent audit, working without JavaScript) simply aren't offered.

Who should pick something else, based on verified facts only:

- **Want the Venice models cheapest, with a named company?** Venice direct sells them about 5% cheaper, discloses its corporate identity, and scores 55/100 on privacy, but it requires an account.
- **Want the biggest catalog and proper documentation?** OpenRouter lists 18 uncensored models, names its New York jurisdiction, and scores 65/100 on privacy with no inference markup, though its credit purchases carry a 5–5.5% fee and it needs an account.
- **Want no signup with more models?** NanoGPT lists 137 models, takes crypto from $0.10, and needs no registration, but scores 35/100 on privacy.
- **Want open-source everything?** Routstr is an open protocol paid with Cashu ecash and scores 8.6/10 for privacy on NoKYCScore, with a far smaller selection.

## What the third-party scores say, side by side

The three specialized trackers disagree on the numbers because they ask different questions, so read them as lenses rather than a ranking:

| Source (date) | Score | KYC level | Notes |
| --- | --- | --- | --- |
| ModelRanker (Oct 27) | 45/100 privacy, joint 10th of 35 | — | Most detailed rubric; upstream disclosure and open-source enclave earn full points |
| NoKYCScore (Oct 23) | Privacy 8.3, Safety 5.0 | Level 0 of 4 | "ID never required"; no incidents on record |
| NoKYC.watch (Nov 28) | 4.81 overall (privacy 50, trust 46) | Level 1 of 4 | Newest check; flags third-party data sharing and account suspension clause |

On the KYC discrepancy: NoKYCScore's level 0 reflects the normal no-account flow, while NoKYC.watch's level 1 accounts for edge cases like MixPay deposits or card payments, where light verification can be requested. Both are consistent with the actual policy. One correction to older reviews: NoKYCScore had Monero support listed as "not stated," but later checks and PayPerQ's own pages confirm Monero is accepted.

## FAQ

**Do I need an account?** No. A credit ID generated in your browser is all it takes, and it works like cash: whoever holds it can spend the balance, and PayPerQ can't recover it for you. Add a passkey, or an email/Google/GitHub login, if you want a way back in.

**Can I use it anonymously?** Yes, with Bitcoin, Lightning, or Monero. A credit card ties the payment to your credit ID inside PayPerQ, and MixPay may hold flagged stablecoin deposits and request identity checks.

**Can I withdraw my balance?** No, deposits are non-withdrawable except for mistaken transactions, service-related issues, or a price change you don't accept.

**Does it work in Claude Code or Cursor?** Yes. OpenAI-compatible base URL is `https://api.ppq.ai/v1`; for Claude Code set `ANTHROPIC_BASE_URL=https://api.ppq.ai`. Invite links like the ones in this article come from PayPerQ's referral program; per the program page, new users arriving through an invite get 5% off open-source models on the API.

## The decision, in one pass

If you want anonymous, account-free, pay-per-prompt access to uncensored models with crypto, PayPerQ is a legitimate choice, and its verifiable enclave is genuinely ahead of most of the market on hiding your prompts from the reseller itself. If you want the cheapest Venice models with a named company behind them, use Venice direct. If you want the widest catalog and the best docs, use OpenRouter.

Before you top up, three things: treat the balance as spent money you won't see again, add a passkey so a cleared browser doesn't strand your credit ID, and if you'll use the API for anything sensitive, enable zero data retention per request since it's not on by default. Then start small: 👉 [open PayPerQ, try the Free Model, and top up from $0.10 when you're ready](https://ppq.ai/invite/febae3ed).
