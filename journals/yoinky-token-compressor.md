---
layout: post
title: Yoink token optimization
author: Asif Sayyed
date: 2026-09-02
excerpt: This journal all the decisions I made and why I made them while developing towards updating / refactoring the Yoink project
tags:
  - yoink
  - project
---
<style>
.post-header h1 {
    font-size: 35px;
}
.post pre,
.post code {
    background-color: #EEEEFF;
    font-size: 13px; /* make code smaller for this post... */
}
</style>

# Plan 

 Phase 1 Plan: microsoft/LLMLingua Feasibility Benchmark

  Goal Description

  Run an isolated Phase 1 feasibility benchmark on theseus_base_package_129,988_tokens.md (70 files,
  129,987 tokens) to measure real token savings, CPU runtime latency, RAM usage, and model footprint across
  LLMLingua-2 model sizes before making any changes to src/yoink.

  After Phase 1 completes and we review the tables and charts together, we will hold a second planning
  round for Phase 2 (plug-and-play src/yoink integration + docs/cli_guide.md documentation).
  ──────
  Answers to Design Questions

  1. Can PyPI users run yoinky[compress]?

  Yes. Once published with [project.optional-dependencies] compress = ["llmlingua>=0.2.2"]:

  • pip install yoinky installs the fast, lightweight core (no torch or transformers).
  • pip install "yoinky[compress]" (or uv tool install "yoinky[compress]") enables --compress-mode for PyPI
  end users, while uv sync --extra compress is for local repo developers.

  2. Free Hosting with Instant Uptime for a GitHub Pages Static Site

  • Core yoink (no cold start, $0): Run shredder, shield, visualizer, and packer 100% client-side in the
  browser via Pyodide (WebAssembly) on GitHub Pages. Static CDN hosting is free and has instant uptime, and
  user code never leaves their browser.
  • Neural compression on a static site: Free server tiers (Render, HF Spaces) sleep on inactivity and have
  cold starts. For free + instant uptime, the only viable path is client-side WebGPU / Transformers.js with
  a quantized ONNX model (first visit downloads the model to browser cache; subsequent runs are local), or
  keeping LLMLingua as a local CLI (yoinky[compress]) feature.
  ──────
  Proposed Changes (Phase 1 Only)

  Benchmark Environment

  Use an isolated/optional dependency group (or scratch venv) with llmlingua, jupyter/nbconvert, pandas,
  and matplotlib so src/yoink and core pyproject.toml dependencies remain untouched during Phase 1.
  ──────
  Benchmark Artifacts

  [NEW] llmlingua_feasibility.ipynb

  Reproducible Jupyter Notebook that:

  1. Parses #SF:<path> ... #EF:<path> blocks from docs/data/theseus_base_package_129,988_tokens.md.
  2. Separates prose/docs files (.md, .mdx, .txt, .rst, .adoc) from source code/data files (which are kept
  100% untouched).
  3. Benchmarks two LLMLingua-2 checkpoints across keep ratios [0.3, 0.5, 0.7]:
      • microsoft/llmlingua-2-bert-base-multilingual-cased-meetingbank (~177M params)
      • microsoft/llmlingua-2-xlm-roberta-large-meetingbank (~560M params)
      • (Plus INT8 dynamic quantization comparison via torch.ao.quantization.quantize_dynamic if supported
      on CPU.)
  4. Exports structured metrics tables to docs/data/llmlingua_benchmark_results.csv (and renders Markdown
  tables in the notebook):
      • Docs-only tokens before vs. after & % reduction (tiktoken cl100k_base)
      • Full-pack tokens before vs. after (impact on the 129,987-token pack)
      • Cold-start model load time (s), compression latency (s), throughput (tokens/s)
      • Peak RSS memory (MB) & model cache size on disk (MB)
  5. Saves publication-ready charts to docs/graphs/:
      • docs/graphs/token_reduction_vs_keep_ratio.png
      • docs/graphs/latency_vs_keep_ratio.png
      • docs/graphs/model_footprint_comparison.png

  ──────
  Verification Plan

  Automated Execution

  1. Execute the notebook end-to-end:
    jupyter nbconvert --to notebook --execute --inplace docs/notebooks/llmlingua_feasibility.ipynb

  2. Verify docs/data/llmlingua_benchmark_results.csv and all three PNG charts in docs/graphs/ are
  generated and non-empty.
  3. Inspect the actual token savings, latency, and memory numbers to decide whether Phase 2 proceeds and
  which model/quantization to recommend.

Takeaway:
Phase 1 Walkthrough: LLMLingua-2 Feasibility Benchmark

What Was Built & Executed

• Notebook: llmlingua_feasibility.ipynb (executed end-to-end in an isolated Python 3.12 venv; src/yoink
and pyproject.toml were left untouched).
• Input Pack: theseus_base_package_129,988_tokens.md — 70 files, 129,988 tokens (cl100k_base), of which
15 prose/doc files (.md, .txt) account for 35,980 tokens (27.7%) and 55 code/data files (94,008 tokens)
were kept untouched.
• CSV Export: llmlingua_benchmark_results.csv
• Charts: Saved under docs/graphs/.
──────
Benchmark Results (12-Core AMD CPU, torch==2.15.0, llmlingua==0.2.2)

 Model    │ Keep  │  Load   │   CPU   │ Throughput │  Docs   │   Docs    │ Full-Pack │  Peak   │  Disk
          │ Ratio │  Time   │ Latency │  (tok/s)   │ Tokens  │ Reduction │ Reduction │   RSS   │  Cache
          │       │   (s)   │   (s)   │            │ (Before │           │           │  (MB)   │  (MB)
          │       │         │         │            │    →    │           │           │         │
          │       │         │         │            │ After)  │           │           │         │
──────────┼───────┼─────────┼─────────┼────────────┼─────────┼───────────┼───────────┼─────────┼─────────
 bert-    │  0.3  │ 89.12*  │  77.61  │   463.6    │ 35,980  │  70.17%   │  19.42%   │  734.5  │  680.3
 base     │       │         │         │            │    →    │           │           │         │
          │       │         │         │            │ 10,732  │           │           │         │
 bert-    │  0.5  │ 89.12*  │  68.38  │   526.1    │ 35,980  │  48.11%   │  13.32%   │  508.1  │  680.3
 base     │       │         │         │            │    →    │           │           │         │
          │       │         │         │            │ 18,670  │           │           │         │
 bert-    │  0.7  │ 89.12*  │  66.49  │   541.1    │ 35,980  │  25.88%   │   7.16%   │  487.3  │  680.3
 base     │       │         │         │            │    →    │           │           │         │
          │       │         │         │            │ 26,669  │           │           │         │
 bert-    │  0.3  │  5.53   │  45.14  │   797.2    │ 35,980  │  69.86%   │  19.34%   │  743.9  │  680.3
 base-    │       │         │         │            │    →    │           │           │         │
 int8     │       │         │         │            │ 10,845  │           │           │         │
 bert-    │  0.5  │  5.53   │  46.74  │   769.8    │ 35,980  │  48.05%   │  13.30%   │  330.4  │  680.3
 base-    │       │         │         │            │    →    │           │           │         │
 int8     │       │         │         │            │ 18,690  │           │           │         │
 bert-    │  0.7  │  5.53   │  52.58  │   684.3    │ 35,980  │  25.82%   │   7.15%   │  238.5  │  680.3
 base-    │       │         │         │            │    →    │           │           │         │
 int8     │       │         │         │            │ 26,690  │           │           │         │
 xlm-     │  0.3  │ 181.67* │ 249.18  │   144.4    │ 35,980  │  71.76%   │  19.86%   │ 1,292.6 │ 2,148.5
 roberta- │       │         │         │            │    →    │           │           │         │
 large    │       │         │         │            │ 10,161  │           │           │         │
 xlm-     │  0.5  │ 181.67* │ 263.32  │   136.6    │ 35,980  │  51.14%   │  14.16%   │ 1,270.4 │ 2,148.5
 roberta- │       │         │         │            │    →    │           │           │         │
 large    │       │         │         │            │ 17,579  │           │           │         │
 xlm-     │  0.7  │ 181.67* │ 242.51  │   148.4    │ 35,980  │  30.81%   │   8.53%   │ 1,287.5 │ 2,148.5
 roberta- │       │         │         │            │    →    │           │           │         │
 large    │       │         │         │            │ 24,894  │           │           │         │

*bert-base and xlm-roberta-large load times include first-time Hugging Face model downloads; bert-base-int8 (5.53s) reflects warm local cache load + dynamic INT8 quantization.
──────
Charts

🖼 Image: Token Reduction vs Keep Ratio → C:\Users\sayye.gemini\antigravity-cli\brain\fb356e0b-3844-494f-
9b02-5c57208a82e8\token_reduction_vs_keep_ratio.png

🖼 Image: CPU Compression Latency and Throughput → C:\Users\sayye.gemini\antigravity-cli\brain\fb356e0b-
3844-494f-9b02-5c57208a82e8\latency_vs_keep_ratio.png

🖼 Image: Model Footprint Comparison → C:\Users\sayye.gemini\antigravity-cli\brain\fb356e0b-3844-494f-
9b02-5c57208a82e8\model_footprint_comparison.png
──────
Key Takeaways for Phase 2 Planning

1. bert-base-int8 is the clear winner on CPU: It achieves virtually identical token savings to bert-base
FP32 (~48% docs / ~13.3% full-pack reduction at keep_ratio=0.5, saving 17,290 tokens) while running ~32%
faster (46.7s vs 68.4s) and using less RSS (330 MB vs 508 MB at 0.5) with a 680 MB disk cache.
2. xlm-roberta-large is not worth it on CPU: It gains only ~3 percentage points more docs compression
(51.1% vs 48.1% at 0.5) at the cost of 5.6x slower CPU inference (263s / ~4.4 min), ~1.3 GB RAM, and 2.15
GB disk.
3. HTML/Markdown formatting caveat: On README.md HTML badge blocks (<div align="center">, <img src="...">), BERT WordPiece token reconstruction inserts spaces around punctuation (< div align = center " >),
which wastes tokens. Pre-stripping HTML/badge blocks in Markdown before LLMLingua (or skipping HTML-heavy
blocks) would improve both quality and savings.

### Yoink improving efficiency:

 Implementation Plan: 10x–100x Speedup of Yoink Pipeline

  Goal Description

  Accelerate yoink's end-to-end scan -> visualize -> pack -> tokenize pipeline by ≥ 10x (and push toward 100x on I/O, graph resolution, and redundant stages) while preserving byte-for-byte identical # YP output (ignoring Gen timestamp) and 51/51 passing tests.

  Measured Baseline (bench_yoink.py)

   Workload            │               files │                scan │    vis (standalone) │ pack (includes vis) │ extra_tok (CLI/API) │           cli_total
  ─────────────────────┼─────────────────────┼─────────────────────┼─────────────────────┼─────────────────────┼─────────────────────┼─────────────────────
   repo-cold           │                  36 │             34.6 ms │             82.7 ms │            161.8 ms │             11.4 ms │            207.8 ms
   repo-warm           │                  36 │             17.2 ms │             45.3 ms │             94.2 ms │             11.9 ms │            123.3 ms
   synthetic-1000      │               1,000 │             97.6 ms │          7,875.0 ms │          1,288.2 ms │             20.3 ms │          1,406.2 ms

  Root-Cause Bottlenecks Identified

  1. Double Disk I/O (visualizer.py + packer.py): pack_codebase(visualize=True) calls build_dependency_graph(files, root) which reads every file from disk, and then pack_codebase reads every file a second time.
  2. O(imports * modules) Quadratic Scan + Syscall resolve() (visualizer.py):
      • Python submodule resolution loops over all module_to_file.items() for every import statement.
      • Non-Python resolve_relative_import calls Path.resolve() (filesystem syscall) and constructs up to 18 Path objects per import.
  3. 5-Pass Sequential Regex (shield.py): mask_secrets runs 5 separate compiled regexes over every file's full text instead of a single combined alternation regex.
  4. Duplicate Full-Document Tokenization (packer.py + cli/main.py / api/routes.py): pack_codebase runs tiktoken over the full packed Markdown, then cli/main.py and api/routes.py call count_tokens(packed_md) a second time on the exact same string.
  5. Single-Threaded File Processing & os.walk Path Allocation (scanner.py, packer.py): os.walk + per-entry Path.relative_to() + pathspec.match_file() runs sequentially, and packer.py processes all files sequentially.
  ──────
  User Review Required

  │ Important
  │ Hard Invariant: Every public function signature (pack_codebase(...) -> str, build_dependency_graph(...), scan_directory(...), mask_secrets(...),
  │ shred_code(...)) and # YP output format (FL, DT, VG, SF, EF, masking, and token count) remains 100% unchanged. New optimizations use optional
  parameters
  │ or internal helpers so existing callers and all 51 tests are unaffected.
  ──────
  Proposed Changes

  1. Scanner (src/yoink/core/scanner.py)

  • Replace os.walk + repeated Path(dirpath) / ... + .relative_to(root_path).as_posix() allocations with recursive os.scandir carrying the relative_posix prefix down the recursion stack.
  • Check entry.name extension (os.path.splitext(entry.name)[1] in allowed_extensions) before building relative paths or running pathspec regexes, skipping non-text files immediately in O(1).
  • Use entry.is_dir(follow_symlinks=False) and entry.is_file(follow_symlinks=False) directly on C-level DirEntry objects.
  ──────
  2. Shield (src/yoink/core/shield.py)

  • Combine the 5 default patterns (ip_address, email, private_key, aws_access_key, generic_api_key) into a single compiled alternation regex with named capture groups ((?P<ip_address>...)|(?P<email>...)|...) when custom_patterns is None.
  • Use a single regex.sub(_replace_default_match, content) callback that dispatches on match.lastgroup (generic_api_key, private_key, or <GROUP_UPPER>), reducing 5 full-text scans per file to 1 pass.
  • Preserve the exact fallback loop for any custom_patterns provided by the user.
  ──────
  3. Visualizer (src/yoink/core/visualizer.py)

  • Accept optional file_contents: dict[Path, str] | None = None in build_dependency_graph (and get_python_imports / get_non_python_imports) so pack_codebase passes already-read file text instead of reading every file twice.
  • Replace the O(imports * modules) loop in Python submodule resolution with an O(1) lookup:
      • Precompute prefix_to_targets: dict[str, list[Path]] mapping every dotted prefix of each module (e.g. a, a.b, a.b.c) to its files, plus check imp prefixes in module_to_file (O(depth) instead of O(N)).
  • Replace Path.resolve() + 18 Path allocations in resolve_relative_import with pure string posixpath.normpath lookup against a rel_posix_to_path: dict[str, Path] map (zero syscalls!).
  ──────
  4. Packer & Tokenizer (src/yoink/core/packer.py, src/yoink/cli/main.py, src/yoink/api/routes.py)

  • Add pack_codebase_with_tokens(...) -> tuple[str, int] (called by cli/main.py and api/routes.py) while keeping pack_codebase(...) -> str as a thin wrapper—eliminating the duplicate count_tokens(packed_md) pass in CLI and /pack + /pack-zip.
  • In pack_codebase_with_tokens:
      • Read and sanitize files in parallel using concurrent.futures.ThreadPoolExecutor when len(files) >= 16 (preserving deterministic files order in the output and skipped_files header).
      • Pass the already-read raw contents (raw_contents: dict[Path, str]) into build_dependency_graph(..., file_contents=raw_contents) so each file is read from disk at most once.

  ──────
  Verification Plan

  Automated Tests

    .venv\Scripts\python.exe -m pytest -v
    uvx ruff check --select E,F,W,B,BLE,UP --ignore E501 src

  Must pass 51/51 tests and 0 Ruff errors.

  Output Parity & Benchmark Verification

  1. Run bench_yoink.py before and after edits on both the 36-file repo (repo-cold, repo-warm) and synthetic-1000 (1,000 files).
  2. Verify byte-for-byte parity of pack_codebase output (modulo Gen: timestamp) on repo and synthetic-1000 against a saved pre-change snapshot.
  3. Report per-stage timings (scan, vis, pack, extra_tok, cli_total) and speedup ratios; if any stage hits an irreducible C/Python floor (e.g., tiktoken BPE or ast.parse), profile and document the exact stage ceiling.
