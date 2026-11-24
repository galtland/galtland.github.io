---
title: "Crypto Anarchy"
volatility: warm
category: concept
created: 2026-05-27
updated: 2026-11-23
verified: 2026-06-18
tags: [cypherpunk, crypto-anarchy, cryptography, privacy, state-power, libertarianism]
aliases: [Crypto-Anarchy, crypto anarchism, crypto anarchist thesis, Crypto Anarchist Manifesto, The Crypto Anarchist Manifesto]
confidence: medium
summary: "Tim May's crypto-anarchy thesis holds that strong cryptography, anonymous communication, and digital cash make new zones of exchange difficult for states to surveil, tax, censor, or regulate."
short: "Tim May's thesis that strong cryptography enables zones of voluntary exchange outside ordinary state surveillance, taxation, censorship, and control."
---

# Crypto Anarchy

> [[crypto-anarchy|Crypto Anarchy]] is Tim May's thesis that strong cryptography can create zones of voluntary communication and exchange outside ordinary state control. It treats privacy tools not only as defenses for existing liberties but as infrastructure for new social and economic arrangements.

## The 1988 Thesis

May's 1988 *Crypto Anarchist Manifesto* opens by deliberately echoing the Communist Manifesto, but the revolution it imagines is technical rather than proletarian. Public-key cryptography, anonymous communication, and computer networks make it possible for people to communicate, trade, and organize without exposing identity or location to every intermediary and public authority.

The core claim is not that cryptography abolishes the state in a single political event. It is that cryptographic tools change what the state can see and therefore what it can practically control. Regulation, taxation, capital controls, censorship, licensing, and surveillance all depend on identifying actors, channels, assets, or records. If those become harder to observe and attribute, some state commands remain legally asserted but lose practical reach. This is why crypto anarchy belongs near [[state-power-and-intervention|State Power and Intervention]]: it attacks enforcement capacity rather than merely arguing against intervention.

## Strong Crypto as Institutional Escape

In *The Cyphernomicon*, especially Section 16 on crypto anarchy, May broadens the manifesto into a FAQ-style political and technical map. Strong cryptography becomes the "building material" for cyberspace: encryption protects content, digital signatures support durable pseudonymous identity, remailers and mixes protect routing, and digital cash lets a payment clear without recording who made it. What May does *not* claim is that the bank disappears. His digital cash is issued and cleared by institutions he calls *digital banks*, and he gives a whole section of the FAQ to whether banking regulators would tolerate them — canvassing charter type, offshore access, money-laundering and know-your-customer law, and the incumbents' incentive to make newcomers jump through the same hoops, before concluding that such banks will not be launched without a great deal of work by lawyers, accountants, tax experts and lobbyists. What the cryptography removes is the legible link between a person and a transaction, not the settlement layer underneath it.

That architecture makes crypto anarchy more than secrecy. Secrecy hides a fact; crypto anarchy tries to alter the institutional environment in which facts must be disclosed. A seller can prove control of a key without revealing a state identity. A buyer can pay without the payment being attributable to them. A publisher can distribute controversial information without a single obvious office to raid. The thesis therefore extends the privacy-as-selective-disclosure frame in [[praxeology-of-privacy|Praxeology of Privacy]] into a strategy for association and exchange.

## The State's Expected Response

May does not present crypto anarchy as frictionless or morally tidy. The manifesto says states will try to slow or halt it, and *The Cyphernomicon* repeatedly discusses Clipper, key escrow, export controls, surveillance, digital telephony mandates, and law-enforcement pressure. The reason is straightforward: if cryptography works, some enforcement levers move from political command to technical infeasibility.

This does not mean every user is libertarian or every outcome is benign. May explicitly expects black markets, leaks, evasion, and conflict. The argument is descriptive and strategic before it is justificatory: strong crypto shifts the margin of control. The normative evaluation then depends on adjacent commitments about voluntary exchange, aggression, and property. On that side, crypto anarchy connects to [[nonaggression-and-property-rights|Nonaggression and Property Rights]] because it supplies tools for exit from coercive demands, but it does not by itself prove that every crypto-anarchic transaction is just.

## Barbed Wire and Wire Clippers

The manifesto's most vivid metaphor compares cryptography to a technology that changes the property map. Barbed wire made range enclosure practical in the physical world; May imagines cryptography as the "wire clippers" for information boundaries. The line is not a full theory of intellectual property, but it is a compact statement of the cypherpunk break with conventional information control.

The metaphor cuts in two directions. First, cryptography lets people fence off access to their own communications and keys. Second, it undermines state and corporate fences around information by making copying, leaking, and anonymous publication harder to stop. That makes crypto anarchy uneasy for any theory that treats information control as a simple extension of physical ownership. The more scarcity-based account in [[nonaggression-and-property-rights|Nonaggression and Property Rights]] can protect bodies, devices, contracts, and access without assuming that every pattern of information can be owned as such.

## Libertarian Strategy Without Electoral Capture

Crypto anarchy is libertarian in orientation, but it is not mainly an electoral program. It asks how much political power can be bypassed by tools that make surveillance, attribution, and seizure expensive. That puts it inside [[libertarianism|Libertarianism]], but with a different emphasis from platform politics or constitutional argument. The question is not only what law should say; it is what law can enforce once people have strong private communications and digital instruments.

May's own rhetoric is anarcho-capitalist, and *The Cyphernomicon* treats crypto anarchy as close to market anarchism in cyberspace. Still, the mechanism is broader than one ideology. Dissidents, journalists, criminals, businesses, minorities, and ordinary users can all benefit from systems that reduce disclosure. The concept is therefore best read as a cypherpunk prediction and strategy, not as a complete political philosophy.

## Limits

The confidence level is medium because the article describes May's thesis accurately but the broader social forecast is interpretive. Strong cryptography did become ordinary infrastructure in PGP, TLS, Tor, cryptocurrencies, secure messaging, and authentication. States also adapted through endpoint compromise, metadata collection, financial chokepoints, exchange regulation, and legal pressure on service providers. Crypto anarchy is therefore not a finished condition. It is a recurring pressure wherever cryptographic control and political control collide.

## See Also

- [[timothy-c-may|Timothy C. May]] - author of the 1988 manifesto and 1994 *Cyphernomicon*
- [[public-key-cryptography|Public-Key Cryptography]] - foundational primitive behind digital signatures and private communication
- [[proof-of-work|Proof of Work]] - cost-function lineage that later made decentralized digital money practical
- [[smart-contracts|Smart Contracts]] - protocol-embedded contract performance in Szabo's broader cypherpunk sense
- [[praxeology-of-privacy|Praxeology of Privacy]] - privacy-as-selective-disclosure framework adjacent to crypto-anarchic practice
- [[state-power-and-intervention|State Power and Intervention]] - intervention framework that crypto anarchy seeks to make harder to enforce
- [[nonaggression-and-property-rights|Nonaggression and Property Rights]] - normative property framework relevant to voluntary cryptographic exchange
- [[libertarianism|Libertarianism]] - broader political tradition in which May's argument sits
- [[privacy-and-cryptography|Privacy and Cryptography]] - topic map for cryptographic implementation and privacy theory
- [[cypherpunk|Cypherpunk]] - topic map for the cypherpunk thread that this article participates in

- [[pgp-and-the-crypto-wars|PGP and the Crypto Wars]] - Zimmermann-centered implementation and policy fight over strong encryption
- [[phil-zimmermann|Phil Zimmermann]] - PGP creator whose work made crypto-anarchic privacy tools practical for ordinary users
- [[are-bitcoins-ownable|Are Bitcoins Ownable?]] - legal-theory paper testing crypto-anarchic transaction security against property law
- [[tor-the-second-generation-onion-router|Tor: The Second-Generation Onion Router]] - The 2004 Tor design paper: low-latency onion routing with telescoping circuits, directory servers, exit policies, congestion control, and hidden services.
- [[bitcoin-whitepaper|Bitcoin Whitepaper]] - Satoshi's 2008 paper: peer-to-peer electronic cash combining digital signatures and proof of work
- [[satoshi-nakamoto|Satoshi Nakamoto]] - pseudonymous author of the 2008 Bitcoin whitepaper and first Bitcoin software release
- [[cypherpunks-mailing-list|The Cypherpunks Mailing List]] - the 1992-2009 Bay Area-founded forum where the cypherpunk program was argued out in public
- [[parallel-economy|The Parallel Economy]] - Hillebrand's strategic synthesis: an integrated stack of privacy-preserving tools
- [[digital-cash-history|Lessons from Digital-Cash History]] - why pre-Bitcoin alternative monies failed and what Bitcoin's design escaped
- [[nostr|Nostr]] - the decentralized identity and social protocol built on relays and signed events
- [[agorism-and-counter-economics|Agorism and Counter-Economics]] - the agorist counter-economy strategy this operationalizes
- [[the-sovereign-individual|The Sovereign Individual]] - reaches the same cryptographic-escape forecast from an investor-and-historian's direction rather than the cryptographer's
- [[the-cybereconomy|The Cybereconomy]] - Davidson and Rees-Mogg's untaxable digital economy, the macro counterpart to May's crypto-anarchic zones
- [[a-lodging-of-wayfaring-men|A Lodging of Wayfaring Men]] - Rosenberg's novel dramatizing crypto anarchy as a lived scenario; the Crypto Anarchist's Bible
- [[paul-rosenberg|Paul Rosenberg]] - author of that crypto-anarchist novel
- [[moxie-marlinspike|Moxie Marlinspike]] - Cryptographer behind Signal; co-author with Trevor Perrin of the X3DH and Double Ratchet specs that define modern end-to-end encrypted messaging.
- [[trevor-perrin|Trevor Perrin]] - Cryptographer, co-author with Moxie Marlinspike of Signal's X3DH and Double Ratchet specs — the key-agreement and ratcheting core of modern end-to-end encrypted messaging.
- [[bitcoin|Bitcoin]] - Peer-to-peer electronic cash secured by proof-of-work, with a fixed 21-million-coin supply that makes it the first verifiably scarce digital good.
- [[b-money|b-money]] - Wei Dai's 1998 proposal for pseudonymous digital money with proof-of-work issuance, signed broadcast transfers, and bonded contracts
- [[offense-defense-balance-of-technology|The Offense–Defense Balance of Technology]] - Every technology tilts power toward attack or defense by changing the cost of predation versus protection — and state formation and dissolution track the shifts. Gunpowder built the state
- [[censorship-resistance|Censorship Resistance]] - The property of a system that no gatekeeper can block — a payment no bank can freeze, a message no platform can delete
- [[seasteading-and-network-states|Seasteading and Network States]] - Two proposals for building new polities that compete with the nation-state: floating ocean settlements (seasteading) and internet communities that crowdfund territory and seek recognition (network states).
- [[meditations-on-cypherpunk-nightmares|Meditations on Cypherpunk Nightmares]] - Goldstein's 2014 essay reads Tim May's crypto anarchy through the Stoics: anonymous information markets make leaks inevitable, so live as though your secrets are already public.
- [[farewell-to-westphalia|Farewell to Westphalia]] - Hope & Ludlow's 2025 book: the nation-state is a 380-year-old governance technology; blockchain communities — voluntary, exit-based, borderless — are the successor under construction.
- [[julian-assange|Julian Assange]] - Founder of WikiLeaks; founding-generation cypherpunk whose 2006 conspiracy essays theorized leaks as a secrecy tax on unjust regimes
- [[anonymous-remailers|Anonymous Remailers]] - The cypherpunks' first deployed infrastructure: mail servers chained so no single operator knows both sender and recipient — Chaum's 1981 mix design made real, and the ancestor of Tor.
- [[tor|Tor]] - The volunteer-run onion-routing overlay: the cypherpunk mix lineage reborn for real-time traffic, and the internet's principal anonymity and censorship-resistance infrastructure.
- [[eric-hughes|Eric Hughes]]
- [[john-perry-barlow|John Perry Barlow]]
- [[silk-road|Silk Road]]
- [[peer-to-peer|Peer-to-Peer and the BitTorrent Lineage]]
- [[martin-hellman|Martin Hellman]]
- [[free-software|Free Software]]
- [[cypherpunks-freedom-and-the-future-of-the-internet|Cypherpunks: Freedom and the Future of the Internet]] - the 2012 conversation among Assange, Appelbaum, Müller-Maguhn and Zimmermann

## Sources

- [The Crypto Anarchist Manifesto](https://www.activism.net/cypherpunk/crypto-anarchy.html) - 1988 statement of the thesis, state-conflict forecast, and barbed-wire metaphor
- [The Cyphernomicon: Full Text](https://nakamotoinstitute.org/library/cyphernomicon/) - especially Sections 6, 9, 12, and 16 on strong crypto, policy conflict, digital cash, and crypto anarchy
