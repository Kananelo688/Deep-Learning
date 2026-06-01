# Deep Learning from First Principles

This repository is my personal sandbox for exploring and understanding deep neural network architectures — not just *using* them, but truly understanding how they work from the ground up.

Most architectures here are implemented from scratch, meaning no high-level abstractions. For example, instead of reaching for `torch.nn.Transformer`, I manually implement the self-attention equations, build up through multi-head attention, and assemble full transformer blocks piece by piece. The goal is clarity over convenience.

All implementations are built using **PyTorch**, and experiments are written in both **Python** and **C++** — giving a low-level perspective that goes beyond typical Python-only deep learning repos.

Current areas of focus include:
- **Natural Language Processing (NLP)**
- **Computer Vision (CV)**
- *(more to come as the repo grows)*

> **Heads up:** This repo is research-oriented and educational. If you're looking for production-ready or scalable neural network solutions, this probably isn't what you need — but if you want to genuinely understand what's happening inside these models, you're in the right place.

Contributions and questions are always welcome — feel free to reach out!
