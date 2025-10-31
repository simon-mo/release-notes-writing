# Performance Claims Verification for v0.11.1 Release Notes

## PR #26207: Qwen3-next Gated RMSNorm Speedup

**Metrics Found:** ✅ Specific metrics provided

**Kernel-Level Performance (B200 GPU):**
- 4K tokens: 1.42× faster
- 16K tokens: 2.44× faster
- 65K tokens: 3.40× faster
- 131K tokens: 3.48× faster
- 262K tokens: 3.61× faster

**End-to-End Performance:**
- Approximately **1% overall throughput improvement** when serving Qwen3-Next-80B

**Hardware/Model Context:**
- GPU: B200
- Model: Qwen/Qwen3-Next-80B-A3B-Instruct
- Configuration: Tensor parallelism = 2-4, Float16, hidden dimension 128

**Caveats:**
- Larger speedups at higher sequence lengths
- End-to-end improvement is modest (1%) despite significant kernel-level gains
- Specific to models using Gated RMSNorm attention mechanism

---

## PR #26437: MTP Speedup via Bool Mask to Index_select

**Metrics Found:** ✅ Specific metrics provided

**Performance Improvements:**
- Output Token Throughput: **15,947.50 → 17,872.27 tok/s (+12%)**
- Mean TTFT: 5,594.84 → 3,953.48 ms (~29% faster)
- Benchmark Duration: 32.88s → 29.34s (~10% faster)

**Hardware/Model Context:**
- GPU: B200 with 4-way tensor parallelism
- Model: Qwen/Qwen3-Next-80B-A3B-Instruct
- Configuration: MTP mode with 2 speculative tokens
- Workload: 512 concurrent requests, 1024 input/output tokens

**Caveats:**
- Specific to Multi-Token Prediction (MTP) mode
- Comparison shows MTP (17,872 tok/s) now outperforms STP (13,976 tok/s)

---

## PR #26440: Concurrent Shared/Selected Experts in FusedMoE

**Metrics Found:** ✅ Specific metrics provided

**Performance Improvements:**
- End-to-end speedup: **~5.7%**
- TPOT (Time Per Output Token): **23.35ms → 22.09ms (1.26ms reduction)**

**Hardware/Model Context:**
- GPU: 8×B200 GPUs
- Model: DeepSeekR1 FP8
- Configuration: Flashinfer latency kernels, batch size 32

**Caveats:**
- Applies to MoE models with both shared and selected experts
- Requires parallel GPU stream execution capability

---

## PR #25955: reshape_and_cache CUDA Kernel Optimization

**Metrics Found:** ✅ Specific metrics provided

**Performance Improvements (L40 GPU):**
- Small tokens (2-16): ~34-38% faster
- 64 tokens: **48.1% faster**
- 128-256 tokens: 91.7% and 94.6% faster
- 32K tokens: **77.6% speedup** (94.7ms → 21.2ms)
- 65K tokens: **77.9% speedup** (189.6ms → 41.9ms)

**Hardware/Model Context:**
- GPU: NVIDIA L40
- Model: Qwen 4B (FP8, max_len 32768)
- Testing: gsm8k benchmarks (0.8378-0.8415 exact match accuracy maintained)

**Caveats:**
- Larger speedups for higher token counts
- Optimization separates key/value loops for specialized indexing

---

## PR #25619: DeepGEMM Warmup Speedup

**Metrics Found:** ❌ No specific metrics in PR

**Description:**
- Qualitative improvement: "greatly reduce the number of batch sizes" and "greatly improves startup time"
- Uses heuristics from DeepGEMM's `get_best_config` function
- Reduces number of batch size configurations requiring compilation during kernel precompilation

**Hardware/Model Context:**
- Related to DeepSeek models
- Targets the precompilation phase of DeepGEMM kernels
- No specific hardware specifications mentioned

**Caveats:**
- Improvement is qualitative, not quantitative
- Benefits appear during model initialization/warmup phase

---

## PR #26717: Fused TopK Softmax

**Metrics Found:** ✅ Specific metrics provided

**Kernel-Level Performance:**
- TopK-softmax kernel execution: **10.4μs → 4.0μs (~62% faster)**

**Serving Benchmark Results (Qwen3-30B model):**
- TTFT: **218.80ms → 203.11ms (~7% improvement)**
- TPOT: 10.28ms → 10.20ms (~0.8% improvement)
- Peak output token throughput: 800 → 808 tokens/sec
- Total token throughput: **1522.33 → 1539.91 tokens/sec (~1.2% gain)**

**Hardware/Model Context:**
- Model: Qwen3-30B with quantization (a3b)
- GPU-based inference (specific GPU model not specified)
- Workload: 32 prompts, 8 concurrency, 1024 input/output tokens

**Caveats:**
- Fuses float cast and renormalization operations into single kernel
- Primarily benefits MoE models using topk_softmax operations

---

## PR #26331: DeepSeek MoE EP8 FusedMoE Configs H200/B200

**Metrics Found:** ❌ No specific metrics in PR

**Description:**
- Adds Expert Parallel 8 (EP8) FusedMoE configuration support for H200 and B200 GPUs
- Configuration addition only, no performance benchmarks provided in PR

**Hardware/Model Context:**
- Target GPUs: NVIDIA H200 and B200
- Model: DeepSeek-R1
- Configuration: Tensor parallelism 8, expert parallelism enabled, FP8 (weight and activation 8-bit)

**Caveats:**
- This is a configuration addition, not a performance optimization
- Test Plan and Test Result sections were left empty in PR
- No before/after metrics provided

---

## Summary

**PRs with Specific Metrics:** 5 out of 7
- #26207, #26437, #26440, #25955, #26717 all have concrete performance numbers

**PRs without Specific Metrics:** 2 out of 7
- #25619: Qualitative improvement only (startup time)
- #26331: Configuration addition, no benchmarks

**Verification Status:**
- Most performance claims appear well-substantiated with specific benchmarks
- Claims should be stated with appropriate context (hardware, model, workload)
- DeepGEMM warmup improvement is qualitative and should be described accordingly
- H200/B200 config PR is not a performance optimization per se
