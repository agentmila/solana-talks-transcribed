---
title: "Solana AI Announcement - Vibhu Norby (Solana Foundation)"
source: "https://www.youtube.com/watch?v=Mf_top0Hvj8"
playlist: "https://www.youtube.com/playlist?list=PLc1gSvH-QkFs"
date: "2026-11-23"
transcribed: "2026-12-19"
model: "whisper.cpp large-v3"
language: "en"
words: 1235
duration_seconds: 531
tags: [transcript, solana-intelligence-summit-london, solana, conference]
series: "Solana Intelligence Summit - London"
series_index: 11
---

# Solana AI Announcement - Vibhu Norby (Solana Foundation)

**Evento:** Solana Intelligence Summit - London
**Data:** 2026-11-23
**Duracao:** 8 min
**Transcricao:** 1235 palavras
**Modelo:** whisper.cpp large-v3
**Playlist position:** 11/14

---

## Transcricao

Cool, so it's my pleasure to represent the Solana Foundation products team. We've been, this year we've done a lot of work in AI, and we're pleased today to announce two new parts of our ongoing strategy. The first is a new website, which is, you can go to right now, it's live today, it's solana.ai, and it's a new hub for our AI ecosystem.
 Rish was just telling me today we have about 120 companies building in AI on Solana, which is pretty cool. I think a lot of them are here today. And we're also going to launch a new product. So this is solana.ai here. So we've got some of the products that we've built, some of our ecosystem friends. And this will get much better if you have ideas for, and you want to see your company on here, just DM Rish on Telegram.
 Let's go back. Okay. So I want to talk about sovereign intelligence. Think of crypto as sovereign money, right? It's money that you own, no one can take away from you. It's something anyone can verify. How do we bring that to AI? How do we bring that to intelligence? And the truth is that we're not using, most of the models that we're using today, it isn't ours.
 And even in crypto, we have a lot of apps that are accessing LMs, and you kind of just trust them to do what they say they do. But you never know if there's maybe someone tampering with that, and that kind of prevents AI models from functioning in a sovereign way, the same way that money does. So today we're announcing Solana Confidential Compute, which was built by a team called Naito.
 It's currently on DevNet. It will be on MainNet post-audits, hopefully in December. And it lets you run any kind of compute or inference in a trusted execution environment. So fundamentally, the way it works is you have a hardware that's in a Google, a GCP, or an AWS, and it's not accessible to anybody. So not even the cloud infrastructure provider can access it.
 It can actually see what's inside the enclave. You will upload your code and generate a fingerprint. If you even change a single character in the code, the fingerprint changes. So this is how you can kind of understand exactly what's running inside that enclave. And whatever program is running, it runs inside of there, and it generates keys for itself inside the enclave that no one can see. And it generates -- and it basically generates attestation. It says, okay, yes, this code that
 you asked me to run, I ran it. And here's the fingerprint of that code. So you know that you can compare those two things. And then this new program, Confidential Compute, posts that attestation to Solana. So you can verify kind of end-to-end that there's some compute, some inferences run, and exactly what it did. And this enables a lot of new use cases. But the first one I want to show you
 is Private Inference, which is finally available on Solana. So -- and this is available right now on Solana.ai. So if you come here and you go to chat, I'll kind of walk you through how it works. This is Confidential Chat. Right now it has a handful of models, open source models available, but we'll be adding more.
 So let's see. What's the price of Bitcoin? I don't know if I want to know. So we'll kind of -- again, we'll kind of like walk you through exactly what's happening with this -- once you post this query. No, it doesn't have a live market ticket. Okay. Horrible demo. But it is -- you can tap in here, and it will kind of share exactly what happened.
 What the fingerprint of the program that ran was. How it was encrypted. And you can also view the attestation on Solana. So this is live. You can actually try this if you want to see how it works. You can even go into your inspector, and you can see what it's actually sending back to the server. You can see that it's completely confidential. Okay. All right. Other things you can do.
 For the first time, you can have, like, truly sovereign agents. So a lot of teams here are talking about trading agents. However, like, if you're trusting an agent with your money, especially an agent that someone else built, how do you know that there isn't somebody else on the other side that's intercepting this request in some way and doing something you didn't ask it to do? This kind of solves that trust issue the same way that crypto solves this trust issue. So here I'm going to show you Milo, which is our -- which is an ecosystem team that is building trading agents.
 I really love their app, other than the fact that I consistently lose money. So they have an agent that's executing trades per strategy that I provided it. It keeps a diary of all the things that it's done. It's got a couple positions right now. It's all on Solana. You can see here, didn't ask it to do this. It sold Zcash. Looks like it bought Render yesterday.
 So it's always thinking and trying to do what you've asked it to do with your money. And you can go and ask how much -- so what did it do? Just bought Zcash. What is my current ZEC position? So this is going into the enclave, asking my sovereign agent what it knows.
 Okay. Oh, I don't have a Zcash position. Okay, it exited the position. But, yeah, you can see here it's been verified, and then you can actually click and see the attestation on chain. And if you were to deconstruct this, you could see that -- and you could prove exactly what the agent was doing. So this is, yeah, truly bringing, like, cryptography and AI together.
 So I think this is pretty cool, because -- did Bunny present already? Yeah. So they're doing these uncensored kind of models. I just think the combination of uncensored models, freedom of intelligence, and confidential inference is pretty powerful.
 So these are agents that could really live on their own and live forever, and as long as you can pay for them. And anyone can kind of verify that. And I think it's dope. So sovereign agents. What are other things that you might do with this? So -- and we're looking for teams that are interested in integrating with this. For example, DAOs. You can actually have an agent that's
 operating a DAO's will. And, again, it's not like you're not trusting the person that set up the DAO to kind of tell you that the AI is fulfilling those -- its members' instructions, and actually do this fully autonomously. You can do AI oracles for prediction markets. There's identity use cases, tons and tons of market use cases. And, yeah, pretty soon after we get to main net in December, we'll be doing a hackathon, so we can
 work together on some other ways to use this. So, yeah, DevNet today. Cool. That's Solana Confidential Computing. That's solana.ai. We'd love to see you build with it. Thank you. That's all I have.
