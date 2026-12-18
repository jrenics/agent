# README for the agent repository

## Objective

This repository contains notes and changes I created during my exploration of agents. 
It focuses on insights and learnings.

I will directly update this doc. Once a note is mature enough I will separate it out to its own md file.

## Content

My first goal is to run a local coding agent that can help producing insightful code and doc, not just useful/runnable stuff.

### Hardware Setup

I have two machines.
  - WSL 26.04.1, 1 x NVIDIA 4070 SUPER (12GB), 32 GB RAM
  - WSL 26.04.1, 2 x NVIDIA 5060 Ti (16GB), 64 GB RAM

### Model: Qwen 4 35B A3B and Qwen 3.8 Flash Next

I now use Qwen 4 35B A3B, because it is better than 3.8 27B, and it is also really fast (140 tok/s on the 5060 machine). 

I also use Qwen 3.8 Flash Next. It is even better than Qwen 4, and it can generate 20 tok/s on the 5060 machine. 

I tried DeepSeek 4.1 Flash. It can run, but accesses SSD all the time, and is too slow. I think it needs to be faster than human reading, so Qwen 3.8 Flash Next is probably as large I can get for the current hardware.

I started with Qwen 3.8 27B because it is even better than Opus 4.6, according to Artificial Analysis. And it fits into my hardware.

### Harness: Claude Code, Codex, Qwen Code

Because claude code made a big impact in harness cli, codex is open sourced from the other company, and qwen code is native with qwen model.

### Serving Stack

#### Strata

[Strata](https://github.com/niko1221/strata) is the one that can run those Qwen models, by leveraging RAM to store experts.

#### Llama.cpp

This also runs Qwen 3.8 27B, but I have not checked it with the newer Qwen models it.

#### vllm

#### Ollama

### Benchmark Task 1: Produce a Book

With Qwen 4 35B A3B I can now generate a book about [Project Maya](https://github.com/mw00/project-maya)

- Issues that are now resolved:
  - The current agent/harness cannot run without human intervention in the current setup.
    - They can run now
  - The speed is limited, but this might be inevitable with the current hardware.
    - Qwen 4 with its smaller active parameters is now pretty fast.
  - Llama.cpp has issue with the CUDA in my hardware
    - It works on 4070, and the issue on 5060 is due to CUDA. Switching to CUDA 13.0 is fine. CUDA 13.5 still does not work. Strata is based on Llama.cpp so I need the same trick. Hope someday NVIDIA can fix this.
  - Local codex or qwen code does not show version number
    - Qwen Code needs to run `npm run bundle`.

- Issues worth noting:
  - Claude Code needs litellm to use Qwen as its auto mode classifier

- Issues remaining:
  - Local codex does not have a usable web search tool

### Change Log
  - 10/20/26: initial
  - 12/17/26: update with new learnings