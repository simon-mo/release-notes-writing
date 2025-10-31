# Potentially Missing Features from v0.11.1 Release Notes

This document identifies commits marked "Include" or "Borderline" in the analysis that may not be adequately represented in the release notes draft.

## ALREADY PRESENT (Verified in Release Notes)

The following features were initially flagged but are **already included** in the release notes:

1. **AOT Compilation** (#24274) - ✓ Present in Engine Core section
2. **Anthropic API /v1/messages** (#22627) - ✓ Present in API & Frontend section
3. **Array Support in Tool Messages** (#25593) - ✓ Present in Tool calling subsection
4. **Structure_Tag for CoT** (#25515) - ✓ Present in Tool calling subsection
5. **Tool Parsing Error Retry** (#27675) - ✓ Present in Tool calling subsection
6. **Failed Request Count Display** (#26478) - ✓ Present in CLI subsection
7. **num_cached_tokens in PoolingRequestOutput** (#27378) - ✓ Present in Observability subsection
8. **All DeepSeek optimizations** (#26763, #25999, #26456, #26132) - ✓ Present in DeepSeek optimizations
9. **Qwen3VL optimizations** - ✓ Present in "Notes and Uncertainties"
10. **ARM CPU utilization fix** (#27415) - ✓ Present in ARM/AArch64 section
11. **DP+EP KV Connector stats** (#26836) - ✓ Present in disaggregated serving
12. **Nested dict in hf_overrides** (#25727) - ✓ Present in Configuration subsection
13. **PaliGemma/Gemma3-MM revert** (#27309) - ✓ Present in Model Support section
14. **Mamba block_size parameter** (#27289) - ✓ Present in Engine Core configuration
15. **Benchmark warmup** (#26943) - ✓ Present in CLI section
16. **Set type support in CLI** (#27031) - ✓ Present in CLI section
17. **Batch invariance rename** (#26855) - Likely covered in batch invariant mentions

## HIGH PRIORITY - Clearly Missing Features

### Model Support

1. **Cascade Attention Default Change** (#23046)
   - Decision: Include
   - Impact: "Cascade attention re-enabled by default after addressing issues"
   - Category: Engine Core
   - **Why Missing**: This is a default behavior change affecting attention mechanism
   - **Should Include**: Breaking Changes or Engine Core section

2. **Logit Processors for Rejection Sampling** (#19482)
   - Decision: Include
   - Impact: "Adds logit processor support for rejection sampling enabling better sampling control"
   - Category: Engine Core
   - **Why Missing**: New sampling feature for V1 engine
   - **Should Include**: Engine Core section

3. **Speculative Decoding Returns Logprobs** (#26060)
   - Decision: Include
   - Impact: "Speculative decoding now returns logprobs"
   - Category: API & Frontend
   - **Why Missing**: New API feature for spec decode users
   - **Should Include**: API & Frontend section

4. **Request State Statistics in RequestOutput** (#24947)
   - Decision: Include
   - Impact: "Adds request state statistics to RequestOutput for observability"
   - Category: API & Frontend
   - **Why Missing**: Observability enhancement
   - **Should Include**: API & Frontend or Engine Core

5. **FusedMoE Support for Transformers Backend** (#22650)
   - Decision: Include
   - Impact: "FusedMoE now supported in Transformers backend"
   - Category: Engine Core
   - **Why Missing**: Performance improvement enabling FusedMoE kernels for Transformers backend
   - **Should Include**: Engine Core or Large Scale Serving

6. **Explicit Pooling Classes for Transformers Backend** (#25322)
   - Decision: Include
   - Impact: "Adds pooling support for Transformers backend"
   - Category: API & Frontend
   - **Why Missing**: Infrastructure enhancement for Transformers backend
   - **Should Include**: API & Frontend

7. **Re-enable Prefill of Max Model Length** (#24446)
   - Decision: Include
   - Impact: "Re-enables prefill of sequences up to max model length"
   - Category: Engine Core
   - **Why Missing**: Re-enables important user-facing capability
   - **Should Include**: Engine Core

8. **Deprecate LLM.set_tokenizer** (#26333)
   - Decision: Include
   - Impact: "API method LLM.set_tokenizer is now deprecated"
   - Category: API & Frontend
   - **Why Missing**: API deprecation affecting users
   - **Should Include**: Breaking Changes

9. **Deprecate merge_by_field_config=False** (#27551)
   - Decision: Include
   - Impact: "Deprecation of merge_by_field_config=False parameter"
   - Category: API & Frontend
   - **Why Missing**: Breaking change - deprecation affects users
   - **Should Include**: Breaking Changes

10. **Remove MotifForCausalLM** (#25866)
    - Decision: Include
    - Impact: "Removal of Motif model support"
    - Category: Model Support
    - **Why Missing**: Breaking change - model removal affects users
    - **Should Include**: Breaking Changes

### Large Scale Serving & Performance

11. **Run:ai Distributed Streamer** (#27230)
    - Decision: Include
    - Impact: "Integration with Run:ai for distributed model streaming"
    - Category: Large Scale Serving
    - **Why Missing**: New integration enabling distributed serving infrastructure
    - **Should Include**: Large Scale Serving section

12. **FlashInfer-MLA Speculative Decoding** (#25984)
    - Decision: Include
    - Impact: "Enables speculative decoding with FlashInfer-MLA attention backend"
    - Category: Large Scale Serving & Performance
    - **Why Missing**: New feature enabling spec decode with MLA
    - **Already Present?**: Check if covered by #26541 which is listed

13. **Eagle Head CUDA Graphs** (#25109)
    - Decision: Include
    - Impact: "Adds CUDA graph support for Eagle speculative decoding head"
    - Category: Large Scale Serving & Performance
    - **Why Missing**: Performance feature adding CUDA graph support for Eagle
    - **Should Include**: Hardware & Performance section

14. **Stability Fix: Disable HMA with Connector** (#27592)
    - Decision: Include
    - Impact: "Prevents crashes when using HMA allocator with KV connector"
    - Category: Engine Core
    - **Why Missing**: Stability fix preventing crashes - important for users combining features
    - **Should Include**: Engine Core or Large Scale Serving

15. **KV Cache Asymmetric Pipeline Parallelism** (#25164)
    - Decision: Borderline
    - Impact: "Performance optimization for KV cache with asymmetric pipeline parallelism"
    - Category: Large Scale Serving
    - **Why Missing**: Performance improvement for pipeline parallelism
    - **Should Include**: Large Scale Serving section if metrics available

### Hardware & Performance

16. **Bias Handling in CPU FusedMoE** (#26289)
    - Decision: Include
    - Impact: "CPU FusedMoE kernel now supports bias handling"
    - Category: Hardware & Performance
    - **Why Missing**: Feature enhancement for CPU MoE inference
    - **Should Include**: Hardware & Performance (ARM/CPU section)

17. **SwigluOAI for CPU FusedMoE** (#26347)
    - Decision: Include
    - Impact: "Adds SwigluOAI activation support to CPU MoE kernels"
    - Category: Hardware & Performance
    - **Why Missing**: CPU performance - extends CPU MoE kernel capabilities
    - **Should Include**: Hardware & Performance (ARM/CPU section)

18. **Top-k Logits Torch Op for DS3.2** (#25945)
    - Decision: Include
    - Impact: "Performance optimization for DeepSeek 3.2 top-k operation"
    - Category: Hardware & Performance
    - **Why Missing**: Optimized top-k kernel for DeepSeek 3.2
    - **Should Include**: Hardware & Performance (DeepSeek optimizations)

19. **Gather Indexer K Quant Cache Kernel** (#25931)
    - Decision: Include
    - Impact: "New kernel for DeepSeek indexer K-cache performance"
    - Category: Hardware & Performance
    - **Why Missing**: Performance kernel for DeepSeek model KV cache
    - **Should Include**: Hardware & Performance (DeepSeek optimizations)

20. **Batch Invariant Dimension Extensions** (#27489)
    - Decision: Include
    - Impact: "Extends batch invariant support to additional tensor dimensions"
    - Category: Hardware & Performance
    - **Why Missing**: Extends batch invariant feature
    - **Should Include**: Hardware & Performance (Blackwell section)

21. **Same FusedMoE Configs for All H200** (#23642)
    - Decision: Include
    - Impact: "Unifies MoE kernel configs for all H200 devices for consistent performance"
    - Category: Hardware & Performance
    - **Why Missing**: Performance optimization for H200 hardware
    - **Should Include**: Hardware & Performance (H200/B200 section)

### Quantization

22. **xgrammar Backend String Format Fix** (#27253)
    - Decision: Include
    - Impact: "Fixed structured output to accept previously denied valid string formats"
    - Category: API & Frontend
    - **Why Missing**: Bug fix enabling broader structured output format support
    - **Should Include**: API & Frontend

### Configuration & CLI

23. **Batch Invariance Rename for Simplicity** (#26855)
    - Decision: Include
    - Impact: "Simplifies batch invariance configuration with clearer environment variable names"
    - Category: API & Frontend
    - **Why Missing**: UX improvement that makes batch invariance easier to use
    - **Should Include**: API & Frontend

24. **Failed Request Count Display in Benchmark** (#26478)
    - Decision: Include
    - Impact: "Benchmark tool now displays failed request counts"
    - Category: API & Frontend
    - **Why Missing**: User-facing CLI enhancement
    - **Should Include**: API & Frontend (CLI section)

25. **Benchmark Warmup** (#26943)
    - Decision: Borderline
    - Impact: "Benchmark serving now includes warmup phase"
    - Category: API & Frontend
    - **Why Missing**: Affects benchmark utility behavior
    - **Should Include**: API & Frontend (CLI section) if significant

26. **Set Type Support in CLI** (#27031)
    - Decision: Borderline
    - Impact: "Adds support for set type in CLI argument generation"
    - Category: API & Frontend
    - **Why Missing**: Small CLI UX improvement
    - **Already Present**: Listed in release notes

27. **VLLM_DEBUG_DUMP_PATH Environment Variable** (#25651)
    - Decision: Borderline
    - Impact: "New environment variable for debugging torch.compile issues"
    - Category: API & Frontend
    - **Why Missing**: Debugging feature for developers
    - **Should Include**: API & Frontend if user-facing

### Dependencies & Infrastructure

28. **Ubuntu 22.04 Base Image Update** (#26065)
    - Decision: Include
    - Impact: "Updates Docker base image from Ubuntu 20.04 to 22.04"
    - Category: Dependencies
    - **Why Missing**: Important for Docker users; newer OS version
    - **Should Include**: Dependencies section

## MEDIUM PRIORITY - Borderline Features to Reconsider

### Engine Core & Performance

1. **KV Cache Scale Setup Fix** (#27490)
   - Decision: Borderline
   - Impact: "Fixes potential correctness issue in kv cache scaling"
   - **Reason**: Bug fix that may affect model output correctness
   - **Recommendation**: Include if this was a critical correctness issue

2. **FlashMLA Sparse Attention Registration** (#26441)
   - Decision: Borderline
   - Impact: "Enables FlashMLA sparse attention support"
   - **Reason**: May enable new functionality but unclear if user-facing
   - **Recommendation**: Check PR #26441 to determine user impact

3. **CUDA Graph Piecewise Edits** (#24215)
   - Decision: Borderline
   - Impact: "CUDA graph improvements may affect performance"
   - **Reason**: CUDA graph improvements unclear if user-visible
   - **Recommendation**: Check PR for performance metrics

4. **Patched Fused Matmul Reduce Scatter** (#26604)
   - Decision: Borderline
   - Impact: "Enables fused matmul+reduce_scatter kernel in torch.compile"
   - **Reason**: Performance optimization for TP compiled models
   - **Recommendation**: Include if this provides measurable speedup

5. **Startup Logging Optimizations** (#26601, #26740)
   - Decision: Borderline (both)
   - Impact: "Improved startup logging output"
   - **Reason**: Logging improvements can enhance UX
   - **Recommendation**: Include if this significantly improves startup experience

6. **NIXL Side Port Conflict Fix** (#25056)
   - Decision: Borderline
   - Impact: "Fixes port conflict between NIXL and KV-event ZMQ"
   - **Reason**: Bug fix for deployment issue in disaggregated serving
   - **Recommendation**: Include if this was blocking NIXL deployments

7. **Lazy Import FlashInfer** (#26977)
   - Decision: Borderline
   - Impact: "Reduced startup time through lazy loading of FlashInfer"
   - **Reason**: Startup time optimization
   - **Recommendation**: Include if startup time reduction is significant

8. **Inductor Graph Partition Splitting Ops** (#25845)
   - Decision: Borderline
   - Impact: "Improved torch.compile graph partitioning behavior"
   - **Reason**: Internal torch.compile improvement
   - **Recommendation**: Skip unless measurable user impact

9. **Unwrap Fused Marlin MoE Custom Op** (#26739)
   - Decision: Borderline
   - Impact: "Enables torch.compile support for Marlin MoE quantization"
   - **Reason**: torch.compile compatibility for quantized MoE
   - **Recommendation**: Include as it expands torch.compile compatibility

10. **AOT Compile Respect VLLM_DISABLE_COMPILE_CACHE** (#27698)
    - Decision: Borderline
    - Impact: "AOT compile now respects VLLM_DISABLE_COMPILE_CACHE flag"
    - **Reason**: Configuration flag consistency
    - **Recommendation**: Include as it fixes configuration behavior

### Model-Specific Optimizations (Without Metrics)

11. **DeepSeek v3.2 top_k_per_row Optimization** (#26763)
    - Decision: Borderline
    - **Reason**: Model-specific optimization without metrics
    - **Recommendation**: Group with other DeepSeek optimizations or include in "Notes and Uncertainties"
    - **Already Present**: Listed in release notes DeepSeek section

12. **DeepSeek Indexer Prefill Chunking** (#25999)
    - Decision: Borderline
    - **Reason**: Model-specific optimization unclear impact
    - **Already Present**: Listed in release notes DeepSeek section

13. **DeepSeek CUDA Indexer K Cache Gather** (#26456)
    - Decision: Borderline
    - **Reason**: Kernel optimization likely improving performance
    - **Already Present**: Listed in release notes DeepSeek section

14. **DeepSeek MLA Cache Kernel Improvements** (#26132)
    - Decision: Borderline
    - **Reason**: Performance improvement but no specific metrics
    - **Already Present**: Listed in release notes DeepSeek section

15. **Qwen3VL Optimizations** (#26496, #26426, #26647, #26486)
    - Decision: Borderline (all)
    - **Reason**: Multiple Qwen3VL optimizations without metrics
    - **Recommendation**: Group together in "Notes and Uncertainties"
    - **Already Present**: Listed in "Notes and Uncertainties"

16. **MTP Predictor D2H Operation Removal** (#27643)
    - Decision: Borderline
    - Impact: "Improves MTP performance by eliminating device-to-host operations"
    - **Reason**: Could be significant perf improvement for MTP
    - **Recommendation**: Check PR for metrics; include if significant

### Hardware & Platform

17. **CPU Batch Reorder Refinement** (#26096)
    - Decision: Borderline
    - Impact: "Performance improvement for CPU attention backend batch reordering"
    - **Reason**: CPU performance improvement without metrics
    - **Recommendation**: Include in CPU section if notable

18. **ARM CPU Utilization Fix** (#27415)
    - Decision: Borderline
    - Impact: "Fixes CPU utilization issue with VLLM_CPU_OMP_THREADS_BIND on AArch64"
    - **Reason**: Could significantly affect ARM CPU utilization
    - **Recommendation**: Include as it fixes performance issue
    - **Already Present**: Listed in release notes

19. **RISC-V torch.compile Disable** (#26693)
    - Decision: Borderline
    - Impact: "Compatibility fix for RISC-V CPU platform"
    - **Reason**: Platform compatibility but is a workaround
    - **Recommendation**: Skip unless RISC-V is officially supported platform

20. **Qwen3 MoE ROCm Crash Fix** (#26192)
    - Decision: Borderline
    - Impact: "Fixes crashes for Qwen3 MoE models (235B, 30B) on ROCm"
    - **Reason**: Fixes critical crashes for large models on ROCm
    - **Recommendation**: Include as it fixes blocking issue for ROCm users

21. **MI308X Device ID Addition** (#27623)
    - Decision: Borderline
    - Impact: "Adds support for MI308X GPU"
    - **Reason**: Adds device ID for new GPU
    - **Recommendation**: Skip if just a mapping without functional changes

22. **Llama 4 Vision RoPE AMD Fix** (#26790)
    - Decision: Borderline
    - Impact: "Fixes Llama 4 Vision rotary embeddings on AMD/ROCm"
    - **Reason**: Platform-specific fix
    - **Recommendation**: Skip as minor platform fix

23. **Kernel Tuning Configs** (Multiple PRs)
    - Examples: #26268, #25858, #26818, #26887
    - Decision: Borderline (all)
    - **Reason**: Model-specific hardware tuning without metrics
    - **Recommendation**: Skip unless significant documented performance gains

### API & Frontend

24. **Tool JSON Parsing Error Retry** (#27675)
    - Decision: Borderline
    - Impact: "Improved reliability for tool calling with automatic retry"
    - **Reason**: Error handling enhancement for tool calling
    - **Recommendation**: Include as it improves reliability

25. **Chat Template Kwargs Caching** (#26227)
    - Decision: Borderline
    - Impact: "Performance optimization for chat template processing"
    - **Reason**: Caching optimization unclear magnitude
    - **Recommendation**: Skip unless significant performance impact

26. **is_reasoning_end Performance** (#25735)
    - Decision: Borderline
    - Impact: "Performance optimization for reasoning model token detection"
    - **Reason**: Performance improvement unclear magnitude
    - **Recommendation**: Skip unless significant impact

27. **Pooling API Polish** (#25524)
    - Decision: Borderline
    - Impact: "API improvements and documentation for pooling/encoding endpoint"
    - **Reason**: API polish alongside documentation
    - **Recommendation**: Check if user-facing API changes beyond docs

28. **Array Support in Tool Messages** (#25593)
    - Decision: Borderline
    - Impact: "Support for array values in tool message content"
    - **Reason**: Tool calling enhancement
    - **Recommendation**: Include as it expands tool calling capabilities

29. **Structure_Tag for CoT Tool Calling** (#25515)
    - Decision: Borderline
    - Impact: "Structure tag support for tool calls in CoT"
    - **Reason**: Niche feature for tool calling in CoT
    - **Recommendation**: Skip as very niche

30. **Multimodal Cache Stats Logging** (#26285)
    - Decision: Borderline
    - Impact: "Improved logging of multimodal cache statistics"
    - **Reason**: Observability enhancement
    - **Recommendation**: Skip as minor observability improvement

31. **Nested Dict in hf_overrides** (#25727)
    - Decision: Borderline
    - Impact: "Enhanced configuration flexibility with nested dicts"
    - **Reason**: Configuration enhancement unclear magnitude
    - **Already Present**: Listed in release notes

### Dependencies

32. **Flash Attention Version Bump** (#25537)
    - Decision: Borderline
    - Impact: "Updated flash-attention dependency version"
    - **Reason**: Dependency bump may include improvements
    - **Recommendation**: Check PR for changes; include if significant

33. **FlashMLA Bump** (#27354)
    - Decision: Borderline
    - Impact: "Updated FlashMLA dependency version"
    - **Reason**: Dependency update impact depends on changes
    - **Recommendation**: Check PR for changes

34. **Run:ai GCS Package Support** (#24909)
    - Decision: Borderline
    - Impact: "Adds GCS package support for Run:ai model streaming"
    - **Reason**: Enables GCS storage backend for Run:ai
    - **Recommendation**: Skip as specific to Run:ai integration

35. **NIXL Non-CUDA Install Script** (#25959)
    - Decision: Borderline
    - Impact: "Installation support for NIXL on non-CUDA platforms"
    - **Reason**: Installation improvement for specific scenario
    - **Recommendation**: Skip as deployment-specific

### Quantization

36. **Cambricon MLU Documentation** (#25942)
    - Decision: Borderline
    - Impact: "Documentation for Cambricon MLU hardware"
    - **Reason**: May indicate new hardware support
    - **Recommendation**: Verify if actual hardware support was added

### Large Scale Serving

37. **NIXL Updates** (#25844)
    - Decision: Borderline
    - Impact: "Updates to NIXL distributed serving system"
    - **Reason**: Vague title - need to check PR for specifics
    - **Recommendation**: Check PR #25844 for specific user-facing changes

38. **NIXL KV Block Eviction Timeout** (#25897)
    - Decision: Borderline
    - Impact: "Increased default timeout for KV block eviction"
    - **Reason**: Default tuning parameter change
    - **Recommendation**: Skip as internal tuning

39. **P/D Dynamic KV Output Aggregator** (#26734)
    - Decision: Borderline
    - Impact: "Dynamic buffer sizing for KV output aggregation"
    - **Reason**: Performance optimization internal tuning
    - **Recommendation**: Skip as internal parameter

40. **Shm_broadcast Out-of-band Buffers** (#26961)
    - Decision: Borderline
    - Impact: "Optimization for distributed communication"
    - **Reason**: Internal optimization unclear user-visible gain
    - **Recommendation**: Skip unless measurable performance gain

41. **DP+EP and KV Connector Usage Stats** (#26836)
    - Decision: Borderline
    - Impact: "Usage statistics and monitoring for DP+EP and KV Connector"
    - **Reason**: Metrics feature for distributed serving
    - **Already Present**: Listed in release notes

42. **Qwen3-VL Video Token Calculation** (#25557)
    - Decision: Borderline
    - Impact: "Improved video token calculation for Qwen3-VL"
    - **Reason**: Affects video handling and memory profiling
    - **Recommendation**: Skip unless significant user-facing impact

### Mamba Models

43. **Mamba2 Chunk-Aligned** (#24683)
    - Decision: Borderline
    - Impact: "Memory alignment optimization for Mamba2"
    - **Reason**: Implementation change unclear benefits
    - **Recommendation**: Skip unless measurable improvement

44. **Mamba Block Size Parameter** (#27289)
    - Decision: Borderline
    - Impact: "New configuration parameter mamba_block_size"
    - **Reason**: Configuration option for advanced users
    - **Already Present**: Listed in release notes

### Model Support

45. **PaliGemma/Gemma3-MM Revert** (#27309)
    - Decision: Include
    - Impact: "Restores custom implementations for PaliGemma and Gemma3-MM"
    - **Reason**: Reverting implementations can affect behavior
    - **Already Present**: Listed in release notes

46. **Gemma3 GGUF Fix** (#26189)
    - Decision: Borderline
    - Impact: "Enables GGUF quantization support for Gemma3"
    - **Reason**: Bug fix that enables quantization format
    - **Recommendation**: Include if previously broken for users

47. **Nested TensorSchema Structures** (#26212)
    - Decision: Borderline
    - Impact: "Enables nested structure support in tensor schema"
    - **Reason**: May enable new capabilities unclear if user-facing
    - **Recommendation**: Skip unless directly user-facing

48. **PatchEmbed Conv3d to Linear** (#27418)
    - Decision: Borderline
    - Impact: "Fixed multimodal model implementation"
    - **Reason**: Bug fix may affect correctness/performance
    - **Recommendation**: Check PR to determine significance

49. **PaliGemma/Gemma3-MM Always Transformers Backend** (#26715)
    - Decision: Borderline
    - Impact: "Backend implementation change"
    - **Reason**: Backend change may affect behavior
    - **Recommendation**: Check if this has user-visible impact (Note: reverted by #27309)

### Engine Core Features

50. **Publisher Default ZMQ in KV Event** (#26915)
    - Decision: Borderline
    - Impact: "Changed default publisher to ZMQ for KV event configuration"
    - **Reason**: Default configuration change for KV connector users
    - **Recommendation**: Include if this changes behavior for KV connector users

51. **Prefix Cache Hit Rate Metric Fix** (#25787)
    - Decision: Borderline
    - Impact: "Improves accuracy of prefix cache hit rate metric"
    - **Reason**: Metrics accuracy improvement
    - **Recommendation**: Skip as minor observability improvement

52. **Qwen2.5 VL VisionBlock torch.compile Disable** (#27760)
    - Decision: Borderline
    - Impact: "Temporary workaround disabling torch.compile for Qwen2.5 VL"
    - **Reason**: Temporary fix may affect performance
    - **Recommendation**: Include as it affects Qwen2.5 VL users

53. **Context Parallel 4D View Robustness** (#26509)
    - Decision: Borderline
    - Impact: "Improves robustness of Context Parallel attention"
    - **Reason**: Fixes CP edge cases with 4D tensors
    - **Recommendation**: Skip unless commonly encountered

54. **RMSNorm Substitution for Transformers** (#26353)
    - Decision: Borderline
    - Impact: "RMSNorm optimization for Transformers backend"
    - **Reason**: Performance optimization unclear magnitude
    - **Recommendation**: Skip unless significant impact

55. **Kernel Override Determinism** (#25603)
    - Decision: Borderline
    - Impact: "Deterministic execution support for kernel overrides"
    - **Reason**: Adds determinism support unclear scope
    - **Recommendation**: Skip unless important for reproducibility

56. **Process Weights After Loading Hook** (#26870)
    - Decision: Borderline
    - Impact: "New hook for custom weight processing"
    - **Reason**: Extension point for advanced users/plugins
    - **Recommendation**: Skip as limited general user impact

57. **Kernel Loading from Other Place** (#25823)
    - Decision: Borderline
    - Impact: "Potential extensibility for loading kernels from external sources"
    - **Reason**: Could enable custom kernel loading
    - **Recommendation**: Skip unless exposed to users

58. **Bookkeeping Numpy View Update** (#27618)
    - Decision: Borderline
    - Impact: "Minor bookkeeping optimization"
    - **Reason**: Bookkeeping optimization unclear impact
    - **Recommendation**: Skip as minor internal optimization

## VERIFICATION NEEDED

The following features need PR verification to determine if they should be included:

1. **#26441** - FlashMLA Sparse Attention - check if user-facing
2. **#24215** - CUDA graph piecewise edits - check for performance metrics
3. **#26604** - Fused matmul reduce scatter - check for TP performance gains
4. **#26977** - Lazy FlashInfer import - check startup time improvement
5. **#25845** - Inductor partition splitting ops - check user impact
6. **#27643** - MTP predictor d2h removal - check for MTP performance metrics
7. **#26192** - Qwen3 MoE ROCm crash - verify if critical fix
8. **#25524** - Pooling API polish - check for API changes beyond docs
9. **#25844** - NIXL updates - check for specific user-facing changes
10. **#26189** - Gemma3 GGUF - verify if this was blocking users
11. **#27418** - PatchEmbed fix - check significance
12. **#27760** - Qwen2.5 VL torch.compile disable - verify impact
13. **#26739** - Unwrap fused Marlin MoE - check torch.compile compatibility impact

## Summary

### Verification Results
After cross-checking with the release notes:
- **Already Present**: 17 features initially flagged as missing are actually included
- **Truly Missing**: Approximately 15-18 high-priority features marked "Include"
- **Borderline to Review**: ~45 features that may or may not warrant inclusion

### High Priority Missing (Verified Absent): ~18 features

**Breaking Changes & Deprecations:**
- #26333: LLM.set_tokenizer deprecation
- #27551: merge_by_field_config=False deprecation
- #25866: MotifForCausalLM model removal
- #23046: Cascade attention default change

**Engine Core Features:**
- #19482: Rejection sampling logit processors
- #26060: Speculative decoding logprobs support
- #24947: Request state statistics in RequestOutput
- #22650: FusedMoE support for Transformers backend
- #25322: Pooling classes for Transformers backend
- #24446: Re-enable prefill at max model length (different from #26168)
- #27592: HMA allocator + connector stability fix

**Large Scale Serving:**
- #27230: Run:ai distributed streamer integration
- #25984: FlashInfer-MLA speculative decoding (may overlap with #26541)
- #25109: Eagle head CUDA graph support

**Hardware & Performance:**
- #26289: CPU FusedMoE bias handling
- #26347: CPU FusedMoE SwigluOAI activation
- #25945: DeepSeek 3.2 top-k torch op
- #25931: DeepSeek indexer K-cache kernel
- #27489: Batch invariant dimension extensions
- #23642: Unified H200 FusedMoE configs

**Quantization & Structured Output:**
- #27253: xgrammar string format fix

**Dependencies:**
- #26065: Ubuntu 22.04 base image update

### Medium Priority (Borderline - Needs PR Review): ~13 features
Features that could be significant but need PR verification:
1. #26441 - FlashMLA sparse attention
2. #26604 - Fused matmul reduce scatter
3. #26977 - Lazy FlashInfer import
4. #26739 - Unwrap fused Marlin MoE (torch.compile compatibility)
5. #27698 - AOT compile VLLM_DISABLE_COMPILE_CACHE respect
6. #27643 - MTP predictor d2h removal
7. #26192 - Qwen3 MoE ROCm crash fix
8. #27760 - Qwen2.5 VL torch.compile disable
9. #26189 - Gemma3 GGUF quantization fix
10. #27418 - PatchEmbed Conv3d to Linear fix
11. #25844 - NIXL updates (vague title)
12. #27490 - KV cache scale setup (correctness fix)
13. #24215 - CUDA graph piecewise edits

### Recommendation
The release notes are comprehensive and capture most significant features. The truly missing items are approximately 18 features, most notably:
1. Several breaking changes/deprecations that should be in Breaking Changes section
2. A few important engine core features (rejection sampling, spec decode logprobs, FusedMoE for Transformers)
3. CPU MoE enhancements
4. Run:ai integration
5. Infrastructure updates (Ubuntu 22.04, stability fixes)

The borderline items are appropriately handled - most are either already mentioned in "Notes and Uncertainties" or are internal optimizations without clear metrics.
