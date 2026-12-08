# Deep Dives

Technical deep-dives into how systems work under the hood. Each article explains a mechanism and then measures it with
small, runnable experiments, so every claim comes with code and output you can reproduce.

## Articles

### Python

How CPython represents and manages its built-in data structures in memory.

| # | Article | Topics |
|---|---------|--------|
| 1 | [Lists](python/1-lists/LESSON.md) | Internal layout of a list, why lists store pointers, over-allocation, dynamic resizing and its cost |
| 2 | [Tuples](python/2-tuple/LESSON.md) | Internal layout of a tuple, memory allocation compared with lists, free lists and memory caching |

### LLM Inference

How large language models are served efficiently.

| # | Article | Topics |
|---|---------|--------|
| 1 | [KV Cache](llm-inference/1-kv-cache/LESSON.md) | *Work in progress* |
| 2 | [Prefix Cache Aware Routing](llm-inference/2-prefix-cache-aware-routing/LESSON.md) | *Work in progress* |

## Repository layout

```
deep-dives/
├── python/
│   ├── 1-lists/
│   └── 2-tuple/
└── llm-inference/
    ├── 1-kv-cache/
    └── 2-prefix-cache-aware-routing/
```

Each article lives in its own folder as `LESSON.md`, together with the charts it uses.

## Running the code

The Python articles were written and measured with CPython 3.14 (64-bit) on macOS. Several experiments read CPython's
internal memory layout directly, so results on other Python versions can differ.

The project uses [uv](https://docs.astral.sh/uv/):

```sh
uv sync                  # create the virtual environment and install dependencies
uv run path/to/script.py
```
