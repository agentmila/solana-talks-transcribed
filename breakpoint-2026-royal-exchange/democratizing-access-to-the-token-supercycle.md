---
title: "Democratizing Access to the Token Supercycle"
source: "https://www.youtube.com/watch?v=934hrk_BPrw"
playlist: "https://www.youtube.com/playlist?list=PLFCQxitEInxA"
date: "2026-11-21"
transcribed: "2026-12-19"
model: "whisper.cpp large-v3"
language: "en"
words: 1407
duration_seconds: 531
tags: [transcript, breakpoint-2026-royal-exchange, solana, conference]
series: "Breakpoint 2026: Royal Exchange"
series_index: 33
---

# Democratizing Access to the Token Supercycle

**Evento:** Breakpoint 2026: Royal Exchange
**Data:** 2026-11-21
**Duracao:** 8 min
**Transcricao:** 1407 palavras
**Modelo:** whisper.cpp large-v3
**Playlist position:** 33/37

---

## Transcricao

Hi, I'm Felix, I lead the technical development team at KAUDAO, and I'm excited to talk to you today about how we brought our world-class intent-based trading system KAU protocol on Solana. Our goal is to level the playing field when it comes to accessing the token super cycle. Because we've heard it for the last two days, the token super cycle is here. It may have started a couple of years ago with meme coins on Solana, but by now
 it has gone way beyond that. Today we trade stable coins, borderless payments, forex trading, all happens on chain. We can trade prediction market outcome tokens in size also on chain, and even the evaluation of private companies, we can trade on perp DEXs way before the companies go public. And then once the companies are public, we can trade their stock through real world assets,
 more on chain, and on Solana in particular. However, actually benefiting from the super cycle still requires a lot of user sophistication. For what I mean by this, let's look at a simple example of a trade where a user wants to buy Nvidia stock with USDC. First, they need to acquire some native SOL token so that they can pay for transaction fees. A user might reasonably ask, why do I need this random token? In order to trade stock on Revolut, I don't need to own any Revolut stock, do I?
 So, the first thing you need to do is find out what the price difference is between the trade you're willing to accept between now and the trade you're willing to execute. The average user probably doesn't know what the impact of their choice is and the outcome, but if they choose a slippage tolerance that is too high, chances are that their trade will get front run and manipulated and they execute at a worse price.
 On the other hand, if they choose a slippage tolerance that is too tight, chances are that benign price movements will render the route inexecutable and they pay transaction fees without any observable outcome. And no matter what they choose, the route that was proposed to them at quoting time is likely stale and no longer optimal by the time the transaction ends on chain. So, to summarize, in order to benefit from the token super cycle, a trader has to be very sophisticated.
 Ethereum used to have the same issue a couple of years ago, until Calswap came along and pioneered a new type of trading system, which is now very much known as intent-based trading. To see the difference between an intent-based trading system and the transaction-based trading system, let's look at the same trade. Instead of signing a concrete transaction, on Calswap, a user only signs a limit order, an off-chain message, if you will, where they commit to a price and a token pair,
 not to a concrete route. Then, every few seconds, or every block on Ethereum, a competitive auction is run, where the right to execute the trade is awarded to the bidder that offers the user the best price. This ensures that A, the trade is maximally competed for, and B, any trade surplus that might accrue is funneled back directly to the user, instead of being intermediated or captured by external rent-seeking MEV actors.
 The highest bidding solver then takes care of settling the order on-chain and abstracts away any complexities like gas fees, revert risk, private mempools, you name it. And for the user, they only pay transaction fees if the trade executes, and they pay it in the token they anyways wanted to sell. This trading model has proven superior on Ethereum and has dominated, has started to dominate the DEX space over there, at least for small and retail traders.
 The other innovation that Kauso pioneered is to settle orders in batches rather than executing them in isolated transactions. Because taken by itself, an order can only be settled against some form of on-chain liquidity, may it be an RFQ, a prop AMM, or an AMM, and those usually take a hefty fee. The cheapest Nvidia AMM on Solana, for instance, charges a 10 basis point fee.
 When batched together and auctioned off as a bundle, users that want to trade the opposite side of a token can be matched at the mid-price at zero spread and zero price impact. That's a 20 basis point price improvement over trading both of these users against an AMM, at least on the shared amount. This effect, this phenomenon, is called a "coincidence of wants" or "short cow," which is where our protocol takes its name from.
 The first is that it allows you to hold an item that the other desires, which allows for this direct exchange, and structurally better prices than any other trading venue can give you on any blockchain today. Now, you might say that this situation where two people want to trade exactly the opposite asset is too rare to matter in practice. But in a highly fragmented market, with many RWA and stablecoin issuers, we can even find efficiency gains when people are not trading the exact opposite asset.
 The traders are not on the same token pair, but they have different stables that they want to trade against the real world asset. Yet, because there is very cheap on-chain liquidity to swap UCC against UCT, the cheapest AMM is only a tenth of the fee that the Nvidia token charges, a solver can still create value from batching these two trades together by executing what we would call a "ring trade." First, we swap the first trader's UCC against UCT.
 Then, we lock the Nvidia from the second trader, which means that we can still execute the core leg of the trade, the real world asset against the stablecoin, at mid-price with zero spread and zero price impact. CalSOA pioneered batch auctions and is dominating intent-based trading systems on Ethereum. And today, we are proud to announce that we have come to Solana. In fact, we launched yesterday.
 You can give us a try by scanning the QR code, or you can find us at swap.cow.fi. We'd love to hear your feedback on what you think about the user experience. But why should you care? Well, first, CalSOA is the only venue where soulless trading is on by default on every order, meaning that we never require you to own or sell your precious soul. Order placement is free and bundled by the protocol together with execution, so that you only pay a fee when your trade executes.
 And you pay it in the token you anyways want to sell. Second, real just-in-time routing. As we said, by the time your transaction lands, the route you saw at quote time is likely stale and no longer optimal. That's particularly true if you take security seriously and carefully review your transaction before signing it, let alone if you're using a multi-signature wallet where you have to get multiple signers online. Some venues advertise just-in-time routing, where they include a couple of route candidates
 that they evaluate inside your transaction when it lands. But this kind of just-in-time routing limits the search space significantly, because you can only have so many different candidates that you evaluate in a single transaction. CalSOA doesn't have that limitation, because users don't commit to a route, only a limit price. Solvers are completely free to optimize whatever route they want to make sure execution is optimal at the slot your transaction lands. Speaking of best execution.
 By having access to all top-class routers, Jupyter, Wintermute, Bitget, you name it, we ensure that your order gets maximally competed for. And the winning solver is then held accountable for its bid, but also takes care of the execution complexity for you. So you don't need to know anything about JITO bundles, about Astralane, lending services. You can sit back and let those specialized entities take care of the complexity for you. To summarize, we think CalSOA upon Solana is a match.
 It is a battle-tested, intent-based trading system that we redesigned from the ground up to cater to Solana-specific technology in need. We think that this will democratize access to the token super cycle and bring us closer in our mission of making DeFi safe and seamless for all. Thank you very much.
