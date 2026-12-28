---
layout: default
title: Sonify
parent: Featured Projects
nav_order: 1
---

# Sonify — FPGA-Accelerated Image Rearrangement

*720p Voronoi animation and hardware-accelerated pixel assignment on a Spartan-7 FPGA.*

<img src="/assets/sonify/sonify_animation_test.gif" width="800" height="450" style="max-width:100%; height:auto" alt="Sonify rearranges pixels from a street scene into a new image">

*MIT 6.2050, Fall 2026 (Team 47) — Patrick Chu, Bing-Dong Liu, Allen Wu*

[Project repository (original submission)](https://github.com/patrick96-chu/sonify/tree/v1.0.0)

*SystemVerilog · Vivado · Python · cocotb · [UberDDR3](https://github.com/AngeloJacobo/UberDDR3)*

## Overview

Given a source image and a target image, both at 320x180 resolution, Sonify rearranges the pixels of the source image to resemble the target. Permuted pixels keep their original RGB value and move to unique destinations. The FPGA optimizes the assignment based on both the color difference at the destination and the distance the pixel travels.

The original idea and pixel assignment algorithm come from SPu7Nix's [Obamify](https://obamify.com/) ([source code](https://github.com/Spu7Nix/obamify)). We adapted the algorithm for the FPGA and built a hardware pipeline to animate the resulting permutation in real time.

We animate the permutation over 128 timesteps. Each moving pixel acts as a seed in a Voronoi diagram. For each pixel on the 720p display, the Jump Flooding Algorithm (JFA) approximates the nearest seed and assigns its color to that pixel.

### My Contributions

I designed and implemented the animation scheduler and tiled JFA engine in SystemVerilog, including the double-buffered seed caches, pipelined distance comparisons, and DDR3 request scheduling. I also tested these subsystems in Python and mapped out the top-level and memory architectures.

Bing-Dong implemented the two pixel assignment algorithms. Allen implemented the DDR3 arbiter, interpolators, image inputs, and HDMI output, and integrated the top-level system.

### Key Specifications

| Metric | Specification |
| :--- | :--- |
| FPGA | AMD/Xilinx Spartan-7 XC7S50 |
| Input resolution | 320 × 180 |
| Output resolution | 1280 × 720 |
| Moving Voronoi seeds | 57,600 |
| Animation target | 30 FPS |
| HDMI refresh rate | 60 Hz |
| JFA clock frequency | 166.67 MHz |
| Optimizer speedup over Python | 3.4–8.9× |

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## System Architecture

[<img src="/assets/sonify/top_level.png" width="800" alt="Sonify camera and UART inputs, DDR3, optimizer, and animation pipeline">](/assets/sonify/top_level.png)

*Top-level system from image capture to HDMI output.*

### Image Capture & Loading

We load the source and target images over UART or capture them with an OV5640 camera. The camera pipeline downsamples each frame by averaging 4 × 4 pixel blocks. Both paths feed a shared FIFO and DDR3 image writer. Once both images are loaded, the optimizer computes the pixel permutation.

{% include sonify-video.html clip="camera" title="Sonify camera input and HDMI output" caption="We capture both the source and target images with the OV5640. The FPGA computes the permutation and animates it on the HDMI display." %}

### Image Optimization

For source pixel $i$ and destination $j$, the assignment cost is

<div style="overflow-x:auto" markdown="0">$$
C(i,j) = \lVert \mathbf{c}_i - \mathbf{c}^{\text{target}}_j \rVert_2^2
+ \lambda \lVert \mathbf{p}_i - \mathbf{p}_j \rVert_2^2.
$$</div>

The first term penalizes RGB error. Increasing $\lambda$ gives more weight to the distance each pixel travels.

* **Random Pairwise Swap** starts with each pixel at its original location and swaps two randomly selected destinations if doing so reduces their combined cost.
* **Batched Hungarian** finds the minimum-cost assignment between 32 randomly selected pixels and their current destinations. The FPGA evaluates the 32 × 32 cost matrix using 8 parallel lanes.

### Memory Architecture

A single 720p map of 16-bit seed IDs requires 14.75 Mbits. The XC7S50 has only 75 36-Kbit BRAMs. Thus, we use the the 128MiB external DDR3 DRAM for 7 frame-level buffers, reserving BRAM for the active tiles, caches, and FIFOs.

| Buffer | Contents per 128-bit DDR3 Word | Words per Buffer |
| :--- | :--- | ---: |
| Seed Data | 2 x (X (Q11.5), Y (Q10.5), and RGB888) | 28,800 |
| Permutation | 8 × 16-bit destination IDs | 7,200 |
| Target Image | 5 × RGB888 | 11,520 |
| Seed Map A/B | 8 × 16-bit seed IDs | 115,200 |
| RGB Framebuffer A/B | 5 × RGB888 | 184,320 |

Each output pixel stores a 16-bit ID pointing to a 55-bit seed record. When a seed moves, the interpolator updates its coordinates once, regardless of how many pixels belong to that seed. The two seed maps let JFA read the previous frame while constructing the next one. The two RGB buffers let HDMI scan out a completed frame while JFA writes the next frame.

## Real-Time Voronoi Rendering

We wanted to animate the image permutation in a visually appealing way that also presented interesting hardware design challenges. While displaying individual swaps as the optimizer performed them would provide insight into how the assignment gradually converges, we decided to animate all pixels moving simultaneously toward their destinations via interpolation for a more visually striking result. Since the moving pixels are sparsely and unevenly distributed throughout the animation, we use a Voronoi diagram to fill the entire display, assigning each output pixel the color of its nearest moving seed.

### Algorithm Selection

An exhaustive search compares every output pixel against all 57,600 moving seeds. At 1280 × 720, that's 53.1 billion distance evaluations per frame, or 1.59 trillion per second at 30 FPS. Obviously, this is not feasible.

The Jump Flooding Algorithm (JFA) propagates seed IDs across the image in a series of passes. At each pixel, we compare the current seed against the seeds at 8 neighboring locations and keep the closest one. The spacing between locations halves each pass. Early passes propagate candidates across the image, while later passes refine the boundaries between cells.

{% include sonify-jfa.html prefix="/assets/sonify/jfa-" extension=".png" stages="Initial seeds|8-pixel jump|4-pixel jump|2-pixel jump|1-pixel jump" caption="JFA on a 16 × 16 grid. The black outlines mark the original seeds. Each colored pixel shows which seed won at that location after each pass. White pixels have yet to receive a seed ID." %}

### Performance Constraints

| Constraint | Budget |
| :--- | ---: |
| Frame time at 30 FPS | 33.33 ms |
| JFA clock | 166.67 MHz |
| Cycles per frame | 5.56 million |
| Output pixels per frame | 921,600 |
| Available cycles per output pixel | 6.03 |

Even at one pixel per clock, conventional JFA would require 11 full-screen passes for a 1,280-pixel-wide image. This is already double the optimistic cycles per pixel budget above, even before accounting for DDR3 stalls or other parts of animation.

### Warm-Start Jump Flooding

The single key invariant enabling almost all of my optimizations:

Across 128 interpolation steps, most seeds move only a few pixels between consecutive frames. I reused the previous frame's winning seed IDs and looked up their current positions. This gives each cell a starting seed without repeating the long-distance passes.

I used jump distances of 4, 2, and 1 pixel. Thus, a candidate can propagate up to 7 pixels along either axis in one frame. This limits how quickly a boundary can move; the tradeoff with warm-start is that a seed that loses its entire region also disappears from subsequent passes.

{% include sonify-jfa.html prefix="/assets/sonify/warm-start-" extension=".png" stages="Previous frame|Moved seeds|4-pixel jump|2-pixel jump|1-pixel jump" caption="The black outlines move to the same seed positions as in the example above. The colors still show the previous frame&#8217;s winning seed IDs until the first pass. Three passes update the boundaries without the 8-pixel jump." %}

### Tiling & Boundary Handling

To keep resource costs (BRAM, DSP) minimal and for predictable behavior, I sought to calculate smaller chunks (tiles) of JFA at a time, making use of the limited information propagation distance per frame as mentioned previously. Since each pass only propagates IDs already in the input tile, I could load the corresponding seed records once and reuse them across all 3 passes and the final RGB lookup, avoiding any cache misses during processing.

The three passes depend on a border of $4 + 2 + 1 = 7$ pixels on each side. Starting with a 64 × 64 tile leaves $64 - 2(7) = 50$ valid output pixels per row and column.

A 26 × 15 grid covers the display with 390 tiles. Adjacent input tiles overlap by 14 pixels, but their 50 × 50 output regions do not overlap. I pad locations outside the image with invalid IDs to abstract into a consistent "full" tile for the JFA engine.

<!-- Media idea: Overlay two adjacent 64 × 64 input tiles and outline the 50 × 50 output regions to show where the borders overlap. -->

## JFA Hardware Architecture

[<img src="/assets/sonify/jfa_top.png" width="800" alt="JFA datapath with seed tables, stencil, candidate comparison, and output packing">](/assets/sonify/jfa_top.png)

*Each 64 × 64 input tile produces a 50 × 50 output tile after passes with step sizes of 4, 2, and 1 pixel.*

### Double-Buffered Seed Cache

In Python, I found that the 4,096 IDs in a tile referenced only about 240 distinct seeds on average, with a maximum of about 450 in our tests. This strongly motivates a cache to minimize DDR3 lookups.

I implemented two 4-way set-associative BRAM tables with 512 sets each. A 16-entry overflow CAM holds records that collide with a full set. Our Python benchmarks averaged 0.03 overflows per tile, with a maximum of 5. Every candidate in later passes comes from the original tile, so the table needs no eviction logic during rendering.

| Tile interval | Seed table A | Seed table B |
| :--- | :--- | :--- |
| $n$ | Serve tile $n$ | Prefetch tile $n+1$ |
| $n+1$ | Prefetch tile $n+2$ | Serve tile $n+1$ |

The second table costs 4 additional RAMB36 blocks. It lets the active table sustain one lookup per cycle while the prefetcher waits on DDR3. The tables swap roles only when the next tile is ready and the JFA FSM accepts it.

### Tile Prefetch & Memory Alignment

Each input row contains 64 seed IDs. The first two tiles start at X offsets of −7 and 43, so the rows are unaligned with the 8-ID DDR3 word boundaries. A row aligner takes a 9-word burst and extracts the 8 words containing the requested 64 IDs.

The prefetcher streams the 4,096 IDs into the input tile FIFO. Long horizontal runs often belong to a single Voronoi region, so the prefetcher skips consecutive duplicates when populating the cache.

My initial implementation stalled on each cache miss until the response crossed back from the DDR3 clock domain. Since this failed to hit $30$ FPS, I replaced that blocking lookup with a 16-entry outstanding miss table. The prefetcher checks new IDs against pending requests and can issue up to 16 distinct misses before waiting for a free entry.

<!-- Media idea: Use a waveform showing table A serving lookups while B prefetches, then mark the tile handshake where they swap roles. -->

### Stencil Generation

For a jump distance $s$, the 3 × 3 stencil exposes the center pixel and its 8 neighbors at horizontal and vertical offsets of $-s$, $0$, and $+s$. Three shift registers and two FIFO line delays generate all 9 candidates from one stream. The JFA FSM adjusts the delays between passes.

### Pipelined Candidate Comparison

A sequential comparison would take 9 candidate evaluations per pixel for just one pass. I pipelined the Euclidean distance calculation and minimum selection across 6 stages, comparing all 9 candidates in parallel. Once filled, the pipeline can accept a new set of candidates each cycle.

The winning ID feeds the inter-pass FIFO for the next stencil pass. After the last JFA pass (step 1), the engine uses the winning IDs to look up RGB values in the active seed table.

| Pass | Input | Output |
| :--- | :--- | :--- |
| Step 4 | 64 × 64 seed IDs | 56 × 56 seed IDs |
| Step 2 | 56 × 56 seed IDs | 52 × 52 seed IDs |
| Step 1 | 52 × 52 seed IDs | 50 × 50 seed IDs |
| RGB Lookup | 50 × 50 winning seed IDs | 50 × 50 RGB888 pixels |

<!-- Media idea: Trace a single 3 × 3 stencil through the comparator. Mark the winning seed ID and the cycle when it becomes valid. -->

### Tile Writeback

The seed packer writes each 50-ID row in 7 memory-aligned words. The RGB packer writes each 50-pixel row in 10 words. Thus, a complete tile produces 350 seed words for the next frame and 500 RGB words for display.

Five RGB888 pixels occupy 120 bits of a 128-bit word. Eight seed IDs fill a word exactly, but a 50-pixel row spans partial words. The scheduler generates write masks to preserve neighboring tiles' IDs at the row boundaries.

## Animation & Memory Scheduling

[<img src="/assets/sonify/animation_top.png" width="800" alt="Animation scheduler connected to DDR3, the interpolator, JFA, and HDMI through FIFOs">](/assets/sonify/animation_top.png)

*Animation scheduler (83.33 MHz), JFA (166.67 MHz), and HDMI pixel output (74.25 MHz).*

### Frame Scheduling

Once optimization finishes, the scheduler steps through `INTPOL`, `JFA`, and `READY` for each frame.

1. **INTPOL:** Stream all 57,600 destination IDs through the interpolator and write the updated seed coordinates back to DDR3.
2. **JFA:** Process a 26 × 15 grid of tiles. Read seed IDs from the previous frame and write the new seed IDs and RGB values to the inactive buffers.
3. **READY:** Wait for the HDMI FIFO to receive the last line of the current display frame before switching the front and back buffers.

For a normalized frame index $t$ between 0 and 1, the interpolator computes a single weight $w(t)$ for all seeds in the frame. Linear interpolation uses $w(t) = t$, while cubic interpolation uses $w(t) = 3t^2 - 2t^3$. The cubic mode starts and ends at zero velocity and reaches 1.5× the linear velocity halfway through the animation.

{% include sonify-video.html clip="interpolation" title="Linear and cubic interpolation on the FPGA" caption="Linear vs. cubic interpolation on the FPGA. Watch how quickly the pixels start moving and how they slow down as the portrait comes into focus." %}

### DDR3 Burst Scheduling

At the top level, the DDR3 arbiter prioritizes the image writer, then animation, then optimization. Within the animation client, I scheduled 7 streams in fixed priority order.

| Priority | Request | Trigger or dependency |
| :--- | :--- | :--- |
| 1 | HDMI refill | Display FIFO drops below one line |
| 2 | Coordinate write | Interpolator output accumulates a burst |
| 3 | Destination ID read | Interpolator input needs refilling |
| 4 | Seed cache miss | Prefetch needs a seed record |
| 5 | Seed map write | A tile of winning IDs is ready |
| 6 | RGB write | A tile of RGB values is ready |
| 7 | Next-tile read | Input FIFO has room for more IDs |

HDMI consumes pixels continuously. A delayed refill can cause underflow, whereas JFA can stall. During rendering, I prioritized completed tile writes over reads for the next tile. Otherwise, prefetch traffic could keep the output FIFOs full and stall the current tile.

Programmable FIFO thresholds group sequential transfers into bursts. The RGB output FIFO holds 512 words, just over one 500-word tile. On the read side, the 1,024-word seed FIFO holds two aligned input tiles. When a downstream stage cannot accept data, the ready/valid handshake stalls the upstream transfer.

<!-- Media idea: Show an HDMI refill taking priority over queued tile traffic. Include FIFO occupancy, requests, and grants on the same timeline. -->

### Clock Domain Crossing

The scheduler and interpolator run at 83.33 MHz, JFA at 166.67 MHz, and HDMI at 74.25 MHz. Asynchronous FIFOs carry tile IDs into JFA and return packed IDs and RGB values. Separate asynchronous queues carry cache miss requests and responses. The display FIFO bridges the scheduler and HDMI pixel clocks.

### HDMI Output & Double Buffering

The display FIFO holds two lines. When it falls below half full, the scheduler requests 256 DDR3 words, enough for 1,280 RGB888 pixels. The controller unpacks 5 pixels per word and drives the TMDS encoders and 5× DDR serializers.

The scheduler waits until the last line of the current frame has entered the HDMI FIFO before switching buffers. This keeps a single scanout from mixing two frames. At 60 Hz, HDMI repeats the last completed frame until another is ready.

## Verification

### Simulation

We used Python models to evaluate tile working sets and cache collisions. In cocotb, we tested the JFA comparator, complete JFA module, seed table lookup latency, and both optimizers. Simulation caught unsigned stencil coordinates and swapped X/Y interpolator fields.

### Hardware Integration

We tested the complete system on the FPGA. A sticky overflow LED flagged a failure in the JFA input FIFO during overlapped prefetch. At 512 words the FIFO could hold one aligned tile, but the next tile could arrive before the first had drained. We doubled its depth to 1,024 words. Integration also exposed a 64-bit vs. 32-bit interpolator FIFO write-width mismatch and an off-by-one error in the DDR3 scheduler.

## Results

### Animation Throughput

| Operation | Active cycles per tile |
| :--- | ---: |
| Step 4 | 4,096 |
| Step 2 | 3,136 |
| Step 1 | 2,704 |
| RGB lookup | 2,500 |
| **Total** | **12,436** |

<div style="overflow-x:auto" markdown="0">$$
T_{\text{compute}} = \frac{390 \cdot 12{,}436}{166.67 \times 10^6} \approx 29.10\text{ ms}
$$</div>

At the **30 FPS target**, that leaves approximately **4.23 ms** per frame for interpolation, non-overlapped DDR3 stalls, and other overhead. The estimated bandwidth requirement including 60 Hz HDMI scanout is 31.6–33.0 million 128-bit words/s.

The **34.4 FPS** figure is the JFA compute ceiling. Our total animation time ($128$ steps) was a little over $4$ seconds, consistent with roughly 30 FPS.

### Optimization Benchmarks

We compared FPGA runtimes against the median of 3 runs of our Python reference model.

| Workload | Python | FPGA | Speedup |
| :--- | ---: | ---: | ---: |
| Random Pairwise Swap (8,192 swaps) | 47.6 ms | 14.0 ms | 3.4× |
| Random Pairwise Swap (2,000,000 swaps) | 12.23 s | 2.21 s | 5.5× |
| Batched Hungarian (65,536 batches, K = 32) | 81.44 s | 9.17 s | 8.9× |

### Resource Utilization

Vivado post-place utilization for the Random Swap build. The JFA row is a subset of the animation total.

| Subsystem | LUTs | FFs | BRAMs | DSPs |
| :--- | ---: | ---: | ---: | ---: |
| Tiled JFA | 5,159 | 9,098 | 12 | 18 |
| Animation (total) | 6,803 | 10,520 | 26 | 21 |
| Full system (Random Swap Config.) | 11,703 | 14,581 | 27 | 25 |
| Device utilization | 36% | 22% | 36% | 21% |

### Timing Closure

The final Random Swap benchmark bitstream met setup and hold timing in all four reported clock domains.

| Clock Domain | Frequency | WNS | WHS |
| :--- | ---: | ---: | ---: |
| Camera / UART | 200.00 MHz | +0.098 ns | +0.029 ns |
| JFA | 166.67 MHz | +0.120 ns | +0.031 ns |
| Sonify / DDR3 User | 83.33 MHz | +0.162 ns | +0.024 ns |
| HDMI Pixel | 74.25 MHz | +2.959 ns | +0.119 ns |

## Limitations & Future Improvements

<figure style="margin: 1em 0">
  <div style="display: flex; flex-wrap: wrap; gap: 1rem; text-align: center">
    <a href="/assets/sonify/seed-loss-reference.svg" style="flex: 1 1 280px; min-width: 0">
      <img src="/assets/sonify/seed-loss-reference.svg" width="1280" alt="Software permutation with a close-up of the white lettering beside the portrait"><br>
      Software permutation
    </a>
    <a href="/assets/sonify/seed-loss-final.svg" style="flex: 1 1 280px; min-width: 0">
      <img src="/assets/sonify/seed-loss-final.svg" width="1280" alt="Final animation frame with a close-up showing rougher edges on the same letters"><br>
      Final animation frame
    </a>
  </div>
  <figcaption><em>The two images look nearly identical at full scale. The 3× insets show where the edges of the lettering became less distinct after 128 interpolation steps.</em></figcaption>
</figure>

If two seeds coincide and one loses all its pixels, the warm start cannot recover it. This leaves small artifacts in the final image. Periodically reinserting seeds could restore missing cells at the cost of extra memory traffic.

Since there were actually more remaining BRAM and DSP resources than expected, an untiled, unfolded linebuffer architecture for JFA calculation (with a larger cache) is reasonable to increase framerate. However, care must be taken to avoid exceeding DDR bandwidth, as it is now possible for the cache to miss the same seed multiple times if it gets evicted (though seeds spanning multiple tiles were already fetched multiple times).
