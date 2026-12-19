---
title: "Breakpoint 2026: Product Keynote: Backpack"
source: "https://www.youtube.com/watch?v=zHA5e-2alfE"
playlist: "https://www.youtube.com/playlist?list=PLTElwmMbQRJg"
date: "2026-11-17"
transcribed: "2026-12-19"
model: "whisper.cpp large-v3"
language: "en"
words: 1451
duration_seconds: 514
tags: [transcript, breakpoint-2026, solana, conference]
series: "Breakpoint 2026"
series_index: 56
---

# Breakpoint 2026: Product Keynote: Backpack

**Evento:** Breakpoint 2026
**Data:** 2026-11-17
**Duracao:** 8 min
**Transcricao:** 1451 palavras
**Modelo:** whisper.cpp large-v3
**Playlist position:** 56/57

---

## Transcricao

Okay, so three years ago, stood on the stage and we introduced the beginnings of the Backpack Exchange. For three going on four years, we have been going all around the world. We've been from everywhere from Dubai, Tokyo, Cyprus, Latvia, Australia, the US, literally
 the entire world. And we're always trying to figure out how do we unify the world's liquidity. And our goal is always very simple. We wanted to build one American regulated exchange for the entire world. It's been hard. It's been super hard. I went from bronzed, skinny, Solana Beach, California lad to pale, chubby, Tokyo, 7-Eleven going lad.
 This is actually my diet, by the way. I'm not proud of it. But after all this time, after all this work, we are very happy to finally announce that for the first time ever, Backpack has achieved the first clearinghouse regulated by the CFTC from scratch from a crypto native exchange. So this is going to give us the ability. Thank you.
 So this is going to give us the ability to margin futures, things like fully collateralized futures, options on futures, swaps, think perps, prediction markets, all onshore inside of the US. And if you're in DeFi and maybe you don't understand why this is so important, it's really simple. If you want to do derivatives in the US, you need to go through a CFTC regulated clearinghouse. And so not only is Backpack going to be coming to the US for the first time,
 but our goal is to bring the entire Solana ecosystem into the US over the next year. So it's going to be a lot of work. We have tons of wood to chop ahead of us, but we couldn't be more excited about it. So let's sit on the exchange side and derivatives. Let's talk about Backpack security. So stocks on Solana. I mean, we've seen tons of great presentations even before me today. You saw Saeed and Sunrise team talk. You know, stocks on Solana is the most important thing happening on the network today.
 And so backpack security is pretty unique and pretty spectacular. So for those that don't know, what we did was we took the US stock exchange, we took an introducing broker, we put it on top of our crypto exchange and allowed the ability to withdraw tokens representing the stock. And the elegance of this is that it's literally just a normal withdrawal in the exact same way that you would withdraw USDC to your wallet on Solana. You can buy stock in the brokerage and withdraw it directly to your wallet.
 And the flip side works as well. So not only can you withdraw, but you could also deposit. And again, it's literally a vanilla crypto deposit. You have an address, you have a token on Solana, you deposit it into the brokerage and it all kind of just works. So in short, we have one-to-one redeemable tokens for stocks on Solana today. Backpack securities was really the first, really the first of its kind to ever give you on the one hand, a bonafide security entitlement sitting in a traditional
 brokerage, but then also to be able to withdraw it and have it move freely to and from DeFi in the true stablecoin form factor. So everything that you would get with a normal stock from user experience perspective, you get strictly more functionality than you would otherwise by having it in a normal brokerage. And so what we've seen people build on top of this platform is nothing short of incredible. You have folks like the Sunrise team that are absolutely going crazy like mad lads going into the
 brokerage, buying stocks, putting it on the Solana and making markets like crazy. But the thing about this platform is that literally anybody can do this. Anybody can deposit and withdraw stocks from the brokerage. And this is very different than if you look at other tokenized stocks. Maybe the best example of this is Robinhood and Robinhood Chain, right? They have an authorized white listed set of market participants that can mint and redeem kind of like a private ETF.
 To compare that to what's going on on Backpack, you basically have an entire swarm of startups that are all just mogging their products on the timeline. You have the market makers, you have the aggregators, you have the DEXs, you have the apps themselves. And all of this is showing up the numbers in pretty incredible ways. So perhaps the most important metric is simply the cost to execute a trade. So this is some data from Blockworks. If you actually look at the numbers, Backpack securities on Solana can give you 40 times better execution than stocks on Robinhood Chain.
 The volume numbers have been absolutely growing day by day, brick by brick, up and to the right ever since the SpaceX IPO, especially given how much Sunrise has been listing on the market. These numbers are like pretty jaw dropping. But the most surprising stat is probably this, which is to say that on any given day, Solana can actually do more volume on select symbols than NYSE and NASDAQ, right? So this was literally just a random, like when I was making this deck, I literally just took a screenshot of the Blockworks site.
 Whatever they were showing, 486% more volume on PTN on Solana than on the traditional venues. So this is getting very real, very fast. All of this is only being done with 94 stocks on Solana today. So quite small, all things considered. And the next big jump that we're going to make is to go from 94 stocks to 10,000 stocks on Solana. And this is how we're going to do it. So we have our system today. Backpack securities, you can freely flow deposit and withdraw stocks to and from your traditional brokerage
 account. The next primitive we built is a Backpack Internal RFQ. So this is a new venue where market makers can show up and they can compete for quotes against the traditional brokerage. We only have one market maker running on this right now. It's an early testing, but even the early data looks spectacular. We have 25% of orders on the RFQ actually beating out the traditional brokerage. So you're getting better execution on Backpack right now than you would in a normal brokerage account.
 And it's really simple. We just compare the two and give the user the best price. The next piece of the puzzle is going to be Intents. So the problem Intents is solving is very simple. For any stock that doesn't have a native market on Solana today, so we're talking about the long tail of stocks, we need wallets to be able to plug into an Intents system and be able to route order flow through Solana into the underlying venues. All this is going to happen with both the Backpack RFQ and the Intents system
 because we don't have access for anybody to use. It's not a closed system. Anybody can plug into these things. And we're very happy to announce our first integration partners starting with Sunrise. These guys are the premier liquidity provider for stocks on Solana. If you're building stocks, if you have a UI, if you have a wallet, talk to the Sunrise guys. Saeed gave his presentation a couple slides before this. This will give you access through the Sunrise API to every stock with nothing but a swap on Solana. Next up, we have the premier aggregators on Solana. I'm sorry,
 I'm not in here. Jupyter is included, but we've got Dflow, Tiein, they're all integrating into this. And then last but not least, we have some of the early apps, trading apps on Solana, JTX, and FOMO. So all this is going to come together. We've got Solana, we've got Backpack Securities, we've got the liquidity providers, we've got the aggregators, we've got the apps, and all of this is going to create the new wave of apps on Solana. This is the era of the Neo brokerage. Solana is going to be the API for all finance.
 If the entire stock market's going to be on chain, if all you need is nothing but access to an internet connection and a cryptographic key pair, namely a wallet, then the entire world is going to get access to stocks. Every app, every wallet, every protocol, everybody, and it's all going to be happening on an internet capital market, and it's all happening on Solana. Thank you, and yeah, have a good Breakpoint.
 you
