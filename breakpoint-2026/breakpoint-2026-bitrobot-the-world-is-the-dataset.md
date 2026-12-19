---
title: "Breakpoint 2026: BitRobot: The World Is the Dataset"
source: "https://www.youtube.com/watch?v=9MIRcWzkTHM"
playlist: "https://www.youtube.com/playlist?list=PLTElwmMbQRJg"
date: "2026-11-19"
transcribed: "2026-12-19"
model: "whisper.cpp large-v3"
language: "en"
words: 1079
duration_seconds: 345
tags: [transcript, breakpoint-2026, solana, conference]
series: "Breakpoint 2026"
series_index: 24
---

# Breakpoint 2026: BitRobot: The World Is the Dataset

**Evento:** Breakpoint 2026
**Data:** 2026-11-19
**Duracao:** 5 min
**Transcricao:** 1079 palavras
**Modelo:** whisper.cpp large-v3
**Playlist position:** 24/57

---

## Transcricao

JOHN VICTOR: Awesome. Hello, everyone. My name's John Victor. This is my co-presenter, Billy Bot. Just giving him a couple seconds to get in position. Billy, do you want to turn and give everyone a wave? Little shy. All right, Billy, no worries. We'll get started without you. Awesome. Well, thanks for-- there we go.
 Thanks, everyone. So with Anthropix IPO around the corner and most crypto VCs pivoting into frontier tech, it seems like collectively everyone is looking for the next big thing. And naturally, robotics has become an area of interest. Today, I'd like to talk to you a little bit about how we at BitRobot are operating at the intersection of both crypto and robotics. But maybe to set the stage a little bit, if you aren't familiar with embodied AI or AI for robotics, we're at a very different place than we were with LLM.
 So as you can see on the screen behind me, LLMs had trillions of tokens that went in for their foundational data assets. Image models, self-driving cars have billions of input data sets. But when you look at robotic models, we're actually operating in a much smaller scale. There's only millions of hours, and we're still at this foundational part of building this data asset. Of course, scale isn't the only issue here. The other thing that matters is entropy. When we talk about entropy and data sets, what we're talking about is the properties that make
 that data unique or novel for the robot when it's trying to learn. So specifically, that means we're looking for data that's representative of the conditions that the robot will operate in. That could be the messy kitchens of the real world where people cook. That could be crowded shops. That could be real factories. This is the data that matters to labs and the data that's most useful for training a robot that can actually operate like a real robot would in the real world. Of course, this requirement for entropy is what makes it difficult to simply use the ways that we've done data
 detection before. If you just spin up a warehouse and try to do folding laundry inside of that warehouse, you will get a lot of repetition. But it won't give you the diversity and the variety that makes that robot policy robust to what the real conditions are for the real world. Similarly, you can use simulation to try to simulate a bunch of permutations of how a robot might do a task. But that's only as good as the modeling that whoever the human is that programmed the simulator did to make it look like the real world. If that simulation has a gap with reality,
 it's not going to be able to do the work that you put at the end. It will also be unrepresentative of what's needed. And this is where we see crowdsourcing as having a superpower. Crowdsourcing means that you can basically ask the whole world to collectively create the data asset in the real conditions that this robot needs to operate in-- new hands, new tasks, new scenes. All of this is what helps contribute that diversity that makes it possible to train a robust robotic policy. And at BitRobot, this is what we specialize in. We incentivize people around the world to create and contribute
 to the real world robotics data. Today, that's culminated in hundreds of thousands of hours of in-the-wild ego video data collected by real humans. That also includes over 500,000 submissions across all of the different subnets that we operate. For BitRobot, we operate as a network of subnets, where each of these subnets is creating a different type of data asset that's sold to a large AI lab. And of course, Solana is critical for us in this mission to create these foundational data assets. Because we're working with a global community with 100,000
 contributors across 100 different countries, we require global rails that allow us to pay people wherever they are. And we also need a way of doing attribution in Providence so that we can see who did what work, and we can provide the labs that are buying this data attribution that this data was sourced in the proper ways. And to give you a sense of what this is actually manifested as, one of our subnets recently released the largest open source data of its kind. This was humanoids placed in real homes around Southeast Asia
 with real tasks and chores for humans. And it was released open source in conjunction with Hugging Face and Unitree. Collectively, this data set gathered about over 600,000 downloads. And it was made available for the whole open source community to work with. We also just announced the RoboColiseum last week as we're in the wild arena for evaluating robot models. This is comprised of millions of dollars worth of hardware and made available inside of NUS. We're doing this in conjunction with Hugging Face and the Embodied AI Center of Singapore.
 We plan to open this up for external contributors through a crowdsourcing model as well. And maybe lastly and most importantly, I can talk about the RoboCAP, which is what I'm wearing today. This is part of our human data stack as a part of another one of our subnets. This allows us to collect egocentric video, which is critical for labs as they collect that diverse, entropy-rich data that we were talking about. With the RoboCAP subnet, we're now making it available for anyone to purchase the RoboCAP and the RoboRIS to participate in this crowdsourcing effort.
 For the data that you submit, we will help score it, grade it, and give you feedback on how to make it more attractive to labs. And you can get compensated directly for the contributions that you make. We're offering up to $6.60 per accepted hour. And for top contributors, we're also offering a hardware rebate. Anyone can scan the QR code to join, either as an individual or as an enterprise managing a fleet of CAPs. And I'd like to just take a moment to thank all of our contributors. We work with roboticists. We work with labs. We work with our broader community
 to create these foundational assets. Robotics requires the data sets of the world, and only you guys can help us create it together. Thank you all for your time.
