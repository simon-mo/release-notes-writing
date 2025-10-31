# vLLM v0.11.1 Release Notes Highlights (DRAFT)

This release contains 537 commits from [contributor count TBD] contributors!

**Breaking Changes:**
- **PyTorch 2.9.0 upgrade** (#24994): Requires Python 3.10+ minimum, CUDA 12.9 support
- **Python 3.9 support removed** (#26416): Python 3.10 is now the minimum required version
- **Environment variable changes**: `VLLM_ALL2ALL_BACKEND` → `--all2all-backend` CLI flag (#26732), `HUGGING_FACE_HUB_TOKEN` deprecated in favor of `HF_TOKEN` (#27020)
- **CompilationConfig deprecations**: `use_inductor` → `backend` parameter (#26113), `compilation_level` → `compilation_mode` (#26355)
- **LoRA bias support removed** (#25807)
- **Environment variable removal**: `VLLM_DISABLE_PAD_FOR_CUDAGRAPH` removed (#26743)
- **Require explicit flag for loading prompt embeds** (#27204)
- **FlashInfer sampler disabled by default** (#26859)
- **AutoAWQ deprecation notice** (#26820)

### Model Support
* **New model families**: DeepSeek-V3.2 (#25896), MiniMax-M2 (#27535), Ouro (#27794), Bee-8B (#27012), FlexOlmo (#24923), Nemotron Nano V2 VL with EVS video support (#27107), LightOnOCR (#26916), ModernBertForTokenClassification (#26340), Lfm2Moe (#26344), Deepseek-OCR (#27247), Kimi Linear (#27809)
* **Embedding model support**: CLIP embeddings (#26010), Siglip embeddings (#27324), Siglip2 (#27566), SPLADE-v3 BERT-based sparse embeddings (#26339)
* **Model features**: Qwen3-VL text-only mode (#26000), MoE support for NemotronH (#25863), Configurable max tiles for Nano 2 VL (#26403), EVS support for Nano Nemotron VL (#26269)
* **Reasoning and tool calling**: DeepSeek-V3.1 reasoning parser (#25589), Ernie45 reasoning and tool parsers (#25027), OLMo 3 reasoning parser (#26054) and tool parser (#26143), Qwen3-Omni MoE thinker (#25550)
* **Speculative decoding**: EAGLE-3 for Qwen3 MoE (#26485), Eagle/Eagle3 multimodal support (#22872), Llama3 Eagle3 head with Llama4 verifier (#25961), Eagle3 multiple hidden layers support (#26164)
* **Performance**: EAGLE 3 speedup fix achieving 32% improvement over EAGLE 1 on MTBench (#25916), shared experts overlap optimization for all models with shared experts (#26145)
* **Breaking changes**: PaliGemma and Gemma3-MM backend changes (#26715, #27309), removal of MotifForCausalLM (#25866), deprecation of `merge_by_field_config=False` (#27551)

### Engine Core
* **Async scheduling**: Support for external launcher mode (#27394), logprobs compatibility (#27615), performance improvements removing CPU→GPU sync (#27455)
* **Prefix caching**: Support with prompt embeds (#27219), LoRA name consistency for KV-cache hashing (#27211)
* **KV cache**: CPU offloading on CUDA-like platforms (#27770), block reuse optimization reducing GC overhead (#24964)
* **Configuration**: Relaxed LoRA max rank constraint (#26461), decode at full context length (max model length) (#26168), `mamba_block_size` parameter for hybrid models (#27289)
* **LoRA**: CUDA graph specialization (#25914), multi-LoRA kernel config loading from JSON (#26319), LoRA support for OPT models (#25717)
* **torch.compile**: Attention and allreduce fusion without custom ops (#24604), FP8 fusion without custom ops (#27146), AOT compilation support (#24274), standalone_compile re-enabled (#27460), sequence parallelism without manual configuration (#26681)
* **Observability**: Prometheus metrics for engine sleep/wake state (#24176), KV connector prefix cache hit rate metrics (#26245), plugin support for custom StatLoggerBase implementations (#22456), num_cached_tokens for PoolingRequestOutput (#27378)
* **Mamba/Hybrid models**: Mamba2 automatic prefix caching (#25752), decouple kernel block size from KV page size (#24486)

### Hardware & Performance
* **NVIDIA Blackwell**: GPU family support (#24673), batch invariant optimizations for R1 TP 8 (#27229, #27127), FlashInfer batch invariant kernel override (#25769, #26373), DeepSeek-v3 batch invariant on 8xH100 (#26609)
* **NVIDIA Hopper**: E8M0 enabled by default for DeepGEMM with 5% E2E throughput improvement (#26197)
* **NVIDIA H200/B200**: DeepSeek MoE EP8 FusedMoE configs (#26331), Llama 4 MoE configs with TP=4/8 tuning (#26837)
* **NVIDIA RTX 5090**: FlashInfer FP4 MoE support (#26669)
* **AMD ROCm**: FlexAttention backend support (#26439), CompressedTensorsWNA16 support (#27187), FP4 MoE CK kernel (#26545), DeepSeek shared experts fusion (#24097), Flash Attention support for Qwen models (#24642), AMD Ryzen AI MAX/AI 300 Series support (#25908), MI308X device ID support (#27623)
* **Intel XPU**: IPEX 2.8 release (#27735), NIXL upgrade removing CUDA dependency (#26570)
* **Intel HPU**: Block size 256 support (#26883)
* **ARM/AArch64**: CPU Docker pipeline support (#26931), default oneDNN/ACL dispatch with weight prepack acceleration (#25948, #27183), CPU utilization fix (#27415)
* **GB200 platform**: Configuration for large EP deployment (#27328)
* **MLA backends**: TensorRT-LLM prefill backend for DeepSeek models (#26397), CUTLASS MLA performance tuning (#26846), decode full-graph support (#26313), FlashMLA speculative decoding (#26541), FlashInfer FP8-qkv support with TRTLLM sinks attention (#25674)
* **Decode Context Parallel (DCP)**: Multi-token prefill support with FA3 (#25049), GQA support (#24864)
* **Performance optimizations**: Qwen3-next gated RMSNorm speedup (#26207), MTP speedup via bool mask to index_select (#26437), concurrent shared/selected experts execution in FusedMoE (#26440, #27578), reshape_and_cache CUDA kernel optimization (#25955), GPU-CPU sync reductions (#25884, #26112), DeepGEMM warmup speedup with heuristics (#25619), fused topk softmax kernel for float cast and renormalize (#26717), MTP predictor refactor avoiding d2h operations (#27643), combo kernel for QK-norm and QK-rope fusion (#26682), vectorized RMS norm variance (#26234)
* **DeepSeek-specific**: DeepSeek v3.2 top_k_per_row optimization (#26763), indexer prefill chunking (#25999), CUDA indexer k cache gather (#26456), MLA cache kernel performance improvement (#26132), DeepGEMM update (#25871)

### Large Scale Serving & Performance
* **Data Parallelism (DP)**: Support for DP>1 when world_size > num_gpus (#26367), Ray DP pack strategy support (#23849), Marlin kernels with GPTOSS DP/EP (#25488, #25997)
* **Disaggregated serving**: CUDA-to-CPU KV connector (#24690), KV load failure recovery (#19330, #26171), hybrid allocator + KV cache connector (#25712), KV connector metrics to Prometheus/Grafana (#26811), usage statistics for DP+EP and KV connector (#26836)
* **NIXL**: MLA cache support for different latent dimensions (#25902), heterogeneous TP support (HND prefill to NHD decode) (#27140, #26556), metrics exposure (#25388), improved debug logging (#25665), host buffer support for TP_ratio > 1 on XPU (#27140)
* **Expert Parallelism**: Ernie 4.5 MoE EPLB support (#22100), Transformers backend support (#26162) with load balancing (#26287)

### Quantization
* **New quantization formats**: GPTQv2 for low-bit and asymmetric quantization (#26092), MXFP6 and mixed MXFP6-MXFP4 (#21166), QuTLASS backend support (#24440)
* **FP4/NVFP4**: Faster TRTLLM NVFP4 MOE weight loading with fixed K/V scale loading for MLA (#25968), MoE K%16==0 constraint removal (#26891), FlashInfer TRTLLM throughput kernel (#26714), cuDNN FP4 GEMM via FlashInfer (#26107)
* **MoE LoRA**: FusedMoE LoRA kernel support (#21229), FP16 support (#27468), split_K implementation (#27291)
* **auto_round**: Regex support for format (#24024), mixed-bit quantization (#23812)
* **Marlin**: GEMM kernels for RTN quantization (#26051)
* **torchao**: Regex support for ModuleFqnToConfig (#26001), safetensors integration (#25969), RL online quantization (#23014)
* **AWQ**: Automatic `modules_to_not_convert` inference (#26909)
* **Granite 4.0**: Quark quantization support (#26944)

### API & Frontend
* **New endpoints**: Anthropic API /v1/messages endpoint support (#22627), `/classify` endpoint for classification tasks (from v0.9.0 #17032)
* **OpenAI API**: `input_messages` parameter in responses API (#26962), streaming function calls for harmony (#24317)
* **Embedding/Pooling enhancements**: FP16 embedding support (#26414), binary embedding response format (#27066), plugin pooling tasks (#26973), multi-vector retrieval (#25370), embedding API polish with better documentation (#25524), rerank endpoint benchmarking support (#26602)
* **CLI enhancements**: `vllm bench sweep` for parameter sweeps (#27639), `set` type support in CLI generation (#27031), benchmark warmup support (#26943), failed request count display (#26478)
* **Tool calling**: Array support in tool message content (#25593), error retry logic (#27675), Structure_Tag support for CoT (#25515), improved message serialization (#26620, #26728)
* **Configuration**: Chat template kwargs caching (#26227), filtering (#25794), `tokenize=False` enforcement (#27205), nested dict support in hf_overrides (#25727)
* **Multimodal**: Configurable MM profiling (#25631, #26200), memory profiling optimization (#25810), media domain restrictions for security (#25783), ViT backend decoupling from LM backend (#27061)
* **Error handling**: Better error messages for long prompts (#25724)
* **Security**: Constant-time API token validation preventing timing attacks (#25781), HTTP redirect security for media domains (#26035)

### Dependencies
* **Major updates**: PyTorch 2.9.0 with CUDA 12.9 support (#24994), Transformers v4.56.2 (#24638), FlashInfer 0.4.0 (#26326), Pydantic v2.12.0 with Python 3.13 improvements (#26481), xformers 0.0.32.post2 for PyTorch 2.9 (#27598, #27768)
* **CUDA support**: CUDA 12.8 precompiled wheel (#25782), FlashInfer default CUDA dependency (#26443)
* **Minor updates**: FlashInfer build script registration (#25782)

### V0 Deprecation
* **Removal of V0 components**: V0 executors (#27142), V0 workers (#25901), V0 metrics code (#27215), vestigial logits_processors.py (#27601), VLLM_USE_V1 from docs/scripts (#26336) and tests (#26341) and config module (#27784), QKVCrossParallelLinear implementation (#26475)
* **Multimodal**: All V0 conditions removed for mm embeddings merge (#25331)

### Borderline Commits for Human Evaluation
The following commits may warrant inclusion but require additional review or PR lookup for impact verification:

**Performance optimizations without specific metrics:**
- Qwen3VL optimizations: cu_seqlens on CPU (#26496), tensor validation speedup (#26426), position embed interpolation (#26647), pad→cat replacement (#26486), contiguous call removal (#27106)
- DeepSeek optimizations without metrics: #26763, #25999, #26456, #26132
- MoE tuning configs for specific hardware: Multiple commits for H100/H200/B200 with various models
- Lazy import FlashInfer (#26977)
- Cache environment variable checks for batch invariance (#26510)
- Out-of-band buffers in shm_broadcast (#26961)

**Bug fixes that may be significant:**
- KV cache scale setup fix (#27490)
- FlashMLA sparse attention registration (#26441)
- Context parallel attention robustness (#26509)
- LMCache connector fix (#27681)
- Qwen3 MoE crash fix on ROCm (#26192)

**Features with unclear user impact:**
- NIXL updates (#25844)
- RMSNorm substitution for Transformers backend (#26353)
- Kernel-override determinism (#25603)
- Various startup log optimizations (#26601, #26740)

**Dependency/compatibility updates:**
- FlashMLA bump (#27354)
- Gemma3 GGUF loading fix (#26189)
- TensorSchema nested structures (#26212)
