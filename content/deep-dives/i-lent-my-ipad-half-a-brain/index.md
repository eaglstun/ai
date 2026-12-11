+++
title = "I Lent My iPad Half a Brain"
date = 2026-12-11
summary = "exo stitches Macs into one AI cluster, but it had never met an iPad. A week later the iPad runs a range of a model's layers over a Thunderbolt 5 cable, the Mac doesn't notice, and the hardest bug was a GPU that falls asleep between sentences."
description = "Teaching exo to hand part of a language model to an iPad over Thunderbolt 5: remote stages, a proxy node, a GPU that naps."
images = ["/og/i-lent-my-ipad-half-a-brain.png"]
thumbnail = "concepts/i-lent-my-ipad-half-a-brain/a-anatomy.webp"
tags = ["apple-silicon", "mlx", "distributed-inference", "ipad"]
+++

There is an M5 iPad Pro on my desk whose GPU, in short bursts, runs within spitting distance of
my M4 Max. Most of the time it sits there. That felt like a waste of a perfectly good brain.

[exo](https://github.com/exo-explore/exo) is an open-source project that joins Macs into one
cluster for running large language models: each machine takes a slice of the model, and together
they answer like one big computer. It runs on Macs, and on Linux it runs on the CPU. It does not
run on iPads, because iPads don't run Python, and exo is mostly Python.

So the plan was simple to say and annoying to do: let a Mac hand part of a model to an iPad
plugged in over Thunderbolt 5, and have the rest of exo never find out.

<!--more-->

![A vintage medical illustration on cream paper: an open laptop and a tablet lie side by side on an examination tray, a pink brain resting on each, joined by a coiled cable, with dotted lines arcing between them like nerve signals.](two-brains.webp)

## Who did what

I didn't write the Swift app or the Python changes, and I couldn't review them line by line.
Claude did the building. My job was closer to a stage manager's: I don't touch the rigging, but
I call the cues, I know what the show is supposed to look like, and I know when an actor has
walked on in the wrong costume. Here, "the wrong costume" meant a single token that came out
different from what the Mac alone would have said. That was the test the whole week hung on.

The word "stage" is also, conveniently, what the code calls the iPad's role. I'll take the pun.

## How you split a language model

A language model is a tall stack of identical-looking layers. Text goes in at the bottom, each
layer reshapes the numbers a little, and a prediction comes out at the top. You can cut the stack
anywhere and run the bottom half on one machine and the top half on another, as long as the first
machine hands its numbers to the second after every word.

It's a relay race where the baton gets passed once per token, and a fast answer is hundreds of
tokens. So the baton handoff matters more than how fast either runner is.

![A screenprinted track poster in orange and navy: a running figure with a briefcase hands a glowing golden baton to a smiling cartoon tablet with little legs, a cable looping between them on the track.](relay.webp)

## Can they even hear each other?

The first experiment was a handshake. MLX, Apple's machine-learning library, runs on both the Mac
and the iPad, and the iPad app was pinned to the exact MLX version exo uses, so both sides speak the
same wire protocol. Over a Thunderbolt 5 cable:

| link          | round trip | bandwidth |
| ------------- | ---------- | --------- |
| Thunderbolt 5 | 0.29 ms    | 858 MB/s  |
| Wi-Fi         | 8.6 ms     | 48 MB/s   |

The cable is thirty times faster in both directions, so the cable it was. One surprise: even on a
Thunderbolt 5 cable, the iPad doesn't join the Mac over Thunderbolt networking. It shows up as a
10-gigabit USB network device, a fraction of what the cable is rated for. That number, 858 MB/s,
turns out to be the ceiling on everything that follows.

Then the smallest real test: Llama-3.2-1B, the Mac running the bottom eight layers and the iPad
the top eight. The words came out identical to the Mac running it alone. The speed did not:
168 tokens a second split, against 400 on the Mac alone. A 1B model fits on either machine with
room to spare, so splitting it only adds baton passes. That's fine. The point of this test was
"does it say the same thing," and it did.

## Teaching exo to hand off layers

The real work was in exo itself. The fork adds what it calls a **remote stage**: a node can hand a
range of its layers to another device over TCP and run them there from then on.

Two design choices made this work without rewriting exo:

1. **The iPad starts empty.** Nothing is copied to it ahead of time. When a model loads, the Mac
   streams the iPad the layers it should own, plus the model's config, and the iPad builds them on
   the spot. Any range, any size that fits.
2. **The iPad keeps its own memory of the conversation.** Each layer remembers what it has seen
   (the "KV cache"), and exo manipulates that cache constantly: trimming it, copying it, reusing it
   when a new prompt starts the same way as an old one. The fork turns every one of those operations
   into a message to the iPad. exo's text generator, its prompt cache and its sampling run unchanged
   and never learn that half the model is across a cable.

The proof: a chat completion through exo's API, Mac plus iPad, came back character for character
what the Mac alone answers. The only place they can ever differ is an exact tie between two
candidate words, where the iPad's GPU rounds the other way. Even ties have opinions.

## The iPad needed a body double

exo assumes one node per machine, and placement (deciding who gets which layers) is driven by each
node's free memory. The iPad can't run an exo node, so the fork adds a **proxy node**: a second exo
node on the Mac that reports the iPad's model and memory as its own. The cluster places layers on
the proxy as if it were a real machine, and the proxy streams each one straight through to the
iPad. The Mac never holds them.

![A black-and-white film noir still: in an office striped with venetian-blind shadows, a man in a trench coat and fedora holds a tablet up over his face like a mask, while the people at the computers around him don't look up.](body-double.webp)

Running two nodes on one machine shook loose a few assumptions in exo's networking: nodes that
couldn't hear each other's replies, and two local nodes finding each other at an address nobody
answers on. The less glamorous win was memory: iPadOS gives an app a modest allowance by
default, and asking for the increased-memory entitlements raised what exo can place on the iPad
from 5.35 GB to 11.45 GB.

## More than one kind of brain

Llama was the easy one. The iPad stage now runs:

- Llama, Qwen3 and Qwen3's mixture-of-experts layers
- Qwen3.5, which mixes in "linear attention," a layer that keeps a running state instead of a
  growing memory
- Nemotron-H, a hybrid with Mamba layers in it, a different family of model altogether

exo's own test suite runs against the iPad: 15 tests across Llama-3.2-1B, Qwen3-0.6B, two Qwen3.5
models and Nemotron-Nano-9B, each generating token for token against the whole model. One of them
found a crash that wasn't ours: on this iPad, MLX's fastest attention kernel fails to compile for
long prompts with wide heads and takes the app down with it. The stage routes around it.

## The GPU that naps between sentences

This was my favorite bug, because it isn't a bug.

In a split model, the iPad does its share of each token, then waits while the Mac does its own:
about five to ten milliseconds. That's long enough for an idle iPad GPU to decide the party's over
and clock down. When the next token arrives, it wakes up slow. A forward pass that takes 2.7 ms on
a warm GPU took about 7 ms on a sleepy one.

The fix is the automotive one: rev the engine at the red light. For a quarter second after each
token, the iPad keeps its GPU busy with throwaway math until the next real request arrives, then
goes quiet if none does.

| model (layers on the iPad)           | warm       | napping   |       |
| ------------------------------------ | ---------- | --------- | ----- |
| Llama-3.2-1B-Instruct-4bit (8-16)    | ~120 tok/s | ~76 tok/s | 1.57x |
| Nemotron-3-Nano-30B-A3B-4bit (40-48) | ~80 tok/s  | ~55 tok/s | 1.43x |

Burning electricity on purpose to go faster feels like cheating. It works anyway. And text generation is light enough that it doesn't overheat: 96 seconds of back-to-back
requests held about 79 tokens a second on the 30B model.

## Then it went on an iPhone

With an icon (a 16x16 pixel tablet cabled to a Mac, in exo yellow) and a name, **exo touch**, the
app also installs on an iPhone. An iPhone 17 Pro has 12 GB of memory, of which an app gets about
half, and iOS enforces that half with a mechanism called jetsam, which is exactly as gentle as it
sounds.

The stage got killed twice. MLX keeps a cache of freed memory to reuse, and iOS counts that cache
against the app. Each time a node reloaded the layers, the old ones lingered: free memory fell from
6.1 GB to 1.2 GB over eleven loads. And one long prompt on Nemotron-9B freed about 2 GB into the
cache at once, then allocated fresh memory right beside it. The fixes were boring and correct:
empty the cache when a node disconnects or swaps layers, and cap it at 512 MB. After that, all 24
of the slow remote-stage tests passed on the phone.

There is now a version of this where a phone in my pocket is running a slice of a 9-billion
parameter model for a laptop. I don't know what that's for yet. Neither did the Walkman.

## The video detour

Halfway through, I drafted the same iPad into
[the FastFrames port](/deep-dives/apple-made-a-video-model-it-had-never-met-a-mac/), Apple's
frame-by-frame video model. Video is a much heavier lift than text, and it taught the lesson text
was too polite to teach.

Here the split was different: instead of a range of layers, each frame was cut in half spatially,
and the two machines traded their halves at every layer. On one real layer of the video model, the
iPad ran at 92% of the Mac's speed. Shared across both machines, a benchmark pass ran about 1.4
times faster and a full chunk of video rendered 1.26 times faster than the Mac alone. But after 20
to 27 seconds of continuous work, the iPad's GPU throttled to about half speed and stayed there,
while iOS's thermal report kept saying everything was nominal. The iPad was running a fever and
telling the nurse it felt great. The split adapts by sliding work back to the Mac as the iPad
slows, which means a tired second brain contributes less and less.

We also tried hiding the data exchange behind the math, which required a small patch to MLX itself
to expose a number its attention kernel already computes but only hands out during training. The
patch works and is numerically correct. It made the split no faster (19.62 seconds a chunk against
19.77), because the bottleneck was never the math. It was the cable: about 24 MB of the Mac's data
per layer, at 858 MB/s, in both directions, every layer. Sometimes the experiment's job is to tell
you where the wall is.

## Are we not nodes?

One more change rode along, for the other end of the hardware spectrum. On a Raspberry Pi 5, MLX's
CPU backend runs half-precision math 8 to 40 times slower than full precision, so the fork has a
CPU node compute in float32 internally while still trading data with GPU nodes in the model's
native format. A Pi can sit in the same pipeline as a Mac.

So the cluster on my desk is now a Mac, a proxy pretending to be an iPad, the iPad, a phone, and
in principle a Pi, all agreeing on every word. Is it faster? For a model that fits on the Mac
alone, no: every baton pass costs time, and the cable is the ceiling. What the iPad adds is room:
about 11 GB more memory that a model can live in.

<!-- EDITORIAL CHECK: the work doesn't record a run where a model that would NOT fit on the Mac
     alone ran because of the iPad. If that run exists, put its numbers here; it's the payoff
     the post is building toward. If not, keep the "room" framing and say plainly that the
     big-model run is the next experiment. -->

That's the real use. Not speed, but a drawer full of last year's devices, each lending a little
brain to something none of them could hold alone.

![A Joseph Cornell style shadow box: an old wooden cabinet of compartments holding a rotary phone, two tablets, a closed laptop and bare circuit boards, each tied by thin red threads to a small brass brain in the center compartment.](the-drawer.webp)

## The fork

- [eaglstun/exo](https://github.com/eaglstun/exo): remote stages, the proxy node, and float32 on CPU.
- [eaglstun/exo-touch](https://github.com/eaglstun/exo-touch): the iPad and iPhone app, MIT
  licensed, with every measurement above in its README.
