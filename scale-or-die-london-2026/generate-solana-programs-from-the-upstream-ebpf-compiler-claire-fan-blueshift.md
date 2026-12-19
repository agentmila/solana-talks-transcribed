---
title: "Generate Solana Programs From the Upstream eBPF Compiler - Claire Fan, Blueshift"
source: "https://www.youtube.com/watch?v=TIjlpgZiLWQ"
playlist: "https://www.youtube.com/playlist?list=PLYpCygmIVkfI"
date: "2026-11-20"
transcribed: "2026-12-19"
model: "whisper.cpp large-v3"
language: "en"
words: 1413
duration_seconds: 671
tags: [transcript, scale-or-die-london-2026, solana, conference]
series: "Scale or Die - London 2026"
series_index: 13
---

# Generate Solana Programs From the Upstream eBPF Compiler - Claire Fan, Blueshift

**Evento:** Scale or Die - London 2026
**Data:** 2026-11-20
**Duracao:** 11 min
**Transcricao:** 1413 palavras
**Modelo:** whisper.cpp large-v3
**Playlist position:** 13/24

---

## Transcricao

Hello, everyone. I'm Claire from BlueShift. I work on compilers. So last year, I shared SPTF linker that enabled us to generate some programs from the upstream compiler. And then for the past year, we've upstreamed few patches to LLVM Roth compiler to address some limitations
 in the upstream. So since LLVM 23 and SPTF linker 2.8, we made a release yesterday to include some more patches, you can generate Solana programs by just running cargo build. And so we also figured out the configuration to this compiler for you to generate an optimal Solana programs.
 So today, I want to focus on a very cool feature in this compiler and how you can build a program with it. So let's start with libcalls. When you do a cargo build, it invokes the Roth compiler.
 And it's very similar to compile each dependency as its own compilation unit. And everything is merged with a BPF linker to a single object file. And then the SPTF linker repackages it into a SPTF code format that SVM understands. If you don't know what I'm talking about, go watch my SPTF linker talk last year. And then this is the thing you deploy on Solana and in SVM.
 There is a JIT workflow that compiles that JIT SPTF to x86. And x86 is the actual hardware that executes our program. So on the top right corner, there is something called libcalls, which is a library of function calls for operations that a target might not have a native support. So for example, for targets like BPF or x86,
 they both use 64-bit registers. So if you're doing something like a 128 math, there's no way to fit a 128-bit number onto 64-bit registers, right? And so how do we do it? We split the number into high and low part, each 64-bit. And then we do the math respectively, handling the overflow, and then combine two parts back to a 128-bit number, and then return it through ABI.
 So that's what we're like, return through registers. As Steve used to say, compilers are stupid. So we have to tell the compilers how to do the math, and then we do it through libcalls. So for a program like this, this is multiplying to a 128-bit number, which BPF doesn't have a native instruction for. So compiler admits a call to multi-three, and then the libraries
 compiler buildings will provide the implementation for it. And so if we don't do anything, it will use the default implementation. So do a software expansion of the 128 multiply that we just went through. So like the program on the left, it's doing a software expansion of the 128 multiply. But what's really cool about libcall is that you can overwrite multi-three and provide your own implementations
 customized to your, that's optimized for your target. So in our case, SVM. So we can combine this technique with a SIMD we recently did for sole multi-three to IBRL the execution. So sole multi-three in the JIT will invoke a x86 subroutine that does u128 multiply in x86. And so doing this, we can avoid the round trip between BPF and x86.
 Because for the program on the left, for each SPP of instruction, you still need to map it to x86. So instead of doing this round trip, we can just step into x86 and finish the 120 and multiply there. And so prototype this in SVM, and it is twice faster in goal clock time. Another example is memcomp. So this program is comparing a key input
 with a constant. So for this array comparison, compiler admits a call to memcomp. And so the default implementation of memcomp is doing a byte by byte comparison, which is very inefficient for SVM because every instruction counts. So we can overwrite that by providing our implementations, which is comparing eight bytes at a time.
 So this is more efficient than the default one. But compiler also runs tons of optimization. And so this will push this even further more. And I will touch a few optimizations that kick in for this program. So let's start with the initial lib call to memcomp. And then because we provide our implementation, so our implementation overrides the default one.
 And then it's inline to that memcomp. And then because the size of the array is known at compile time, so that constant is propagated during inlining. And then we are comparing this array with a constant. So this constant is folded into the compare instruction. And then again, the size is 32, which is not a compile time.
 And then I'm comparing eight bytes at a time. So I need four iterations. So the loop is unrolled to four instances, four sequences of load and compare. And then since there won't be any remaining bytes, so the bottom while loop is entirely of myself. So this is how you get this super optimal code just by running--
 just by writing a normal Rust and compiling your program, which is pretty cool. And then you don't need to implement any of this yourself. We have published a lot of compiler buildings for you to include in your program when you compile it. And then your program will just instantly get this optimal operation for free. And so right now, so a lot of compiler buildings have provided memory operations, 128 math, folding point.
 So if you find any missing ones, or if you find any implementation could be better, we welcome any PRs. So there are two ways to add some non-computer buildings to your project. The first is to do it in your project route. Do a cargo add some non-computer buildings. That will add the dependency into your cargo.tomo. And then in the lib.rs, add this use non-computer buildings on the top of the file. And then just run cargo build.
 Or another way is we've made another build command, build sppf, to compile your program with the Solana compiler buildings auto-included. So it's like when you do cargo build, it actually pulls in the compiler buildings shipped with the Rust toolchain. And then you never have to declare it yourself. It also builds the program with all the flags I just mentioned.
 So if you already have a NOSDD program that you've been using build sppf to compile, you can switch to build sppf without changing any single line in your projects, and everything will just work. So a lot of people ask, what's the performance of this compiler? Is it generating better code? My go-to answer is if you write idiomatic Rust, this compiler usually
 gives you the best result. And I have two examples. So people have been hand-rolling 32 byte array comparison for a key compare. But with a lib call and the compiler optimization I just mentioned, if you just do this, the upstream compiler actually saves you one CU. And another example is the error handling pattern in the ptoken program. It basically split the errors with essentially like happy
 path and cold path. And on the happy path, everything is inline. On the cold path, everything is inline never. So it basically enforces an optimization boundary for the compilers. And so if we don't do this error splitting and then just write normal Rust, the upstream compiler actually generates four less CUs for this program. And it's more readable, more maintainable.
 So the point I'm trying to make here today is I'm not shaming the curve. I think it's brilliant that people have found ways to make a compiler optimize things the way they want. But I'm trying to say is if we use a compiler that's optimized for common scenarios, we don't need to do any of this. And I think this is very important, because if we want to onboard more seasoned Rust developers, we want them to bring over the best practices they've
 accumulated throughout the years. So with the upstream compiler, no more chewing assembly glass, no more chewing compiler glass. The only thing that's left for you to chew is to write NoSTD programs. And so we published this article a while ago. If you haven't, give it a read. It's very short, but you will understand why NoSTD programs makes the most sense when you develop on Solana. And that's all I have for today. Thank you very much.
 Thank you.
