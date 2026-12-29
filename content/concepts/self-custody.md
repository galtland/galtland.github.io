---
title: "Self-Custody"
volatility: warm
category: concept
type: concept
created: 2026-07-03
updated: 2026-12-29
verified: 2026-12-29
tags: [self-custody, private-keys, bitcoin, censorship-resistance, bearer-asset, custodial, not-your-keys, cypherpunk, hard-money]
aliases: [Self-Custody, self custody, not your keys not your coins, private key custody, non-custodial, hold your own keys]
short: "Holding your own private keys rather than trusting a custodian. The slogan — not your keys, not your coins — names the precondition for the censorship and seizure resistance Bitcoin offers — the step a great many users skip."
summary: "Self-custody is holding your own cryptographic private keys and thereby controlling your money directly, rather than trusting a bank, exchange, or other custodian to hold it for you. The cypherpunk slogan — not your keys, not your coins — states the stakes: a coin a third party holds on your behalf is an IOU that can be frozen, seized, lost in the custodian's failure, or blocked at the custodian's discretion, whereas a coin whose keys you alone control is a bearer asset that only you can move. Self-custody is therefore the precondition for the properties that make Bitcoin distinctive — censorship resistance, seizure resistance, permissionless payment — because re-introducing a custodian re-introduces exactly the trusted third party the protocol was built to remove. It also carries the full weight of responsibility: lose the keys and the money is gone, with no recourse. That trade-off is why so many users choose custodians; how large that share is, this wiki's sources assert rather than measure."
confidence: medium
---

# Self-Custody

> Self-custody means holding your own private keys — the secret data that authorizes spending — so that you control your money directly, instead of trusting a bank or exchange to hold it for you. The cypherpunk slogan is *not your keys, not your coins*: a coin a custodian holds *for* you is an IOU it can freeze, seize, lose, or block, while a coin whose keys you alone hold is a bearer asset that only you can move. Self-custody is the precondition for the properties [[bitcoin|Bitcoin]] can give the *individual* — [[censorship-resistance|censorship resistance]], seizure resistance, permissionless payment — and the step a great many users, choosing convenience, quietly skip.

## Keys, not accounts

In a cryptocurrency the "coin" is not a file you possess but an entry on a shared ledger, and what authorizes moving it is a valid signature rather than possession of any object — Bitcoin defines an electronic coin as a "chain of digital signatures", and it is the payee who can "verify the signatures to verify the chain of ownership". Control therefore follows the signing secret, not the ledger entry; everything else is bookkeeping. In the ordinary case that secret is a single private key, and whoever holds it controls the coin. It need not be: an output can require several keys, or conditions other than a bare signature, in which case control is divided rather than singular. The custody question is the same either way, and it is the one this article is about — *who holds the secrets*, you or someone else. This makes the custody question sharp in a way it is not for ordinary money. A dollar in a bank account is *always* custodial — the bank holds it and you hold a claim — but a bitcoin can be held either way. Under **self-custody** you generate and keep the keys yourself (in a hardware wallet, or as a backed-up seed phrase), and the coins are yours in the strong sense of a bearer instrument. Under **custodial** holding, an exchange or app keeps the keys and credits you a balance — which means, once again, that you own an IOU and the custodian owns the money.

## Why it is the precondition

[[satoshi-nakamoto|Nakamoto]]'s design removed the intermediary so that value could move, in the whitepaper's phrase, "without going through a financial institution." Custody is where that gain is kept or thrown away. A self-custodied coin cannot be frozen by any account provider; to take it the state must coerce or compromise the person who holds the key rather than issue an order to a custodian — which is exactly the point the wiki's [[2026-07-02-bitcoin-frees-the-individual-not-the-collective|Bitcoin thesis]] turns on: it goes after the person, not the key. A coin left on a custodial exchange, by contrast, is as freezable, seizable, and reversible as a bank balance, because the custodian is the very [[trusted-third-parties-as-security-holes|trusted third party]] the protocol was built to make unnecessary. Bitcoin's [[hard-money|hardness]] is a property of the protocol, but its censorship resistance reaches the *individual* only through self-custody; for everyone else it is a promise about someone else's database.

## The burden it carries

Self-sovereignty is also self-responsibility, and this is the honest cost. There is no password reset for a lost seed phrase, no fraud department to reverse a mistaken payment, no institution to sue if you are tricked into signing. The finality that puts a self-custodied coin beyond any custodian's freeze also makes it unrecoverable by you if you err — and beyond a custodian is not beyond reach, since whoever obtains the key, by theft or by coercing the holder, moves the coin just as irreversibly. Managing keys securely — against theft, loss, fire, and coercion — is a real skill and a real anxiety, and it is the main reason the [[digital-cash-history|history of digital cash]] is a history of custodians: convenience, recoverability, and support pull relentlessly toward letting someone else hold the keys. Middle grounds — multisignature and collaborative custody, which split key control so that no single loss or seizure is fatal — try to soften the trade-off without surrendering it.

## Where it is contested

The custody gap is the strongest empirical point in the critique of crypto's political promise, though its size is asserted rather than measured. The Mises Wire essay claims it of "the overwhelming majority of its user base" — coins sitting in "heavily-compliant custodial architectures" and exchange-traded products rather than peer-to-peer hands — but offers no figure, and no source in this wiki measures the share. Take the direction as well evidenced and the magnitude as open. If most holders do keep coins on exchanges and, now, in custodial ETFs, then the censorship resistance and sovereignty the technology *can* provide belong to a competent and diligent minority, while the median user holds an ordinary, freezable claim and has simply swapped one set of institutions for another. Bitcoin's champions answer that the *option* of self-custody is itself the decisive change — a floor that, for fiat, exists only in physical cash — which Hillebrand, in [[praxeology-of-privacy|The Praxeology of Privacy]], calls "the only base money citizens can hold directly", central bank reserves being accessible only to banks and governments — and not at all for the bank balances most value now takes — and that tooling is making it steadily easier and safer. Both are true: self-custody is a genuine capability, and for money that must also move at a distance it is a new one, and it is one that a great many holders, on the critique's account, decline to use.

## See Also

- [[bitcoin|Bitcoin]] - the bearer asset that can be held with or without a custodian
- [[censorship-resistance|Censorship Resistance]] - the property that holds only for self-custodied coins
- [[hard-money|Hard Money]] - resistance to supply expansion — a protocol property distinct from custody-dependent censorship resistance
- [[trusted-third-parties-as-security-holes|Trusted Third Parties Are Security Holes]] - the custodian that self-custody removes
- [[byzantine-generals-and-double-spending|The Byzantine Generals Problem and Double-Spending]] - the consensus that lets a coin exist without an issuer to custody it
- [[digital-cash-history|Digital Cash History]] - the custodial designs whose single points of failure Bitcoin made avoidable
- [[parallel-economy|Parallel Economy]] - the exit strategy that self-custody makes real for the individual
- [[2026-07-02-bitcoin-frees-the-individual-not-the-collective|Bitcoin Frees the Individual, Not the Collective]] - the thesis on why self-custody is the precondition for Bitcoin's individual freedom
- [[fungibility|Fungibility]] - The property that any one unit of a money is interchangeable with any other — a requirement of sound money that a transparent ledger puts under pressure, and that privacy technology exists to restore.
- [[seasteading-and-network-states|Seasteading and Network States]] - Two proposals for building new polities that compete with the nation-state: floating ocean settlements (seasteading) and internet communities that crowdfund territory and seek recognition (network states).
- [[financial-surveillance|Financial Surveillance]]
- [[flag-theory|Flag Theory]] - self-custodied bitcoin as the asset flag no single government can freeze
- [[self-hosting|Self-Hosting]] - running one's own infrastructure instead of renting a platform's

## Sources

- [Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf) - value moving "without going through a financial institution" — the removed intermediary that custody either keeps out or lets back in
- [Bitcoin Is Not Freedom: The Delusion of Digital Escape](https://mises.org/mises-wire/bitcoin-not-freedom-delusion-digital-escape) - Soleimani on custodial capture, KYC exchanges, and BlackRock/Fidelity ETFs — the custody gap between Bitcoin's promise and most users' practice
- [The Bitcoin Standard (Full Text Aggregate)](https://archive.org/details/the-bitcoin-standard-the-decentralized-alternative-to-central-banking_202205) - Ammous on Bitcoin as a self-sovereign bearer asset and the significance of holding one's own coins
- [The Praxeology of Privacy (Full Text)](https://towardsliberty.com/pop) - Hillebrand on key management and non-custodial holding as the practical basis of self-sovereignty
