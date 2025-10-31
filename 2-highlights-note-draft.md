# vLLM Release Notes Highlights (DRAFT)

## Highlights

**NOTE: This release includes the complete removal of V0 engine.** V0 engine code including AsyncLLMEngine, LLMEngine, MQLLMEngine, attention backends, and all related components have been removed. All users must now use V1 engine.

### Model Support
* **New model families**: DeepSeek-V3.2-Exp (#25896), Qwen3-VL series (#24727), OLMo3 (#24534), LongCat-Flash (#23991), Dots OCR (#24645), Ling2.0 (#24627), CWM (mapped to Llama) (#25611)
* **Vision encoders**: RADIO vision encoder support (#24595), encoder-only models for Transformers backend (#25174)
* **New task support**: BERT token classification and Named Entity Recognition (NER) (#24872), multimodal-to-pooling task conversion (#24451)
* **Reasoning parsers**: SeedOSS reasoning parser (#24263)
* **Data parallel for VLM encoders**: InternVL (#23909), Qwen2-VL (#25445), Qwen3-VL (#24955)
* **Speculative decoding expansion**: EAGLE3 for MiniCPM3 (#24243) and GPT-OSS (#25246)
* **Model features**: Qwen3-VL text-only mode (#26000), EVS video token pruning (#22980), Mamba2 TP with quantization (#24593), MRoPE + YaRN support (#25384), Whisper on Intel XPU (#25123), LongCat-Flash-Chat tool calling (#24083)
* **Performance optimizations**: GLM-4.1V fused RMSNorm 916ms TTFT reduction (#24733), GLM-4 MoE shared fused MoE (#24849), Qwen2.5-VL CUDA sync removal (#24741), Qwen3-VL Triton MRoPE kernel (#25055), FP8 checkpoint support for Qwen3-Next (#25079)

### Engine Core
* **Dual-Batch Overlap (DBO)**: New overlapping computation mechanism for improved throughput (#23693), DeepEP high throughput and prefill support (#24845)
* **KV cache offloading**: Complete CPU offloading infrastructure with LRU management (#19848, #20075), worker-side support (#21448), offloading connector (#22595), configuration spec (#24251)
* **V1 engine features**: Prompt embeddings support (#24278), sharded state loading (#25308), sliding window for FlexAttention (#24089), LLM.apply_model API (#18465)
* **Hybrid allocator**: Pipeline parallel support (#23974), full attention with different hidden sizes (#25101)
* **Async scheduling**: Uniprocessor executor support (#24219)
* **Architecture changes**: Tokenizer group removal (#24078), shared memory for multimodal caching (#20452)
* **Attention enhancements**: Hybrid SSM/Attention model support in Triton kernel (#21197), FlashAttention 3 for Vision Transformers (#24347)
* **Performance**: FlashInfer RoPE implementation (#21126), fused Q/K RoPE operations (#24511, #25005), 8x overhead reduction for batch parallel N-gram spec decode (#24986), FlashInfer spec decode backend (#25196), model info caching for faster loading (#23558), avoid inputs_embeds copy unless needed (#25739)
* **LoRA**: Optimized weight loading (#25403)
* **Default behavior changes**: CUDA graph mode PIECEWISE ’ FULL_AND_PIECEWISE (#25444), Inductor standalone compile disabled by default (#25391)
* **torch.compile**: CUDA graph Inductor partition integration (#24281)

### Hardware & Performance
* **NVIDIA Hopper/Blackwell**: FP8 FlashInfer MLA decode (#24705), BF16 fused MoE for expert parallel (#25503)
* **DeepGEMM**: Enabled by default (#24462), 5.5% throughput improvement from contiguous layout fix (#24783)
* **New hardware support**: RISC-V 64-bit (#22112), non-x86 CPU fixes for ARM (#25166), ARM 4-bit fused MoE (#23809)
* **AMD ROCm**: ROCm 7.0 base update (#25178), GLM-4.5 MI300X tuning (#25703)
* **Intel XPU**: MoE DP accuracy fix (#25465)
* **MoE optimizations**: Shared expert overlap with combine (#24254), SiLU kernel for DeepSeek-R1 (#24054)
* **Distributed communication**: NCCL symmetric memory for all-reduce (#24532), symmetric memory enabled by default for TP (#25070)
* **Triton**: Sliding window attention optimization (#24390)

### Large Scale Serving & Performance
* **Data Parallelism**: torchrun launcher support (#24899), Ray placement groups by device key (#25026), Triton matmul-ogs kernels for DP/EP (#24588)
* **Expert Parallel Load Balancer (EPLB)**: Hunyuan V1 support (#23078), Mixtral support (#22842), static placement strategy (#23745), reduced inference overhead (#24573)
* **Disaggregated serving**: KV transfer metrics and aggregation (#22188), NIXL MLA cache latent dimension support (#25902)

### Quantization
* **FP8**: Per-token-group quantization for QuantFP8 (#24342), hardware-accelerated float to FP8 instruction (#24757), torch.compile KV cache fix (#22758), paged attention update (#22222)
* **FP4**: NVFP4 for dense models via FBGEMM (#25609), Gemma3 NVFP4/FP8 support (#22771), Llama 3.1 405B FP4 (#25135)
* **W4A8**: Faster preprocessing (#23972)
* **Compressed tensors**: Blocked FP8 for MoE (#25219)

### API & Frontend
* **OpenAI compatibility**: Prompt logprobs for all tokens (#24956), logprobs=-1 for full vocabulary (#25031), reasoning streaming events (#24938), Responses API MCP tools and headers (#24628, #24985), health endpoint returns 503 when engine dead (#24897)
* **Multimodal**: Media caching by UUID (#23950), image path input format (#25081)
* **Tool calling**: XML parser for Qwen3-Coder (#25028), Hermes-style special token handling (#25281)
* **CLI**: --enable-logging flag (#25610), improved --help formatting (#24903)
* **Configuration**: Engine-level arguments for speculative models (#25250), environment variable validation (#24761), NVTX profiling scopes (#25501), backward compatibility for guided decoding API (#25615, #25422)
* **Metrics**: V1 per-request TPOT histogram (#24015), deprecated gpu_ prefix metrics hidden (#24245), KV cache log units changed to GiB (#25204), log level to debug (#25479)
* **UX**: Removed misleading quantization warning (#25012)

### Dependencies
* **Major updates**: PyTorch 2.8 for CPU backend (#25652), FlashInfer 0.3.1 (#24470), CUDA 13 compatibility (#24599), ROCm 7.0 (#25178)

### V0 Deprecation (Breaking Changes)
* **Core engine removal**: AsyncLLMEngine (#25025), LLMEngine (#25033), MQLLMEngine (#25019), V0 core scheduler and block manager (#25321), V0 model runner and worker base (#25328), multiprocessing executor (#25329)
* **Component removal**: V0 attention backends (#25351), encoder-decoder support (#24907), output processor (#25320), sampling metadata (#25345), Sequence class and Sampler (#25332)
* **Interface cleanup**: V0 LoRA (#25686), async output processor and configs (#25334), MultiModalPlaceholderMap (#25366), sequence group methods (#25330), placeholder attention (#25510), input embeddings V0 logic (#25242), multimodal registry V0 methods (#25362), max_seq_len_to_capture (#25543), unused attention classes (#25541), hybrid model V0 code paths (#25400), attention backend name suffixes (#25489), compilation config fallbacks (#25675), default args function (#25409)
* **Symbol cleanup**: DeepGEMM old wrapper (#24902)

## Borderline Commits for Human Evaluation

The following commits may warrant inclusion but require human judgment:

1. **[Core] Force PIECEWISE CUDAGraph mode for encoder-decoder** (#25701) - Default behavior change but limited scope
2. **[Frontend] Skip `stop` in reasoning content** (#14550) - Behavior change for reasoning models
3. **[Kernel] Support DCP for Triton backend** (#25132) - Distributed checkpoint support
4. **[Model] MTP fallback to eager for DeepSeek v32** (#25982) - Fallback behavior change
5. **[NIXL][OOT platform] support nixl_connector with oot platform** (#25121) - Infrastructure change
6. **[OOT] Support sync_model_loading for OOT** (#25126) - Out-of-tree platform feature
7. **[P/D]`kv_output_aggregator` support heterogeneous** (#23917) - Infrastructure enhancement
8. **[Quantization] Add field to skip unquantized modules for GPTQ config** (#25455) - New GPTQ configuration
9. **[ROCm] Add skinny gemm bias support for dtypes fp16 bf16 fp8** (#24988) - ROCm hardware-specific feature
10. **[Spec Decode] Efficient padded speculation** (#24539) - Speculative decoding optimization
11. **[Spec Decoding]Support Spec Decoding Metrics in DP Mode** (#24049) - Metrics for DP mode
12. **[TPU] Deprecate `xm.mark_step` in favor of `torch_xla.sync`** (#25254) - TPU API deprecation
13. **[V1][Kernel] Add triton implementation for `reshape_and_cache_flash`** (#24503) - V1 kernel implementation
14. **Add VLLM_ENABLE_INDUCTOR_MAX_AUTOTUNE & VLLM_ENABLE_INDUCTOR_COORDINA&** (#25493) - Advanced compilation config
15. **allow disable flashinfer prefill** (#25276) - Configuration option
16. **Enable Allgather/ReduceScatter backend for NaiveAllToAll** (#23964) - Communication backend change
17. **feat: Add Grafana and Perces monitoring dashboards for vLLM** (#23498) - Monitoring tooling
18. **Force use C++17 globally to avoid compilation error** (#24823) - Build requirement change
19. **Mark prompt logprobs as incompatible with prompt embeds at API level** (#25077) - API validation
20. **Reinstate existing torch script** (#24729) - Reinstating previously removed feature
21. **Support mnnvl all2allv from Flashinfer** (#21003) - Advanced distributed feature
22. **Update num_tokens_across_dp to use nccl instead of gloo** (#24105) - Infrastructure change for DP
