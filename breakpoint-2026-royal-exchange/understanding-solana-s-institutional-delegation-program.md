---
title: "Understanding Solana's Institutional Delegation Program"
source: "https://www.youtube.com/watch?v=mc3afj8uuVk"
playlist: "https://www.youtube.com/playlist?list=PLFCQxitEInxA"
date: "2026-11-21"
transcribed: "2026-12-19"
model: "whisper.cpp large-v3"
language: "en"
words: 1357
duration_seconds: 568
tags: [transcript, breakpoint-2026-royal-exchange, solana, conference]
series: "Breakpoint 2026: Royal Exchange"
series_index: 19
---

# Understanding Solana's Institutional Delegation Program

**Evento:** Breakpoint 2026: Royal Exchange
**Data:** 2026-11-21
**Duracao:** 9 min
**Transcricao:** 1357 palavras
**Modelo:** whisper.cpp large-v3
**Playlist position:** 19/37

---

## Transcricao

I'm Jake Burden, Staking Operations Lead at the Solana Foundation. Earlier this year, we kicked off a project internally known as the Institutional Delegation Program. Complementary to our SFDP, the Institutional Delegation Program is a way for us to delegate stake to validators ran by institutions who are looking to grow the Solana network. In partnership with our progress for this, we've worked with
 many managed node providers. Two of them are here with us. We've got Harriet from TwinStake and Eva from Figment. Harriet, would you mind doing an intro on yourself? Yeah, sure. So Harriet, I lead the commercial division of TwinStake. We run validator services in a non-custodial capacity on behalf of institutions such as banks, asset managers, hedge funds across multiple protocols, including Solana. We've been working very closely with Jake and the Solana team on that for the last year
 and we've been working very closely with Jake and the Solana team on that for the last year and we've been working very closely with Jake and the Solana team on that for the last year and we've been working very closely with Jake and the Solana team on that for the last year
 Europe, and of course, London. And looking forward to the conversation today. Amazing. Thank you so much for coming. I've got a few questions for you. So an institution can already earn soul by staking to one of your validators. What do they gain by running a validator of their own? Eva, do you want to start? Sure, of course. So I'd say that most customers come to us if they want to run a validator themselves, it's just for a pilot scheme, pilot program.
 So generally, they come to us and say, I'm going to test out on a pilot scheme with our own validator, and then I want to launch with Figment. So they use their own validator as a sandbox. Generally, they come to us for the expertise that we provide that they don't have around staking specifically. For example, we announced last week that we are partnering with Bank of New York to launch their staking product on their new custody,
 business. And they obviously have an extremely experienced and large team globally, but they come to Figment to provide their staking expertise to add on to their digital assets and their traditional finance expertise. So in short, it's mainly around pilots, production. That's where we see Figment step in. That makes sense. Harriet, how about yourself?
 Historically, and I'm seeing this shift happening right now in the type of financial market participants who are entering into the infrastructure layer. And so at TwinStake, historically, we were covering spot holders of crypto assets. So your hedge funds, your crypto VCs. We actually launched the first North American ETF on Solana. We supported that on the staking side. And we cover about 40% of the ETP and ETF market here in Europe, providing the staking back end.
 And now we're seeing this shift to more traditional institutions such as banks, asset managers who are issuing products at the asset layer above the protocol. And so what's interesting about this program, it's an opportunity for those particular participants to get more involved in the infrastructure and custody layer. And so they're coming to us because of our expertise, our operational framework,
 that we've established. We've got a long history of building institutional-only staking services. And so for them, it's a way of participating in the actual infrastructure itself, which isn't something that's possible in traditional market structure. You would rely on third parties clearing custodians and exchanges for execution. But in permissionless architecture, it's a really beautiful opportunity for them to have a direct say in what happens at the protocol level. And we're seeing more institutions be interested in the governance because ultimately,
 if you're issuing products at the asset level, you want to back that up with the credibility and security at the protocol level. Yeah, I love that. I love institutions participating in the Solana governance proposals. So when a validator comes to work with you, or when an institution comes to work with you and run a validator, what stays with you and what sits with them? Where is there the barrier between what you're doing and what they're doing? Yeah. So as I mentioned in the start, we are non-customers.
 We are custodial. And so what that means effectively is the keys that are the keys to sign the assets stay with the custodial partner that an institution works with. And all institutions will have a custodian because they want that separation of church and state. And so we integrate with those custodial partners to enable institutions to delegate the assets to our validators. Or in this case of the program, run a white-labeled validator where they can delegate the assets. And so what stays with us is really everything that is operationally complex for an institution.
 All the security, maintenance, software upgrades, everything that happens at the consensus layer, we're running that on their behalf. And then they obviously receive the rewards. So it really is a very clean setup for an institution looking to engage in the infrastructure layer on Solana. Yeah. Eva, how about you? When an institution is running a validator with you, what's with you and what's with them? Yeah. So we are also non-custodial. So again, we would never take custody of clients' assets, of clients' Solana.
 So it's a very clean setup. So we are also non-custodial. So we are also non-custodial. So we are also non-custodial.
 So we are also non-custodial. So we are also non-custodial. So we are also non-custodial.
 What do they have to start doing right now to be live by spring? Let's have Eva go first. Yeah, sure. So great question. And I would say we can narrow this down into three categories. First of all, the where they will stake from. Staking happens at the point of custody, as Harriet already mentioned. So you have to stake from your custodial setup or where the assets are held. Understand where that will be. Will it be self-custody? Will it be with a partner? Will it be with a custody tech provider?
 Will it be with a provider? Will it be with a pure custodian? That's the place to start. Then secondly, security, security, security. They want to look at the security credentials of their staking partner. So that means what certifications they have. Do they have a CISO? What's their track record? Have they ever had a slashing event on any network? How can they show that their rewards are best in class and risk adjusted?
 And then finally, they should do their diligence. They should do a detailed RFP, looking at who they're going to partner with to make sure that it meets their needs, whether that's regulatory, compliance, security, or just generally getting a product to market. And they should make sure they walk away with a clear roadmap of how they will implement that plan with their customer. Sounds great. And Harriet?
 In terms of setting up the validators and getting commercial terms in place, that's a pretty quick process. It takes a matter of weeks. The thing that typically takes the longest time is operational readiness internally. So I would always say to someone looking to get ready by spring, it's kicking off that process early. Eva mentioned the due diligence process. We fill out many detailed RFPs at TwinStake. We know how that process runs. And typically, we would be getting on a call as early as possible with your compliance, legal, operations,
 teams, just so that they can understand the risks and get comfortable as quickly as possible. Because typically, I find for institutions, getting things operationally ready internally can take a lot longer than it is with working with a TwinStake as your provider. Well, thank you, Harriet and Eva, for answering my questions. That's all the time that we have. So thank you for everyone coming to listen. Really appreciate it.
