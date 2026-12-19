---
title: "Follow the Money: Payment Flows as Collateral"
source: "https://www.youtube.com/watch?v=yksDQNq2cEw"
playlist: "https://www.youtube.com/playlist?list=PLFCQxitEInxA"
date: "2026-11-21"
transcribed: "2026-12-19"
model: "whisper.cpp large-v3"
language: "en"
words: 1091
duration_seconds: 409
tags: [transcript, breakpoint-2026-royal-exchange, solana, conference]
series: "Breakpoint 2026: Royal Exchange"
series_index: 15
---

# Follow the Money: Payment Flows as Collateral

**Evento:** Breakpoint 2026: Royal Exchange
**Data:** 2026-11-21
**Duracao:** 6 min
**Transcricao:** 1091 palavras
**Modelo:** whisper.cpp large-v3
**Playlist position:** 15/37

---

## Transcricao

Good afternoon, everybody. My name is Mohamed Ahmad. I am the co-founder of Credit Coupe. Before I get into Credit Coupe, I wanted to just give a brief sort of background on how I got into the space. I started in 2018 at a company called Credmark. I was working on risk models for the DeFi ecosystem, specifically risk models to help enable under-collateralized or, you know,
 less than over-collateralized lending. And while doing that, I found mostly bad ideas, but one great idea that I ended up encountering was when I met my current co-founder, Chris Walker, and he had this idea of using cash flows as collateral, future cash flows to support financing, which to me was the first idea I had heard for under-collateralized
 lending. And it made a lot of sense. And so in 2023, we decided to start Credit Coupe, and we had a mission to finance on-chain receivables and using cash flows and payments as collateral. So we spent some time trying to figure out what the best first use case or first sort of on-chain protocol or company that we could do this with would be. And that's when we met Rain, which I'm sure many of you know is one of the biggest card issuers now in the crypto space.
 And they had a need for pre-funding their cards and the spend on those cards for the next month of spend. And it took me a while to understand why like a pre-funded card needed credit. I think that took a lot of people a while to understand. And one thing that I learned is that even though we have stable coins, which are instant payments, which is kind of like the promise that they initially made,
 people still like the ability to say, yeah, that charge, I don't want that charge or a charge back or a refund. And once I understood that concept, the idea of credit really started to click. Even if you have instant settlement, the ability to, you know, pull it back in one or two days or three days made a lot of sense. But in order to facilitate that, Rain or whoever the card issuer were still needs to pre-fund. There still needs to be capital somewhere that allows Visa to settle or whoever the card issuer were
 the card network to settle with their customers or their merchants are. So we decided that the best place to start with on-chain credit was issuing credit against these charges, these authorized spends that Visa has given to their customers and giving the card issuer a float so they can run their business. You know, to this point, we've done about 3 billion in volume with a number of partners. And what we've seen is that
 as these customers grow in volume, you know, when they first start out, the float they need is small enough to where you could fund it with balance sheet or with your own capital. But as you grow, that becomes, you know, too expensive. And the need for credit becomes extremely urgent. And we've seen that with customers like Rain and other partners that as they've grown, this need just continues to grow as well. And it becomes a pretty, you know, a pretty impressive,
 business model moving forward. The cool thing, though, about, you know, doing this on-chain versus the traditional world is in the traditional world, you're still sort of relying on a promise at the end of the day. Most of us have credit cards when we spend the bank that we use because it's a line of credit and they sort of fund the other side of it. And they're just kind of relying on us to pay it back. And most of us do. But blockchain gives us
 the ability to remove that trust, if not entirely, allows us to get rid of it almost most of the way. And with smart contracts and having balances on-chain, you can actually enforce where capital goes and enforce when it gets pulled out. And that component really is what we like to dig in on at Credit Coup. So not only do we have, you know, pretty rigorous underwriting metrics and philosophies, our smart contract expertise
 allows us to actually secure these cash flows such that there's, you know, pretty high certainty that a repayment will flow back to a facility to repay interest, top-up principal, et cetera, et cetera. And that control is sort of the bedrock of our system. As you can see, you know, a cardholder spends. We've secured it with our infrastructure. Their spend, at whatever point it gets liquidated, flows back to our infrastructure. We pay down interest.
 And then that capital can flow back to the card issuer so they can continue to run their business. And this happens in a fully automated cycle. Most borrowers that we work with don't really ever think about Credit Coup, which is a great thing for us. And they can run their business, you know, knowing that that component of their business is taken care of and they don't have to really worry about it. And as we see increases in their cardholders' balances, increases in volume, we have systems in place to actually
 programmatically increase those credit limits. So you don't have to worry about scrambling on a weekend or figuring out how to, you know, fund your massive increase of customer acquisitions last minute. It's kind of happening as you go. And as I said, we've done this, you know, pretty well for the last three years. You know, in the last, I would say, year alone, we've probably done as much business as we've done in the first two because, you know, as, you know, MC said, we've seen
 a massive uptick in stablecoin adoption, in crypto card issuance, and the number of assets moving on chain is only increasing. So we think that this business model and this way of issuing credit is only going to become more relevant and more potent as we move forward. And as of like, I think an hour ago, we announced that we're going to be building this natively on Solana. So we're excited to work with
 you. Yeah, thanks. We're excited to, you know, leverage the very robust Solana ecosystem and all the great partners that are on this chain to continue issuing credit on chain. And yeah, keep the promise, keep it in code.
