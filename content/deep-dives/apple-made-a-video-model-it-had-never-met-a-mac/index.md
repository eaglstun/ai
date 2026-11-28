+++
title = "Getting Apple’s FastFrames Running on a Mac"
date = 2026-11-27
summary = "Apple's research team shipped FastFrames, a video model that paints one frame at a time and runs only on Linux and NVIDIA. Dragging it home to an M4 Max took a hand-rolled Metal kernel, int8 caches, a borrowed iPad, and a grey box that turned cars into planters."
description = "Porting Apple's own FastFrames video model, built for NVIDIA only, onto an M4 Max: a Metal kernel, int8 caches, an iPad."
images = ["/og/apple-made-a-video-model-it-had-never-met-a-mac.png"]
thumbnail = "concepts/apple-made-a-video-model-it-had-never-met-a-mac/c-clay-diorama.jpg"
tags = ["apple-silicon", "mps", "metal", "inference"]
+++

In November, Apple's machine-learning research group released
[FastFrames](https://github.com/apple-aiml-research/ml-fastframes) with open weights, research
code, and a camera-control demo. The published requirements specify Linux and an NVIDIA GPU;
the headline benchmark uses a B200.

I spent a week adapting inference to an M4 Max with 64 GB of unified memory. The work involved
replacing the attention implementation, reducing memory use, and investigating several incorrect
results in the PyTorch MPS backend. This is an account of those changes and the performance of
the resulting port.

<!--more-->

![Three frames from a FastFrames-S video generated on an M4 Max from the prompt "A corgi surfing a wave at sunset": a dark dog silhouette on a surfboard, sun low over a tree line, the wave rolling under it across the clip.](corgi-strip.jpg)

_Frames 0, 40 and 80 of the first video the port made on the Mac. The prompt was "a corgi surfing
a wave at sunset." The small model produced a silhouetted dog with few identifiable corgi features._

## How FastFrames generates video

Many video generators refine a whole clip from noise before returning the finished video.
FastFrames instead generates video _autoregressively_: each new latent frame depends on earlier
ones. A latent frame is the model's compressed representation of several output frames; in the
generation benchmark discussed below, one latent frame corresponds to four video frames.

Like a language model generating one [token](/glossary/token/) at a time, FastFrames uses a
[KV cache](/glossary/kv-cache/) to retain attention keys and values from previous steps. This
avoids recomputing them as the sequence grows.

Incremental generation also allows camera control between steps. The accompanying LingBot-World
demo starts from an image and generates video in response to camera movements. Here, a
**generation step** means producing one latent frame; a **camera step** in the demo requests
roughly one second of video and involves multiple generation steps.

FastFrames also uses a small, specialized decoder to turn the latent representation into pixels.
The reported B200 benchmark is about 35–36 milliseconds per generation step, supporting real-time
generation in that configuration.

## How the port was developed

As with the [CTranslate2 series](/deep-dives/ctranslate2-metal-backend/) and the
[other ports](/deep-dives/porting-ml-to-apple-silicon/), agents wrote the implementation. I can't
read most of this code. My role was to direct the work using the skills and playbook developed
across previous ports, set acceptance criteria, and review the generated videos.

The rules were that CUDA behavior must remain unchanged, Mac-specific changes must be gated on
the device, and changes claimed to be numerically neutral must produce byte-identical video.
The [fork is public](https://github.com/eaglstun/ml-fastframes), along with an 800-line lab
notebook recording changes and measurements. The measurements below come from that notebook.

## Attention exhausted unified memory

The first runs exhausted memory rather than failing with a useful error.

In these runs, PyTorch's MPS [attention](/glossary/attention/) path cached compiled programs and
associated buffers for each distinct input shape. Because the KV cache grew at every generation
step, the run accumulated new shapes continuously. Across 21 steps, retained memory reached
56–68 GB, and the cache-clearing call did not release it.

On a Mac, the GPU and CPU share one pool of memory, so this affected the whole system. One early
benchmark ran while a demo server was still holding 13 GB in the background. Memory pressure
became severe enough that macOS's watchdog rebooted the machine. Since then, I have run one model
job at a time and put profilers under a hard memory cap so they fail without exhausting system
memory.

## Replacing attention with a Metal kernel

The fix was to replace this attention path with a custom kernel written in
[Metal](/glossary/metal/), Apple's GPU programming language. It compiles on first use, and one
compiled program handles every cache length.

The kernel uses a FlashAttention-style approach: it processes keys and values in tiles and
accumulates the result without materializing the full attention matrix. Across the 21 cache
sizes used in the attention benchmark, the measured time fell from 673 to 275 milliseconds.
Separately, end-to-end generation of a five-second clip fell from about 75 to 47 seconds.

<!-- Editorial check: confirm whether 275/673 ms is the sum or mean across the 21 cache sizes,
     and add model, resolution, and timing scope for both benchmarks from the lab notebook. -->

Three implementation details mattered:

- **Explicitly unrolling the kernel improved performance.** The generated source gives each
  8×8 tile its own named variable and spells out offsets as literals. The equivalent version
  using loops and arrays ran two to four times slower in these tests.
- **Loading tiles ahead of use improved throughput.** Loading each tile three stages before it
  was needed increased throughput from 10.6 to about 12.5 trillion operations per second, with
  bit-identical output. Other approaches, including sharing tiles between workers and using
  larger tiles, were slower. The notebook records those results.
- **The fast path relies on an undocumented matrix layout.** It assumes a particular distribution
  of matrix elements across 32 GPU threads. The kernel checks that layout at startup and falls
  back to a slower implementation if the check fails.

The kernel also accumulates intermediate totals at higher [precision](/glossary/precision/).
Against the CPU reference used in testing, its maximum error was about one-tenth that of the
PyTorch implementation, while also running faster.

## The remaining performance limit

The reported B200 generation step takes about 35 milliseconds, compared with about 3.2 seconds
in the M4 Max measurement: roughly a ninety-fold difference.

<!-- Editorial check: identify the model, resolution, and timing boundaries for this comparison,
     and explain how this configuration differs from the 47-second end-to-end clip above. -->

After the attention replacement, most of the remaining work is matrix multiplication. The Mac
achieved about 13 trillion operations per second in these measurements. This suggests that
kernel optimization alone will not bring the tested configuration to real time on the M4 Max.
Offline video generation is usable, but real-time interaction remains beyond this port's measured
performance.

## Fitting a 14-billion-parameter model into 64 GB

FastFrames comes in two sizes. The small one fit after the attention fix. The big one,
FastFrames-L, has 14 billion [parameters](/glossary/parameters/) and required further reductions
in peak memory use. The main allocations and changes were:

| Part                    | Size on its own | What changed                                                                                       |
| ----------------------- | --------------: | -------------------------------------------------------------------------------------------------- |
| The model's weights     |         28.6 GB | loaded straight to the GPU (the default route held 57 GB on the way in); optional int8 halves them |
| KV cache, all 81 frames |         26.8 GB | stored as 8-bit integers: 13.8 GB                                                                  |
| A second copy of q/k/v  |          6.3 GB | a CUDA optimization that was slower on Mac: skipped                                                |
| The text encoder        |           11 GB | released after encoding the prompt                                                                 |

These allocations occur at different stages, so their sum is not a measurement of peak memory.
Direct loading reduces the temporary duplication of weights, releasing the text encoder frees
memory before video generation, and quantizing the cache reduces memory use as the sequence grows.
After these changes, the large model generated an 81-frame clip in about six minutes, with a few
GB to spare. At the same prompt and seed, it produced a more recognizable corgi than the small
model shown above.

<!-- Editorial check: confirm whether the six-minute FastFrames-L run used optional int8 weights
     or only the int8 KV cache, and record its resolution and measured peak memory. -->

The 8-bit changes use [quantization](/glossary/quantization/): storing values in fewer bits and
retaining scale factors to reconstruct approximate values during computation. Cache quantization
introduced no noticeable quality loss in the large-model clips I reviewed and no measurable
runtime penalty.

A separate PyTorch operation for multiplying with 8-bit weights proved unreliable on Apple
Silicon in these tests. Roughly one call in fifty returned a 16×8 patch of incorrect values,
with errors as large as 20%. It raised no error, but repeated runs with the same seed could
produce different videos. The port avoids this operation and includes a regression test that
runs it fifty times and checks for identical results.

The port also exposed several backend correctness and synchronization problems:

- A 2D convolution returned incorrect results when its weights were a _view_ of another tensor
  rather than an independent copy.
- An asynchronous GPU-to-CPU copy returned corrupt data in all ten trials under the same
  condition. This caused every video frame after the first to appear black.
- Two GPU synchronization calls blocked other Python threads while waiting.

These failures required output checks and profiling to detect; none produced an explicit error.

## Camera-controlled generation

The LingBot demo takes an image, a prompt, and camera controls. Each camera step generates
roughly one second of video in the requested direction.

For this example, I generated a starting image with FLUX, running locally in Draw Things.
That took about three and a half minutes on the same Mac.

![A golden-hour photograph of a beach: a corgi sits on a red surfboard lying in the sand, seen from behind, looking out at turquoise waves breaking on the right. A weathered wooden lifeguard tower and a row of palm trees line the left, the sun is low over the horizon, and footprints run through the sand toward the water.](corgi-beach.jpg)

_The start frame. Everything after it is LingBot's guess about what the rest of this beach looks
like._

I then supplied an eight-step camera path: stand still, move forward twice, turn right, move
forward, turn left, and move forward twice more. Generating the resulting eight-second video
took about two and a half minutes.

<figure class="video-figure">
<video poster="corgi-walk-poster.jpg" autoplay muted loop playsinline preload="metadata" aria-label="LingBot's eight-second walk along the beach from the start frame. The camera moves forward toward the corgi on its surfboard; the corgi climbs off the board and trots away down the sand toward the sunset while the lifeguard tower and palm trees stay in place on the left.">
<source src="corgi-walk.mp4" type="video/mp4">
</video>
<figcaption>Rendered on the M4 Max: 125 frames, 832x464, 149 seconds. I asked the camera to walk
forward; the dog’s movement was generated without an explicit instruction.</figcaption>
</figure>

The camera path was the only motion I specified. The model also generated the corgi climbing off
the board and moving down the beach, while preserving the position of the lifeguard tower.
Camera control constrains the viewpoint, but the model still generates the scene's motion.

At full resolution, each camera step takes 12–25 seconds on the Mac. To reduce the apparent wait,
the demo decodes intermediate model output into a rough preview, sends completed frames before
finishing bookkeeping, and prepares the next step while the current result is displayed. At a
smaller frame size, a camera step takes about five seconds, with a preview available in under two.

Another optimization reduced repeated encoding work. Each camera step re-encodes the starting
image followed by black frames. In the tested sequences, the encoded values stopped changing
around the thirtieth chunk and converged to the same values across several different starting
images. Reusing the converged encoding instead of continuing to encode black frames reduced
whole-video runtime by about 20% in those tests.

## Guiding generation with a Blender scene

LingBot can follow a recorded camera path as well as live controls. I added a pipeline that uses
an untextured Blender scene to define the layout and camera movement, then guides video
generation with images rendered from that scene.

![An overhead view of a grey-box village in Blender: two rows of flat-roofed buildings with balconies and awnings, boxy parked cars, lollipop trees, a fountain in a plaza at the far end, and an orange arrow up the middle of the street marking the camera's walk.](blender-overview.jpg)

_The test set: a village street opening onto a plaza, every building a box with holes cut for
windows. The orange arrow is the camera, walking up the road for five seconds._

The pipeline has four stages:

1. **Export the camera path and first-frame depth map from Blender.** This took four seconds.
2. **Generate a photorealistic starting image.** FLUX with a depth ControlNet, running locally in
   Draw Things, used the depth map to guide image generation. This took about four minutes.
3. **Render guidance frames.** The generated image was projected onto the Blender geometry, then
   rendered along the camera path. This took 37 seconds.
4. **Generate the video with LingBot.** The camera path and guidance frames steered a 77-frame
   sequence, which took about a minute and a half.

![A two-by-two grid. Top left: the grey-box street from the camera's eye, boxy cars with round wheels parked on the left. Top right: the same view as a depth map, near things white, far things black. Bottom left: the FLUX keyframe, a sunny whitewashed Mediterranean street with potted trees, where the cars have become cream stone planters. Bottom right: frame 40 of the LingBot video, further down the same street, planters and all.](blender-stages.jpg)

_Grey box, depth map, keyframe, and frame 40 of the finished walk. Look at the left side of the
street._

The first version supplied only the starting image and camera path. LingBot followed the path,
but generated geometry beyond the initial view that differed from the Blender scene.

The revised version also uses the rendered guidance sequence to influence generation. Weak
guidance had little effect on the layout; strong guidance retained the flat appearance of the
Blender rendering. An intermediate strength, using the projected image rather than untextured
grey geometry, gave the best balance of layout consistency and image quality in these tests.

<!-- Editorial check: specify where the rendered guidance enters the generation process
     (for example, latent initialization or a conditioning input) from the implementation. -->

<figure class="video-figure">
<video autoplay muted loop playsinline preload="metadata" aria-label="Three versions of the same walk up a village street, playing together. First: the Blender grey box. Second: LingBot from the keyframe alone, sharp and sunny but drifting from the blocking. Third: LingBot steered by the projected keyframe, following the grey box's layout and the walk.">
<source src="blender-steering-stacked.mp4" type="video/mp4" media="(max-width: 700px)">
<source src="blender-steering.mp4" type="video/mp4">
</video>
<figcaption>Same five-second walk, three ways. First the grey box, then LingBot from the
keyframe alone: sharp, but past the first frame it's making up the street. Last, steered by the
projected keyframe. It follows the blocking all the way, at the price of some smeared pavement
near the lens.</figcaption>
</figure>

The parked objects on the left show a limitation of this pipeline. Blender contained cars, but
FLUX interpreted them as concrete planters in every tested scene. The depth maps apparently did
not preserve enough distinctive detail for the image model to identify them reliably as cars.
The resulting videos retained the planters because their guidance came from the generated image.

For this workflow, object identity needs to be clear in the rendered geometry or specified in
the prompt. Approximate dimensions and placement alone were not sufficient in these examples.

## Sharing inference with an iPad

I also tested whether an M5 iPad Pro could share inference work with the Mac. In short bursts,
its GPU performance was within about 10–25% of the M4 Max in the tested workload.

A USB connection provided a 10-gigabit network link. The port divided the spatial workload
between the two devices and exchanged intermediate data at each model layer. A benchmark pass
ran about 1.4 times faster across both devices; a complete world-generation run was 1.26 times
faster.

Under sustained load, the iPad maintained full throughput for 20–27 seconds, then dropped to
roughly half that rate. Its reported thermal state remained nominal, so that signal did not
explain the observed slowdown. The workload split adapts by moving work back to the Mac as the
iPad slows. Sustained performance limits the benefit of using the second device.

## Evaluating output quality

PSNR (_peak signal-to-noise ratio_) measures how closely an image matches a reference by
comparing corresponding pixel values. It expresses the size of those differences relative to
the maximum possible pixel value, on a logarithmic scale measured in decibels (dB). A higher
score means a closer pixel-level match, not necessarily a better-looking image.

In these autoregressive video tests, PSNR was not a reliable measure of perceptual quality when
numerical changes caused sequences to diverge.

A small rounding difference can affect later frames, eventually producing visibly different
motion. A low similarity score then tells us that the sequences differ, but not whether one is
worse. Pixel comparisons remain useful for checking exact equivalence; they do not settle the
quality question when the generated trajectories have changed.

The acceptance criteria therefore depended on the change. Optimizations claimed to be
numerically neutral had to produce byte-identical videos. Changes that altered the numerical
results required visual review, supported by sharpness and contrast measurements.

## The fork

This lives in [my fork](https://github.com/eaglstun/ml-fastframes), and that's where it stays:
Apple's repo takes no issues or pull requests. There's a
[thread on the model page](https://huggingface.co/apple/FastFrames-S/discussions/1) for anyone
else trying to run it on a Mac. Training remains CUDA-only; this port covers inference.

The port makes both FastFrames models usable for video generation on a 64 GB M4 Max, but the
interactive demo remains well below real time. The largest improvements came from replacing
attention and reducing peak memory use. Further speedups are constrained by the
matrix-multiplication workload.
