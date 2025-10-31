# vLLM v0.11.1 Release Notes

This release contains 537 commits from [contributor count TBD] contributors!

## Breaking Changes

This release includes several breaking changes affecting dependencies, configuration, and API:

- **PyTorch 2.9.0 + Python 3.10 minimum** (#24994, #26416): Requires Python 3.10+ and includes CUDA 12.9 support. Python 3.9 is no longer supported.
- **Environment variables**: `HUGGING_FACE_HUB_TOKEN` deprecated → use `HF_TOKEN` (#27020); `VLLM_ALL2ALL_BACKEND` removed → use `--all2all-backend` CLI flag (#26732); `VLLM_DISABLE_PAD_FOR_CUDAGRAPH` removed (#26743)
- **CompilationConfig API changes**: `use_inductor` deprecated → use `backend` (#26113); `compilation_level` deprecated → use `compilation_mode` (#26355)
- **API deprecations**: `LLM.set_tokenizer()` method deprecated (#26333); `merge_by_field_config=False` parameter deprecated (#27551)
- **Model removals**: MotifForCausalLM model removed (#25866)
- **LoRA bias support removed** (#25807)
- **Prompt embeds require explicit flag** (#27204)
- **FlashInfer sampler disabled by default** (#26859)
- **AutoAWQ deprecation notice** (#26820)
- **Cascade attention re-enabled by default** (#23046)

## Highlights

### Model Support
* **New model families**: DeepSeek-V3.2-Exp (#25896), MiniMax-M2 (#27535), Ouro (#27794), Bee-8B (#27012), FlexOlmo (#24923), Nemotron Nano V2 VL with EVS video support (#27107), LightOnOCR (#26916), ModernBertForTokenClassification (#26340), Lfm2Moe (#26344), Deepseek-OCR (#27247), Kimi Linear (#27809)
* **Embedding models**: CLIP (#26010), Siglip (#27324), Siglip2 (#27566), SPLADE-v3 BERT-based sparse embeddings (#26339)
* **Model features**: Qwen3-VL text-only mode (#26000), MoE support for NemotronH (#25863), configurable max tiles for Nano 2 VL (#26403), EVS support for Nano Nemotron VL (#26269)
* **Reasoning and tool calling**: DeepSeek-V3.1 reasoning parser (#25589), Ernie45 reasoning/tool parsers (#25027), OLMo 3 reasoning parser (#26054) and tool parser (#26143), Qwen3-Omni MoE thinker (#25550)
* **Speculative decoding**: EAGLE-3 for Qwen3 MoE (#26485), Eagle/Eagle3 multimodal support (#22872), Llama3 Eagle3 head with Llama4 verifier (#25961), Eagle3 multiple hidden layers (#26164)
* **Performance**: EAGLE 3 fix achieving 33% speedup over EAGLE 1 on MTBench (from 4.32ms to 3.25ms per token, #25916), shared experts overlap optimization for models with shared experts (#26145)

### Engine Core
* **Async scheduling**: External launcher mode support (#27394), logprobs compatibility (#27615), CPU→GPU sync elimination (#27455)
* **Prefix caching**: Prompt embeds support (#27219), LoRA name consistency for KV-cache hashing (#27211), cascade attention re-enabled by default (#23046)
* **KV cache**: CPU offloading on CUDA-like platforms (#27770), block reuse optimization reducing GC overhead (#24964)
* **Configuration**: Relaxed LoRA max rank constraint (#26461), decode at max model length (#26168), prefill at max model length re-enabled (#24446), `mamba_block_size` parameter for hybrid models (#27289)
* **LoRA**: CUDA graph specialization (#25914), multi-LoRA kernel config from JSON (#26319), OPT model support (#25717)
* **Sampling**: Logit processors for rejection sampling in V1 (#19482)
* **torch.compile**: Attention/allreduce fusion without custom ops (#24604), FP8 fusion without custom ops (#27146), AOT compilation (#24274), standalone_compile re-enabled (#27460), sequence parallelism without manual config (#26681)
* **Observability**: Prometheus metrics for engine sleep/wake state (#24176), KV connector prefix cache hit rate (#26245), custom StatLoggerBase plugin support (#22456), num_cached_tokens in PoolingRequestOutput (#27378), request state statistics in RequestOutput (#24947)
* **Mamba models**: Mamba2 automatic prefix caching (#25752), kernel block size decoupling from KV page size (#24486)
* **Transformers backend**: FusedMoE support (#22650), pooling classes for embedding models (#25322)
* **Stability**: HMA allocator disabled when KV connector is active to prevent crashes (#27592)

### Hardware & Performance
* **NVIDIA Blackwell**: GPU family support with CUDA 12.9 (#24673), batch invariant optimizations for R1 TP 8 (#27229, #27127), FlashInfer batch invariant kernel override with additional dimensions (#25769, #26373, #27489), DeepSeek-v3 batch invariant on 8xH100 (#26609)
* **NVIDIA Hopper**: E8M0 enabled by default for DeepGEMM with 5.8% E2E throughput improvement (33.89 → 35.84 req/s, #26197)
* **NVIDIA H200/B200**: DeepSeek MoE EP8 FusedMoE configuration support (#26331), Llama 4 MoE configs with TP=4/8 tuning (#26837), unified H200 FusedMoE configs (#23642)
* **NVIDIA RTX 5090**: FlashInfer FP4 MoE support (#26669)
* **AMD ROCm**: FlexAttention backend (#26439), CompressedTensorsWNA16 (#27187), FP4 MoE CK kernel (#26545), DeepSeek shared experts fusion (#24097), Flash Attention for Qwen (#24642), AMD Ryzen AI MAX/AI 300 Series (#25908), MI308X device ID (#27623)
* **Intel XPU**: IPEX 2.8 release (#27735), NIXL upgrade removing CUDA dependency (#26570)
* **Intel HPU**: Block size 256 support (#26883)
* **ARM/AArch64**: CPU Docker pipeline (#26931), oneDNN/ACL default dispatch with weight prepack acceleration (#25948, #27183), CPU utilization fix (#27415), CPU FusedMoE bias handling (#26289), CPU FusedMoE SwigluOAI activation support (#26347)
* **GB200 platform**: Expert parallel deployment configuration (#27328)
* **MLA backends**: TensorRT-LLM prefill backend for DeepSeek (#26397), CUTLASS MLA tuning (#26846), decode full-graph support (#26313), FlashMLA speculative decoding (#26541), FlashInfer FP8-qkv with TRTLLM sinks attention (#25674)
* **Decode Context Parallel (DCP)**: Multi-token prefill with FA3 (#25049), GQA support (#24864)
* **Performance optimizations**: Qwen3-next gated RMSNorm 1.42×-3.61× kernel speedup, ~1% E2E improvement on B200 (#26207), MTP 12% output token throughput improvement and 29% faster TTFT on 4×B200 (#26437), concurrent shared/selected experts in FusedMoE with 5.7% E2E speedup on 8×B200 (#26440, #27578), reshape_and_cache CUDA kernel 48-95% faster (#25955), GPU-CPU sync reductions (#25884, #26112), DeepGEMM warmup startup time improvement (#25619), fused topk softmax with 7% TTFT and 1.2% throughput improvement (#26717), MTP predictor d2h operation removal (#27643), fused QK-norm and QK-rope (#26682), vectorized RMS norm variance (#26234)
* **DeepSeek optimizations**: v3.2 top_k_per_row optimization (#26763), top-k logits torch op (#25945), indexer prefill chunking (#25999), CUDA indexer k cache gather kernel (#25931, #26456), MLA cache kernel improvements (#26132), DeepGEMM update (#25871)

### Large Scale Serving & Performance
* **Data Parallelism**: DP>1 support when world_size > num_gpus (#26367), Ray DP pack strategy (#23849), Marlin kernels with GPTOSS DP/EP (#25488, #25997), Run:ai distributed streamer integration (#27230)
* **Disaggregated serving**: CUDA-to-CPU KV connector (#24690), KV load failure recovery (#19330, #26171), hybrid allocator + KV cache connector (#25712), KV connector metrics in Prometheus/Grafana (#26811), DP+EP and KV connector usage statistics (#26836)
* **NIXL**: MLA cache with different latent dimensions (#25902), heterogeneous TP (HND prefill to NHD decode) (#27140, #26556), metrics exposure (#25388), debug logging improvements (#25665), host buffer for TP_ratio > 1 on XPU (#27140)
* **Expert Parallelism**: Ernie 4.5 MoE EPLB (#22100), Transformers backend support (#26162) with load balancing (#26287)
* **Speculative decoding**: EAGLE CUDA graph support (#25109), logprobs support (#26060), FlashInfer-MLA efficient spec decode (#25984)

### Quantization
* **New formats**: GPTQv2 for low-bit and asymmetric quantization (#26092), MXFP6 and mixed MXFP6-MXFP4 (#21166), QuTLASS backend (#24440)
* **FP4/NVFP4**: Faster TRTLLM NVFP4 MOE weight loading with MLA K/V scale fix (#25968), MoE K%16==0 constraint removal (#26891), FlashInfer TRTLLM throughput kernel (#26714), cuDNN FP4 GEMM via FlashInfer (#26107)
* **MoE LoRA**: FusedMoE LoRA kernel (#21229), FP16 support (#27468), split_K implementation (#27291)
* **auto_round**: Regex format support (#24024), mixed-bit quantization (#23812)
* **Marlin**: GEMM kernels for RTN quantization (#26051)
* **torchao**: Regex for ModuleFqnToConfig (#26001), safetensors integration (#25969), RL online quantization (#23014)
* **AWQ**: Automatic `modules_to_not_convert` inference (#26909)
* **Granite 4.0**: Quark quantization (#26944)

### API & Frontend
* **New endpoints**: Anthropic API `/v1/messages` (#22627)
* **OpenAI API**: `input_messages` parameter in responses API (#26962), streaming function calls for harmony (#24317)
* **Embedding/Pooling**: FP16 embedding support (#26414), binary embedding response format (#27066), plugin pooling tasks (#26973), multi-vector retrieval (#25370), rerank endpoint benchmarking (#26602), pooling classes for Transformers backend (#25322)
* **CLI**: `vllm bench sweep` for parameter sweeps (#27639), `set` type support (#27031), benchmark warmup (#26943), failed request count display (#26478)
* **Tool calling**: Array support in tool messages (#25593), error retry logic (#27675), Structure_Tag for CoT (#25515), improved message serialization (#26620, #26728)
* **Configuration**: Chat template kwargs caching (#26227) and filtering (#25794), `tokenize=False` enforcement (#27205), nested dict support in hf_overrides (#25727)
* **Multimodal**: Configurable MM profiling (#25631, #26200), memory profiling optimization (#25810), media domain restrictions (#25783), ViT backend decoupling (#27061)
* **Error handling**: Better error messages for long prompts (#25724)
* **Structured outputs**: xgrammar backend now accepts valid string formats previously denied (#27253)
* **Security**: Constant-time API token validation (#25781), HTTP redirect security for media domains (#26035)

### Dependencies
* **Major updates**: PyTorch 2.9.0 with CUDA 12.9 (#24994), Transformers v4.56.2 (#24638), FlashInfer 0.4.0 (#26326), Pydantic v2.12.0 with Python 3.13 improvements (#26481), xformers 0.0.32.post2 for PyTorch 2.9 (#27598, #27768)
* **CUDA support**: CUDA 12.8 precompiled wheel (#25782), FlashInfer as default CUDA dependency (#26443)
* **Docker**: Ubuntu 22.04 base image upgrade (#26065)

### V0 Deprecation
* **Component removal**: V0 executors (#27142), V0 workers (#25901), V0 metrics (#27215), vestigial logits_processors.py (#27601), VLLM_USE_V1 from docs/scripts/tests/config (#26336, #26341, #27784), QKVCrossParallelLinear (#26475)
* **Multimodal**: V0 conditions removed for mm embeddings merge (#25331)

## Notes and Uncertainties

The following items may warrant inclusion but require human evaluation:

**Performance optimizations without specific metrics:**
- Multiple Qwen3VL optimizations: #26496, #26426, #26647, #26486, #27106
- DeepSeek optimizations: #26763, #25999, #26456, #26132
- Hardware-specific MoE tuning configs
- FlashInfer lazy import (#26977)
- Batch invariance caching (#26510)

**Bug fixes that may be significant:**
- KV cache scale setup (#27490)
- FlashMLA sparse attention registration (#26441)
- Context parallel attention robustness (#26509)
- LMCache connector fix (#27681)
- Qwen3 MoE crash on ROCm (#26192)

**Features with unclear user impact:**
- NIXL updates (#25844)
- RMSNorm substitution for Transformers backend (#26353)
- Kernel-override determinism (#25603)
