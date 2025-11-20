# vLLM v0.11.1 Release Notes Highlights

**REVIEW NOTES FOR HUMAN VERIFICATION:**
- PR #27615 (async scheduling with logprobs): Claims 12.7% improvement but this number was not found in the PR description. Needs verification from test results or commit messages.
- Borderline section contains 81 items organized by impact level - review for inclusion decisions.
- All major breaking changes captured and marked clearly at the top.
- Performance numbers verified against PR descriptions where possible.

---

This release features approximately 537 commits!

**Breaking Changes:**
* Python 3.9 support dropped - minimum Python version now 3.10 (#26416)
* `use_inductor` parameter deprecated in CompilationConfig in favor of `backend` parameter (#26113, #26502)
* `compilation_level` renamed to `compilation_mode` in CompilationConfig (#26355)
* PaliGemma and Gemma3-MM now require Transformers backend instead of custom implementation (#26715, reverted in #27309 for TPU)
* LoRA bias support completely removed (#25807)
* Chat template application now enforces `tokenize=False` (#27205)
* Loading text and image embeddings now requires explicit flag (#27204)
* `merge_by_field_config=False` deprecated, will change to True in v0.12 (#27551)
* Benchmark `--endpoint-type` flag removed (documented v0.11.0 deprecation) (#26007)
* `LLM.set_tokenizer()` method deprecated (#26333)
* Environment variable `HUGGING_FACE_HUB_TOKEN` deprecated in favor of `HF_TOKEN` (#27020)

## Model Support

### New Model Families
* **DeepSeek-V3.2** (#25896) with indexer prefill chunking for longer contexts up to 32K (#25999)
* **Kimi Linear** (#27809) - hybrid attention model with 75% KV cache reduction and up to 6x throughput improvement for long-context tasks (up to 1M tokens)
* **FlexOlmo** (#24923)
* **LFM2-8B-A1B** (#26344) - hybrid MoE architecture for on-device inference
* **MiniMax-M2** (#27535)
* **Ouro** (#27794)
* **Bee-8B VLM** (#27012)
* **LightOnOCR** (#26916) - 1B parameter OCR vision-language model
* **Deepseek-OCR** (#27247)
* **ModernBertForTokenClassification** (#26340) - for NER and token classification
* **SPLADE-v3** (#26339) - sparse embedding model generating ~30K vocabulary-sized vectors
* **CLIP embeddings** (#26010) - text and image embedding generation
* **Siglip** (#27324) and **Siglip2** (#27566) embedding support
* **Nemotron Nano V2 VL** with EVS video support (#27107)
* **Qwen3-Omni MoE thinker** (#25550) - multimodal audio/video support

### Model Enhancements
* **NemotronH**: MoE support (#25863)
* **Qwen3-VL**: Text-only mode via `--limit-mm-per-prompt.image 0 --limit-mm-per-prompt.video 0` (#26000)
* **Nano Nemotron VL**: EVS (Efficient Video Sampling) support for token pruning (#26269)
* **DeepSeek-V3.1**: Reasoning parser support (#25589)
* **Ernie45**: Reasoning and tool calling parsers (#25027)
* **Olmo 3**: Reasoning parser with `<think>` tags (#26054), tool calling support with XML parsing (#26143)
* **Nano 2 VL**: Configurable max_num_tiles per-request or globally (#26403)
* **Llama 4**: Configurable max tiles; MoE configs for H200 TP=4/8 (#26837)
* **OPT**: LoRA support enabled (#25717)
* **Llama3 Eagle3**: Compatible with Llama4 verifier for speculative decoding (#25961)
* **Qwen3 MoE**: EAGLE-3 speculative decoding support (Qwen3-235B-A22B) (#26485)
* **Eagle3**: Multi-layer drafter support (#26164)
* **Qwen2.5-VL**: Eagle3 multimodal speculative decoding with 1.3x speedup (94.66→124.09 tok/s) (#22872)

### Model-Specific Performance
* **DeepSeek MLA**: 58% faster cache kernel (104.7→165.7M tok/s) (#26132)
* **DeepSeek V3.2**: 2.5x top_k_per_row speedup (#26763)
* **Qwen3-Next**: Gated RMSNorm 1% E2E throughput improvement (55.7k→56.2k tok/s), 3.6x at 262k tokens (#26207)
* **Qwen3-Next MTP**: 12% output throughput (15.9k→17.9k tok/s), 29% faster TTFT (5.6s→4.0s) (#26437)
* **Qwen3VL**: 1-2% TTFT improvement via CPU cu_seqlens computation (#26496); 15% speedup for fast_pos_embed_interpolate (#26647)
* **Qwen3-Next-80B FP8**: 5.7-5.8% throughput improvement on dual H100 (2,111→2,231 tok/s) (#26887)
* **Qwen VL (ROCm)**: 17-35% throughput improvement with Flash Attention RoPE (124.84→168.12 tok/s, 35% gain) (#24642)
* **GLM-4.6 (MI300X)**: 13.3-17.9% throughput improvement with Triton MoE tuning, 19.1% TTFT reduction (#27323)
* **GPT-OSS**: 6.9% throughput improvement with FP8-qkv FlashInfer (20,977→22,427 tok/s) (#25674)
* **ViT models**: Critical performance fix by replacing Conv3d with linear layers in PatchEmbed (#27418)

### Model Bug Fixes & Stability
* **MLA attention**: Critical KV cache scale setup fix (#27490)
* **ERNIE-4.5-MoE**: EPLB (Expert Parallel Load Balancing) support (#22100)
* **MotifForCausalLM**: Model removed, no longer supported (#25866)

## Engine Core

### Major Features
* **Prefix caching with prompt embeds**: 8x speedup (3,178→26,164 tok/s on Llama 3.2-1B/A100) with `--enable-prefix-caching` (#27219)
* **Async scheduling with logprobs**: Improved throughput when using logprobs with `--async-scheduling` (#27615)
* **Async scheduling**: Enabled for external_launcher mode (#27394)
* **Full context length usage**: Removed limitation preventing generation at max_model_len-1, now matches HuggingFace behavior (#26168)
* **Decode Context Parallel (DCP) for GQA**: 6.57x concurrency improvement, accuracy boost (88.36%→89.88% on GSM8K) with `--decode-context-parallel-size` (#24864)
* **DCP with MTP**: 1.54-1.60x speedup combining Multi-Token Prediction with Decode Context Parallelism (#25049)
* **FlashMLA speculative decoding**: Extends spec decode to MLA backend (#26541)
* **Eagle speculative decoding**: Piecewise CUDA graph support for Eagle head (#25109)
* **Speculative decoding with FlashInfer-MLA**: MTP support for DeepSeek-R1 with 95%+ accuracy (#25984)
* **Speculative decoding logprobs**: Returns raw_logits, raw_logprobs, processed_logits, processed_logprobs (#26060)
* **Greedy temperature detection fix**: Fixes spec decode after sampler refactor (#27077)
* **Hybrid allocator + KV connector**: Enables CPU offloading for 70K+ token contexts (#25712)
* **Mamba2 prefix caching**: ~56% inference time reduction for long-context prefill workloads with `--enable-prefix-caching` (#25752)
* **LoRA max rank relaxed**: Allows larger LoRA adapters (#26461)
* **LoRA with prefix caching**: Deterministic KV-cache block hashing using LoRA names (#27211)
* **MoE LoRA edge cases**: Improved stability (#27335)

### Performance Optimizations
* **KV cache block reuse**: 3-4% throughput improvement by reusing empty block lists (#24964)
* **RMS norm vectorization**: 3-12% improvement typical, up to 47.8% for large configs (16,384 tokens × 8,192 hidden) (#26234)
* **MTP predictor refactor**: Eliminates device-to-host sync, enables static graph mode on vllm-ascend (#27643)
* **Async scheduling CPU->GPU sync removal**: Performance improvement for async scheduling (#27455)
* **Environment variable caching**: 55% speedup for env var access (11µs→5µs) (#26146)
* **FlashInfer lazy import**: Faster startup times (#26977)
* **Combo kernel fusion**: Fuses Q-K norm and RoPE, reduces kernel count from 5→2 after QKV projection (#26682)
* **AOT compilation**: Enables compile artifact caching across runs with `VLLM_USE_AOT_COMPILE`, reduces cold-start overhead (#24274)
* **AOT compilation fallback**: Graceful degradation when serialization fails (#27350)
* **Sequence parallelism simplification**: No manual compile sizes needed, just set `use_inductor_graph_partition=True` (#26681)
* **torch.compile**: Attention and allreduce fusion without custom ops (~200ms TTFT improvement at TP=1, 1-2ms TPOT at TP=4 for Llama 3.1 70B FP8) (#24604)
* **torch.compile**: SiLU mul FP8 quant fusion without custom ops (#27146)
* **Standalone compile re-enabled** (#27460)

### Configuration & Observability
* **Prometheus metrics**: Engine sleep/wake_up state (#24176)
* **KV connector prefix cache hit rate**: New metrics (#26245)
* **Multimodal cache stats**: Logging and reset fix (#26285)
* **Request performance stats**: Exposes detailed timing in RequestOutput (first_token_latency, token timing, scheduling timestamps) (#24947)
* **Prefix cache hit rate fix**: Excludes preempted tokens for accuracy (#25787)
* **Mamba block size configuration**: `mamba_block_size` parameter for memory tuning with prefix caching (#27289)
* **Kernel block size decoupling**: Independent tuning of logical kernel block size from physical page size (#24486)

### Correctness & Stability
* **Compile cache hash**: Includes enable_prompt_embeds to prevent cache bugs (#27285)
* **Multimodal memory profiling**: Fixes OOM risk by decoupling ViT from encoder cache profiling (#25810)
* **KV load failure recovery**: Automatic recovery from KV cache transfer failures in distributed serving (#26171)
* **Offloading connector block tracking**: Fixes critical crash during block allocation failure (#25856)
* **Hybrid Memory Allocator stability**: Disabled when KV connector set to prevent issues (#27592)
* **Output type conversion fix**: Fixes accuracy issues for BF16/FP32 output types (#27159)
* **Qwen2.5 VL torch.compile**: Temporarily disabled for VisionBlock stability (#27760)
* **Transformers backend FusedMoE**: <3% slower vs dedicated implementation (previously 24x slower) for MoE models like Qwen3-30B-A3B (#22650)

## Hardware & Performance

### NVIDIA Hardware Support
* **Blackwell GPU Family**: Hardware detection and optimizations for B200, SM100, SM120 with CUDA 12.9+ (#24673)
* **GB200 NVL72**: 50% throughput improvement with Multi-Node NVLink (5K tok/s prompt, 2.9K tok/s generation per GPU) via `VLLM_DEEPEP_LOW_LATENCY_ALLOW_NVLINK`, `VLLM_DEEPEP_LOW_LATENCY_USE_MNNVL`, `VLLM_DEEPEP_HIGH_THROUGHPUT_FORCE_INTRA_NODE` env vars (#27328)
* **H200**: Unified fused_moe configs for H200/H200 NVL, prevents performance degradation (#23642)
* **RTX 5090 (SM120)**: CUDA compilation fix, FP4 MoE kernel support (#25843, #26669)
* **Batch invariance**: DeepSeek-V3 on 8xH100 (#26609), DeepSeek-R1 TP=8 on Blackwell (#27229), Blackwell DeepGEMM support via `VLLM_USE_DEEP_GEMM=1` (#27127)

### NVIDIA Performance Optimizations
* **DeepGEMM E8M0 on Hopper**: 5% E2E throughput improvement (37.3K→39.4K tok/s) enabled by default (#26197)
* **DeepGEMM warmup**: Faster startup with heuristics when cache is warm (#25619)
* **FusedMoE dual stream**: 5.7% E2E latency reduction (23.35ms→22.09ms TPOT) for DeepSeekR1 FP8 on 8xB200 (#26440)
* **TensorRT-LLM ragged attention**: 12.7% QPS improvement, 10.2% TTFT reduction for DeepSeek MLA with `VLLM_USE_TRTLLM_RAGGED_DEEPSEEK_PREFILL=1` (#26397)
* **FP8 KV cache query quantization**: ~8% throughput (220.42→237.97 tok/s), ~17% TTFT reduction (24.18ms→20.13ms) for FlashInfer (#26534)
* **DeepSeekR1 FP8 shared/selected experts**: Enabled concurrent execution, <0.5% improvement (#27578)
* **Solve_tril TMA acceleration**: 3.2% TTFT reduction for Qwen3-Next-80B (#26746)
* **FlashInfer-MLA decode full-graph**: 97 TPS baseline for DSR1-FP4 on 4xB200 (#26313)

### AMD ROCm Support
* **FlexAttention backend**: Available via `VLLM_ATTENTION_BACKEND=FLEX_ATTENTION` (#26439)
* **FP4 MoE CK kernel**: Enables FP4 MoE on AMD with 97.2% GSM8K accuracy, enable with `VLLM_ROCM_USE_CK_MXFP4_MOE=1` (#26545)
* **CompressedTensors WNA16**: Quantization support for RDNA3 with `VLLM_USE_TRITON_AWQ=1` (#27187)
* **DeepSeek shared experts fusion**: AITER backend optimization (#24097)
* **Vision transformer fix**: Correct flash attention dispatcher for Qwen3-VL, GLM, InternVL3 (#26104)
* **MI350/MI355**: GLM-4.5 performance tuning (#25586)
* **MI308X**: Hardware support added (#27623)
* **Ryzen AI MAX/AI 300 Series**: Consumer GPU support (gfx1150, gfx1151) (#25908)

### Intel XPU Support
* **IPEX 2.8 upgrade**: Improved normalization kernels (rms_norm, fused_add_rms_norm) (#27735)
* **NIXL without CUDA**: Removes deployment barrier for UCX backend on non-CUDA hardware (#26570)
* **Heterogeneous TP for disaggregated serving**: TP ratio > 1 support with host buffers via `enable_permute_local_kv` (#27140)

### CPU Support
* **AArch64 oneDNN/ACL by default**: 78% higher throughput for unquantized linear on ARM servers (#25948)
* **AArch64 CPU utilization fix**: Proper usage with `VLLM_CPU_OMP_THREADS_BIND` (#27415)
* **AArch64 Docker images**: Now available for GB200, ARM platforms (#26931)
* **Container/single-NUMA fix**: Prevents crash in Kubernetes/AKS environments (#26562)
* **SwigluOAI for CPU**: Enables GPT-OSS models on CPU hardware (#26347)
* **CPU FusedMoE bias**: Supports bias in MoE layers (#26289)
* **RISC-V torch.compile fix**: Prevents APIError crashes (#26693)
* **PowerPC fixes**: torch.compile topk sampling (#26987), oneDNN path disabled (#27422)

### Other Hardware
* **KV offload on ROCm**: CPU KV offload enabled for AMD GPUs (#27770)
* **Intel HPU**: Block size 256 support (#26883)
* **TPU support restoration**: PaliGemma and Gemma3-MM TPU inference restored (#27309)
* **Cambricon MLU**: Hardware support documented (#25942)

### Kernel & Performance Tuning
* **LoRA CUDA graph specialization**: Reduces overhead from 10.5%→1.4% when enabled but unused (#25914)
* **Multi-LoRA tuned configs**: 12-17% ITL gain on Llama3.3 70B with 16 adapters via `VLLM_TUNED_CONFIG_FOLDER` (#26319)
* **MoE tuning configs**: H100 fused MoE (#25398), Qwen3-30B A3/A3B FP8/BF16 (#26268), GLM 4.6-FP8/4.5 Air B200 (#26818)
* **SiLU v2 kernels**: Optimized CUDA kernels for MoE with CUDA graph support (#25074)
* **Batch invariant kernels**: Experimental determinism via `VLLM_KERNEL_OVERRIDE_BATCH_INVARIANT=1` (#25603, #25769, #26373)

## Large Scale Serving & Performance

### Data Parallelism & Distributed Serving
* **Ray DP pack strategy**: `VLLM_RAY_DP_PACK_STRATEGY` env var for rank placement, fixes MoE CUDA IPC requirements (#23849)
* **Multi-node DP**: Removes limitation for DP>1 when world_size > num_gpus per node (#26367)
* **External launcher DP benchmarking**: Enables throughput benchmarking for RL frameworks (~6,837 tok/s) (#25913)
* **DP + EP usage stats**: Telemetry for observability (#26836)

### Disaggregated Serving (Prefill/Decode)
* **NIXL 0.6 updates**: Parallel posting performance and stability improvements (#25844)
* **CUDA-to-CPU NixlConnector**: Enables GPU prefill + CPU decode (#24690)
* **MLA with varying latent dim**: NIXL KV cache transfer for DeepSeekV3-2 (#25902)
* **Heterogeneous TP**: Different TP strategies for prefill vs decode (#26556)
* **KV connector port conflict fix**: Prevents port binding failures (#25056)
* **KV connector publish timing**: Events published after output (#25875)
* **KV load recovery**: Automatic retry for failed KV blocks (#19330)
* **KV connector preemption**: Propagates all tokens on resumed preemptions (#24926)

### MoE & Expert Parallelism
* **FusedMoE LoRA**: Parallel inference with multiple LoRA adapters on MoE, supports TP and torch.compile, experimental ≤256 experts (#21229)
* **Transformers backend EP**: Expert parallelism enabled (#26162) with load balancing (#26287)
* **GPTOSS DP/EP Marlin**: Distributed inference with Marlin quantization kernels (#25488, #25997)
* **Shared expert overlap**: Optimization for Llama, Qwen, DeepSeek, Aria, ERNIE45_VL_MoE with flashinfer + DP (#26145)

### Performance Metrics
* **NIXL metrics**: CLI logging for observability (#25388)
* **Connector prefix cache hit rate**: New metrics (#26245)

## Quantization

### New Quantization Formats
* **GPTQv2**: Low-bit and asymmetric quantization support, fixes BitDistiller models (#26092)
* **MXFP6 and mixed MXFP6-MXFP4**: Native support for AMD MI350/MI355 GPUs (#21166)
* **QuTLASS**: MXFP4/NVFP4 support on Blackwell and RTX 5090 (#24440)
* **Granite 4.0 Quark**: Quantization framework support (#26944)

### Quantization Features
* **Auto_round regex**: Flexible layer selection via regex patterns (#24024)
* **Auto_round mixed bits**: Different bit-widths per layer (#23812)
* **TorchAO regex support**: ModuleFqnToConfig using regex instead of individual names (#26001)
* **TorchAO safetensors**: Loading support for safetensors format (#25969)
* **AWQ automatic inference**: Eliminates manual `modules_to_not_convert` configuration (#26909)
* **RTN Marlin GEMM kernels**: 62% Int8 latency reduction (0.458s→0.174s), 81% Int4 reduction (0.720s→0.139s) on Llama3.1-8B (#26051)
* **RL online quantization**: TorchAO backend support (#23014)

### Quantization Performance
* **NVFP4 MoE weight loading**: 10x faster (441-457s→41-44s) plus K/V scale loading fix for MLA (#25968)
* **cuDNN FP4 GEMM**: ~1% E2E throughput improvement with `VLLM_USE_CUDNN_FP4_GEMM=1` (#26107)
* **FlashInfer TRTLLM FP4 MoE**: Throughput kernel optimization (#26714)
* **NVFP4 MoE K%16==0 removal**: Enables TP>2 for NVFP4 quantized MoE (#26891)
* **MoE LoRA FP16**: Adds FP16 support to MoE LoRA kernels (#27468)
* **MoE LoRA split_K**: Performance optimization for MoE+LoRA (#27291)

### Quantization Bug Fixes
* **Gemma3 GGUF**: Loading and quantization fix (#26189)

### Quantization Deprecation
* **AutoAWQ deprecation notice**: Upcoming removal announced (#26820)

## API & Frontend

### OpenAI API Compatibility
* **Anthropic API /v1/messages**: New endpoint enabling Anthropic API format (#22627)
* **Streaming function calls**: Incremental delta events with `client.responses.create(stream=True)` (#24317)
* **Multi-turn conversations**: `previous_input_messages` parameter for stateful interactions (#26962)
* **Tool call JSON retry**: Automatic retry for malformed JSON via `TOOL_CALL_JSON_PARSING_AUTOMATIC_RETRY` (enabled by default) (#27675)
* **Tool message arrays**: Support for arrays in tool message content (#25593)
* **Better error messages**: Long prompt errors show actual vs max length instead of cryptic negative max_tokens (#25724)
* **Harmony message serialization**: Fixes empty content bug in ResponsesAPI (#26185)

### CLI Enhancements
* **vllm bench sweep**: New command for parameter sweep benchmarking (#27639)
* **Benchmark warmup**: `--num-warmups` flag for stable benchmarks (#26943)
* **Benchmark failed requests**: Shows count of failed requests in output (#26478)
* **Benchmark rerank support**: Testing for /rerank endpoint (#26602)
* **Benchmark thinking control**: `--extra-body` param to disable thinking tokens (#26784)
* **Set support in CLI**: Python set data type support (#27031)

### Configuration & UX
* **Configurable MM profiling**: Granular control via `limit_mm_per_prompt` for image/video/audio dimensions (#25631)
* **Nested hf_overrides**: Enables nested dictionary overrides (e.g., `{'text_config': {'num_layers': 4}}`) (#25727)
* **All2all backend CLI flag**: Replaces `VLLM_ALL2ALL_BACKEND` env var with `--all2all-backend` (#26732)
* **Pooling/encoding improvements**: FP16 embeddings as base64 (#26414), binary embedding response (#27066), plugin pooling tasks (#26973), multi-vector retrieval for ColBERT/ColPali (#25370)
* **RMSNorm substitution**: Transformers backend support (#26353)
* **Transformers backend pooling**: Dedicated pooling classes for embeddings and sequence classification (#25322)

### Observability & Metrics
* **Custom StatLogger plugins**: Plugin support via Python entry-points (#22456)
* **Pooling num_cached_tokens**: Tracking for prefix cache utilization (#27378)
* **KV connector metrics**: Prometheus-Grafana dashboard (#26811)

### Breaking Changes & Deprecations
* **Encode task split**: `token_embed` and `token_classify` replace single encode task (#25370)
* **FlashInfer sampler**: No longer default, must be explicitly enabled (#26859)

## Dependencies

### Major Updates
* **PyTorch 2.9.0**: Upgrade to 2.9.0+cu129 (#24994, #25526)
* **FlashInfer 0.4.0**: Major update with optimized kernels (#26326)
* **FlashInfer as default CUDA dependency**: Included by default without nvcc/CUDA toolkit (#26443)
* **FlashMLA bump**: Latest version update (#27354)
* **Transformers v4.56.2**: Upgrade with bug fixes and model support (#24638)
* **Pydantic v2.12.0**: Upgrade with native Python 3.13 support (#26481)
* **xformers 0.0.32.post2**: Built with PyTorch 2.9.0 (#27598, #27768)

### Platform & Deployment
* **Ubuntu 22.04 base image**: Docker base updated to Jammy (#26065)
* **Run:ai GCS package**: Google Cloud Storage support out-of-the-box in Docker (#24909, #26464)
* **Run:ai distributed streamer**: Faster model loading from object storage (#27230)
* **CUDA 12.9 + 13.0 support**: SM100/SM120 architecture wheels (#26592, #27303)

### Deprecations
* **Python 3.9 dropped**: Minimum version now 3.10 (#26416)
* **HF_TOKEN**: Replaces `HUGGING_FACE_HUB_TOKEN` (#27020)

## Security

* **GHSA-wr9h-g72x-mwhm**: Constant-time API token validation prevents timing attacks (#25781)
* **GHSA-6fvq-23cw-5628 & GHSA-4hw3-g54f-xfrj**: Chat template kwargs filtering prevents injection (#25794)
* **GHSA-3f6c-7fw2-ppm4j**: Media domain restriction and redirect bypass prevention (#25783, #26035)

## V0 Deprecation

This release continues the V0 engine cleanup:
* V0 executors removed (#27142)
* V0 metrics code removed (#27215)
* V0 logits processors removed (#27601)
* QKVCrossParallelLinear implementation removed (#26475)
* vllm.worker module removed (#25901)
* VLLM_USE_V1 references removed from docs, scripts, tests, and config (#26336, #26341, #27784)
* Multimodal embedding merge V0 conditions removed (#25331)

---

## Borderline Commits for Human Evaluation

### High Priority - Potentially User-Impacting

**Attention/Backend:**
* FlashMLA metadata builder fix for q_len > 1 (#27368) - May affect multi-token scenarios
* CUTLASS MLA num_splits tuning (#26846) - Performance tuning without metrics

**Engine Core:**
* Compile hash for prompt embeds (#27285) - Correctness fix for cache
* Standalone_compile re-enabled (#27460) - Re-enables previously disabled feature
* MoE LoRA edge cases handling (#27335) - Stability improvement
* GC debug callback (#24829) - Debugging feature gated by env vars

**Hardware & Performance:**
* CPU batch reorder for decode priority (#26096) - Performance change without metrics
* DeepSeek-V3.2 indexer kernel integration (#26456) - Kernel integration without metrics
* Batch invariant shims dimension expansion (#27489) - Determinism improvement

**Large Scale Serving:**
* Connector events publish timing change (#25875) - May affect disaggregated serving
* KV connector default ZMQ publisher (#26915) - Default behavior change
* NIXL metrics CLI exposure (#25388) - Observability improvement
* KVConnector metrics aggregation (#26046) - Metrics improvement

**Quantization:**
* MoE LoRA FP16 support (#27468) - Adds FP16 support to kernels
* MoE LoRA split_K implementation (#27291) - Performance optimization
* Compressed tensors clone for compile robustness (#26849) - Robustness fix

**API & Frontend:**
* Benchmark E2EL default (#27014) - Default metric change for pooling
* Benchmark thinking disable default (#26784) - Default behavior change
* CompilationConfig backend deprecation unrevert (#26502) - Deprecation completion
* Compilation_mode rename (#26355) - Parameter rename
* KVConnector metrics dashboard (#26811) - Observability dashboard

### Medium Priority - Technical Improvements

**Attention:**
* FLASHMLA_SPARSE registration (#26441) - Backend registration
* CUDA graph piecewise edits for short_conv backends (#24215) - CUDA graph improvement

**Benchmarking:**
* Infinity API support (#26641) - Benchmark compatibility
* Truncation default for pooling benchmarks (#26992) - Default behavior change
* Qwen 3 VL MoE tuning support (#26419) - Tuning configuration

**Hardware & Performance:**
* Mamba2 chunk alignment (#24683) - Mamba model optimization
* Kernel tuning configs without specific metrics (#26268, #25858, #26818, #26717)
* Platform pluggability for DP group init (#22243) - Extensibility improvement
* Qwen3VL tensor validation optimization (#26426) - Validation optimization
* QwenVL contiguous() call removal (#27106) - Memory optimization
* Llama4 Vision RoPE HIP override (#26790) - ROCm compatibility
* RISC-V/PowerPC torch.compile fixes (#26693, #26987, #27422) - Platform fixes

**Large Scale Serving:**
* Dynamic kv_output_aggregator size (#26734) - Dynamic sizing improvement
* NIXL metadata refactor (#26410) - Metadata handling improvement

**Quantization:**
* FP8 tuning script import fix (#26407) - Script fix
* Kernel configs INT8/FP8 tuning (#25858) - Tuning configurations
* FP8 MOE backend logging (#26044) - Logging improvement
* Batch invariant kernel override for FlashInfer (#25769, #26373) - Determinism option

### Lower Priority - Internal/Developer-Facing

**API & Frontend:**
* Pooling improvements - encode API polish (#25524) - API refinement
* GPT-OSS disable tool server when no tools (#25790) - Optimization
* GPT-OSS structure tag in CoT (#25515) - CoT improvement
* GPT-OSS DP/EP Marlin batched (#25997) - Distributed optimization
* Chat template kwargs caching (#26227) - Performance optimization
* Log severity reduction for cache misses (#26917) - Logging adjustment
* Scheduler naming update (#26758) - Naming consistency
* Inductor partition splitting_ops (#25845) - Compilation optimization
* torch.compile unwrap fused_marlin_moe (#26739) - Compilation support
* VLLM_DEBUG_DUMP_PATH env var (#25651) - Debug feature
* Kernel loading from other places (#25823) - Kernel loading flexibility

**Model Support:**
* TensorSchema nested structures (#26246) - Schema improvement
* Qwen3VL video token calculation update (#25557) - Token calculation update

**Testing/Deployment:**
* FlashInfer build script and cu128 wheel (#25782) - Build improvement

**Other:**
* AOT compile cache respect (#27698) - Cache behavior fix
* Gemma3n audio endpoints (#23735) - Audio endpoint support
* EAGLE 3 preamble fix (#25916) - Small fix
* Prefix prefill kernel IMA quick fix (#25983) - Quick fix
* Hybrid model CUDA graph override cleanup (#26226) - Cleanup
* MistralTokenizer refactor with breaking changes (#26358) - Tokenizer refactor
* Qwen2.5 VL torch.compile disable (#27760) - Stability measure
* Asymmetric pipeline parallelism memory optimization - 40% reduction (#25164) - Memory optimization
* DBO CUDA graph memory - 25% reduction (#25779) - Memory optimization
* xgrammar string format fix (#27531) - Format fix
* Bookkeeping numpy view optimization (#27618) - Optimization
