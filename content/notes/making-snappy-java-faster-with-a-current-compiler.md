---
title: "Making snappy-java 2-3x Faster With a Current Compiler"
date: 2026-12-18T12:15:00+01:00
draft: false
tags:
  - java
  - performance
  - benchmarking
---

If you are using snappy-java for decompressing Snappy payloads on the JVM, you can likely speed things up by 2x or even 3x (and save CPU resources) just by building its native library with a current compiler.

Turns out snappy-java's Linux x86-64 library is currently built with an ancient version of GCC (4.8.3, more than ten years old), which lacks many optimizations of current compilers. Moving to GCC 16 makes decompression 1.6x–2.1x faster, compiling with clang 23 even 2.4x–3.2x. As an aside, invoking the native Snappy lib via FFM instead of JNI didn't make any noticeable difference.

For comparison, I also had Claude work on a Java-only Snappy decompressor. Depending on the workload, it's 0.9x–1.7x of today's snappy-java. Using the incubating Vector API, i.e. SIMD, moves this to 1.2x–2.0x, but I haven't managed to build a version which beats native Snappy with current GCC for all workloads (best I got: up to 1.19x of GCC 16 on some workloads, but only 0.56x on others), let alone clang (0.46x–0.84x).

I think it's due to how the JIT compiles such tight loops: Java works with arrays and int indexes instead of pointers, which costs extra instructions on the hot path. But I'd love to be proven wrong on this one!

![Bar chart: decompression speed-up over snappy-java 1.1.10.12 as shipped, on five inputs. Rebuilt with GCC 16: 1.6x to 2.1x. Rebuilt with clang 23: 2.4x to 3.2x. Pure Java: 0.9x to 1.7x. Pure Java with the Vector API: 1.2x to 2.0x.](/images/snappy_java_decompression.png)

The complete benchmark code and the Java-only Snappy PoC can be found in [this repo](https://github.com/gunnarmorling/snappy-java-decompress-bench/).
Any improvements and fixes welcome!

I have also sent a PR which moves snappy-java's x86-64 and aarch64 builds to GCC 10, a first step that already gives 1.25x–1.6x: [xerial/snappy-java#789](https://github.com/xerial/snappy-java/pull/789).

## How this was measured

Benchmarks were run via single-threaded JMH on an AMD Ryzen 9 9950X with the clock pinned at 4.3 GHz, Java 25.

Workloads:

* **midjourney:** Parquet pages of the INT64 `size` column of three files of the [vivym/midjourney-messages](https://huggingface.co/datasets/vivym/midjourney-messages) dataset on Hugging Face, as published (27 pages, 23.7 MiB uncompressed)
* **taxi:** all 3,604 pages of the [NYC TLC](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) yellow taxi trip file for January 2025, rewritten with Snappy by PyArrow (87.1 MiB uncompressed); short literals and copies in irregular order
* **urls, html, geo:** three of Snappy's own [test files](https://github.com/google/snappy/tree/1.1.10/testdata) (`urls.10K`, `html`, `geo.protodata`; 0.7, 0.1 and 0.1 MiB), each compressed as a single block

How the libraries were rebuilt, all contenders, error bars and the raw results are in the [benchmark repo](https://github.com/gunnarmorling/snappy-java-decompress-bench/).
