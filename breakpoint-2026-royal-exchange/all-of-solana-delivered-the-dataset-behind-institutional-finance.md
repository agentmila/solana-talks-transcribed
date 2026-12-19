---
title: "All of Solana, Delivered: The Dataset Behind Institutional Finance"
source: "https://www.youtube.com/watch?v=JPs9ui7VPh4"
playlist: "https://www.youtube.com/playlist?list=PLFCQxitEInxA"
date: "2026-11-21"
transcribed: "2026-12-19"
model: "whisper.cpp large-v3"
language: "en"
words: 960
duration_seconds: 588
tags: [transcript, breakpoint-2026-royal-exchange, solana, conference]
series: "Breakpoint 2026: Royal Exchange"
series_index: 30
---

# All of Solana, Delivered: The Dataset Behind Institutional Finance

**Evento:** Breakpoint 2026: Royal Exchange
**Data:** 2026-11-21
**Duracao:** 9 min
**Transcricao:** 960 palavras
**Modelo:** whisper.cpp large-v3
**Playlist position:** 30/37

---

## Transcricao

Good afternoon, everyone. Let's look at the right side of the slides. Each square is one block. Solana wrote this block right after the slides opened. My name is Jay. I'm from Noted. Noted runs Solana infrastructure, validators, RPC nodes, data APIs. And we are the first RPC provider
 from Asia Pacific on the Solana developer platform. And we are SOC 2 type 2 compliant. Today, I will show you one thing, how to have all of Solana data ready to use and deliver to your own storage. And maybe why you may need it. So let's look at the numbers.
 This is on November 12th. So it's five days ago. Today, Solana writes one block about 200 milliseconds. So on November 12th, we observed almost 17,000 blocks in an hour. And one day, it's 400,000 blocks.
 And this is about 1.2 billion rows of data. And the whole history, it's about 3 trillion rows of data, which size is about 4 petabytes before compression. So this is huge public record of financial activities. And it grows every second.
 So why is it important for you? Why does it matter? At two days at Breakpoint, we have talked about tokenized securities, RWA, stablecoins, and even commodities. And every tokenized asset leaves its trail in this record. So who holds it? Where did it come from?
 Where did it move? How much exists? And who controls it? So your risk team will ask these kind of questions. Also, compliance team will ask these kind of questions. And reporting team will also ask. And they will probably want to have the answer inside their own system. Maybe you can think of--
 we already have data APIs out there for Solana. I believe APIs are great for building applications. There are wallets, DeFi apps, and other apps that run pretty well around APIs. They are made for great. They are made for that.
 But there are other use cases that those APIs cannot cover. So for example, if you think of your finance team have to report your tax accounting, or there is other examples like data team will need certain types of data for their own purpose. And research team will need, for example,
 for another purpose. So there are going to be many different needs for the data in different ways. So you need to have the full set of data on hand. So maybe you think, why don't we build on our own? Actually, taking care of Solana data takes a lot of--
 effort, time, and resources. For example, you have to have node to run. You have to collect the data from the block. You have to index also post-process to make sure the data is correct. And it is really hard for one institution to have all that kind of function in-house.
 So you can think it is almost impossible. I would say it can be pretty similar to Tuna. So Tuna is hard to catch. It is harder to cut. If you want to catch a Tuna, you need to have a boat. You need to have a crew. You go out every day. And even catching is not a difficult way.
 The most hardest one is cutting the Tuna because it takes a lot of time-- I mean, several years to learn how to cut Tuna, whole Tuna, properly. So I think Solana data is the same. So most of restaurants do not start with the whole Tuna.
 They normally receive the fish that is cut clean and ready for their cook. So if you think of the Tuna, the whole bodies can be split into the different parts. And it has different names. With the Solana data, those parts are the blocks, the tables.
 So they can be blocks, transactions, token transfers, instructions, and authority changes, and all ready for any kitchen. So with this data, the restaurant should cook, not focusing on catching and cutting.
 It is their core value. The cook is their core value. And the data itself is the same for internal teams. So this is what we do for Solana. I want to introduce our product, DataShare. It has two parts. One is data delivery.
 So we collect the data, new blocks, and refine to the clean tables and check whether there is no duplicates or there are no missing. And we deliver it to your own cloud storage and your environment and your title. So what if-- I think the second part is my favorite.
 And what if you could have all of it from block zero to today? It will take a day or two, maybe, not a month. And after that, the daily delivery will keep this data complete. So what can you cook exactly with that? These are some of the examples that are actually being used at Korea's largest
 crypto exchanges in Korea-- crypto exchanges. And it is built with DataShare data. So it is an illustrative example that whether you can see the activity-- the asset is cheaper or expensive, or the activity is going up or down, or who really holds the asset itself.
 So this is the data that we use. And Solana kept writing the blocks. And it already wrote more than 5,200 blocks. So if you want to know more about DataShare, please scan the QR code. It will take you to our website. And you can simply download and test the sample data from our console. You can take a look at the Solana RWA dashboard.
 We have curated data sets that you are interested in. So remember just one thing-- all of Solana data from block zero ready to use and delivered to your own storage. Thank you.
