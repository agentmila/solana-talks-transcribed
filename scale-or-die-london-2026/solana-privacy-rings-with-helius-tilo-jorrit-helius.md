---
title: "Solana Privacy Rings with Helius - Tilo & Jorrit, Helius"
source: "https://www.youtube.com/watch?v=or-RrtWl-6Y"
playlist: "https://www.youtube.com/playlist?list=PLYpCygmIVkfI"
date: "2026-11-20"
transcribed: "2026-12-19"
model: "whisper.cpp large-v3"
language: "en"
words: 1378
duration_seconds: 613
tags: [transcript, scale-or-die-london-2026, solana, conference]
series: "Scale or Die - London 2026"
series_index: 19
---

# Solana Privacy Rings with Helius - Tilo & Jorrit, Helius

**Evento:** Scale or Die - London 2026
**Data:** 2026-11-20
**Duracao:** 10 min
**Transcricao:** 1378 palavras
**Modelo:** whisper.cpp large-v3
**Playlist position:** 19/24

---

## Transcricao

Thank you, guys. Today, we'll give an overview of what we've built here at Helios over the past months with the privacy team. So I'm Thilo. I lead product for the privacy team. And this is Jorrit. He's head of privacy. And we'll sort of give a deep dive to what we've been doing, highlight the programmability and why it's private and how it scales. But before, let's set the context right.
 What are we talking about when we talk about rings? Now, rings are a programmable shielded pool with encrypted on-chain balances on Solana. And you can think of rings as we have a permissionless default ring, which is confidential. Only the user can decrypt their balances. And we have custom rings for compliance and businesses that need auditor visibility.
 And one of the things is that it's programmable. So we envision here building a privacy ecosystem with private swaps, yield, and staking, and so forth. And that's what we'll also get to in a minute. But first, let's define privacy right, because it's a spectrum, and everybody defines it differently for some reason. So let's just compare the different levels of privacy which we have. So by default, we have pseudonymity, where we can see the transaction hash on-chain.
 We have the sender and recipient public keys, which mint, and also which amount. Now, for confidentiality, we encrypt the mint and the amount on-chain. You can still see the sender and recipient's wallet addresses. And sort of the last level then is anonymity, where everything's encrypted except for that the transaction actually happened on-chain. And Jorrit is now going to tell you more about why it's private.
 Let's dive into like the core concepts of why it is private. So to start, we have our ZK proof that will verify our state transition without revealing the details of such. We use growth 16 proofs. The next concept is our state is encrypted on Solana and stored in Merkle trees. So we use UTXOs. These UTXOs are hashed. And these hashes are then leaves of this Merkle tree so that we can efficiently prove
 that our state exists in our ZK proofs. And lastly, to actually make sure that we can only spend every token we own once, we use nullifiers. And these nullifiers are then inserted into nullifier trees on-chain. For privacy to work at scale, it needs to be composable. And Solana programs, as you all know, are composed via CPIs.
 So you can CPI an SPL token program. Then it has a PDA. This PDA will own a token account. And to do transfer, you update like the balances of these token accounts that are owned by your PDAs. Composability with ZK programs will like works in a very similar way that you have your ZK program with your custom ZK proof. And this ZK program then like verify your custom logic proof.
 And this ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof. Composability with ZK program then like verify your custom logic proof.
 Composability with ZK program then like verify your custom logic proof.
