+++
date = 2026-11-24
title = "Rust Meetup #17"
description = "BaselTech and ERNI introductions, experiences from mixed Rust/C++ codebases, and GPU programming in Rust"
authors = ["Jan Cristina"]

[taxonomies]
tags = ["Talks", "ERNI", "BaselTech", "C++", "Interoperability", "GPU"]

[extra]
image = "alexander.jpeg"
+++

# Rust Basel Meetup #17 – Talk Evening @ ERNI

Our 17th on-site meetup, generously sponsored and hosted by [ERNI](https://www.betterask.erni/) at Aeschenvorstadt 36, Basel.

### 👋 Welcome & Introductions

---

#### Michael Schaefer – BaselTech

[![BaselTech logo](./baseltech.png)](https://baseltech.swiss/)

Michael introduced [BaselTech](https://baseltech.swiss/).

---

#### Alexander Walter – ERNI

![Alexander Walter introducing ERNI at Rust Meetup #17](./alexander.jpeg)

Alexander introduced ERNI as a company and how they use Rust.

---

### 🎤 The Talks

---

#### Yasin Weber – Experiences from mixed Rust/C++ Codebases

![Yasin Weber presenting at Rust Meetup #17](./yasin.jpeg)

Yasin shared practical experiences from adopting Rust alongside existing C++ code. He covered incremental approaches behind a C ABI, combining pre-existing components, and starting with small, self-contained libraries that have a narrow API. He also talked about organizational challenges such as hiring and knowledge gaps, and demonstrated Rust/C++ integration with `cxx.rs` and CMake.

- [Slides](https://yguenduez.dev/talks/experience-mixed-codebase.pdf)

---

#### Jan Cristina – GPU programming in Rust

![Jan Cristina presenting GPU programming in Rust](./jan.jpeg)

Jan gave an introduction to GPU programming in Rust: the GPU execution model with threads, warps, blocks, and streaming multiprocessors, followed by an overview of the Rust GPU ecosystem including Rust-GPU, `cuda-oxide`, and CubeCL. He then compared implementations of a BPE tokenization kernel using Rust-GPU/wgpu and `cuda-oxide`, both sharing the same Rust tokenization logic. The benchmark results were a good reminder that moving code to the GPU doesn't always make it faster.

- [Slides](./gpu-programming-in-rust.pdf)

---

### 🧃 Community + Apéro

The evening wrapped up with a nice apéro and plenty of Rust discussion.

---

### 🧡 Thank You!

- **ERNI** – for the lovely venue, apéro, and sponsorship.

### ➕ Stay in Touch

- Join us on [Discord](https://rust-basel.ch/discord)
- Check out blog posts at [rust-basel.ch](https://rust-basel.ch)
- Look for upcoming events at [meetup.com](https://www.meetup.com/rust-basel)
- Or just drop by the next meetup and say hi!

---
