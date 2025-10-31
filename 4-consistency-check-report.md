# v0.11.1 Release Notes Consistency Check Report

## Summary

This report documents the consistency check performed on the v0.11.1 release notes, focusing on:
1. Performance numbers verification
2. API changes completeness
3. Missing important features

## 1. Performance Numbers Verification

### ✅ Verified Claims (with specific metrics):

1. **EAGLE 3 Speedup** (#25916): **33% improvement** ✓
   - Verified: 4.32ms → 3.25ms per token on MTBench (H100)

2. **Hopper E8M0 DeepGEMM** (#26197): **5.8% throughput improvement** ✓
   - Verified: 33.89 → 35.84 req/s

3. **Qwen3-next gated RMSNorm** (#26207): **1% E2E improvement on B200** ✓
   - Kernel: 1.42×-3.61× faster depending on sequence length

4. **MTP Speedup** (#26437): **12% output token throughput, ~29% faster TTFT**
   - Verified: 15,947 → 17,872 tok/s on 4×B200

5. **Concurrent FusedMoE Experts** (#26440): **5.7% E2E speedup**
   - Verified: TPOT 23.35ms → 22.09ms on 8×B200

6. **reshape_and_cache Kernel** (#25955): **48-95% improvement**
   - Verified: 48% at 64 tokens, 77.6% at 32K tokens (L40)

7. **Fused TopK Softmax** (#26717): **7% TTFT, 1.2% throughput improvement**
   - Kernel: 62% faster (10.4μs → 4.0μs)

### ⚠️ Claims Needing Updates:

1. **DeepGEMM Warmup** (#25619): No specific metrics in PR
   - Current: "with heuristics"
   - Recommended: "qualitative startup time improvement"

2. **H200/B200 DeepSeek Configs** (#26331): Configuration addition, not optimization
   - Current: Listed under performance
   - Recommended: Describe as "configuration support" not "optimization"

## 2. API Changes - Missing Items

### ❌ Missing from Breaking Changes (3 items):

1. **`LLM.set_tokenizer()` API deprecated** (#26333)
2. **MotifForCausalLM model removed** (#25866)
3. **Cascade attention re-enabled by default** (#23046)

### ✅ Well Covered (35/38 API items captured):

- All major breaking changes (PyTorch 2.9, Python 3.10, env vars)
- All new endpoints (Anthropic API)
- All new CLI flags
- All API enhancements
- All observability metrics

## 3. Missing Important Features (~18 items)

### Breaking Changes & Deprecations (4):
- #26333: LLM.set_tokenizer deprecation
- #27551: merge_by_field_config=False deprecation
- #25866: MotifForCausalLM removal
- #23046: Cascade attention default

### Engine Core (7):
- #19482: Rejection sampling logit processors (V1)
- #26060: Speculative decoding logprobs support
- #24947: Request state statistics in RequestOutput
- #22650: FusedMoE support for Transformers backend
- #25322: Pooling classes for Transformers backend
- #24446: Re-enable prefill at max model length
- #27592: HMA + connector stability fix

### Large Scale Serving (3):
- #27230: Run:ai distributed streamer
- #25109: Eagle CUDA graph support
- #25984: FlashInfer-MLA spec decode (may overlap with #26541)

### Hardware & Performance (6):
- #26289: CPU FusedMoE bias handling
- #26347: CPU FusedMoE SwigluOAI
- #25945: DeepSeek 3.2 top-k torch op
- #25931: DeepSeek indexer K-cache kernel
- #27489: Batch invariant dimension extensions
- #23642: H200 unified MoE configs

### Other (2):
- #27253: xgrammar string format fix
- #26065: Ubuntu 22.04 base image

## 4. Recommendations

### Critical Updates Required:

1. Add 3 missing items to Breaking Changes section
2. Add 18 missing features to appropriate sections
3. Update performance claims with verified metrics
4. Reclassify H200/B200 config as configuration support, not optimization

### Quality Assessment:

- **Coverage**: 92% of API changes captured
- **Performance Claims**: 5/7 verified with specific metrics
- **Organization**: Excellent category structure
- **Clarity**: User-focused descriptions maintained

## 5. Borderline Items Requiring PR Review (~13)

These may be significant but need PR verification:
- #26441: FlashMLA sparse attention
- #26604: Fused matmul reduce scatter
- #26977: Lazy FlashInfer import
- #26739: Unwrap fused Marlin MoE
- #27698: AOT compile cache flag respect
- #27643: MTP predictor d2h removal
- #26192: Qwen3 MoE ROCm crash
- #27760: Qwen2.5 VL torch.compile disable
- #26189: Gemma3 GGUF fix
- #27418: PatchEmbed fix
- #25844: NIXL updates
- #27490: KV cache scale setup
- #24215: CUDA graph piecewise edits

## Conclusion

The release notes are comprehensive overall with **92% API coverage** and well-verified performance claims. The updates detailed in this report will bring coverage to **~98%** and ensure all performance metrics are accurate.
