---
title: "Self-Hosting"
volatility: warm
category: concept
type: concept
created: 2026-11-23
updated: 2026-11-23
verified: 2026-11-23
tags: [self-hosting, decentralization, infrastructure, cloud-computing, cypherpunk, julian-assange, andy-mueller-maguhn, jeremie-zimmermann, free-software, bitcoin, censorship-resistance]
aliases: [self-hosting, self hosting, own infrastructure, running your own server, running your own infrastructure, decentralized infrastructure]
confidence: medium
short: "Running your own servers and services instead of renting them from a platform: the cypherpunk case that who operates the infrastructure decides who controls it, and Assange's objection that centralized services win on cost."
summary: "Self-hosting is running the services one depends on (mail, publishing, payments, storage) on infrastructure one controls, instead of using a centralized platform. The 2012 book Cypherpunks holds the clearest debate on it in this wiki's sources: Andy Müller-Maguhn and Jérémie Zimmermann argue that decentralized architecture must be 'put in the hands of the people', while Julian Assange answers that centralized services are cheaper and easier and so 'will dominate'. The disagreement is about economics, not principle. Satoshi Nakamoto conceded a version of the same point for Bitcoin in 2008, expecting node operation to pass to specialists."
---

# Self-Hosting

> Self-hosting means running the services a person or group depends on, on machines and software they control, instead of using a centralized platform. For the cypherpunks it follows from a claim about architecture: whoever operates the infrastructure can be made to censor, surveil or cut off its users, so control over one's own communications requires operating one's own infrastructure. The claim's weak point is economic, and the cypherpunks have argued about it among themselves: centralized services are cheaper and easier, and most people choose them.

## Architecture Is Politics

The fullest discussion in this wiki's sources is the 2012 conversation published as [[cypherpunks-freedom-and-the-future-of-the-internet|Cypherpunks: Freedom and the Future of the Internet]]. Andy Müller-Maguhn, a long-time member of Germany's Chaos Computer Club, lists decentralization among the things the public has to hold for itself: "the architectural dimension of decentralized systems is a core thing that also needs to be put in the hands of the people, because now we have this centralized cloud computing." [[julian-assange|Julian Assange]] states what centralization means in practice:

> We have Facebook completely centralized. Twitter completely centralized. Google completely centralized. All in the United States; all controllable by whoever controls coercive force.
>
> — [[julian-assange|Julian Assange]], [[cypherpunks-freedom-and-the-future-of-the-internet|Cypherpunks: Freedom and the Future of the Internet]]

His example is his own: after WikiLeaks published the diplomatic cables, "Amazon dropped our site from its servers." Müller-Maguhn adds that cloud computing moves data "into US jurisdictions, just like the payment companies", so that a choice made for cost becomes a choice of ruler. A hosted service is a [[trusted-third-parties-as-security-holes|trusted third party]] in [[nick-szabo|Nick Szabo]]'s sense, and its location is a fact about [[jurisdictional-competition|jurisdiction]].

His conclusion is the self-hosting position in one sentence:

> And we need to know what our role is here — our role is to keep decentralized, have our own infrastructure, not rely on cloud computing and other bullshit, but have our own thing.
>
> — Andy Müller-Maguhn, in [[cypherpunks-freedom-and-the-future-of-the-internet|Cypherpunks: Freedom and the Future of the Internet]]

Jérémie Zimmermann, of the French advocacy group La Quadrature du Net, gives the list of means: "decentralized services, everybody hosting their own data, encrypted data, everybody trusting providers close to them that help them with encrypted data services, and so on." He ties it to [[free-software|free software]], which he calls one of the bases of a free online society, "in order to have the potential to always control the machine and not let the machine control you." His version does not require everyone to run everything. It allows for a provider, so long as the provider is close, chosen, and unable to read what it stores.

## Assange's Objection: The Centralized Version Wins

Assange agrees about the danger and doubts the remedy. Centralization, he argues, is not imposed; it is cheaper. Servers cluster because "piling up servers in the one location is cheaper than spreading them out", and "In economic competition, the centralized version wins out." He then puts the objection in a conditional form:

> If it’s a fact that it’s easier to use Twitter than start your own Twitter; if it’s a fact that it’s easier to use Facebook than DIASPORA, or some alternative; if it’s a fact that cloud computing is cheaper, then these techniques and services will dominate.
>
> — [[julian-assange|Julian Assange]], [[cypherpunks-freedom-and-the-future-of-the-internet|Cypherpunks: Freedom and the Future of the Internet]]

From which he concludes that exhortation is useless: "It’s not a matter of saying that we should start our own local services, because these local services simply will not be competitive, and they will only ever be used by a small minority of people." What is needed is "something better than saying that we should have a poor-man’s version of Facebook and expect people to use it."

The objection is an empirical premise about cost and ease, and the conclusion holds only as long as the premise does. That makes self-hosting's prospects depend on tooling. Anything that lowers the skill and effort needed to run a service moves the balance, and nothing in Assange's argument says the balance is fixed.

## Deploying, Not Only Writing

The older cypherpunk texts already treated operation as part of the program. [[eric-hughes|Eric Hughes]] is remembered for "Cypherpunks write code", but the same manifesto says that privacy "must be part of a social contract" and that code is not enough by itself:

> People must come and together deploy these systems for the common good.
>
> — [[eric-hughes|Eric Hughes]], “A Cypherpunk's Manifesto”

The cypherpunks' own infrastructure fit the description. Their mailing list ran on a machine owned by [[john-gilmore|John Gilmore]], and the [[anonymous-remailers|anonymous remailers]] and later the [[tor|Tor]] network exist only because volunteers run the servers.

## Money as Infrastructure

Müller-Maguhn extends the argument from publishing to payment. So that projects such as WikiLeaks can be supported "without relying on a central infrastructure which all goes through one jurisdiction", he says, "we need our own money". He gives the general form:

> So the architecture of the technology is becoming a key issue because it affects all the other areas, and that’s what we need to actually rethink, meaning that if we want a decentralized economic way of handling our payments, we need to take the infrastructure in our hands.
>
> — Andy Müller-Maguhn, in [[cypherpunks-freedom-and-the-future-of-the-internet|Cypherpunks: Freedom and the Future of the Internet]]

[[bitcoin|Bitcoin]] is that infrastructure, and it shows the same tension Assange describes. Answering a scaling objection in November 2008, [[satoshi-nakamoto|Satoshi Nakamoto]] expected most users to stop running nodes as the network grew: "At first, most users would run network nodes, but as the network grows beyond a certain point, it would be left more and more to specialists with server farms of specialized hardware." Verification by ordinary users would rest on a lighter method the whitepaper describes. The designer of the most successful self-run monetary network assumed, as Assange did, that operation tends to concentrate. [[self-custody|Self-custody]] of keys and the running of one's own node are the two places where a user can decline that concentration.

## Limits

- **Most people will not do it.** This is Assange's point. A practice confined to "a small minority" protects that minority and leaves the platforms in control of everyone else.
- **A self-hosted server still stands somewhere.** In his introduction to the same book Assange notes that the internet's foundations are cables, satellites and "computer servers housed in buildings in cities from New York to Nairobi", and that the state learned "to leverage its control of physical space". Hosting one's own service changes who the operator is. It does not remove the machine from a territory, and a machine rented from a hosting company is still that company's machine (see [[rothbard-on-renting-and-owning|Rothbard on renting and owning]]).
- **Skill is a barrier and a risk.** A badly run server is less secure than a well run platform. Zimmermann himself grants that "the power of the state and the power of some companies may always exceed the power of the geeks we are".
- **Decentralization is not a guarantee.** Müller-Maguhn calls the early faith that the net simply routes around censorship "a kind of wishful thinking". Satoshi's 2008 comparison is more careful: governments are good at shutting down centrally controlled networks, "but pure P2P networks like Gnutella and Tor seem to be holding their own."

## See Also

- [[cypherpunks-freedom-and-the-future-of-the-internet|Cypherpunks: Freedom and the Future of the Internet]] - the 2012 discussion in which the debate takes place
- [[peer-to-peer|Peer-to-Peer]] - networks with no central operator to enjoin
- [[trusted-third-parties-as-security-holes|Trusted Third Parties as Security Holes]] - why a hosting platform is a point of control
- [[censorship-resistance|Censorship Resistance]] - the property self-hosting is meant to secure
- [[self-custody|Self-Custody]] - the same principle applied to keys and money
- [[free-software|Free Software]] - software the operator can inspect and change
- [[nostr|Nostr]] - a protocol built so that anyone can run a relay
- [[tor|Tor]] - an anonymity network that exists because volunteers run its relays
- [[flag-theory|Flag Theory]] - a server's hosting country treated as a flag
- [[rothbard-on-renting-and-owning|Rothbard on Renting and Owning]] - what a tenant does and does not own
- [[cypherpunk|Cypherpunk]] - topic map for the movement this debate belongs to
- [[satoshi-nakamoto|Satoshi Nakamoto]]
- [[the-sovereign-individual|The Sovereign Individual]]

## Sources

- [Cypherpunks: Freedom and the Future of the Internet (Full Text Aggregate)](https://archive.org/details/CypherpunksFreedomAndTheFutureOfTheInternet_201708) - the exchange between Assange, Müller-Maguhn and Zimmermann on cloud computing and local services; the introduction on the internet's physical foundations
- [A Cypherpunk's Manifesto](https://www.activism.net/cypherpunk/manifesto.html) - Hughes on deploying systems as a social contract
- [Satoshi Nakamoto on the Cryptography Mailing List, November 2008](https://www.metzdowd.com/pipermail/cryptography/2008-November/thread.html) - node operation passing to specialists; centrally controlled versus pure P2P networks
- [The Cyphernomicon (Full Text)](https://nakamotoinstitute.org/library/cyphernomicon/) - the cypherpunks list hosted on John Gilmore's machine
