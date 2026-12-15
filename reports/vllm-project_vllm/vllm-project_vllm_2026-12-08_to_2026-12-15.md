# vllm-project/vllm — Weekly Change Report
**Period:** 2026-12-08 → 2026-12-15  |  **Total commits:** 567

## ✨ New Features This Week

- **2026-12-15** [#68853](https://github.com/vllm-project/vllm/pull/68853) — [Frontend][EPD] Return prompt features from Python Generate (#68853)
- **2026-12-15** [#72934](https://github.com/vllm-project/vllm/pull/72934) — [KV Transfer] Add PCP and DCP context parallelism support to KV checksums (#72934)
- **2026-12-15** [#73833](https://github.com/vllm-project/vllm/pull/73833) — [Rust Frontend] Support `tool_addition` in Anthropic Messages (#73833)
- **2026-12-15** [#72808](https://github.com/vllm-project/vllm/pull/72808) — [KV Connector] Support LMCacheMPConnector for Step5 Preview (#72808)
- **2026-12-15** [#73030](https://github.com/vllm-project/vllm/pull/73030) — [LoRA][DP] Support LoRA for MoE models with data parallelism (#73030)
- **2026-12-15** [#74011](https://github.com/vllm-project/vllm/pull/74011) — [Recipe] Add Hygon BW1100 DCU support for GLM-5.3 (#74011)
- **2026-12-15** [#69031](https://github.com/vllm-project/vllm/pull/69031) — [Quantization][KV Cache] support NVFP4 KV cache for full attention + FP8 for sliding-window layers (#69031)
- **2026-12-15** [#73950](https://github.com/vllm-project/vllm/pull/73950) — [Quantization] Support compressed-tensors MXFP6 MoE experts via Humming (#73950)
- **2026-12-14** [#74366](https://github.com/vllm-project/vllm/pull/74366) — [Model] Add RedHat NVFP4 Qwen4 recipe (#74366)
- **2026-12-14** [#65754](https://github.com/vllm-project/vllm/pull/65754) — [ROCm][RDNA][MoE] Add hybrid W4A16 MoE backend for gfx115x (HIP decode + Triton prefill) (#65754)
- _…and 105 more_

## 🔴 ROCm / AMD Spotlight

### Commits touching ROCm

- **2026-12-15** [`2ad2330600`](https://github.com/vllm-project/vllm/commit/2ad2330600) [#72609](https://github.com/vllm-project/vllm/pull/72609) — [ROCm][Mamba] Fix read-after write hazard in convert_rs_fp16x2 causing test_replayssm_standard_decode_stochastic_rounding to fail in Triton 3.9 for ROCm 10.2 (#72609)
- **2026-12-14** [`57701430bf`](https://github.com/vllm-project/vllm/commit/57701430bf) [#69919](https://github.com/vllm-project/vllm/pull/69919) — [ROCm] Replace deprecated __hip_atomic_load with __scoped_atomic_load_n (#69919)
- **2026-12-14** [`0a3d6f7038`](https://github.com/vllm-project/vllm/commit/0a3d6f7038) [#71458](https://github.com/vllm-project/vllm/pull/71458) — [ROCm] Fit the Muse Spark router's 257-1024 token tile in LDS on Triton 3.9 for ROCm 10.2 (#71458)
- **2026-12-14** [`7a2304db7d`](https://github.com/vllm-project/vllm/commit/7a2304db7d) [#72103](https://github.com/vllm-project/vllm/pull/72103) — [ROCm][CI] Fix test_rotary_embedding and test_fused_indexer_q_rope_quant on ROCm 10.2 by bounding RoPE outputs by the exact rotation (#72103)
- **2026-12-14** [`2415be71ad`](https://github.com/vllm-project/vllm/commit/2415be71ad) [#65754](https://github.com/vllm-project/vllm/pull/65754) — [ROCm][RDNA][MoE] Add hybrid W4A16 MoE backend for gfx115x (HIP decode + Triton prefill) (#65754)
- **2026-12-14** [`4579663d4f`](https://github.com/vllm-project/vllm/commit/4579663d4f) [#72915](https://github.com/vllm-project/vllm/pull/72915) — [CI][ROCm] Give the generated RDNA attention units provenance in the kernel map (#72915)
- **2026-12-14** [`39bd8d5612`](https://github.com/vllm-project/vllm/commit/39bd8d5612) [#71245](https://github.com/vllm-project/vllm/pull/71245) — [ROCm][Model] Add Amazon-FMR Ergo (#71245)
- **2026-12-14** [`98a38a32ae`](https://github.com/vllm-project/vllm/commit/98a38a32ae) [#73188](https://github.com/vllm-project/vllm/pull/73188) — [MoE] Make expert-bias support an opt-in kernel capability (#73188)
- **2026-12-14** [`437f8a3521`](https://github.com/vllm-project/vllm/commit/437f8a3521) [#71788](https://github.com/vllm-project/vllm/pull/71788) — [ROCm][Muse Spark] Monokernel: FP8 dense weights and FP8 (e4m3) KV cache for the decoder and the DSpark drafter (#71788)
- **2026-12-14** [`28a900f3f5`](https://github.com/vllm-project/vllm/commit/28a900f3f5) [#73256](https://github.com/vllm-project/vllm/pull/73256) — [ROCm][Perf] Handle missing memory-side cache in skinny GEMM guard (#73256)
- **2026-12-14** [`a5fa25151a`](https://github.com/vllm-project/vllm/commit/a5fa25151a) [#71176](https://github.com/vllm-project/vllm/pull/71176) — [Core][PP] Plan the KV cache config across all pipeline stages (#71176)
- **2026-12-14** [`42dfe1d2f5`](https://github.com/vllm-project/vllm/commit/42dfe1d2f5) [#69616](https://github.com/vllm-project/vllm/pull/69616) — [ROCm][Bugfix][MoE] Keep fused shared experts computed once per token under DP + EP with AG/RS dispatch (#69616)
- **2026-12-13** [`d3c988236e`](https://github.com/vllm-project/vllm/commit/d3c988236e) [#73172](https://github.com/vllm-project/vllm/pull/73172) — [ROCm][CI] Add non-eager GPT-OSS GSM8K steps for Strix Halo and R9700 (#73172)
- **2026-12-13** [`b052dcda17`](https://github.com/vllm-project/vllm/commit/b052dcda17) [#72527](https://github.com/vllm-project/vllm/pull/72527) — [Bugfix][ROCm][Qwen4Exp] Pin the PLE table at its exact size instead of the next power of two (#72527)
- **2026-12-13** [`a68008c275`](https://github.com/vllm-project/vllm/commit/a68008c275) [#71778](https://github.com/vllm-project/vllm/pull/71778) — [ROCm][Muse Spark] Monokernel: compile launchers once, fail-stop on peer timeouts, lower HM / HA fixed costs (#71778)
- **2026-12-13** [`2e8a03db49`](https://github.com/vllm-project/vllm/commit/2e8a03db49) [#68970](https://github.com/vllm-project/vllm/pull/68970) — [Bugfix][Model] Skip unbuilt indexer weights in DeepseekV32Model loaders (#68970)
- **2026-12-12** [`5d8fb5b037`](https://github.com/vllm-project/vllm/commit/5d8fb5b037) [#73517](https://github.com/vllm-project/vllm/pull/73517) — [Kernel] Remove gptq_gemm and ExllamaLinearKernel (#73517)
- **2026-12-12** [`f1d2ef2f8e`](https://github.com/vllm-project/vllm/commit/f1d2ef2f8e) [#73426](https://github.com/vllm-project/vllm/pull/73426) — [Model][Spec Decode] ZAYA1.5-8B-Diffusion: single- and double-forward self-speculative decoding (#73426)
- **2026-12-12** [`c75d81d160`](https://github.com/vllm-project/vllm/commit/c75d81d160) [#70002](https://github.com/vllm-project/vllm/pull/70002) — [ROCm][Kernel] Migrate skinny gemms to libtorch stable (#70002)
- **2026-12-12** [`6bd44f0c26`](https://github.com/vllm-project/vllm/commit/6bd44f0c26) [#71719](https://github.com/vllm-project/vllm/pull/71719) — [Bugfix][Spec Decode][PP] Keep the target input embedding on the last PP stage for drafters (#71719)
- **2026-12-12** [`94c3c76329`](https://github.com/vllm-project/vllm/commit/94c3c76329) [#71891](https://github.com/vllm-project/vllm/pull/71891) — [Recipe][ROCm] DeepSeek-V4.1-Flash MI355X AgentX PD disaggregation over Mooncake (main nightly) (#71891)
- **2026-12-12** [`f3a973288b`](https://github.com/vllm-project/vllm/commit/f3a973288b) [#69180](https://github.com/vllm-project/vllm/pull/69180) — [Spec Decode][Mamba] GDN ReplaySSM for Qwen3.5/3.6 speculative decoding (#69180)
- **2026-12-11** [`0b77a0f7d2`](https://github.com/vllm-project/vllm/commit/0b77a0f7d2) [#70848](https://github.com/vllm-project/vllm/pull/70848) — [ROCm][Model] Inkling 2 mini (#70848)
- **2026-12-11** [`b386d51529`](https://github.com/vllm-project/vllm/commit/b386d51529) [#73737](https://github.com/vllm-project/vllm/pull/73737) — [CI][ROCm] Spawn engine processes in the AMD V1 Attention steps (#73737)
- **2026-12-11** [`57b3937344`](https://github.com/vllm-project/vllm/commit/57b3937344) [#73689](https://github.com/vllm-project/vllm/pull/73689) — [CI][ROCm] Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with AITER RMSNorm (#73689)
- **2026-12-11** [`1bafc73729`](https://github.com/vllm-project/vllm/commit/1bafc73729) [#55098](https://github.com/vllm-project/vllm/pull/55098) — [ROCm] Route AWQ linear through choose_mp_linear_kernel (#55098)
- **2026-12-11** [`c9f30c6ebc`](https://github.com/vllm-project/vllm/commit/c9f30c6ebc) [#73121](https://github.com/vllm-project/vllm/pull/73121) — [Bugfix][LoRA] Fix lm_head-only LoRA warmup and enable lm_head LoRA on Qwen4Exp (#73121)
- **2026-12-11** [`407a5016b1`](https://github.com/vllm-project/vllm/commit/407a5016b1) [#71603](https://github.com/vllm-project/vllm/pull/71603) — [Bugfix][Hy4] Fix PP buffer slicing for M-RoPE positions (#71603)
- **2026-12-11** [`907669cb22`](https://github.com/vllm-project/vllm/commit/907669cb22) [#69719](https://github.com/vllm-project/vllm/pull/69719) — [ROCm][CI] Add an aiter unified attention decode test mirroring FlashInfer XQA (#69719)
- **2026-12-11** [`566215bbbb`](https://github.com/vllm-project/vllm/commit/566215bbbb) [#69685](https://github.com/vllm-project/vllm/pull/69685) — [ROCm][CI] Run the per-PR MI355 8-GPU steps only on the csrc files they use (#69685)
- **2026-12-11** [`215acf2c54`](https://github.com/vllm-project/vllm/commit/215acf2c54) [#70311](https://github.com/vllm-project/vllm/pull/70311) — [ROCm][Perf] Fuse GeluAndMul(tanh) with per-token FP8 quantization of the down_proj input (#70311)
- **2026-12-11** [`f24e976403`](https://github.com/vllm-project/vllm/commit/f24e976403) [#72408](https://github.com/vllm-project/vllm/pull/72408) — [ROCm][CI] Trim the amd-kernels route tests for DeepSeek-V4.1-Flash and run them in CI (#72408)
- **2026-12-11** [`27070facb4`](https://github.com/vllm-project/vllm/commit/27070facb4) [#69406](https://github.com/vllm-project/vllm/pull/69406) — [Platform] Make accelerator UVA tensor views platform-extensible (#69406)
- **2026-12-10** [`2e0e628036`](https://github.com/vllm-project/vllm/commit/2e0e628036) [#71085](https://github.com/vllm-project/vllm/pull/71085) — [ROCm][CI] Run seven MI355 2-GPU steps only on the csrc files they use (#71085)
- **2026-12-10** [`10ab3ab893`](https://github.com/vllm-project/vllm/commit/10ab3ab893) [#73448](https://github.com/vllm-project/vllm/pull/73448) — [CI][ROCm] Add nightly GPQA steps for Strix Halo and R9700 (#73448)
- **2026-12-10** [`d0cd91ac4c`](https://github.com/vllm-project/vllm/commit/d0cd91ac4c) [#73171](https://github.com/vllm-project/vllm/pull/73171) — [ROCm][CI] Add Attention Kernels steps for Strix Halo and R9700 (#73171)
- **2026-12-10** [`9681182045`](https://github.com/vllm-project/vllm/commit/9681182045) [#73410](https://github.com/vllm-project/vllm/pull/73410) — [Security] Replace orjson with meteorjson (#73410)
- **2026-12-10** [`98477bfe6c`](https://github.com/vllm-project/vllm/commit/98477bfe6c) [#72479](https://github.com/vllm-project/vllm/pull/72479) — [Config] Add RuntimeDefault for config fields set at runtime (#72479)
- **2026-12-10** [`e22196d83b`](https://github.com/vllm-project/vllm/commit/e22196d83b) [#52979](https://github.com/vllm-project/vllm/pull/52979) — [ROCm][MoE] Pack UE8M0 scales directly in Triton silu_mul_quant (#52979)
- **2026-12-10** [`fd38cfaf1c`](https://github.com/vllm-project/vllm/commit/fd38cfaf1c) [#73270](https://github.com/vllm-project/vllm/pull/73270) — [ROCm] Add include/hipccl to the LMCache HIP build (#73270)
- **2026-12-10** [`121823da75`](https://github.com/vllm-project/vllm/commit/121823da75) [#72799](https://github.com/vllm-project/vllm/pull/72799) — [ROCm] Use the file:// rendezvous again now that AITER accepts FileStore (#72799)
- **2026-12-10** [`4cdfa607fe`](https://github.com/vllm-project/vllm/commit/4cdfa607fe) [#71619](https://github.com/vllm-project/vllm/pull/71619) — [MoE oracle][2/N] Move generic MXFP4 weight conversion onto the experts classes (#71619)
- **2026-12-10** [`355bd23731`](https://github.com/vllm-project/vllm/commit/355bd23731) [#72853](https://github.com/vllm-project/vllm/pull/72853) — [Perf][Qwen] Fuse attention gating with block FP8 quantization (#72853)
- **2026-12-10** [`434cb8cb91`](https://github.com/vllm-project/vllm/commit/434cb8cb91) [#72757](https://github.com/vllm-project/vllm/pull/72757) — [Model Refactoring] Move Nemotron-H to vllm/models/nemotron_h/ (#72757)
- **2026-12-10** [`974bded893`](https://github.com/vllm-project/vllm/commit/974bded893) [#70473](https://github.com/vllm-project/vllm/pull/70473) — [Bugfix][Inkling2] Defer same-step prefix hits on short-conv state (#70473)
- **2026-12-10** [`7d183981fe`](https://github.com/vllm-project/vllm/commit/7d183981fe) [#69266](https://github.com/vllm-project/vllm/pull/69266) — [ROCm][Perf] QSA: run FP8 K/V sparse attention as FP8 MFMA on gfx942 and gfx950 (#69266)
- **2026-12-10** [`49a5be3bf0`](https://github.com/vllm-project/vllm/commit/49a5be3bf0) [#71249](https://github.com/vllm-project/vllm/pull/71249) — [ROCm][Bugfix] Keep the amd-kernels serving transient free without the extensible KV cache (#71249)
- **2026-12-10** [`b6ff852460`](https://github.com/vllm-project/vllm/commit/b6ff852460) [#73195](https://github.com/vllm-project/vllm/pull/73195) — [Recipe] Add MiniMax M3.1 MI355X UMBP SSD preset (#73195)
- **2026-12-10** [`9822878689`](https://github.com/vllm-project/vllm/commit/9822878689) [#73273](https://github.com/vllm-project/vllm/pull/73273) — [Recipe] Muse Spark Open: keep prefix caching on for AMD (#73273)
- **2026-12-10** [`efc54157f6`](https://github.com/vllm-project/vllm/commit/efc54157f6) [#60911](https://github.com/vllm-project/vllm/pull/60911) — [ROCm][Bugfix] Fix mixed-ROCm import crash while preserving GPU profiling (#60911)
- **2026-12-10** [`e3fd93ca17`](https://github.com/vllm-project/vllm/commit/e3fd93ca17) [#73162](https://github.com/vllm-project/vllm/pull/73162) — [Qwen4][ROCm] Remove torch.compile (#73162)
- **2026-12-10** [`1167eee019`](https://github.com/vllm-project/vllm/commit/1167eee019) [#71351](https://github.com/vllm-project/vllm/pull/71351) — [Model] Gemma4: choose per-layer multimodal-prefix attention at construction (#71351)
- **2026-12-10** [`58bf048dbf`](https://github.com/vllm-project/vllm/commit/58bf048dbf) [#70087](https://github.com/vllm-project/vllm/pull/70087) — [ROCm][AITER] Support in-place fused add RMSNorm (#70087)
- **2026-12-10** [`a33c7b8254`](https://github.com/vllm-project/vllm/commit/a33c7b8254) [#70085](https://github.com/vllm-project/vllm/pull/70085) — [Bugfix][ROCm] Skip unavailable all-reduce fusion without AITER (#70085)
- **2026-12-10** [`487d786fdc`](https://github.com/vllm-project/vllm/commit/487d786fdc) [#72955](https://github.com/vllm-project/vllm/pull/72955) — [Bugfix][DeepSeek] Don't report other EP ranks' experts as loaded (#72955)
- **2026-12-10** [`a234281b50`](https://github.com/vllm-project/vllm/commit/a234281b50) [#73186](https://github.com/vllm-project/vllm/pull/73186) — [Model] Inkling 2: make weight updates reload directly (#73186)
- **2026-12-09** [`6886c6a909`](https://github.com/vllm-project/vllm/commit/6886c6a909) [#70550](https://github.com/vllm-project/vllm/pull/70550) — [Bugfix] Clear the pending CUDA/HIP error after a failed host (un)registration (#70550)
- **2026-12-09** [`4e02c02907`](https://github.com/vllm-project/vllm/commit/4e02c02907) [#72507](https://github.com/vllm-project/vllm/pull/72507) — [ROCm][CI] Run the Qwen4Exp monokernel tests on a whole MI355 GPU (#72507)
- **2026-12-09** [`542a4ceb5d`](https://github.com/vllm-project/vllm/commit/542a4ceb5d) [#70677](https://github.com/vllm-project/vllm/pull/70677) — [Feat] [AMD] dflash2: Fit sliding-window draft pages inside the hybrid page (#70677)
- **2026-12-09** [`6f5c73c62d`](https://github.com/vllm-project/vllm/commit/6f5c73c62d) [#69718](https://github.com/vllm-project/vllm/pull/69718) — [ROCm][CI] Run aiter unified attention tests on RDNA (#69718)
- **2026-12-09** [`9b2d6eb346`](https://github.com/vllm-project/vllm/commit/9b2d6eb346) [#71593](https://github.com/vllm-project/vllm/pull/71593) — [CI] Require schemathesis 4.27.5 so the schema test keeps streamed line separators in one SSE event (#71593)
- **2026-12-09** [`dbd1dc03c8`](https://github.com/vllm-project/vllm/commit/dbd1dc03c8) [#72515](https://github.com/vllm-project/vllm/pull/72515) — [CI] Upgrade huggingface-hub to 2.6.0 (#72515)
- **2026-12-09** [`a3cd98f880`](https://github.com/vllm-project/vllm/commit/a3cd98f880) [#62736](https://github.com/vllm-project/vllm/pull/62736) — [ROCm][Kernel] Add split-K and shape-based tiles to Triton W4A16 on gfx950 (#62736)
- **2026-12-09** [`5bc21eb098`](https://github.com/vllm-project/vllm/commit/5bc21eb098) [#72481](https://github.com/vllm-project/vllm/pull/72481) — [ROCm][Perf][MiniMax-M3.1] Decode glue: use AITER's fused_shared_w* argument names (#72481)
- **2026-12-09** [`ee3f5684ac`](https://github.com/vllm-project/vllm/commit/ee3f5684ac) [#70209](https://github.com/vllm-project/vllm/pull/70209) — [ROCm][Perf] W4A16: per-dtype dense prefill threshold, bf16 from M=65 (#70209)
- **2026-12-09** [`7db633e137`](https://github.com/vllm-project/vllm/commit/7db633e137) [#56523](https://github.com/vllm-project/vllm/pull/56523) — [MoE] Complete transition of packed mxfp4 quantization methods to the mxfp4 oracle (#56523)
- **2026-12-09** [`409c0af407`](https://github.com/vllm-project/vllm/commit/409c0af407) [#68471](https://github.com/vllm-project/vllm/pull/68471) — [Bugfix][vLLM IR] Format tensors without reading data in `tensors_str_no_data` (#68471)
- **2026-12-09** [`c0f053be34`](https://github.com/vllm-project/vllm/commit/c0f053be34) [#66769](https://github.com/vllm-project/vllm/pull/66769) — [ROCm][Attention][Kimi-K3.1] Accept fp8_ds_mla on gfx942 (#66769)
- **2026-12-09** [`090fad9329`](https://github.com/vllm-project/vllm/commit/090fad9329) [#72941](https://github.com/vllm-project/vllm/pull/72941) — [ROCm][Docs] DeepSeek-V4.1-Flash: MI300X and MI325X AgentX presets from InferenceX #5046 and #5395 (#72941)
- **2026-12-09** [`4255fc93be`](https://github.com/vllm-project/vllm/commit/4255fc93be) [#72383](https://github.com/vllm-project/vllm/pull/72383) — [ROCm][Perf][DSv4.1] Support EPLB initial placement for static mode and add expert placement plan for DeepSeek-V4.1-Flash (#72383)
- **2026-12-09** [`8fd55d77fc`](https://github.com/vllm-project/vllm/commit/8fd55d77fc) [#71402](https://github.com/vllm-project/vllm/pull/71402) — [ROCm][Perf] Add quantized FlyDSL all-reduce for large eager TP collectives (#71402)
- **2026-12-09** [`4f3cf68868`](https://github.com/vllm-project/vllm/commit/4f3cf68868) [#72820](https://github.com/vllm-project/vllm/pull/72820) — [CI] Bump Transformers version to 5.27.0 (#72820)
- **2026-12-09** [`0af4466462`](https://github.com/vllm-project/vllm/commit/0af4466462) [#72893](https://github.com/vllm-project/vllm/pull/72893) — [Bugfix][MRV2] Set the current stream before the model runner caches it (#72893)
- **2026-12-09** [`88134d4443`](https://github.com/vllm-project/vllm/commit/88134d4443) [#72164](https://github.com/vllm-project/vllm/pull/72164) — [ROCm][Quantization] Add FP8 W8A16 dequant linear kernel for ROCm and CPU (#72164)
- **2026-12-09** [`798cec8639`](https://github.com/vllm-project/vllm/commit/798cec8639) [#66322](https://github.com/vllm-project/vllm/pull/66322) — [ROCm][Attention] Support PCP and DCP on ROCM_AITER_MLA_SPARSE and mirror LM Eval PCP on MI355 (#66322)
- **2026-12-09** [`2ef14f90f0`](https://github.com/vllm-project/vllm/commit/2ef14f90f0) [#72846](https://github.com/vllm-project/vllm/pull/72846) — [Bugfix][Spec Decode][Qwen4Exp] Avoid temporary MTP vocab allocations (#72846)
- **2026-12-09** [`0e2973ef23`](https://github.com/vllm-project/vllm/commit/0e2973ef23) [#64735](https://github.com/vllm-project/vllm/pull/64735) — [Refactor] Simplify GLM sparse indexer decode grouping with gather (#64735)
- **2026-12-09** [`c49ad619b5`](https://github.com/vllm-project/vllm/commit/c49ad619b5) [#69950](https://github.com/vllm-project/vllm/pull/69950) — [ROCm][Kernel] Migrate quick reduce to libtorch stable (#69950)
- **2026-12-09** [`9f07cbd062`](https://github.com/vllm-project/vllm/commit/9f07cbd062) [#67327](https://github.com/vllm-project/vllm/pull/67327) — [Feat] [AMD] ultraquant: Add MTP verify decode (#67327)
- **2026-12-08** [`b624cae81f`](https://github.com/vllm-project/vllm/commit/b624cae81f) [#72023](https://github.com/vllm-project/vllm/pull/72023) — [ROCm][Perf][DSv4.1] Faster DSv4.1 mono decode: fp8_e4m3 KV, merged K2+K1, K2 seam, DSpark draft fusions, step glue and fused LM head (#72023)
- **2026-12-08** [`43075931c4`](https://github.com/vllm-project/vllm/commit/43075931c4) [#67354](https://github.com/vllm-project/vllm/pull/67354) — [CI][ROCm] Mirror PP equivalence tests on AMD (#67354)
- **2026-12-08** [`53bbcf18ab`](https://github.com/vllm-project/vllm/commit/53bbcf18ab) [#67573](https://github.com/vllm-project/vllm/pull/67573) — [ROCm][Build] Install device code through the device-<arch> extras in one pip install (#67573)
- **2026-12-08** [`70d00f8b31`](https://github.com/vllm-project/vllm/commit/70d00f8b31) [#68505](https://github.com/vllm-project/vllm/pull/68505) — [Refactor][Quantization] Split FP8 and int8 linear kernels into fp8/ and int8/, drop ScaledMM names (#68505)
- **2026-12-08** [`0b7e4fefc4`](https://github.com/vllm-project/vllm/commit/0b7e4fefc4) [#72653](https://github.com/vllm-project/vllm/pull/72653) — [Chore] Burn down the ty baseline: Phase 1, PR 1 (Cleanups) (#72653)
- **2026-12-08** [`acc9667300`](https://github.com/vllm-project/vllm/commit/acc9667300) [#72867](https://github.com/vllm-project/vllm/pull/72867) — [ROCm] Drop the block-table wipe now that AITER bounds its page gather (#72867)
- **2026-12-08** [`1802262d33`](https://github.com/vllm-project/vllm/commit/1802262d33) [#72852](https://github.com/vllm-project/vllm/pull/72852) — [ROCm][CI] Give the R9700 GPQA steps their own config so the server starts (#72852)
- **2026-12-08** [`04e567bade`](https://github.com/vllm-project/vllm/commit/04e567bade) [#72165](https://github.com/vllm-project/vllm/pull/72165) — [ROCm][Quantization] Run compressed-tensors MXFP4A16 checkpoints weight-only on ROCm (#72165)
- **2026-12-08** [`087f3bfe38`](https://github.com/vllm-project/vllm/commit/087f3bfe38) [#72155](https://github.com/vllm-project/vllm/pull/72155) — [ROCm][Tests] Harden the DSv41 decode kernel tests and run them on MI355 (#72155)
- **2026-12-08** [`bcf33c0fe2`](https://github.com/vllm-project/vllm/commit/bcf33c0fe2) [#71824](https://github.com/vllm-project/vllm/pull/71824) — [CI] Bump Transformers version to 5.26.0 (#71824)
- **2026-12-08** [`917ce22b5a`](https://github.com/vllm-project/vllm/commit/917ce22b5a) [#72701](https://github.com/vllm-project/vllm/pull/72701) — [Bugfix][ROCm] Stop forcing legacy HSA IPC in ROCm images (#72701)
- **2026-12-08** [`130bbe3e4d`](https://github.com/vllm-project/vllm/commit/130bbe3e4d) [#69471](https://github.com/vllm-project/vllm/pull/69471) — [ROCm] Lower the extensible KV cache margin floor back to 2 GiB (#69471)
- **2026-12-08** [`05574f85bf`](https://github.com/vllm-project/vllm/commit/05574f85bf) [#65410](https://github.com/vllm-project/vllm/pull/65410) — [ROCm][Step5] Give the CSA prefill indexer its own ROCm kernel, with native fnuz FP8 MFMA on gfx942 (#65410)
- **2026-12-08** [`8bef93323b`](https://github.com/vllm-project/vllm/commit/8bef93323b) [#72791](https://github.com/vllm-project/vllm/pull/72791) — [CI][ROCm] Run the MI300 DPX groups broken by #71717 on MI300 (#72791)
- **2026-12-08** [`36b0fd4d94`](https://github.com/vllm-project/vllm/commit/36b0fd4d94) [#72621](https://github.com/vllm-project/vllm/pull/72621) — [ROCm][Bugfix][DSv4.1] Keep the amd_kernels indexer route's skip_decode within its own call (#72621)
- **2026-12-08** [`4fe6dfb8f0`](https://github.com/vllm-project/vllm/commit/4fe6dfb8f0) [#68124](https://github.com/vllm-project/vllm/pull/68124) — [ROCm][Perf][DSv4.1] Mono: tuned K1/K2 for every compress ratio at TP2 (#68124)
- **2026-12-08** [`6a9800614a`](https://github.com/vllm-project/vllm/commit/6a9800614a) [#71469](https://github.com/vllm-project/vllm/pull/71469) — [Kimi-Linear/K3][XPU] Isolate Kimi implementations from ROCm (#71469)
- **2026-12-08** [`16ef4223f6`](https://github.com/vllm-project/vllm/commit/16ef4223f6) [#70829](https://github.com/vllm-project/vllm/pull/70829) — [Core][Spec Decode] Allow prefill nodes to skip Mamba speculative blocks (#70829)
- **2026-12-08** [`eea6499852`](https://github.com/vllm-project/vllm/commit/eea6499852) [#64928](https://github.com/vllm-project/vllm/pull/64928) — [ROCm][Multimodal][MiniMax-M3, M3.1-Flash] FP8 ViT attention: opt-in AITER asm path for head_dim 80 (padded to 128); single-writer scale file (#64928)
- **2026-12-08** [`db8f03fe87`](https://github.com/vllm-project/vllm/commit/db8f03fe87) [#72322](https://github.com/vllm-project/vllm/pull/72322) — [ROCm] Bump AITER to v0.1.31.post1 (#72322)
- **2026-12-08** [`4d2516dab7`](https://github.com/vllm-project/vllm/commit/4d2516dab7) [#67863](https://github.com/vllm-project/vllm/pull/67863) — [KV Connector][MoRIIO] Prefer the LBHNC KV cache layout for non-MLA models (#67863)
- **2026-12-08** [`e099daf160`](https://github.com/vllm-project/vllm/commit/e099daf160) [#66733](https://github.com/vllm-project/vllm/pull/66733) — [MORI] Run MORI EPv2 on Quark MXFP4 MoE models; stop passing the received-row count (#66733)
- **2026-12-08** [`1b6097dc52`](https://github.com/vllm-project/vllm/commit/1b6097dc52) [#72230](https://github.com/vllm-project/vllm/pull/72230) — [Bugfix][ROCm] Octave KV: no scratch in RDNA decode kernels (gfx1151, ROCm 10), test it (#72230)
- **2026-12-08** [`bc6b89ad68`](https://github.com/vllm-project/vllm/commit/bc6b89ad68) [#71846](https://github.com/vllm-project/vllm/pull/71846) — [Misc] Raise the minimum Transformers version to 5.18.0 (#71846)
- **2026-12-08** [`716091df5f`](https://github.com/vllm-project/vllm/commit/716091df5f) [#71232](https://github.com/vllm-project/vllm/pull/71232) — [Recipe][ROCm] Add Amazon-FMR/Ergo on AMD Instinct MI350X and MI355X (#71232)
- **2026-12-08** [`353cd1da89`](https://github.com/vllm-project/vllm/commit/353cd1da89) [#70882](https://github.com/vllm-project/vllm/pull/70882) — [ROCm] Support `nvfp4_per_token` quantization on MI350, used by default for `MiniMaxAI/MiniMaxM3.1-Flash` (#70882)

### Open Issues mentioning ROCm / AMD

| # | Title | Labels | Updated |
|---|-------|--------|---------|
| [#74395](https://github.com/vllm-project/vllm/issues/74395) | [Bug]: Signed int32 row-offset overflow in _rmsnorm_nw_kernel (kernels | rocm | 2026-12-15 |
| [#74457](https://github.com/vllm-project/vllm/issues/74457) | [RFC]: Per-stage dual batch overlap under pipeline parallelism, incl.  | rocm, deepseek | 2026-12-15 |
| [#74426](https://github.com/vllm-project/vllm/issues/74426) | [Bug]: Signed int32 pointer-offset overflow in MiniMax-M3 _swiglu_oai_ | rocm, minimax | 2026-12-15 |
| [#74431](https://github.com/vllm-project/vllm/issues/74431) | [Bug]: Signed int32 pointer-offset overflow in Inkling _q_kernel (inkl | rocm, nvidia, inkling | 2026-12-15 |
| [#52125](https://github.com/vllm-project/vllm/issues/52125) | [RFC]: vLLM Native Reusable Engine Snapshot Sleep (L3) | RFC, stale | 2026-12-15 |
| [#74211](https://github.com/vllm-project/vllm/issues/74211) | [Bug]: https://github.com/vllm-project/vllm/issues/new?template=bug.ym | bug, quantization | 2026-12-15 |
| [#60904](https://github.com/vllm-project/vllm/issues/60904) | [RFC]: A standard for Specialized (MonoKernels) Decodes in vllm/models | rocm, RFC, quantization, kimi | 2026-12-15 |
| [#74461](https://github.com/vllm-project/vllm/issues/74461) | [RFC]: DeepSeek-V4.1-Flash Performance Optimization on ROCm (MI355X) ( | rocm, RFC, deepseek, DSv4 | 2026-12-15 |
| [#74261](https://github.com/vllm-project/vllm/issues/74261) | [Bug]: Rust frontend: `vllm-rs render` memory grows with the number of | multi-modality, rust | 2026-12-15 |
| [#74323](https://github.com/vllm-project/vllm/issues/74323) | [Bug]: Signed int32 token-offset overflow in triton_merge_attn_states. | rocm | 2026-12-15 |
| [#72875](https://github.com/vllm-project/vllm/issues/72875) | [RFC]: Replace the Python KV Cache Manager with Rust | RFC, rust, kv-cache-manager | 2026-12-15 |
| [#74403](https://github.com/vllm-project/vllm/issues/74403) | [Bug]: draft_model with a standalone Qwen3.5 checkpoint is rewritten t | qwen | 2026-12-15 |
| [#74114](https://github.com/vllm-project/vllm/issues/74114) | [RFC]: Weight Checker Architecture & Feature Parity Roadmap for RL | RFC, rl, quantization | 2026-12-15 |
| [#74449](https://github.com/vllm-project/vllm/issues/74449) | [RFC][Rust Frontend]: Extension composition and lifecycle for the supe | rust | 2026-12-15 |
| [#52911](https://github.com/vllm-project/vllm/issues/52911) | [RFC]: DeepSeek-V4-Pro Performance Optimization on ROCm (Phase Two) | rocm, RFC, deepseek, DSv4 | 2026-12-15 |
| [#74215](https://github.com/vllm-project/vllm/issues/74215) | [Bug]: torch.ops._C.gptq_shuffle: SIGFPE (exit 136) when bit == 0 — un | bug, quantization | 2026-12-15 |
| [#74139](https://github.com/vllm-project/vllm/issues/74139) | [RFC]: [KV Offload] Unified Lifecycle Contract & Parameterized Conform | — | 2026-12-15 |
| [#74412](https://github.com/vllm-project/vllm/issues/74412) | [Bug]: ZAYA1.5 single_forward on ROCm no longer defaults cudagraph_mod | bug, rocm | 2026-12-14 |
| [#74400](https://github.com/vllm-project/vllm/issues/74400) | [Bug]: NIXL push mode silently skips KV transfer when the router omits | kv-connector | 2026-12-14 |
| [#65502](https://github.com/vllm-project/vllm/issues/65502) | [RFC]: First-class, trusted forwarded prompt token IDs on the chat, Me | — | 2026-12-14 |

## Summary by Component

| Component | Commits |
|-----------|:-------:|
| ROCm / AMD | 102 |
| Multimodal | 59 |
| Attention | 51 |
| Other | 50 |
| KV Cache / Offload | 47 |
| MoE / Expert Parallel | 37 |
| Disaggregation / PD | 36 |
| Serving / API | 33 |
| Scheduler / Engine | 29 |
| CI / Build | 29 |
| Models | 28 |
| Quantization | 21 |
| Perf / Benchmark | 15 |
| Speculative Decoding | 13 |
| LoRA | 12 |
| Docs | 3 |
| Compilation / CUDA Graph | 2 |

## ROCm / AMD  (102 commits)

- **2026-12-15** [`2ad2330600`](https://github.com/vllm-project/vllm/commit/2ad2330600) [#72609](https://github.com/vllm-project/vllm/pull/72609)
  [ROCm][Mamba] Fix read-after write hazard in convert_rs_fp16x2 causing test_replayssm_standard_decode_stochastic_rounding to fail in Triton 3.9 for ROCm 10.2 (#72609)
  _Files: `setup.py`, `tests/kernels/mamba/test_mamba_ssm.py`, `vllm/model_executor/layers/mamba/ops/cvt_sr_f16_f32.ll`, `vllm/model_executor/layers/mamba/ops/mamba_ssm.py` _+1 more__
- **2026-12-14** [`57701430bf`](https://github.com/vllm-project/vllm/commit/57701430bf) [#69919](https://github.com/vllm-project/vllm/pull/69919)
  [ROCm] Replace deprecated __hip_atomic_load with __scoped_atomic_load_n (#69919)
  _Files: `csrc/attention/dsa/topk/persistent_topk.cuh`, `csrc/rocm/rdna_decode_attn.cu`, `csrc/rocm/skinny_gemms.cuh`_
- **2026-12-14** [`0a3d6f7038`](https://github.com/vllm-project/vllm/commit/0a3d6f7038) [#71458](https://github.com/vllm-project/vllm/pull/71458)
  [ROCm] Fit the Muse Spark router's 257-1024 token tile in LDS on Triton 3.9 for ROCm 10.2 (#71458)
  _Files: `tests/kernels/test_muse_spark_router_bf16x3.py`, `vllm/models/muse_spark/amd/ops/router_bf16x3.py`_
- **2026-12-14** [`7a2304db7d`](https://github.com/vllm-project/vllm/commit/7a2304db7d) [#72103](https://github.com/vllm-project/vllm/pull/72103)
  [ROCm][CI] Fix test_rotary_embedding and test_fused_indexer_q_rope_quant on ROCm 10.2 by bounding RoPE outputs by the exact rotation (#72103)
  _Files: `tests/kernels/core/test_rotary_embedding_mla_cache_fused.py`, `tests/kernels/ir/test_rotary_embedding.py`, `tests/kernels/test_fused_indexer_q_rope_quant.py`, `tests/kernels/utils.py`_
- **2026-12-14** [`2415be71ad`](https://github.com/vllm-project/vllm/commit/2415be71ad) [#65754](https://github.com/vllm-project/vllm/pull/65754)
  [ROCm][RDNA][MoE] Add hybrid W4A16 MoE backend for gfx115x (HIP decode + Triton prefill) (#65754)
  _Files: `CMakeLists.txt`, `csrc/rocm/ops_stable.h`, `csrc/rocm/skinny_gemms_int4.cuh`, `csrc/rocm/skinny_gemms_int4.h` _+12 more__
- **2026-12-14** [`4579663d4f`](https://github.com/vllm-project/vllm/commit/4579663d4f) [#72915](https://github.com/vllm-project/vllm/pull/72915)
  [CI][ROCm] Give the generated RDNA attention units provenance in the kernel map (#72915)
  _Files: `cmake/rocm_rdna_attn.cmake`, `tests/tools/test_kernel_symbol_map.py`, `tools/ci/rocm_kernel_symbol_map.py`_
- **2026-12-14** [`39bd8d5612`](https://github.com/vllm-project/vllm/commit/39bd8d5612) [#71245](https://github.com/vllm-project/vllm/pull/71245)
  [ROCm][Model] Add Amazon-FMR Ergo (#71245)
  _Files: `.buildkite/test-amd.yaml`, `.buildkite/test_areas/distributed.yaml`, `.buildkite/test_areas/model_executor.yaml`, `.buildkite/test_areas/models_basic.yaml` _+17 more__
- **2026-12-14** [`98a38a32ae`](https://github.com/vllm-project/vllm/commit/98a38a32ae) [#73188](https://github.com/vllm-project/vllm/pull/73188)
  [MoE] Make expert-bias support an opt-in kernel capability (#73188)
  _Files: `docs/design/plugin_system.md`, `tests/kernels/moe/test_cutedsl_moe.py`, `tests/kernels/moe/test_moe_layer.py`, `tests/kernels/moe/test_ocp_mx_moe.py` _+27 more__
- **2026-12-14** [`437f8a3521`](https://github.com/vllm-project/vllm/commit/437f8a3521) [#71788](https://github.com/vllm-project/vllm/pull/71788)
  [ROCm][Muse Spark] Monokernel: FP8 dense weights and FP8 (e4m3) KV cache for the decoder and the DSpark drafter (#71788)
  _Files: `.buildkite/test_areas/distributed.yaml`, `.buildkite/test_areas/monokernels.yaml`, `docs/models/supported_models.md`, `tests/distributed/test_muse_spark_drafter_fp8_kv.py` _+14 more__
- **2026-12-14** [`28a900f3f5`](https://github.com/vllm-project/vllm/commit/28a900f3f5) [#73256](https://github.com/vllm-project/vllm/pull/73256)
  [ROCm][Perf] Handle missing memory-side cache in skinny GEMM guard (#73256)
  _Files: `tests/model_executor/layers/test_lmhead_skinny_gemm_guard.py`, `vllm/envs.py`, `vllm/model_executor/layers/utils.py`_
- **2026-12-14** [`42dfe1d2f5`](https://github.com/vllm-project/vllm/commit/42dfe1d2f5) [#69616](https://github.com/vllm-project/vllm/pull/69616)
  [ROCm][Bugfix][MoE] Keep fused shared experts computed once per token under DP + EP with AG/RS dispatch (#69616)
  _Files: `tests/kernels/moe/test_rocm_aiter_topk.py`, `vllm/model_executor/layers/fused_moe/experts/rocm_aiter_moe.py`, `vllm/model_executor/layers/fused_moe/prepare_finalize/naive_dp_ep.py`_
- **2026-12-13** [`d3c988236e`](https://github.com/vllm-project/vllm/commit/d3c988236e) [#73172](https://github.com/vllm-project/vllm/pull/73172)
  [ROCm][CI] Add non-eager GPT-OSS GSM8K steps for Strix Halo and R9700 (#73172)
  _Files: `.buildkite/test-amd.yaml`, `tests/evals/gsm8k/configs/gpt-oss-20b-gfx1151.yaml`, `tests/evals/gsm8k/configs/gpt-oss-20b-gfx1201.yaml`, `tests/evals/gsm8k/configs/models-gfx1151.txt` _+1 more__
- **2026-12-13** [`b052dcda17`](https://github.com/vllm-project/vllm/commit/b052dcda17) [#72527](https://github.com/vllm-project/vllm/pull/72527)
  [Bugfix][ROCm][Qwen4Exp] Pin the PLE table at its exact size instead of the next power of two (#72527)
  _Files: `tests/models/qwen4_exp/test_ple.py`, `vllm/models/qwen4_exp/common/ngram_embedding.py`_
- **2026-12-13** [`a68008c275`](https://github.com/vllm-project/vllm/commit/a68008c275) [#71778](https://github.com/vllm-project/vllm/pull/71778)
  [ROCm][Muse Spark] Monokernel: compile launchers once, fail-stop on peer timeouts, lower HM / HA fixed costs (#71778)
  _Files: `tests/models/test_muse_spark_rocm_mono.py`, `vllm/models/muse_spark/amd/mono/README.md`, `vllm/models/muse_spark/amd/mono/decoder.py`, `vllm/models/muse_spark/amd/mono/drafter.py` _+6 more__
- **2026-12-13** [`2e8a03db49`](https://github.com/vllm-project/vllm/commit/2e8a03db49) [#68970](https://github.com/vllm-project/vllm/pull/68970)
  [Bugfix][Model] Skip unbuilt indexer weights in DeepseekV32Model loaders (#68970)
  _Files: `.buildkite/test_areas/models_basic.yaml`, `tests/models/deepseek_v32/test_indexer_skip.py`, `vllm/models/deepseek_v32/amd/model.py`, `vllm/models/deepseek_v32/nvidia/model.py`_
- **2026-12-12** [`5d8fb5b037`](https://github.com/vllm-project/vllm/commit/5d8fb5b037) [#73517](https://github.com/vllm-project/vllm/pull/73517)
  [Kernel] Remove gptq_gemm and ExllamaLinearKernel (#73517)
  _Files: `CMakeLists.txt`, `csrc/ops.h`, `csrc/quantization/activation_kernels.cu`, `csrc/quantization/gptq/compat.cuh` _+24 more__
- **2026-12-12** [`f1d2ef2f8e`](https://github.com/vllm-project/vllm/commit/f1d2ef2f8e) [#73426](https://github.com/vllm-project/vllm/pull/73426)
  [Model][Spec Decode] ZAYA1.5-8B-Diffusion: single- and double-forward self-speculative decoding (#73426)
  _Files: `.buildkite/test_areas/models_basic.yaml`, `.gitignore`, `benchmarks/kernels/benchmark_moe.py`, `docs/features/speculative_decoding/README.md` _+93 more__
- **2026-12-12** [`c75d81d160`](https://github.com/vllm-project/vllm/commit/c75d81d160) [#70002](https://github.com/vllm-project/vllm/pull/70002)
  [ROCm][Kernel] Migrate skinny gemms to libtorch stable (#70002)
  _Files: `CMakeLists.txt`, `csrc/quantization/w8a8/fp8/common.cuh`, `csrc/rocm/dispatch_utils.h`, `csrc/rocm/ops.h` _+15 more__
- **2026-12-12** [`6bd44f0c26`](https://github.com/vllm-project/vllm/commit/6bd44f0c26) [#71719](https://github.com/vllm-project/vllm/pull/71719)
  [Bugfix][Spec Decode][PP] Keep the target input embedding on the last PP stage for drafters (#71719)
  _Files: `.buildkite/test_areas/spec_decode.yaml`, `docs/features/speculative_decoding/README.md`, `tests/models/test_registry.py`, `tests/v1/e2e/spec_decode/test_mtp_parallel_load.py` _+32 more__
- **2026-12-12** [`94c3c76329`](https://github.com/vllm-project/vllm/commit/94c3c76329) [#71891](https://github.com/vllm-project/vllm/pull/71891)
  [Recipe][ROCm] DeepSeek-V4.1-Flash MI355X AgentX PD disaggregation over Mooncake (main nightly) (#71891)
  _Files: `recipes/models/deepseek-ai/DeepSeek-V4.1-Flash.yaml`_
- **2026-12-12** [`f3a973288b`](https://github.com/vllm-project/vllm/commit/f3a973288b) [#69180](https://github.com/vllm-project/vllm/pull/69180)
  [Spec Decode][Mamba] GDN ReplaySSM for Qwen3.5/3.6 speculative decoding (#69180)
  _Files: `docs/features/automatic_prefix_caching.md`, `tests/kernels/mamba/test_replayssm_spec_decode_gdn.py`, `tests/kernels/mamba/test_ssu_dispatch.py`, `tests/model_executor/test_qwen_triton_warmup.py` _+18 more__
- **2026-12-11** [`0b77a0f7d2`](https://github.com/vllm-project/vllm/commit/0b77a0f7d2) [#70848](https://github.com/vllm-project/vllm/pull/70848)
  [ROCm][Model] Inkling 2 mini (#70848)
  _Files: `docs/models/supported_models.md`, `tests/models/inkling2/test_attention.py`, `tests/models/inkling2/test_core_ops.py`, `tests/models/inkling2/test_dspark.py` _+18 more__
- **2026-12-11** [`b386d51529`](https://github.com/vllm-project/vllm/commit/b386d51529) [#73737](https://github.com/vllm-project/vllm/pull/73737)
  [CI][ROCm] Spawn engine processes in the AMD V1 Attention steps (#73737)
  _Files: `.buildkite/test_areas/attention.yaml`_
- **2026-12-11** [`57b3937344`](https://github.com/vllm-project/vllm/commit/57b3937344) [#73689](https://github.com/vllm-project/vllm/pull/73689)
  [CI][ROCm] Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with AITER RMSNorm (#73689)
  _Files: `tests/models/multimodal/generation_ppl_test/test_qwen.py`_
- **2026-12-11** [`1bafc73729`](https://github.com/vllm-project/vllm/commit/1bafc73729) [#55098](https://github.com/vllm-project/vllm/pull/55098)
  [ROCm] Route AWQ linear through choose_mp_linear_kernel (#55098)
  _Files: `tests/quantization/test_auto_awq.py`, `vllm/model_executor/layers/quantization/auto_awq.py`_
- **2026-12-11** [`c9f30c6ebc`](https://github.com/vllm-project/vllm/commit/c9f30c6ebc) [#73121](https://github.com/vllm-project/vllm/pull/73121)
  [Bugfix][LoRA] Fix lm_head-only LoRA warmup and enable lm_head LoRA on Qwen4Exp (#73121)
  _Files: `tests/lora/test_lora_manager.py`, `vllm/lora/model_manager.py`, `vllm/models/qwen4_exp/amd/model.py`, `vllm/models/qwen4_exp/nvidia/model.py` _+1 more__
- **2026-12-11** [`407a5016b1`](https://github.com/vllm-project/vllm/commit/407a5016b1) [#71603](https://github.com/vllm-project/vllm/pull/71603)
  [Bugfix][Hy4] Fix PP buffer slicing for M-RoPE positions (#71603)
  _Files: `vllm/models/hy_v4/amd/model.py`, `vllm/models/hy_v4/nvidia/model.py`_
- **2026-12-11** [`907669cb22`](https://github.com/vllm-project/vllm/commit/907669cb22) [#69719](https://github.com/vllm-project/vllm/pull/69719)
  [ROCm][CI] Add an aiter unified attention decode test mirroring FlashInfer XQA (#69719)
  _Files: `tests/v1/attention/test_attention_backends.py`_
- **2026-12-11** [`566215bbbb`](https://github.com/vllm-project/vllm/commit/566215bbbb) [#69685](https://github.com/vllm-project/vllm/pull/69685)
  [ROCm][CI] Run the per-PR MI355 8-GPU steps only on the csrc files they use (#69685)
  _Files: `.buildkite/test_areas/monokernels.yaml`_
- **2026-12-11** [`215acf2c54`](https://github.com/vllm-project/vllm/commit/215acf2c54) [#70311](https://github.com/vllm-project/vllm/pull/70311)
  [ROCm][Perf] Fuse GeluAndMul(tanh) with per-token FP8 quantization of the down_proj input (#70311)
  _Files: `docs/features/quantization/online.md`, `tests/fusion/test_quant_activation_contract.py`, `tests/kernels/test_fused_quant_activation.py`, `vllm/model_executor/kernels/linear/fp8/pytorch.py` _+3 more__
- **2026-12-11** [`f24e976403`](https://github.com/vllm-project/vllm/commit/f24e976403) [#72408](https://github.com/vllm-project/vllm/pull/72408)
  [ROCm][CI] Trim the amd-kernels route tests for DeepSeek-V4.1-Flash and run them in CI (#72408)
  _Files: `.buildkite/test-amd.yaml`, `.buildkite/test_areas/kernels.yaml`, `docker/Dockerfile.rocm`, `tests/model_executor/test_amd_kernels_routes.py` _+2 more__
- **2026-12-11** [`27070facb4`](https://github.com/vllm-project/vllm/commit/27070facb4) [#69406](https://github.com/vllm-project/vllm/pull/69406)
  [Platform] Make accelerator UVA tensor views platform-extensible (#69406)
  _Files: `tests/kernels/core/test_uva.py`, `tests/kernels/moe/test_moe.py`, `vllm/model_executor/model_loader/utils.py`, `vllm/model_executor/offloader/uva.py` _+8 more__
- **2026-12-10** [`2e0e628036`](https://github.com/vllm-project/vllm/commit/2e0e628036) [#71085](https://github.com/vllm-project/vllm/pull/71085)
  [ROCm][CI] Run seven MI355 2-GPU steps only on the csrc files they use (#71085)
  _Files: `.buildkite/test_areas/compile.yaml`, `.buildkite/test_areas/distributed.yaml`, `.buildkite/test_areas/kernels.yaml`, `.buildkite/test_areas/misc.yaml`_
- **2026-12-10** [`10ab3ab893`](https://github.com/vllm-project/vllm/commit/10ab3ab893) [#73448](https://github.com/vllm-project/vllm/pull/73448)
  [CI][ROCm] Add nightly GPQA steps for Strix Halo and R9700 (#73448)
  _Files: `.buildkite/test_areas/lm_eval.yaml`_
- **2026-12-10** [`d0cd91ac4c`](https://github.com/vllm-project/vllm/commit/d0cd91ac4c) [#73171](https://github.com/vllm-project/vllm/pull/73171)
  [ROCm][CI] Add Attention Kernels steps for Strix Halo and R9700 (#73171)
  _Files: `.buildkite/test-amd.yaml`_
- **2026-12-10** [`9681182045`](https://github.com/vllm-project/vllm/commit/9681182045) [#73410](https://github.com/vllm-project/vllm/pull/73410)
  [Security] Replace orjson with meteorjson (#73410)
  _Files: `requirements/common.txt`, `requirements/test/cpu.txt`, `requirements/test/cuda.in`, `requirements/test/cuda.txt` _+12 more__
- **2026-12-10** [`98477bfe6c`](https://github.com/vllm-project/vllm/commit/98477bfe6c) [#72479](https://github.com/vllm-project/vllm/pull/72479)
  [Config] Add RuntimeDefault for config fields set at runtime (#72479)
  _Files: `.agents/skills/add-cli-arg/SKILL.md`, `.agents/skills/add-config-field/SKILL.md`, `.claude/skills/add-config-field`, `tests/compile/fullgraph/test_full_graph.py` _+22 more__
- **2026-12-10** [`e22196d83b`](https://github.com/vllm-project/vllm/commit/e22196d83b) [#52979](https://github.com/vllm-project/vllm/pull/52979)
  [ROCm][MoE] Pack UE8M0 scales directly in Triton silu_mul_quant (#52979)
  _Files: `tests/kernels/moe/test_silu_mul_fp8_quant_deep_gemm.py`, `vllm/model_executor/layers/fused_moe/experts/batched_deep_gemm_moe.py`_
- **2026-12-10** [`fd38cfaf1c`](https://github.com/vllm-project/vllm/commit/fd38cfaf1c) [#73270](https://github.com/vllm-project/vllm/pull/73270)
  [ROCm] Add include/hipccl to the LMCache HIP build (#73270)
  _Files: `docker/Dockerfile.rocm`_
- **2026-12-10** [`121823da75`](https://github.com/vllm-project/vllm/commit/121823da75) [#72799](https://github.com/vllm-project/vllm/pull/72799)
  [ROCm] Use the file:// rendezvous again now that AITER accepts FileStore (#72799)
  _Files: `rust/src/chat/examples/README.md`, `rust/src/cmd/examples/README.md`, `rust/src/engine-core-client/examples/README.md`, `rust/src/llm/examples/README.md` _+6 more__
- **2026-12-10** [`4cdfa607fe`](https://github.com/vllm-project/vllm/commit/4cdfa607fe) [#71619](https://github.com/vllm-project/vllm/pull/71619)
  [MoE oracle][2/N] Move generic MXFP4 weight conversion onto the experts classes (#71619)
  _Files: `tests/kernels/moe/modular_kernel_tools/common.py`, `tests/kernels/moe/test_b12x.py`, `tests/kernels/moe/test_cutlass_moe.py`, `tests/kernels/moe/test_deepgemm.py` _+30 more__
- **2026-12-10** [`355bd23731`](https://github.com/vllm-project/vllm/commit/355bd23731) [#72853](https://github.com/vllm-project/vllm/pull/72853)
  [Perf][Qwen] Fuse attention gating with block FP8 quantization (#72853)
  _Files: `tests/kernels/core/test_fused_sigmoid_gate_mul.py`, `vllm/kernels/triton/fused_sigmoid_gate_mul.py`, `vllm/model_executor/models/qwen3_next.py`, `vllm/models/hy_v4/nvidia/attention.py` _+2 more__
- **2026-12-10** [`434cb8cb91`](https://github.com/vllm-project/vllm/commit/434cb8cb91) [#72757](https://github.com/vllm-project/vllm/pull/72757)
  [Model Refactoring] Move Nemotron-H to vllm/models/nemotron_h/ (#72757)
  _Files: `.buildkite/test-amd.yaml`, `.buildkite/test_areas/engine.yaml`, `.buildkite/test_areas/lm_eval.yaml`, `.buildkite/test_areas/model_executor.yaml` _+17 more__
- **2026-12-10** [`974bded893`](https://github.com/vllm-project/vllm/commit/974bded893) [#70473](https://github.com/vllm-project/vllm/pull/70473)
  [Bugfix][Inkling2] Defer same-step prefix hits on short-conv state (#70473)
  _Files: `tests/v1/core/test_kv_cache_planning.py`, `tests/v1/core/test_prefix_caching.py`, `tests/v1/core/test_scheduler.py`, `vllm/models/inkling/amd/sconv_swa_attn.py` _+6 more__
- **2026-12-10** [`7d183981fe`](https://github.com/vllm-project/vllm/commit/7d183981fe) [#69266](https://github.com/vllm-project/vllm/pull/69266)
  [ROCm][Perf] QSA: run FP8 K/V sparse attention as FP8 MFMA on gfx942 and gfx950 (#69266)
  _Files: `tests/models/qwen4_exp/test_qsa_amd.py`, `vllm/models/qwen4_exp/amd/ops/qsa.py`_
- **2026-12-10** [`49a5be3bf0`](https://github.com/vllm-project/vllm/commit/49a5be3bf0) [#71249](https://github.com/vllm-project/vllm/pull/71249)
  [ROCm][Bugfix] Keep the amd-kernels serving transient free without the extensible KV cache (#71249)
  _Files: `docs/features/amd_kernels.md`, `tests/model_executor/test_amd_kernels_routes.py`, `tests/v1/worker/test_gpu_worker.py`, `vllm/config/kernel.py` _+5 more__
- **2026-12-10** [`b6ff852460`](https://github.com/vllm-project/vllm/commit/b6ff852460) [#73195](https://github.com/vllm-project/vllm/pull/73195)
  [Recipe] Add MiniMax M3.1 MI355X UMBP SSD preset (#73195)
  _Files: `recipes/models/MiniMaxAI/MiniMax-M3.1-Flash.yaml`_
- **2026-12-10** [`9822878689`](https://github.com/vllm-project/vllm/commit/9822878689) [#73273](https://github.com/vllm-project/vllm/pull/73273)
  [Recipe] Muse Spark Open: keep prefix caching on for AMD (#73273)
  _Files: `recipes/models/meta-models/Muse-Spark-Open-816B-A42B.yaml`_
- **2026-12-10** [`efc54157f6`](https://github.com/vllm-project/vllm/commit/efc54157f6) [#60911](https://github.com/vllm-project/vllm/pull/60911)
  [ROCm][Bugfix] Fix mixed-ROCm import crash while preserving GPU profiling (#60911)
  _Files: `.buildkite/test_areas/misc.yaml`, `docs/contributing/profiling.md`, `tests/utils_/test_rocm_rtld_global_skip.py`, `tests/v1/worker/test_gpu_profiler.py` _+1 more__
- **2026-12-10** [`e3fd93ca17`](https://github.com/vllm-project/vllm/commit/e3fd93ca17) [#73162](https://github.com/vllm-project/vllm/pull/73162)
  [Qwen4][ROCm] Remove torch.compile (#73162)
  _Files: `tests/models/qwen4_exp/test_hc_ops_amd.py`, `tests/models/qwen4_exp/test_ple.py`, `tests/models/qwen4_exp/test_qsa_amd.py`, `tests/models/qwen4_exp/test_tpsp.py` _+12 more__
- **2026-12-10** [`1167eee019`](https://github.com/vllm-project/vllm/commit/1167eee019) [#71351](https://github.com/vllm-project/vllm/pull/71351)
  [Model] Gemma4: choose per-layer multimodal-prefix attention at construction (#71351)
  _Files: `tests/kernels/attention/test_rocm_rdna_hip.py`, `tests/models/multimodal/processing/test_gemma4.py`, `tests/models/multimodal/processing/test_gemma4_mm_optimizations.py`, `tests/v1/attention/test_attention_backends.py` _+11 more__
- **2026-12-10** [`58bf048dbf`](https://github.com/vllm-project/vllm/commit/58bf048dbf) [#70087](https://github.com/vllm-project/vllm/pull/70087)
  [ROCm][AITER] Support in-place fused add RMSNorm (#70087)
  _Files: `tests/kernels/ir/test_layernorm.py`, `vllm/kernels/aiter_ops.py`_
- **2026-12-10** [`a33c7b8254`](https://github.com/vllm-project/vllm/commit/a33c7b8254) [#70085](https://github.com/vllm-project/vllm/pull/70085)
  [Bugfix][ROCm] Skip unavailable all-reduce fusion without AITER (#70085)
  _Files: `tests/compile/passes/test_pass_manager.py`, `vllm/compilation/passes/pass_manager.py`_
- **2026-12-10** [`487d786fdc`](https://github.com/vllm-project/vllm/commit/487d786fdc) [#72955](https://github.com/vllm-project/vllm/pull/72955)
  [Bugfix][DeepSeek] Don't report other EP ranks' experts as loaded (#72955)
  _Files: `tests/model_executor/model_loader/test_reload.py`, `vllm/model_executor/models/deepseek_mtp.py`, `vllm/model_executor/models/deepseek_v2.py`, `vllm/model_executor/models/glm4_moe_lite.py` _+5 more__
- **2026-12-10** [`a234281b50`](https://github.com/vllm-project/vllm/commit/a234281b50) [#73186](https://github.com/vllm-project/vllm/pull/73186)
  [Model] Inkling 2: make weight updates reload directly (#73186)
  _Files: `tests/models/inkling2/test_moe.py`, `vllm/models/inkling2/amd/model.py`, `vllm/models/inkling2/amd/vision.py`, `vllm/models/inkling2/nvidia/attention.py` _+3 more__
- **2026-12-09** [`6886c6a909`](https://github.com/vllm-project/vllm/commit/6886c6a909) [#70550](https://github.com/vllm-project/vllm/pull/70550)
  [Bugfix] Clear the pending CUDA/HIP error after a failed host (un)registration (#70550)
  _Files: `tests/distributed/test_engram_dp_shard.py`, `tests/distributed/test_shm_broadcast.py`, `tests/kernels/test_engram.py`, `tests/utils_/test_host_memory.py` _+8 more__
- **2026-12-09** [`4e02c02907`](https://github.com/vllm-project/vllm/commit/4e02c02907) [#72507](https://github.com/vllm-project/vllm/pull/72507)
  [ROCm][CI] Run the Qwen4Exp monokernel tests on a whole MI355 GPU (#72507)
  _Files: `.buildkite/test-amd.yaml`, `.buildkite/test_areas/monokernels.yaml`, `tests/models/qwen4_exp/amd_specialized_decode/test_mono_gdn.py`, `vllm/models/qwen4_exp/amd/specialized_decode/README.md` _+2 more__
- **2026-12-09** [`542a4ceb5d`](https://github.com/vllm-project/vllm/commit/542a4ceb5d) [#70677](https://github.com/vllm-project/vllm/pull/70677)
  [Feat] [AMD] dflash2: Fit sliding-window draft pages inside the hybrid page (#70677)
  _Files: `tests/v1/attention/test_backend_per_kind.py`, `vllm/model_executor/layers/attention/attention.py`_
- **2026-12-09** [`6f5c73c62d`](https://github.com/vllm-project/vllm/commit/6f5c73c62d) [#69718](https://github.com/vllm-project/vllm/pull/69718)
  [ROCm][CI] Run aiter unified attention tests on RDNA (#69718)
  _Files: `.buildkite/test-amd.yaml`, `tests/kernels/attention/test_rocm_aiter_unified_attn.py`, `tests/v1/attention/test_attention_backends.py`_
- **2026-12-09** [`9b2d6eb346`](https://github.com/vllm-project/vllm/commit/9b2d6eb346) [#71593](https://github.com/vllm-project/vllm/pull/71593)
  [CI] Require schemathesis 4.27.5 so the schema test keeps streamed line separators in one SSE event (#71593)
  _Files: `requirements/test/cpu.txt`, `requirements/test/cuda.in`, `requirements/test/cuda.txt`, `requirements/test/rocm.in` _+4 more__
- **2026-12-09** [`dbd1dc03c8`](https://github.com/vllm-project/vllm/commit/dbd1dc03c8) [#72515](https://github.com/vllm-project/vllm/pull/72515)
  [CI] Upgrade huggingface-hub to 2.6.0 (#72515)
  _Files: `requirements/common.txt`, `requirements/test/cpu.txt`, `requirements/test/cuda.txt`, `requirements/test/kv_connectors_cuda.txt` _+2 more__
- **2026-12-09** [`a3cd98f880`](https://github.com/vllm-project/vllm/commit/a3cd98f880) [#62736](https://github.com/vllm-project/vllm/pull/62736)
  [ROCm][Kernel] Add split-K and shape-based tiles to Triton W4A16 on gfx950 (#62736)
  _Files: `benchmarks/kernels/benchmark_triton_w4a16_gemm.py`, `tests/kernels/quantization/test_triton_w4a16.py`, `vllm/model_executor/kernels/linear/mixed_precision/triton_w4a16.py`_
- **2026-12-09** [`5bc21eb098`](https://github.com/vllm-project/vllm/commit/5bc21eb098) [#72481](https://github.com/vllm-project/vllm/pull/72481)
  [ROCm][Perf][MiniMax-M3.1] Decode glue: use AITER's fused_shared_w* argument names (#72481)
  _Files: `tests/models/minimax_m3/test_glue_shared.py`, `vllm/models/minimax_m3/amd/glue/runtime.py`, `vllm/models/minimax_m3/amd/glue/shared.py`_
- **2026-12-09** [`ee3f5684ac`](https://github.com/vllm-project/vllm/commit/ee3f5684ac) [#70209](https://github.com/vllm-project/vllm/pull/70209)
  [ROCm][Perf] W4A16: per-dtype dense prefill threshold, bf16 from M=65 (#70209)
  _Files: `tests/kernels/quantization/test_rdna_hybrid_w4a16.py`, `vllm/model_executor/kernels/linear/mixed_precision/rdna_hybrid_w4a16.py`_
- **2026-12-09** [`7db633e137`](https://github.com/vllm-project/vllm/commit/7db633e137) [#56523](https://github.com/vllm-project/vllm/pull/56523)
  [MoE] Complete transition of packed mxfp4 quantization methods to the mxfp4 oracle (#56523)
  _Files: `.buildkite/intel_jobs/test-intel.yaml`, `.buildkite/test_areas/kernels.yaml`, `.buildkite/test_areas/quantization.yaml`, `docs/features/quantization/README.md` _+25 more__
- **2026-12-09** [`409c0af407`](https://github.com/vllm-project/vllm/commit/409c0af407) [#68471](https://github.com/vllm-project/vllm/pull/68471)
  [Bugfix][vLLM IR] Format tensors without reading data in `tensors_str_no_data` (#68471)
  _Files: `.buildkite/test-amd.yaml`, `.buildkite/test_areas/kernels.yaml`, `tests/ir/test_op.py`, `tests/test_logger.py` _+1 more__
- **2026-12-09** [`c0f053be34`](https://github.com/vllm-project/vllm/commit/c0f053be34) [#66769](https://github.com/vllm-project/vllm/pull/66769)
  [ROCm][Attention][Kimi-K3.1] Accept fp8_ds_mla on gfx942 (#66769)
  _Files: `tests/v1/attention/test_sparse_mla_backends.py`, `vllm/v1/attention/backends/mla/rocm_aiter_mla_sparse.py`_
- **2026-12-09** [`090fad9329`](https://github.com/vllm-project/vllm/commit/090fad9329) [#72941](https://github.com/vllm-project/vllm/pull/72941)
  [ROCm][Docs] DeepSeek-V4.1-Flash: MI300X and MI325X AgentX presets from InferenceX #5046 and #5395 (#72941)
  _Files: `recipes/models/deepseek-ai/DeepSeek-V4.1-Flash.yaml`_
- **2026-12-09** [`4255fc93be`](https://github.com/vllm-project/vllm/commit/4255fc93be) [#72383](https://github.com/vllm-project/vllm/pull/72383)
  [ROCm][Perf][DSv4.1] Support EPLB initial placement for static mode and add expert placement plan for DeepSeek-V4.1-Flash (#72383)
  _Files: `.buildkite/test-amd.yaml`, `.buildkite/test_areas/kernels.yaml`, `docs/serving/expert_parallel_deployment.md`, `setup.py` _+23 more__
- **2026-12-09** [`8fd55d77fc`](https://github.com/vllm-project/vllm/commit/8fd55d77fc) [#71402](https://github.com/vllm-project/vllm/pull/71402)
  [ROCm][Perf] Add quantized FlyDSL all-reduce for large eager TP collectives (#71402)
  _Files: `tests/distributed/test_quick_all_reduce.py`, `vllm/_aiter_ops.py`, `vllm/distributed/device_communicators/quick_all_reduce.py`, `vllm/envs.py`_
- **2026-12-09** [`4f3cf68868`](https://github.com/vllm-project/vllm/commit/4f3cf68868) [#72820](https://github.com/vllm-project/vllm/pull/72820)
  [CI] Bump Transformers version to 5.27.0 (#72820)
  _Files: `requirements/common.txt`, `requirements/test/cpu.txt`, `requirements/test/cuda.in`, `requirements/test/cuda.txt` _+8 more__
- **2026-12-09** [`0af4466462`](https://github.com/vllm-project/vllm/commit/0af4466462) [#72893](https://github.com/vllm-project/vllm/pull/72893)
  [Bugfix][MRV2] Set the current stream before the model runner caches it (#72893)
  _Files: `.buildkite/test-amd.yaml`, `.buildkite/test_areas/kernels.yaml`, `.buildkite/test_areas/lm_eval.yaml`, `.buildkite/test_areas/quantization.yaml` _+2 more__
- **2026-12-09** [`88134d4443`](https://github.com/vllm-project/vllm/commit/88134d4443) [#72164](https://github.com/vllm-project/vllm/pull/72164)
  [ROCm][Quantization] Add FP8 W8A16 dequant linear kernel for ROCm and CPU (#72164)
  _Files: `tests/evals/gsm8k/configs/humming/Qwen2-1.5B-Instruct-FP8W8-ROCm.yaml`, `tests/evals/gsm8k/configs/humming/config-rocm.yaml`, `tests/quantization/test_compressed_tensors.py`, `vllm/model_executor/kernels/linear/__init__.py` _+2 more__
- **2026-12-09** [`798cec8639`](https://github.com/vllm-project/vllm/commit/798cec8639) [#66322](https://github.com/vllm-project/vllm/pull/66322)
  [ROCm][Attention] Support PCP and DCP on ROCM_AITER_MLA_SPARSE and mirror LM Eval PCP on MI355 (#66322)
  _Files: `.buildkite/test_areas/lm_eval.yaml`, `tests/evals/gsm8k/configs/GLM-5.2-MXFP4-TP1-PCP4-DCP4-EP-ROCm.yaml`, `tests/evals/gsm8k/configs/GLM-5.2-MXFP4-TP1-PCP4-EP-ROCm.yaml`, `tests/evals/gsm8k/configs/GLM-5.2-MXFP4-TP2-PCP2-EP-ROCm.yaml` _+15 more__
- **2026-12-09** [`2ef14f90f0`](https://github.com/vllm-project/vllm/commit/2ef14f90f0) [#72846](https://github.com/vllm-project/vllm/pull/72846)
  [Bugfix][Spec Decode][Qwen4Exp] Avoid temporary MTP vocab allocations (#72846)
  _Files: `vllm/models/qwen4_exp/amd/model.py`, `vllm/models/qwen4_exp/amd/mtp.py`, `vllm/models/qwen4_exp/nvidia/model.py`, `vllm/models/qwen4_exp/nvidia/mtp.py` _+2 more__
- **2026-12-09** [`0e2973ef23`](https://github.com/vllm-project/vllm/commit/0e2973ef23) [#64735](https://github.com/vllm-project/vllm/pull/64735)
  [Refactor] Simplify GLM sparse indexer decode grouping with gather (#64735)
  _Files: `.buildkite/test_areas/attention.yaml`, `tests/v1/attention/test_sparse_indexer_decode_seq_lens.py`, `vllm/models/glm5next/amd/sparse_indexer.py`, `vllm/models/glm5next/common/sparse_indexer.py` _+1 more__
- **2026-12-09** [`c49ad619b5`](https://github.com/vllm-project/vllm/commit/c49ad619b5) [#69950](https://github.com/vllm-project/vllm/pull/69950)
  [ROCm][Kernel] Migrate quick reduce to libtorch stable (#69950)
  _Files: `CMakeLists.txt`, `csrc/attention/octave_rdna4/torch_bindings.cpp`, `csrc/attention/octave_torch_bindings.cpp`, `csrc/rocm/quickreduce/custom_quickreduce.cu` _+4 more__
- **2026-12-09** [`9f07cbd062`](https://github.com/vllm-project/vllm/commit/9f07cbd062) [#67327](https://github.com/vllm-project/vllm/pull/67327)
  [Feat] [AMD] ultraquant: Add MTP verify decode (#67327)
  _Files: `.buildkite/test_areas/kernels.yaml`, `tests/kernels/ultraquant/test_flydsl_decode_d256.py`, `tests/kernels/ultraquant/test_spec_decode.py`, `vllm/v1/attention/backends/turboquant_attn.py` _+3 more__
- **2026-12-08** [`b624cae81f`](https://github.com/vllm-project/vllm/commit/b624cae81f) [#72023](https://github.com/vllm-project/vllm/pull/72023)
  [ROCm][Perf][DSv4.1] Faster DSv4.1 mono decode: fp8_e4m3 KV, merged K2+K1, K2 seam, DSpark draft fusions, step glue and fused LM head (#72023)
  _Files: `.buildkite/test_areas/monokernels.yaml`, `tests/models/test_deepseek_v41_pcp.py`, `tests/models/test_dspark_mla.py`, `tests/models/test_dsv41_mono_decode.py` _+31 more__
- **2026-12-08** [`43075931c4`](https://github.com/vllm-project/vllm/commit/43075931c4) [#67354](https://github.com/vllm-project/vllm/pull/67354)
  [CI][ROCm] Mirror PP equivalence tests on AMD (#67354)
  _Files: `.buildkite/test_areas/models_distributed.yaml`, `tests/models/test_pp_equivalence.py`, `vllm/models/deepseek_v4/__init__.py`, `vllm/models/deepseek_v41/__init__.py`_
- **2026-12-08** [`53bbcf18ab`](https://github.com/vllm-project/vllm/commit/53bbcf18ab) [#67573](https://github.com/vllm-project/vllm/pull/67573)
  [ROCm][Build] Install device code through the device-<arch> extras in one pip install (#67573)
  _Files: `docker/Dockerfile.rocm_base`, `docker/Dockerfile.rocm_base_gfx1250`_
- **2026-12-08** [`70d00f8b31`](https://github.com/vllm-project/vllm/commit/70d00f8b31) [#68505](https://github.com/vllm-project/vllm/pull/68505)
  [Refactor][Quantization] Split FP8 and int8 linear kernels into fp8/ and int8/, drop ScaledMM names (#68505)
  _Files: `.buildkite/hardware_tests/cpu.yaml`, `.buildkite/test_areas/distributed.yaml`, `.buildkite/test_areas/models_basic.yaml`, `.github/mergify.yml` _+73 more__
- **2026-12-08** [`0b7e4fefc4`](https://github.com/vllm-project/vllm/commit/0b7e4fefc4) [#72653](https://github.com/vllm-project/vllm/pull/72653)
  [Chore] Burn down the ty baseline: Phase 1, PR 1 (Cleanups) (#72653)
  _Files: `tests/entrypoints/launchers/test_ssl_cert_refresher.py`, `tests/entrypoints/llm/test_accuracy.py`, `tests/kernels/moe/test_deepep_v2_moe.py`, `tests/kernels/quantization/test_rdna_hybrid_w4a16.py` _+50 more__
- **2026-12-08** [`acc9667300`](https://github.com/vllm-project/vllm/commit/acc9667300) [#72867](https://github.com/vllm-project/vllm/pull/72867)
  [ROCm] Drop the block-table wipe now that AITER bounds its page gather (#72867)
  _Files: `tests/v1/worker/test_gpu_block_table.py`, `vllm/v1/worker/gpu/block_table.py`, `vllm/v1/worker/gpu_worker.py`_
- **2026-12-08** [`1802262d33`](https://github.com/vllm-project/vllm/commit/1802262d33) [#72852](https://github.com/vllm-project/vllm/pull/72852)
  [ROCm][CI] Give the R9700 GPQA steps their own config so the server starts (#72852)
  _Files: `.buildkite/test-amd.yaml`, `tests/evals/gpt_oss/configs/gpt-oss-20b-gfx1201.yaml`, `tests/evals/gpt_oss/configs/models-gfx1201.txt`_
- **2026-12-08** [`04e567bade`](https://github.com/vllm-project/vllm/commit/04e567bade) [#72165](https://github.com/vllm-project/vllm/pull/72165)
  [ROCm][Quantization] Run compressed-tensors MXFP4A16 checkpoints weight-only on ROCm (#72165)
  _Files: `tests/evals/gsm8k/test_gsm8k_correctness.py`, `tests/quantization/test_compressed_tensors.py`, `vllm/model_executor/kernels/linear/mxfp4/emulation.py`, `vllm/model_executor/layers/quantization/compressed_tensors/compressed_tensors.py` _+1 more__
- **2026-12-08** [`087f3bfe38`](https://github.com/vllm-project/vllm/commit/087f3bfe38) [#72155](https://github.com/vllm-project/vllm/pull/72155)
  [ROCm][Tests] Harden the DSv41 decode kernel tests and run them on MI355 (#72155)
  _Files: `.buildkite/test_areas/monokernels.yaml`, `tests/kernels/models/amd/test_dsv41_gfx942_fused_markov.py`, `tests/models/test_dsv41_mono_numerics.py`_
- **2026-12-08** [`bcf33c0fe2`](https://github.com/vllm-project/vllm/commit/bcf33c0fe2) [#71824](https://github.com/vllm-project/vllm/pull/71824)
  [CI] Bump Transformers version to 5.26.0 (#71824)
  _Files: `requirements/common.txt`, `requirements/test/cpu.txt`, `requirements/test/cuda.in`, `requirements/test/cuda.txt` _+11 more__
- **2026-12-08** [`917ce22b5a`](https://github.com/vllm-project/vllm/commit/917ce22b5a) [#72701](https://github.com/vllm-project/vllm/pull/72701)
  [Bugfix][ROCm] Stop forcing legacy HSA IPC in ROCm images (#72701)
  _Files: `docker/Dockerfile.rocm`, `docker/Dockerfile.rocm_gfx1250`_
- **2026-12-08** [`130bbe3e4d`](https://github.com/vllm-project/vllm/commit/130bbe3e4d) [#69471](https://github.com/vllm-project/vllm/pull/69471)
  [ROCm] Lower the extensible KV cache margin floor back to 2 GiB (#69471)
  _Files: `vllm/v1/worker/extensible_kv_cache.py`_
- **2026-12-08** [`05574f85bf`](https://github.com/vllm-project/vllm/commit/05574f85bf) [#65410](https://github.com/vllm-project/vllm/pull/65410)
  [ROCm][Step5] Give the CSA prefill indexer its own ROCm kernel, with native fnuz FP8 MFMA on gfx942 (#65410)
  _Files: `.buildkite/test-amd.yaml`, `.buildkite/test_areas/models_basic.yaml`, `tests/models/step5/test_amd_csa_indexer_scores.py`, `vllm/models/step5/amd/csa_attention.py` _+1 more__
- **2026-12-08** [`8bef93323b`](https://github.com/vllm-project/vllm/commit/8bef93323b) [#72791](https://github.com/vllm-project/vllm/pull/72791)
  [CI][ROCm] Run the MI300 DPX groups broken by #71717 on MI300 (#72791)
  _Files: `.buildkite/test-amd.yaml`, `.buildkite/test_areas/kernels.yaml`, `.buildkite/test_areas/lm_eval.yaml`, `.buildkite/test_areas/quantization.yaml`_
- **2026-12-08** [`36b0fd4d94`](https://github.com/vllm-project/vllm/commit/36b0fd4d94) [#72621](https://github.com/vllm-project/vllm/pull/72621)
  [ROCm][Bugfix][DSv4.1] Keep the amd_kernels indexer route's skip_decode within its own call (#72621)
  _Files: `tests/models/deepseek_v41/amd/test_amd_kernels_routes.py`, `vllm/models/deepseek_v41/amd/rocm.py`_
- **2026-12-08** [`4fe6dfb8f0`](https://github.com/vllm-project/vllm/commit/4fe6dfb8f0) [#68124](https://github.com/vllm-project/vllm/pull/68124)
  [ROCm][Perf][DSv4.1] Mono: tuned K1/K2 for every compress ratio at TP2 (#68124)
  _Files: `tests/models/test_dsv41_mono_numerics.py`, `vllm/models/deepseek_v41/amd/mono/README.md`, `vllm/models/deepseek_v41/amd/mono/layer.py`, `vllm/models/deepseek_v41/amd/mono/runner.py`_
- **2026-12-08** [`6a9800614a`](https://github.com/vllm-project/vllm/commit/6a9800614a) [#71469](https://github.com/vllm-project/vllm/pull/71469)
  [Kimi-Linear/K3][XPU] Isolate Kimi implementations from ROCm (#71469)
  _Files: `.buildkite/intel_jobs/models_language_intel.yaml`, `tests/models/language/generation/test_kimi_linear.py`, `vllm/models/kimi_k3/__init__.py`, `vllm/models/kimi_k3/xpu/__init__.py` _+6 more__
- **2026-12-08** [`16ef4223f6`](https://github.com/vllm-project/vllm/commit/16ef4223f6) [#70829](https://github.com/vllm-project/vllm/pull/70829)
  [Core][Spec Decode] Allow prefill nodes to skip Mamba speculative blocks (#70829)
  _Files: `docs/features/speculative_decoding/README.md`, `tests/compile/test_config.py`, `tests/models/kimi_k3/test_amd_kda_checkpoint.py`, `tests/models/kimi_k3/test_kda_metadata.py` _+20 more__
- **2026-12-08** [`eea6499852`](https://github.com/vllm-project/vllm/commit/eea6499852) [#64928](https://github.com/vllm-project/vllm/pull/64928)
  [ROCm][Multimodal][MiniMax-M3, M3.1-Flash] FP8 ViT attention: opt-in AITER asm path for head_dim 80 (padded to 128); single-writer scale file (#64928)
  _Files: `docs/features/quantization/fp8_vit_attn.md`, `tests/kernels/attention/test_mha_attn.py`, `tests/kernels/core/test_vit_fp8_scaling.py`, `tests/test_envs.py` _+6 more__
- **2026-12-08** [`db8f03fe87`](https://github.com/vllm-project/vllm/commit/db8f03fe87) [#72322](https://github.com/vllm-project/vllm/pull/72322)
  [ROCm] Bump AITER to v0.1.31.post1 (#72322)
  _Files: `docker/Dockerfile.rocm`, `docker/Dockerfile.rocm_base`, `docker/Dockerfile.rocm_base_gfx1250`, `tests/kernels/moe/test_modular_kernel_combinations.py` _+1 more__
- **2026-12-08** [`1b6097dc52`](https://github.com/vllm-project/vllm/commit/1b6097dc52) [#72230](https://github.com/vllm-project/vllm/pull/72230)
  [Bugfix][ROCm] Octave KV: no scratch in RDNA decode kernels (gfx1151, ROCm 10), test it (#72230)
  _Files: `csrc/attention/octave_attn.cu`, `csrc/attention/octave_decode_wmma_rdna3.cu`, `tests/kernels/attention/test_rocm_octave.py`_
- **2026-12-08** [`bc6b89ad68`](https://github.com/vllm-project/vllm/commit/bc6b89ad68) [#71846](https://github.com/vllm-project/vllm/pull/71846)
  [Misc] Raise the minimum Transformers version to 5.18.0 (#71846)
  _Files: `docs/models/supported_models.md`, `requirements/common.txt`, `tests/models/glm5next/test_sequence_parallel.py`, `tests/models/hy_v4/test_flash_swa_kv_cache_dtype.py` _+24 more__
- **2026-12-08** [`716091df5f`](https://github.com/vllm-project/vllm/commit/716091df5f) [#71232](https://github.com/vllm-project/vllm/pull/71232)
  [Recipe][ROCm] Add Amazon-FMR/Ergo on AMD Instinct MI350X and MI355X (#71232)
  _Files: `recipes/models/Amazon-FMR/Ergo.yaml`_
- **2026-12-08** [`353cd1da89`](https://github.com/vllm-project/vllm/commit/353cd1da89) [#70882](https://github.com/vllm-project/vllm/pull/70882)
  [ROCm] Support `nvfp4_per_token` quantization on MI350, used by default for `MiniMaxAI/MiniMaxM3.1-Flash` (#70882)
  _Files: `.buildkite/test_areas/kernels.yaml`, `.buildkite/test_areas/quantization.yaml`, `benchmarks/kernels/benchmark_nvfp4_emulation_moe.py`, `docs/features/quantization/online.md` _+15 more__

## Multimodal  (59 commits)

- **2026-12-15** [`b1b7ed4b41`](https://github.com/vllm-project/vllm/commit/b1b7ed4b41) [#68853](https://github.com/vllm-project/vllm/pull/68853)
  [Frontend][EPD] Return prompt features from Python Generate (#68853)
  _Files: `docs/features/disagg_encoder.md`, `docs/serving/online_serving/renderer.md`, `examples/disaggregated/disaggregated_encoder/disagg_epd_proxy.py`, `tests/entrypoints/e2e/scale_out/token_in_token_out/test_serving_multimodal_tokens.py` _+12 more__
- **2026-12-15** [`5b2921a35a`](https://github.com/vllm-project/vllm/commit/5b2921a35a) [#73713](https://github.com/vllm-project/vllm/pull/73713)
  [Bugfix][MM] Exclude chat turn tokens from the Gemma PPL tests (#73713)
  _Files: `tests/models/multimodal/generation_ppl_test/test_gemma.py`_
- **2026-12-14** [`4a9da59fc7`](https://github.com/vllm-project/vllm/commit/4a9da59fc7) [#72034](https://github.com/vllm-project/vllm/pull/72034)
  [Model] Support SigLIP2 NaFlex embedding models (#72034)
  _Files: `docs/models/pooling_models/embed.md`, `tests/models/multimodal/pooling/test_siglip.py`, `tests/models/registry.py`, `vllm/model_executor/models/registry.py` _+3 more__
- **2026-12-14** [`d047f0bda1`](https://github.com/vllm-project/vllm/commit/d047f0bda1) [#73144](https://github.com/vllm-project/vllm/pull/73144)
  [4/4][Rust Frontend] Add multimodal SHM cache hit benchmark to vllm-bench (#73144)
  _Files: `rust/Cargo.lock`, `rust/src/bench/Cargo.toml`, `rust/src/bench/src/benchmark.rs`, `rust/src/bench/src/cli.rs` _+3 more__
- **2026-12-14** [`e9afc4c5d5`](https://github.com/vllm-project/vllm/commit/e9afc4c5d5) [#73986](https://github.com/vllm-project/vllm/pull/73986)
  [Build] Override nvidia-cublas to 13.8.2.12 in CUDA 13 Docker images (#73986)
  _Files: `.pre-commit-config.yaml`, `docker/Dockerfile`, `docker/versions.json`, `requirements/test/kv_connectors_cuda.txt` _+1 more__
- **2026-12-14** [`253ff04922`](https://github.com/vllm-project/vllm/commit/253ff04922) [#73885](https://github.com/vllm-project/vllm/pull/73885)
  [Rust Frontend] Allow disabling the multimodal processor cache without SHM (#73885)
  _Files: `rust/src/cmd/src/cli.rs`, `rust/src/cmd/src/cli/tests.rs`_
- **2026-12-14** [`433cf31917`](https://github.com/vllm-project/vllm/commit/433cf31917) [#66237](https://github.com/vllm-project/vllm/pull/66237)
  [Security] Validate decoded scale-out multimodal features (#66237)
  _Files: `docs/serving/online_serving/renderer.md`, `rust/src/server/src/grpc/media.rs`, `rust/src/server/src/mm_wire.rs`, `rust/src/server/src/routes/inference/generate/features.rs` _+8 more__
- **2026-12-14** [`59f5c165c9`](https://github.com/vllm-project/vllm/commit/59f5c165c9) [#72320](https://github.com/vllm-project/vllm/pull/72320)
  [Bugfix][Frontend] Hold back one output token when offline generation truncates prompts (#72320)
  _Files: `tests/entrypoints/unit_tests/llm/test_generate.py`, `tests/models/multimodal/processing/test_moss_audio.py`, `tests/renderers/test_completions.py`, `vllm/multimodal/processing/context.py` _+2 more__
- **2026-12-14** [`7917ef88ad`](https://github.com/vllm-project/vllm/commit/7917ef88ad) [#71738](https://github.com/vllm-project/vllm/pull/71738)
  [Perf][Model] Nemotron Shortcut: build image prompt token IDs from the patch grid (#71738)
  _Files: `tests/models/nemotron_shortcut/test_video_processing.py`, `vllm/models/nemotron_shortcut/nvidia/vision.py`_
- **2026-12-14** [`23e48cfeca`](https://github.com/vllm-project/vllm/commit/23e48cfeca) [#73788](https://github.com/vllm-project/vllm/pull/73788)
  [Model] Add Molmo3 multimodal model support (#73788)
  _Files: `docs/models/supported_models.md`, `tests/models/multimodal/processing/test_molmo3.py`, `tests/models/registry.py`, `vllm/model_executor/models/molmo3.py` _+8 more__
- **2026-12-14** [`562b8b37a0`](https://github.com/vllm-project/vllm/commit/562b8b37a0) [#73763](https://github.com/vllm-project/vllm/pull/73763)
  [Bugfix] Hash video decode settings in MediaWithBytes.io_config (#73763)
  _Files: `tests/multimodal/media/test_video.py`, `tests/multimodal/test_hasher.py`, `vllm/multimodal/hasher.py`, `vllm/multimodal/media/video.py` _+1 more__
- **2026-12-14** [`ff878d9907`](https://github.com/vllm-project/vllm/commit/ff878d9907) [#73775](https://github.com/vllm-project/vllm/pull/73775)
  [Bugfix] Parse 2-D audio waveforms as one item (#73775)
  _Files: `tests/multimodal/test_parse.py`, `vllm/multimodal/parse.py`_
- **2026-12-14** [`f0bbc81eca`](https://github.com/vllm-project/vllm/commit/f0bbc81eca) [#72617](https://github.com/vllm-project/vllm/pull/72617)
  [Bugfix][Rust Frontend] Release unsent SHM mm cache handles on request failure (#72617)
  _Files: `rust/Cargo.lock`, `rust/src/chat/src/beam_search.rs`, `rust/src/chat/src/lib.rs`, `rust/src/chat/src/multimodal.rs` _+18 more__
- **2026-12-13** [`02b583b271`](https://github.com/vllm-project/vllm/commit/02b583b271) [#72380](https://github.com/vllm-project/vllm/pull/72380)
  [Bugfix][Multimodal] Pass layer prefixes to Molmo2 text model and lm_head (#72380)
  _Files: `vllm/model_executor/models/molmo2.py`_
- **2026-12-13** [`58278924a4`](https://github.com/vllm-project/vllm/commit/58278924a4) [#67561](https://github.com/vllm-project/vllm/pull/67561)
  [Bugfix][Multimodal] Hash image decode options for video/jpeg frames (#67561)
  _Files: `tests/multimodal/test_processing.py`, `vllm/multimodal/processing/inputs.py`_
- **2026-12-13** [`b859e6d01b`](https://github.com/vllm-project/vllm/commit/b859e6d01b) [#73945](https://github.com/vllm-project/vllm/pull/73945)
  [CI] Limit GPU memory requested by the multimodal OOV logprobs test (#73945)
  _Files: `tests/v1/sample/test_logprobs.py`_
- **2026-12-12** [`cfdd6fb5a8`](https://github.com/vllm-project/vllm/commit/cfdd6fb5a8) [#68878](https://github.com/vllm-project/vllm/pull/68878)
  [Model] Add Kanana-2-v-decide to structured decisions (#68878)
  _Files: `docs/models/pooling_models/embed.md`, `docs/models/structured_decisions_models.md`, `tests/entrypoints/e2e/generate/structured_decisions/test_kanana_v_decide_e2e.py`, `tests/entrypoints/unit_tests/generate/structured_decisions/test_kanana_v_decide.py` _+8 more__
- **2026-12-12** [`fa63c976db`](https://github.com/vllm-project/vllm/commit/fa63c976db) [#66083](https://github.com/vllm-project/vllm/pull/66083)
  [Bugfix] Handle OOV multimodal prompt logprobs (#66083)
  _Files: `tests/v1/sample/test_logprobs.py`, `vllm/sampling_params.py`, `vllm/v1/worker/gpu/sample/prompt_logprob.py`_
- **2026-12-11** [`fde35c4632`](https://github.com/vllm-project/vllm/commit/fde35c4632) [#71408](https://github.com/vllm-project/vllm/pull/71408)
  [Bugfix][Frontend] Fix echo for text-only prompts on encoder-decoder … (#71408)
  _Files: `tests/models/multimodal/generation/test_nemotron_parse.py`, `vllm/renderers/inputs/preprocess.py`_
- **2026-12-11** [`10343338da`](https://github.com/vllm-project/vllm/commit/10343338da) [#73147](https://github.com/vllm-project/vllm/pull/73147)
  [Bugfix] Mark `skip_mm_cache` renders so the engine's multimodal cache skips them too (#73147)
  _Files: `tests/entrypoints/e2e/generate/structured_decisions/test_mm_cache_e2e.py`, `vllm/renderers/base.py`_
- **2026-12-11** [`61fffbc9c8`](https://github.com/vllm-project/vllm/commit/61fffbc9c8) [#65154](https://github.com/vllm-project/vllm/pull/65154)
  [Bugfix][XPU] Make layer_norm batch invariant under VLLM_BATCH_INVARIANT (#65154)
  _Files: `tests/v1/determinism/test_batch_invariance_vlm.py`, `vllm/model_executor/determinism/batch_invariant.py`_
- **2026-12-11** [`6a1ff7bdb7`](https://github.com/vllm-project/vllm/commit/6a1ff7bdb7) [#73442](https://github.com/vllm-project/vllm/pull/73442)
  [Bugfix][MM] Exclude image layout tokens from the remaining PPL tests (#73442)
  _Files: `tests/models/multimodal/generation_ppl_test/test_gemma.py`, `tests/models/multimodal/generation_ppl_test/test_glm.py`, `tests/models/multimodal/generation_ppl_test/test_internvl.py`, `tests/models/multimodal/generation_ppl_test/test_qwen.py`_
- **2026-12-11** [`e0a4fb81be`](https://github.com/vllm-project/vllm/commit/e0a4fb81be) [#73561](https://github.com/vllm-project/vllm/pull/73561)
  [MM] Support mm_device_do_normalize for Cosmos3-Edge (#73561)
  _Files: `docs/design/mm_processing.md`, `tests/models/multimodal/generation_ppl_test/test_cosmos.py`, `vllm/model_executor/models/alpamayo2_edge.py`, `vllm/model_executor/models/cosmos3_edge.py`_
- **2026-12-11** [`a7d961e7eb`](https://github.com/vllm-project/vllm/commit/a7d961e7eb) [#71936](https://github.com/vllm-project/vllm/pull/71936)
  [EC] Request-level capacity admission for ECCPUConnector consumers (#71936)
  _Files: `docs/features/ec_cpu_connector.md`, `tests/multimodal/test_cache.py`, `tests/v1/core/test_scheduler.py`, `tests/v1/ec_connector/unit/test_scheduler_nixl_consumer.py` _+9 more__
- **2026-12-11** [`a4050053a9`](https://github.com/vllm-project/vllm/commit/a4050053a9) [#73329](https://github.com/vllm-project/vllm/pull/73329)
  [Deprecation] Deprecate LLM(chat_template=...) in favor of ChatTemplateConfig (#73329)
  _Files: `docs/models/generative_models.md`, `tests/entrypoints/unit_tests/llm/test_chat_template_config.py`, `tests/entrypoints/unit_tests/multimodal/llm/test_mm_processor_kwargs.py`, `tests/entrypoints/unit_tests/pooling/scoring/test_io_processor_unit.py` _+11 more__
- **2026-12-11** [`6442f9db30`](https://github.com/vllm-project/vllm/commit/6442f9db30) [#71637](https://github.com/vllm-project/vllm/pull/71637)
  [MM] Support mm_device_do_normalize for the rest of the Qwen-VL family (#71637)
  _Files: `docs/design/mm_processing.md`, `tests/models/multimodal/generation/test_opencua.py`, `tests/models/multimodal/generation_ppl_test/ppl_utils.py`, `tests/models/multimodal/generation_ppl_test/test_qwen.py` _+4 more__
- **2026-12-10** [`d1283770fc`](https://github.com/vllm-project/vllm/commit/d1283770fc) [#73416](https://github.com/vllm-project/vllm/pull/73416)
  [CI] Run test_dummy_maverick in a spawned process (#73416)
  _Files: `tests/models/multimodal/generation/test_maverick.py`_
- **2026-12-10** [`7ef549b974`](https://github.com/vllm-project/vllm/commit/7ef549b974) [#71107](https://github.com/vllm-project/vllm/pull/71107)
  [Bugfix][Multimodal] Keep Kimi tool images in rendered call order (#71107)
  _Files: `tests/models/multimodal/processing/test_kimi_k3.py`, `vllm/renderers/kimi_k3.py`_
- **2026-12-10** [`35f3f3a02b`](https://github.com/vllm-project/vllm/commit/35f3f3a02b) [#73364](https://github.com/vllm-project/vllm/pull/73364)
  [CI] Encode the OmniEVIE prefix test requests separately so they run with the same batch shape (#73364)
  _Files: `tests/models/multimodal/pooling/test_omnievie.py`_
- **2026-12-10** [`51fcbdc8c7`](https://github.com/vllm-project/vllm/commit/51fcbdc8c7) [#72077](https://github.com/vllm-project/vllm/pull/72077)
  [Bugfix][Multimodal] Apply max_concurrent_reads to the Azure Blob transport (#72077)
  _Files: `tests/multimodal/test_tensor_transport.py`, `vllm/multimodal/azure_transport.py`_
- **2026-12-10** [`76dcc99ef9`](https://github.com/vllm-project/vllm/commit/76dcc99ef9) [#72237](https://github.com/vllm-project/vllm/pull/72237)
  [Bugfix][Multimodal] Validate per-item embedding sizes in chat merge (#72237)
  _Files: `tests/entrypoints/multimodal/openai/chat_completion/test_vision_embeds.py`, `tests/renderers/chat_utils/test_item_tracker.py`, `vllm/renderers/chat_utils/item_tracker.py`_
- **2026-12-10** [`61b20482d4`](https://github.com/vllm-project/vllm/commit/61b20482d4) [#71322](https://github.com/vllm-project/vllm/pull/71322)
  [EPD] Support Llama 4 image metadata-only inputs (#71322)
  _Files: `tests/models/multimodal/processing/test_llama4.py`, `vllm/model_executor/models/mllama4.py`_
- **2026-12-10** [`f68b1cf74f`](https://github.com/vllm-project/vllm/commit/f68b1cf74f) [#72401](https://github.com/vllm-project/vllm/pull/72401)
  [Rust Frontend] Add `VLLM_USE_RUST_FRONTEND=auto` to choose the frontend per configuration (#72401)
  _Files: `.buildkite/test_areas/rust_frontend.yaml`, `tests/entrypoints/common/test_cli_args.py`, `tests/entrypoints/launchers/test_frontend_selection.py`, `tests/entrypoints/serve/middleware/test_optional_middleware.py` _+12 more__
- **2026-12-10** [`a2531b7ec4`](https://github.com/vllm-project/vllm/commit/a2531b7ec4) [#72039](https://github.com/vllm-project/vllm/pull/72039)
  [Multimodal][CUDA Graph] Add encoder CUDA graph support for Llama-3.1-Nemotron-Nano-VL (#72039)
  _Files: `docs/design/cuda_graphs_multimodal.md`, `examples/generate/multimodal/vision_language_offline.py`, `tests/models/multimodal/generation/test_vit_cudagraph.py`, `vllm/model_executor/models/nemotron_vl.py`_
- **2026-12-10** [`25d4c1ca09`](https://github.com/vllm-project/vllm/commit/25d4c1ca09) [#73096](https://github.com/vllm-project/vllm/pull/73096)
  [Perf] Cut per-request CPU work in audio chunking and EncoderDecoderModelState (#73096)
  _Files: `tests/multimodal/test_audio.py`, `vllm/multimodal/audio.py`, `vllm/multimodal/media/audio.py`, `vllm/v1/worker/gpu/model_states/encoder_decoder.py`_
- **2026-12-09** [`2d3688ecc8`](https://github.com/vllm-project/vllm/commit/2d3688ecc8) [#71170](https://github.com/vllm-project/vllm/pull/71170)
  [Bugfix][Multimodal] Gemma 4: accept torch.Tensor videos (#71170)
  _Files: `vllm/model_executor/models/gemma4_mm.py`_
- **2026-12-09** [`492afd7bd2`](https://github.com/vllm-project/vllm/commit/492afd7bd2) [#65835](https://github.com/vllm-project/vllm/pull/65835)
  [Model] Gemma 4: clear error for checkpoints without a vision tower (#65835)
  _Files: `docs/models/supported_models.md`, `tests/models/multimodal/processing/test_gemma4.py`, `vllm/model_executor/models/config.py`_
- **2026-12-09** [`b088dbb151`](https://github.com/vllm-project/vllm/commit/b088dbb151) [#73071](https://github.com/vllm-project/vllm/pull/73071)
  [CI] Move the OmniEVIE tests into their own module so the ColQwen3.5 … (#73071)
  _Files: `tests/models/multimodal/pooling/test_colqwen3_5.py`, `tests/models/multimodal/pooling/test_omnievie.py`_
- **2026-12-09** [`e81f0740e4`](https://github.com/vllm-project/vllm/commit/e81f0740e4) [#72904](https://github.com/vllm-project/vllm/pull/72904)
  [Misc] Use canonical Hugging Face model and dataset IDs (#72904)
  _Files: `docs/benchmarking/cli.md`, `docs/models/supported_models.md`, `examples/generate/multimodal/vision_language_multi_image_offline.py`, `examples/generate/multimodal/vision_language_offline.py` _+8 more__
- **2026-12-09** [`292b0be48c`](https://github.com/vllm-project/vllm/commit/292b0be48c) [#73038](https://github.com/vllm-project/vllm/pull/73038)
  [Rust Frontend] Write the Inkling soft media placeholders in the native renderer (#73038)
  _Files: `rust/src/chat/src/multimodal/audio.rs`, `rust/src/chat/src/renderer/inkling/fixtures/text_audio_output.txt`, `rust/src/chat/src/renderer/inkling/fixtures/text_image_output.txt`, `rust/src/chat/src/renderer/inkling/fixtures/tool_media_output.txt` _+2 more__
- **2026-12-09** [`06212c6cd2`](https://github.com/vllm-project/vllm/commit/06212c6cd2) [#73036](https://github.com/vllm-project/vllm/pull/73036)
  [Rust Frontend] Refuse a positive `--video-pruning-rate` at startup (#73036)
  _Files: `rust/src/cmd/src/cli.rs`, `rust/src/cmd/src/cli/tests.rs`, `rust/src/cmd/src/cli/unsupported.rs`_
- **2026-12-09** [`8860e18ced`](https://github.com/vllm-project/vllm/commit/8860e18ced) [#72275](https://github.com/vllm-project/vllm/pull/72275)
  [Rust][Frontend] Match Muse Spark grid-fit ties to the reference (#72275)
  _Files: `rust/src/chat/src/multimodal/models/muse_spark/processor.rs`_
- **2026-12-09** [`9b5ec8091e`](https://github.com/vllm-project/vllm/commit/9b5ec8091e) [#72956](https://github.com/vllm-project/vllm/pull/72956)
  [CI/Build] Lock cuda-bindings and cuda-python to the CUDA 13 image's versions (#72956)
  _Files: `requirements/test/cuda.txt`, `requirements/test/kv_connectors_cuda.txt`_
- **2026-12-09** [`d906bfd6e3`](https://github.com/vllm-project/vllm/commit/d906bfd6e3) [#69353](https://github.com/vllm-project/vllm/pull/69353)
  [Bugfix][Multimodal] Accept NumPy and tensor images in the remaining vLLM-owned processors (#69353)
  _Files: `docs/features/multimodal_inputs.md`, `vllm/model_executor/models/kanana_v.py`, `vllm/model_executor/models/kimi_vl.py`, `vllm/models/deepseek_v4/common/mm_preprocess.py` _+7 more__
- **2026-12-09** [`12ce625362`](https://github.com/vllm-project/vllm/commit/12ce625362) [#71616](https://github.com/vllm-project/vllm/pull/71616)
  [Model] Add OmniEVIE-4B support (#71616)
  _Files: `docs/models/pooling_models/specific_models.md`, `docs/models/pooling_models/token_embed.md`, `tests/models/multimodal/pooling/test_colqwen3_5.py`, `tests/models/registry.py` _+3 more__
- **2026-12-08** [`168833ef85`](https://github.com/vllm-project/vllm/commit/168833ef85) [#71081](https://github.com/vllm-project/vllm/pull/71081)
  [CI][Test] Run the multimodal root tests that no job selects (#71081)
  _Files: `.buildkite/test_areas/models_multimodal.yaml`, `tests/models/multimodal/test_nano_nemotron_vl.py`_
- **2026-12-08** [`3a1f13268e`](https://github.com/vllm-project/vllm/commit/3a1f13268e) [#71639](https://github.com/vllm-project/vllm/pull/71639)
  [CI/Build] Drop nixl-cu12 from CUDA 13 release images; verify KV connectors on aarch64/nightly images (#71639)
  _Files: `.buildkite/scripts/check-kv-connectors.sh`, `.buildkite/test_areas/docker.yaml`, `docker/Dockerfile`, `tests/tools/test_kv_connector_lock.py` _+1 more__
- **2026-12-08** [`f19f6812a9`](https://github.com/vllm-project/vllm/commit/f19f6812a9) [#71534](https://github.com/vllm-project/vllm/pull/71534)
  [CI][Rust Frontend] Run more Python server tests against the Rust frontend (#71534)
  _Files: `.buildkite/test_areas/rust_frontend.yaml`, `tests/entrypoints/multimodal/openai/responses/test_image.py`, `tests/entrypoints/scale_out/token_in_token_out/test_serving_multimodal_tokens.py`, `tests/entrypoints/scale_out/token_in_token_out/test_serving_tokens.py`_
- **2026-12-08** [`ef3d77311c`](https://github.com/vllm-project/vllm/commit/ef3d77311c) [#69772](https://github.com/vllm-project/vllm/pull/69772)
  [Model] Nemotron Shortcut: EVS video token pruning for frames and tubelets (#69772)
  _Files: `tests/config/test_multimodal_config.py`, `tests/models/nemotron_shortcut/test_video_processing.py`, `vllm/config/model.py`, `vllm/models/nemotron_shortcut/nvidia/vision.py`_
- **2026-12-08** [`869ecfde92`](https://github.com/vllm-project/vllm/commit/869ecfde92) [#71561](https://github.com/vllm-project/vllm/pull/71561)
  [Bugfix][Multimodal] Qwen3-VL dummy video and GLM4.1V test: count padded frames in the transformers video budget (#71561)
  _Files: `tests/models/multimodal/processing/test_glm4_1v.py`, `vllm/model_executor/models/qwen3_vl.py`_
- **2026-12-08** [`d26baa6e90`](https://github.com/vllm-project/vllm/commit/d26baa6e90) [#72506](https://github.com/vllm-project/vllm/pull/72506)
  [Rust Frontend] Support media domain and local path allow-lists (#72506)
  _Files: `rust/src/chat/src/backend/hf.rs`, `rust/src/chat/src/backend/mod.rs`, `rust/src/chat/src/multimodal.rs`, `rust/src/chat/src/multimodal/models/hy_v4_vl.rs` _+13 more__
- **2026-12-08** [`fce098680c`](https://github.com/vllm-project/vllm/commit/fce098680c) [#70942](https://github.com/vllm-project/vllm/pull/70942)
  [3/4][Rust Frontend] Skip media fetch and decode on shm mm cache hits (#70942)
  _Files: `rust/src/chat/src/error.rs`, `rust/src/chat/src/multimodal.rs`, `rust/src/chat/src/multimodal/audio.rs`, `rust/src/chat/src/multimodal/cache.rs` _+5 more__
- **2026-12-08** [`d257f5e055`](https://github.com/vllm-project/vllm/commit/d257f5e055) [#72732](https://github.com/vllm-project/vllm/pull/72732)
  [Bugfix][Multimodal] Bound async media fetches by the same total deadline as sync (#72732)
  _Files: `tests/multimodal/media/test_media_fetch_deadline.py`, `vllm/connections.py`, `vllm/multimodal/media/connector.py`_
- **2026-12-08** [`b09bc47aab`](https://github.com/vllm-project/vllm/commit/b09bc47aab) [#71853](https://github.com/vllm-project/vllm/pull/71853)
  [Model] Count Qwen3-VL video patches with the HF video processor (#71853)
  _Files: `vllm/model_executor/models/interns1_pro.py`, `vllm/model_executor/models/qwen3_vl.py`_
- **2026-12-08** [`de4be6302f`](https://github.com/vllm-project/vllm/commit/de4be6302f) [#68713](https://github.com/vllm-project/vllm/pull/68713)
  [Rust Frontend][EPD] Token-level EPD handoff over gRPC Generate (#68713)
  _Files: `rust/proto/inference.proto`, `rust/src/chat/src/error.rs`, `rust/src/chat/src/lib.rs`, `rust/src/chat/src/multimodal.rs` _+10 more__
- **2026-12-08** [`e18abae078`](https://github.com/vllm-project/vllm/commit/e18abae078) [#72684](https://github.com/vllm-project/vllm/pull/72684)
  [CI] Fix ty failure on MultiModalConfig kwargs in ModelConfig (#72684)
  _Files: `tools/pre_commit/ty-baseline.json`, `vllm/config/model.py`_
- **2026-12-08** [`786ee51675`](https://github.com/vllm-project/vllm/commit/786ee51675) [#71552](https://github.com/vllm-project/vllm/pull/71552)
  [Feature][PCP] Enable multimodal PCP for Kimi-VL and Kimi-K2.5/K2.6 (#71552)
  _Files: `tests/distributed/test_context_parallel.py`, `vllm/v1/worker/gpu/pcp_manager.py`_
- **2026-12-08** [`aa6565ef4f`](https://github.com/vllm-project/vllm/commit/aa6565ef4f) [#69453](https://github.com/vllm-project/vllm/pull/69453)
  [Bugfix][Multimodal] Treat non-positive fps as unset for video/jpeg and the GLM-GA loader (#69453)
  _Files: `tests/multimodal/media/test_video.py`, `vllm/multimodal/media/video.py`, `vllm/multimodal/video.py`_
- **2026-12-08** [`e2d392cd28`](https://github.com/vllm-project/vllm/commit/e2d392cd28) [#72066](https://github.com/vllm-project/vllm/pull/72066)
  [Bugfix][Multimodal][LoRA] Reject encoder CUDA graphs with tower/connector LoRA (#72066)
  _Files: `docs/design/cuda_graphs_multimodal.md`, `tests/test_config.py`, `vllm/config/lora.py`, `vllm/config/vllm.py`_

## Attention  (51 commits)

- **2026-12-15** [`f600c8135d`](https://github.com/vllm-project/vllm/commit/f600c8135d) [#74065](https://github.com/vllm-project/vllm/pull/74065)
  [Perf][Batch Invariance] Keep FlashInfer GDN prefill under batch invariance (#74065)
  _Files: `tests/v1/determinism/test_batch_invariance.py`, `vllm/model_executor/layers/mamba/gdn/qwen_gdn_linear_attn.py`_
- **2026-12-15** [`471de1666d`](https://github.com/vllm-project/vllm/commit/471de1666d) [#66763](https://github.com/vllm-project/vllm/pull/66763)
  [Bugfix][Model] Fix pipeline-parallel loading and generation for LongCat-Flash-Lite (#66763)
  _Files: `tests/distributed/test_pipeline_parallel.py`, `tests/models/test_pp_equivalence.py`, `vllm/model_executor/models/longcat_flash_ngram.py`_
- **2026-12-15** [`e72bba74b8`](https://github.com/vllm-project/vllm/commit/e72bba74b8) [#69031](https://github.com/vllm-project/vllm/pull/69031)
  [Quantization][KV Cache] support NVFP4 KV cache for full attention + FP8 for sliding-window layers (#69031)
  _Files: `docs/features/quantization/quantized_kvcache.md`, `tests/config/test_kv_cache_dtype.py`, `tests/model_executor/model_loader/test_weight_cache.py`, `tests/model_executor/test_flashinfer_autotune_warmup.py` _+17 more__
- **2026-12-14** [`ef810e574b`](https://github.com/vllm-project/vllm/commit/ef810e574b) [#72644](https://github.com/vllm-project/vllm/pull/72644)
  [Bugfix][PCP][Spec Decode] Keep DSpark draft logits replicated and reset dummy block tables under PCP (#72644)
  _Files: `tests/v1/worker/test_dspark_utils.py`, `vllm/v1/worker/gpu/spec_decode/dflash/speculator.py`, `vllm/v1/worker/gpu/spec_decode/dspark/speculator.py`_
- **2026-12-14** [`3c1f1a8afc`](https://github.com/vllm-project/vllm/commit/3c1f1a8afc) [#74276](https://github.com/vllm-project/vllm/pull/74276)
  [Recipe] DeepSeek-V4.1-Flash: add the 1214 checkpoint as an opt-in variant (#74276)
  _Files: `recipes/models/deepseek-ai/DeepSeek-V4.1-Flash.yaml`_
- **2026-12-14** [`b8bba18ce2`](https://github.com/vllm-project/vllm/commit/b8bba18ce2) [#72901](https://github.com/vllm-project/vllm/pull/72901)
  [Bugfix][DSv4] Size the SM120 FlashInfer workspace for split-K decode (#72901)
  _Files: `vllm/models/deepseek_v4/nvidia/flashinfer_sparse.py`_
- **2026-12-14** [`5a7d937029`](https://github.com/vllm-project/vllm/commit/5a7d937029) [#70205](https://github.com/vllm-project/vllm/pull/70205)
  [Perf] Add a CuTe DSL skinny block-FP8 GEMM to the small-M dispatch on SM103 (#70205)
  _Files: `.buildkite/test_areas/kernels.yaml`, `tests/kernels/quantization/test_block_fp8.py`, `vllm/model_executor/kernels/linear/cute_dsl/skinny_fp8_block_gemm.py`, `vllm/model_executor/kernels/linear/fp8/flashinfer.py`_
- **2026-12-14** [`7dbd4e0748`](https://github.com/vllm-project/vllm/commit/7dbd4e0748) [#68284](https://github.com/vllm-project/vllm/pull/68284)
  [Bugfix][MiniMax-M3] Match NVFP4 indexer reference to SM107 decode precision (#68284)
  _Files: `tests/kernels/attention/test_minimax_m3.py`_
- **2026-12-13** [`349acd674c`](https://github.com/vllm-project/vllm/commit/349acd674c) [#68771](https://github.com/vllm-project/vllm/pull/68771)
  [HiSparse] Add hisparse_config.auto_total_host_mem_gib to configure HiSparse with indexer offloading (#68771)
  _Files: `docs/design/hisparse.md`, `docs/usage/metrics.md`, `tests/test_config.py`, `tests/v1/core/test_kv_cache_utils.py` _+9 more__
- **2026-12-13** [`267e91ff61`](https://github.com/vllm-project/vllm/commit/267e91ff61) [#73758](https://github.com/vllm-project/vllm/pull/73758)
  [CI][Kernel] Avoid ~70 GiB peak VRAM spike in test_cutlass_mla_decode ref_mla (#73758)
  _Files: `tests/kernels/attention/test_cutlass_mla_decode.py`_
- **2026-12-13** [`59c7a68fb8`](https://github.com/vllm-project/vllm/commit/59c7a68fb8) [#73213](https://github.com/vllm-project/vllm/pull/73213)
  [Bugfix][KV Offload] Match HiSparse's KV layout for non-MLA models in OffloadingConnector (#73213)
  _Files: `tests/v1/kv_connector/unit/test_hisparse_connector.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading_connector.py`_
- **2026-12-13** [`35cb101afa`](https://github.com/vllm-project/vllm/commit/35cb101afa) [#69488](https://github.com/vllm-project/vllm/pull/69488)
  [Feature] Batch invariance for the Qwen GatedDeltaNet (GDN_ATTN) layers (#69488)
  _Files: `.buildkite/test_areas/misc.yaml`, `docs/features/batch_invariance.md`, `tests/models/qwen3_5/test_gemma_add_rms_norm_quant.py`, `tests/v1/attention/test_attention_backends_selection.py` _+13 more__
- **2026-12-12** [`98796b49bb`](https://github.com/vllm-project/vllm/commit/98796b49bb) [#58979](https://github.com/vllm-project/vllm/pull/58979)
  [Bugfix][Model] Avoid rank-local compilation of GLM indexer key norm (#58979)
  _Files: `tests/test_config.py`, `vllm/models/glm5next/common/attention.py`_
- **2026-12-12** [`693a0e50c3`](https://github.com/vllm-project/vllm/commit/693a0e50c3) [#68620](https://github.com/vllm-project/vllm/pull/68620)
  [Spec Decode] Run bfloat16 DFlash drafts in bfloat16 next to a float16 target (#68620)
  _Files: `tests/v1/e2e/spec_decode/acceptance_rates/dflash/test_dflash.py`, `tests/v1/spec_decode/test_draft_attention_backend_override.py`, `tests/v1/spec_decode/test_draft_dtype.py`, `tests/v1/spec_decode/test_lilicorr.py` _+6 more__
- **2026-12-12** [`714ca9c79e`](https://github.com/vllm-project/vllm/commit/714ca9c79e) [#60732](https://github.com/vllm-project/vllm/pull/60732)
  [Bugfix][DBO] Plan DSA indexer schedule for the microbatch's DeepGEMM SM count (#60732)
  _Files: `tests/v1/attention/test_indexer_deepseek_v4_slot_mapping.py`, `vllm/v1/attention/backends/mla/indexer.py`, `vllm/v1/worker/gpu/ubatch_utils.py`_
- **2026-12-12** [`096b1262a8`](https://github.com/vllm-project/vllm/commit/096b1262a8) [#71530](https://github.com/vllm-project/vllm/pull/71530)
  [HiSparse][HY4 Flash] Fix fp8_ds_mla KV cache with HiSparse (#71530)
  _Files: `tests/models/hy_v4/test_flash_swa_kv_cache_dtype.py`, `tests/v1/attention/test_dspark_noncausal_sparse_mla.py`, `tests/v1/attention/test_sparse_mla_backends.py`, `vllm/models/hy_v4_flash/nvidia/swa.py` _+1 more__
- **2026-12-12** [`211a61485c`](https://github.com/vllm-project/vllm/commit/211a61485c) [#69538](https://github.com/vllm-project/vllm/pull/69538)
  [Perf][Attention] Apply the causal sliding window in the V load at head size 256 in Triton unified attention (#69538)
  _Files: `tests/kernels/attention/test_triton_unified_attention.py`, `vllm/v1/attention/ops/triton_unified_attention.py`_
- **2026-12-11** [`9efef1f49c`](https://github.com/vllm-project/vllm/commit/9efef1f49c) [#72532](https://github.com/vllm-project/vllm/pull/72532)
  [Build] Bump vllm-flash-attn to cb32b881 (flash-attention#228, flash-attention#219) (#72532)
  _Files: `cmake/external_projects/vllm_flash_attn.cmake`, `tests/v1/attention/test_fa4_dense_warmup.py`, `vllm/v1/attention/backends/flash_attn.py`_
- **2026-12-11** [`81444e56e0`](https://github.com/vllm-project/vllm/commit/81444e56e0) [#73069](https://github.com/vllm-project/vllm/pull/73069)
  [Perf][Model] Ergo: specialized decode for several requests (#73069)
  _Files: `tests/models/ergo/nvidia/specialized_decode/test_collectives.py`, `tests/models/ergo/nvidia/specialized_decode/test_kernels.py`, `vllm/models/ergo/nvidia/specialized_decode/__init__.py`, `vllm/models/ergo/nvidia/specialized_decode/boundary.py` _+4 more__
- **2026-12-11** [`e7a7d3d03a`](https://github.com/vllm-project/vllm/commit/e7a7d3d03a) [#65397](https://github.com/vllm-project/vllm/pull/65397)
  [Rust Frontend] End reasoning at a tool-call opener like Python (#65397)
  _Files: `rust/src/chat/tests/grammar_replay/GLM-4.5.json`, `rust/src/chat/tests/grammar_replay/GLM-4.5.txt`, `rust/src/chat/tests/grammar_replay/GLM-4.7-Flash.json`, `rust/src/chat/tests/grammar_replay/GLM-4.7-Flash.txt` _+24 more__
- **2026-12-11** [`4b924cae38`](https://github.com/vllm-project/vllm/commit/4b924cae38) [#70039](https://github.com/vllm-project/vllm/pull/70039)
  [Perf][HY4 Flash] Support asynchronous prefetch for Engram lookups (#70039)
  _Files: `vllm/models/hy_v4_flash/common/engram.py`, `vllm/models/hy_v4_flash/common/engram_ops.py`, `vllm/models/hy_v4_flash/common/model.py`, `vllm/models/hy_v4_flash/nvidia/model.py`_
- **2026-12-11** [`a4eb68bdcf`](https://github.com/vllm-project/vllm/commit/a4eb68bdcf) [#72349](https://github.com/vllm-project/vllm/pull/72349)
  [Perf][Spec Decode] Qwen3 DFlash/DSpark draft: fuse QK-norm/RoPE/KV writes (#72349)
  _Files: `tests/v1/spec_decode/test_dflash2.py`, `vllm/model_executor/models/qwen3_dflash.py`, `vllm/models/beam/nvidia/dflash2.py`, `vllm/models/common/ops/draft_context_kv.py`_
- **2026-12-11** [`c41cd1b6d1`](https://github.com/vllm-project/vllm/commit/c41cd1b6d1) [#72980](https://github.com/vllm-project/vllm/pull/72980)
  [Perf][Model] Ergo: specialized global decode attention (#72980)
  _Files: `tests/models/ergo/nvidia/specialized_decode/test_kernels.py`, `vllm/cute_utils/_tcgen05.py`, `vllm/models/ergo/nvidia/specialized_decode/decode.py`, `vllm/models/ergo/nvidia/specialized_decode/global_attention.py`_
- **2026-12-10** [`db95b52862`](https://github.com/vllm-project/vllm/commit/db95b52862) [#66770](https://github.com/vllm-project/vllm/pull/66770)
  [Bugfix] Fix FlashInfer DCP with FP8 KV cache (#66770)
  _Files: `tests/distributed/test_context_parallel.py`, `tests/kernels/attention/test_flashinfer_trtllm_attention.py`, `tests/v1/attention/test_attention_backends.py`, `tests/v1/attention/test_trtllm_attention_integration.py` _+3 more__
- **2026-12-10** [`22e5fa6134`](https://github.com/vllm-project/vllm/commit/22e5fa6134) [#73336](https://github.com/vllm-project/vllm/pull/73336)
  [Recipe] Drop `rust_frontend: unsupported` from Flint and ERNIE-5.5-Flash (#73336)
  _Files: `recipes/models/Amazon-FMR/Ergo.yaml`, `recipes/models/RecursiveSI/flint.yaml`, `recipes/models/baidu/ERNIE-5.5-Flash.yaml`_
- **2026-12-10** [`198327ec5a`](https://github.com/vllm-project/vllm/commit/198327ec5a) [#71152](https://github.com/vllm-project/vllm/pull/71152)
  [Perf][Startup] Warm up each MRV2 CUDA graph regime once (#71152)
  _Files: `.buildkite/test_areas/cuda.yaml`, `tests/kernels/mhc/test_mhc_kernels.py`, `tests/models/kimi_k3/nvidia/specialized_decode/test_specialized_decode_runtime.py`, `tests/v1/cudagraph/test_breakable_cudagraph.py` _+13 more__
- **2026-12-10** [`a1c1b8a016`](https://github.com/vllm-project/vllm/commit/a1c1b8a016) [#72971](https://github.com/vllm-project/vllm/pull/72971)
  [CI][XPU] Use platform block size in Mooncake packed MLA test config (#72971)
  _Files: `tests/v1/kv_connector/unit/test_mooncake_connector.py`_
- **2026-12-10** [`6a80b74631`](https://github.com/vllm-project/vllm/commit/6a80b74631) [#73004](https://github.com/vllm-project/vllm/pull/73004)
  [XPU] Honor explicit ViT attention backend for float32 (#73004)
  _Files: `vllm/platforms/xpu.py`_
- **2026-12-09** [`5a580232cb`](https://github.com/vllm-project/vllm/commit/5a580232cb) [#59465](https://github.com/vllm-project/vllm/pull/59465)
  [HiSparse] Standardize terminology and add a nomenclature to the design doc (#59465)
  _Files: `csrc/hisparse_kernels.cu`, `csrc/ops.h`, `csrc/torch_bindings.cpp`, `docs/design/hisparse.md` _+33 more__
- **2026-12-09** [`b54e0cc442`](https://github.com/vllm-project/vllm/commit/b54e0cc442) [#71062](https://github.com/vllm-project/vllm/pull/71062)
  [Perf][Model] Nemotron Shortcut SDSA: block-outer KV cache (#71062)
  _Files: `tests/models/nemotron_shortcut/sdsa/test_block_outer.py`, `tests/models/nemotron_shortcut/sdsa/test_sdsa_backend.py`, `tests/models/nemotron_shortcut/sdsa/test_sdsa_dcp.py`, `tests/models/nemotron_shortcut/test_pp_engine.py` _+10 more__
- **2026-12-09** [`10d2504273`](https://github.com/vllm-project/vllm/commit/10d2504273) [#72950](https://github.com/vllm-project/vllm/pull/72950)
  [Perf][GDN] Run FlashInfer GDN prefill on the state cache in place (#72950)
  _Files: `tests/kernels/mamba/test_gdn_forward_core_split.py`, `tests/kernels/mamba/test_gdn_prefill_flashinfer.py`, `vllm/model_executor/layers/mamba/gdn/qwen_gdn_linear_attn.py`_
- **2026-12-09** [`f6313a38f9`](https://github.com/vllm-project/vllm/commit/f6313a38f9) [#68585](https://github.com/vllm-project/vllm/pull/68585)
  [Bugfix][MLA] Drop PCP padding-only rows from FlashMLA sparse FP8 decode metadata (#68585)
  _Files: `tests/v1/attention/test_sparse_mla_backends.py`, `vllm/v1/attention/backends/mla/flashmla_sparse.py`_
- **2026-12-09** [`862adb7bb2`](https://github.com/vllm-project/vllm/commit/862adb7bb2) [#69861](https://github.com/vllm-project/vllm/pull/69861)
  [Model][HY4 Flash] Load compressed-tensors W4A16 expert shape metadata (#69861)
  _Files: `vllm/models/hy_v4_flash/common/model.py`_
- **2026-12-09** [`4145bc3e20`](https://github.com/vllm-project/vllm/commit/4145bc3e20) [#68805](https://github.com/vllm-project/vllm/pull/68805)
  [CI] Add nightly DGX Spark smoke, NVFP4 kernel, GSM8K and MTP steps (#68805)
  _Files: `.buildkite/test_areas/cuda.yaml`, `.buildkite/test_areas/kernels.yaml`, `.buildkite/test_areas/lm_eval.yaml`, `tests/evals/gsm8k/configs/Gemma-4-26B-A4B-NVFP4-dgx-spark.yaml` _+6 more__
- **2026-12-09** [`5787df724f`](https://github.com/vllm-project/vllm/commit/5787df724f) [#72751](https://github.com/vllm-project/vllm/pull/72751)
  [Perf][Model] Ergo: specialized SWA decode attention (#72751)
  _Files: `tests/models/ergo/nvidia/specialized_decode/test_kernels.py`, `vllm/models/ergo/nvidia/model_state.py`, `vllm/models/ergo/nvidia/specialized_decode/decode.py`, `vllm/models/ergo/nvidia/specialized_decode/qkv_front.py` _+1 more__
- **2026-12-09** [`d1a4c11024`](https://github.com/vllm-project/vllm/commit/d1a4c11024) [#69949](https://github.com/vllm-project/vllm/pull/69949)
  [Perf] Run small-M block-FP8 GEMMs on FlashInfer's TRT-LLM kernel on SM100 and SM103 (#69949)
  _Files: `.buildkite/test_areas/kernels.yaml`, `tests/fusion/test_quant_activation_contract.py`, `tests/kernels/quantization/test_block_fp8.py`, `vllm/model_executor/kernels/linear/__init__.py` _+2 more__
- **2026-12-09** [`b80620d0bd`](https://github.com/vllm-project/vllm/commit/b80620d0bd) [#69494](https://github.com/vllm-project/vllm/pull/69494)
  [Bugfix][Spec Decode] Allow DP dummy runs to skip drafts (#69494)
  _Files: `tests/v1/spec_decode/test_dflash_profile.py`, `tests/v1/worker/test_gpu_model_runner_v2.py`, `vllm/v1/worker/cpu/standalone_model_runner.py`, `vllm/v1/worker/gpu/model_runner.py` _+1 more__
- **2026-12-08** [`2d281d1116`](https://github.com/vllm-project/vllm/commit/2d281d1116) [#71416](https://github.com/vllm-project/vllm/pull/71416)
  [Bugfix][Spec Decode] Build FULL-replay draft metadata for the captured max_seq_len (#71416)
  _Files: `tests/v1/spec_decode/test_eagle_draft_attn_metadata.py`, `vllm/v1/worker/gpu/spec_decode/dflash/speculator.py`, `vllm/v1/worker/gpu/spec_decode/speculator.py`_
- **2026-12-08** [`5bb1622d61`](https://github.com/vllm-project/vllm/commit/5bb1622d61) [#72500](https://github.com/vllm-project/vllm/pull/72500)
  [Spec Decode] Enable adaptive verification for FlashInferMLASparseSM120Backend (#72500)
  _Files: `tests/v1/worker/test_attn_utils.py`, `vllm/v1/attention/backends/mla/flashinfer_mla_sparse.py`_
- **2026-12-08** [`4b4f92cb99`](https://github.com/vllm-project/vllm/commit/4b4f92cb99) [#72514](https://github.com/vllm-project/vllm/pull/72514)
  [Bugfix][Model] SDSA: fix the MTP head's union prefill masks (#72514)
  _Files: `tests/models/nemotron_shortcut/sdsa/test_sdsa_backend.py`, `tests/models/nemotron_shortcut/sdsa/test_sdsa_dcp.py`, `vllm/models/nemotron_shortcut/nvidia/sdsa/attention.py`, `vllm/models/nemotron_shortcut/nvidia/sdsa/backend.py` _+1 more__
- **2026-12-08** [`61d671c256`](https://github.com/vllm-project/vllm/commit/61d671c256) [#72496](https://github.com/vllm-project/vllm/pull/72496)
  [GLM 5.3 Flash Perf] Support hopper fp8 latency specialized kernel, 30% E2E Throughput Improvement (#72496)
  _Files: `tests/models/glm5next/test_specialized_decode_ar_mhc.py`, `vllm/models/glm5next/nvidia/specialized_decode/all_reduce_mhc.py`, `vllm/models/glm5next/nvidia/specialized_decode/runtime/__init__.py`_
- **2026-12-08** [`67fc819303`](https://github.com/vllm-project/vllm/commit/67fc819303) [#69588](https://github.com/vllm-project/vllm/pull/69588)
  [XPU][Attention] Add XPU_ATTN backend (#69588)
  _Files: `.buildkite/intel_jobs/lm_eval_intel.yaml`, `.buildkite/lm-eval-harness/configs/Qwen2.5-1.5B-Instruct-XPU-ATTN.yaml`, `.buildkite/lm-eval-harness/configs/models-small-xpu-attn.txt`, `.buildkite/lm-eval-harness/test_lm_eval_correctness.py` _+6 more__
- **2026-12-08** [`cc5391ef58`](https://github.com/vllm-project/vllm/commit/cc5391ef58) [#72486](https://github.com/vllm-project/vllm/pull/72486)
  [Refactor][PCP] Replace hardcoded sparse MLA CUDA graph allowlist with layer capability (#72486)
  _Files: `tests/v1/worker/test_cp_utils.py`, `tests/v1/worker/test_gpu_pcp_manager.py`, `vllm/model_executor/layers/attention/mla_attention.py`, `vllm/models/deepseek_v32/attention.py` _+2 more__
- **2026-12-08** [`b54c779b37`](https://github.com/vllm-project/vllm/commit/b54c779b37) [#65613](https://github.com/vllm-project/vllm/pull/65613)
  [Feature][KV Connector][Mooncake] Add opt-in layerwise KV transfer (#65613)
  _Files: `docs/features/mooncake_connector_usage.md`, `tests/model_executor/layers/test_mla_short_prefill_indexer.py`, `tests/v1/kv_connector/unit/test_mooncake_connector.py`, `tests/v1/kv_connector/unit/test_mooncake_layerwise_connector.py` _+6 more__
- **2026-12-08** [`fa6a195649`](https://github.com/vllm-project/vllm/commit/fa6a195649) [#72584](https://github.com/vllm-project/vllm/pull/72584)
  [XPU][CI] Mock is_xpu in SM120 flattened qlen test (#72584)
  _Files: `tests/v1/attention/test_deepseek_v41_sm120_flattened_qlen.py`_
- **2026-12-08** [`4d2516dab7`](https://github.com/vllm-project/vllm/commit/4d2516dab7) [#67863](https://github.com/vllm-project/vllm/pull/67863)
  [KV Connector][MoRIIO] Prefer the LBHNC KV cache layout for non-MLA models (#67863)
  _Files: `tests/distributed/test_kvlayout.py`, `vllm/distributed/kv_transfer/kv_connector/v1/moriio/moriio_connector.py`_
- **2026-12-08** [`fb87fa1c26`](https://github.com/vllm-project/vllm/commit/fb87fa1c26) [#72370](https://github.com/vllm-project/vllm/pull/72370)
  [Perf][Model] Ergo: fuse QK-norm, RoPE and KV insert (#72370)
  _Files: `csrc/fused_muse_spark_qknorm_rope_kv_insert_api.cu`, `csrc/fused_muse_spark_qknorm_rope_kv_insert_entry.h`, `csrc/fused_muse_spark_qknorm_rope_kv_insert_kernel.cuh`, `csrc/ops.h` _+4 more__
- **2026-12-08** [`783549bd09`](https://github.com/vllm-project/vllm/commit/783549bd09) [#72126](https://github.com/vllm-project/vllm/pull/72126)
  [Perf] FlashInferMLA: skip FlashInfer's auto dispatch in eager decode calls (#72126)
  _Files: `vllm/v1/attention/backends/mla/flashinfer_mla.py`_
- **2026-12-08** [`86e12b7aa6`](https://github.com/vllm-project/vllm/commit/86e12b7aa6) [#72020](https://github.com/vllm-project/vllm/pull/72020)
  [Perf] TritonMLA: allocate decode outputs with torch.empty (#72020)
  _Files: `vllm/v1/attention/backends/mla/triton_mla.py`_
- **2026-12-08** [`6329e83d43`](https://github.com/vllm-project/vllm/commit/6329e83d43) [#72494](https://github.com/vllm-project/vllm/pull/72494)
  [CI Bug] Fix multuple ci `ty` error (#72494)
  _Files: `tests/v1/attention/test_fa4_dense_warmup.py`, `vllm/config/utils.py`, `vllm/models/inkling/nvidia/ops/fa4_rel_attention.py`, `vllm/models/inkling2/nvidia/vision.py` _+1 more__
- **2026-12-08** [`f2cbd74267`](https://github.com/vllm-project/vllm/commit/f2cbd74267) [#57747](https://github.com/vllm-project/vllm/pull/57747)
  [XPU][Attention] Enable per-sequence causal masking with FA2 (#57747)
  _Files: `.buildkite/intel_jobs/kernels_intel.yaml`, `tests/kernels/attention/test_mixed_causal_attn.py`, `vllm/_xpu_ops.py`, `vllm/v1/attention/backends/flash_attn.py`_

## Other  (50 commits)

- **2026-12-15** [`b4f5182c64`](https://github.com/vllm-project/vllm/commit/b4f5182c64) [#74432](https://github.com/vllm-project/vllm/pull/74432)
  [Rust Frontend] Bump zeromq to published 0.7.0 (#74432)
  _Files: `rust/Cargo.lock`, `rust/Cargo.toml`_
- **2026-12-15** [`ae51dc2470`](https://github.com/vllm-project/vllm/commit/ae51dc2470) [#72808](https://github.com/vllm-project/vllm/pull/72808)
  [KV Connector] Support LMCacheMPConnector for Step5 Preview (#72808)
  _Files: `recipes/models/stepfun-ai/Step-5-Preview.yaml`, `vllm/models/step5/nvidia/model.py`_
- **2026-12-15** [`a26e9c772a`](https://github.com/vllm-project/vllm/commit/a26e9c772a) [#74011](https://github.com/vllm-project/vllm/pull/74011)
  [Recipe] Add Hygon BW1100 DCU support for GLM-5.3 (#74011)
  _Files: `recipes/models/zai-org/GLM-5.3.yaml`_
- **2026-12-14** [`1dc003ebdd`](https://github.com/vllm-project/vllm/commit/1dc003ebdd) [#74349](https://github.com/vllm-project/vllm/pull/74349)
  [Recipe] Kimi-K3.1-Pro: correct the vLLM version in the GB300 c46 preset note (#74349)
  _Files: `recipes/models/moonshotai/Kimi-K3.1-Pro.yaml`_
- **2026-12-14** [`d7725f2bfc`](https://github.com/vllm-project/vllm/commit/d7725f2bfc) [#73889](https://github.com/vllm-project/vllm/pull/73889)
  [Bugfix][Structured Output] Match bitmask stride to worker on P/D prefill (#73889)
  _Files: `tests/v1/structured_output/test_structured_output_manager.py`, `vllm/v1/structured_output/__init__.py`_
- **2026-12-14** [`1276872d86`](https://github.com/vllm-project/vllm/commit/1276872d86) [#74330](https://github.com/vllm-project/vllm/pull/74330)
  [Recipe] Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-mc-cu132-d72a8848 (#74330)
  _Files: `recipes/models/moonshotai/Kimi-K3.1-Pro.yaml`_
- **2026-12-14** [`d45427311f`](https://github.com/vllm-project/vllm/commit/d45427311f) [#73972](https://github.com/vllm-project/vllm/pull/73972)
  [Bugfix][Core] Clip computed block ids by the DCP-scaled block size (#73972)
  _Files: `tests/v1/core/test_prefix_caching.py`, `vllm/v1/core/kv_cache_manager.py`_
- **2026-12-14** [`a0a8dcc733`](https://github.com/vllm-project/vllm/commit/a0a8dcc733) [#73696](https://github.com/vllm-project/vllm/pull/73696)
  [Bugfix][Rust Frontend] Stop auto-selecting nemotron_v3 for any model ID containing "nano" (#73696)
  _Files: `rust/src/chat/src/parser/reasoning/mod.rs`, `rust/src/chat/src/parser/reasoning/tests.rs`_
- **2026-12-14** [`6d9e82864b`](https://github.com/vllm-project/vllm/commit/6d9e82864b) [#73847](https://github.com/vllm-project/vllm/pull/73847)
  [Bugfix][Rust Frontend] Read `process_resident_memory_bytes` from `/proc/self/statm` (#73847)
  _Files: `rust/src/metrics/src/process.rs`_
- **2026-12-14** [`68345b4bbf`](https://github.com/vllm-project/vllm/commit/68345b4bbf) [#72632](https://github.com/vllm-project/vllm/pull/72632)
  [Test] Make LLM repr contract test tolerate HF_HUB_OFFLINE=1 (#72632)
  _Files: `tests/entrypoints/unit_tests/llm/test_collective_rpc.py`_
- **2026-12-14** [`a3bcabec71`](https://github.com/vllm-project/vllm/commit/a3bcabec71) [#73977](https://github.com/vllm-project/vllm/pull/73977)
  [Bugfix] Don't scale max_model_len by the factor of proportional RoPE (#73977)
  _Files: `tests/test_config.py`, `vllm/config/model.py`_
- **2026-12-14** [`5a57e68540`](https://github.com/vllm-project/vllm/commit/5a57e68540) [#74122](https://github.com/vllm-project/vllm/pull/74122)
  [Rust Frontend] Stream JSON tool names before the arguments key (#74122)
  _Files: `rust/src/chat/src/output/default/unified.rs`, `rust/src/parser/src/tool/json/internlm2.rs`, `rust/src/parser/src/tool/json/mod.rs`_
- **2026-12-14** [`44d15cc43d`](https://github.com/vllm-project/vllm/commit/44d15cc43d) [#53981](https://github.com/vllm-project/vllm/pull/53981)
  [Bugfix] Route directly constructed embeddings through CPU offload (#53981)
  _Files: `tests/basic_correctness/cpu_offload/test_cpu_offload.py`, `vllm/model_executor/model_loader/utils.py`_
- **2026-12-13** [`ebf0f0c00c`](https://github.com/vllm-project/vllm/commit/ebf0f0c00c) [#73765](https://github.com/vllm-project/vllm/pull/73765)
  [Bugfix][SleepMode] Isolate post-load runtime state from 'weights' memory pool (#73765)
  _Files: `tests/basic_correctness/memory/sleep_mode/test_sleep_mode.py`, `tests/v1/worker/test_gpu_worker.py`, `vllm/v1/worker/gpu/model_runner.py`, `vllm/v1/worker/gpu_worker.py`_
- **2026-12-13** [`136978ab22`](https://github.com/vllm-project/vllm/commit/136978ab22) [#74028](https://github.com/vllm-project/vllm/pull/74028)
  [Test] Check that hybrid models' packed block size hook is used (#74028)
  _Files: `tests/v1/worker/test_gpu_model_runner.py`_
- **2026-12-12** [`a7369709cf`](https://github.com/vllm-project/vllm/commit/a7369709cf) [#72792](https://github.com/vllm-project/vllm/pull/72792)
  [Rust Frontend] Export standard process metrics on /metrics (#72792)
  _Files: `rust/Cargo.lock`, `rust/src/metrics/Cargo.toml`, `rust/src/metrics/src/lib.rs`, `rust/src/metrics/src/process.rs`_
- **2026-12-12** [`9514440d4b`](https://github.com/vllm-project/vllm/commit/9514440d4b) [#73580](https://github.com/vllm-project/vllm/pull/73580)
  [Recipe] Kimi-K3.1-Pro: follow InferenceX#5466's six-point GB300 set (#73580)
  _Files: `recipes/models/moonshotai/Kimi-K3.1-Pro.yaml`_
- **2026-12-12** [`3b7abdbcb3`](https://github.com/vllm-project/vllm/commit/3b7abdbcb3) [#50303](https://github.com/vllm-project/vllm/pull/50303)
  [Bugfix] Stop the Granite reasoning marker leaking into streamed reasoning (#50303)
  _Files: `tests/reasoning/test_granite_reasoning_parser.py`, `vllm/reasoning/granite_reasoning_parser.py`_
- **2026-12-11** [`c1ce83e924`](https://github.com/vllm-project/vllm/commit/c1ce83e924) [#72602](https://github.com/vllm-project/vllm/pull/72602)
  [Spec Decode][MRV2] Reuse batch arrays when sizing adaptive verification (#72602)
  _Files: `tests/v1/spec_decode/test_adaptive_verification.py`, `tests/v1/worker/test_gpu_batch_ordering.py`, `vllm/v1/worker/gpu/model_runner.py`, `vllm/v1/worker/gpu/spec_decode/adaptive_verification.py`_
- **2026-12-11** [`22103155af`](https://github.com/vllm-project/vllm/commit/22103155af) [#73571](https://github.com/vllm-project/vllm/pull/73571)
  [Rust Frontend] Accept `--tokenizer-mode hy_v4` as the HF renderer (#73571)
  _Files: `rust/src/chat/src/backend/hf.rs`, `rust/src/chat/src/renderer/selection.rs`, `rust/src/cmd/src/cli/tests.rs`_
- **2026-12-11** [`9338831806`](https://github.com/vllm-project/vllm/commit/9338831806) [#73249](https://github.com/vllm-project/vllm/pull/73249)
  [Bugfix][Batch Invariance] Make the early-return FP32 logits contiguous (#73249)
  _Files: `tests/v1/determinism/test_batch_invariance.py`, `vllm/v1/worker/gpu/sample/sampler.py`_
- **2026-12-10** [`400090cbf6`](https://github.com/vllm-project/vllm/commit/400090cbf6) [#73428](https://github.com/vllm-project/vllm/pull/73428)
  [Recipe] Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-cbadf19, align with InferenceX#5466 (#73428)
  _Files: `recipes/models/moonshotai/Kimi-K3.1-Pro.yaml`_
- **2026-12-10** [`79dd9a88f7`](https://github.com/vllm-project/vllm/commit/79dd9a88f7) [#73429](https://github.com/vllm-project/vllm/pull/73429)
  [Recipe] Add Zyphra/ZAYA1.5-8B-Diffusion (#73429)
  _Files: `recipes/models/Zyphra/ZAYA1.5-8B-Diffusion.yaml`_
- **2026-12-10** [`a020393152`](https://github.com/vllm-project/vllm/commit/a020393152) [#69708](https://github.com/vllm-project/vllm/pull/69708)
  [Bugfix][Structured Output] Fix outlines regex universal start state check (#69708)
  _Files: `tests/v1/structured_output/test_backend_outlines.py`, `vllm/v1/structured_output/backend_outlines.py`_
- **2026-12-10** [`96858438d8`](https://github.com/vllm-project/vllm/commit/96858438d8) [#73311](https://github.com/vllm-project/vllm/pull/73311)
  [Rust Frontend] Record `vllm:request_render_duration_seconds` on the `/render` routes (#73311)
  _Files: `rust/src/chat/src/beam_search.rs`, `rust/src/chat/src/lib.rs`, `rust/src/server/src/render.rs`, `rust/src/server/src/routes/render.rs` _+1 more__
- **2026-12-10** [`b3056a4265`](https://github.com/vllm-project/vllm/commit/b3056a4265) [#73312](https://github.com/vllm-project/vllm/pull/73312)
  [Rust Frontend] Run decision reads on the requested data parallel rank (#73312)
  _Files: `rust/src/server/src/routes/decisions.rs`, `rust/src/server/src/routes/decisions/next_token.rs`, `rust/src/server/src/routes/tests.rs`, `rust/src/server/src/routes/tests/decisions.rs`_
- **2026-12-10** [`39f7b0ba29`](https://github.com/vllm-project/vllm/commit/39f7b0ba29) [#73067](https://github.com/vllm-project/vllm/pull/73067)
  [Bugfix][Rust Frontend] Track decision requests in server load (#73067)
  _Files: `rust/src/server/src/middleware/load.rs`, `rust/src/server/src/routes/tests/decisions.rs`_
- **2026-12-10** [`fa947c1c8b`](https://github.com/vllm-project/vllm/commit/fa947c1c8b) [#69899](https://github.com/vllm-project/vllm/pull/69899)
  [Bugfix][Core] Track unmaterialized blocks in BlockPool to prevent same-step CoW hazards (#69899)
  _Files: `tests/v1/core/prefix_cache/test_partial_prefix_cache_hits.py`, `tests/v1/core/test_prefix_caching.py`, `vllm/v1/core/block_pool.py`, `vllm/v1/core/kv_cache_coordinator.py` _+2 more__
- **2026-12-10** [`4866a2afc4`](https://github.com/vllm-project/vllm/commit/4866a2afc4) [#72604](https://github.com/vllm-project/vllm/pull/72604)
  [XPU] Make the torch.cuda.Event shim a class so Event annotations evaluate (#72604)
  _Files: `tests/v1/worker/test_xpu_model_runner.py`, `vllm/v1/worker/xpu_model_runner.py`_
- **2026-12-10** [`25136c519e`](https://github.com/vllm-project/vllm/commit/25136c519e) [#73175](https://github.com/vllm-project/vllm/pull/73175)
  [Bugfix][Ergo] Update ErgoResidual coefficients in place on reload (#73175)
  _Files: `tests/model_executor/model_loader/test_reload.py`, `vllm/models/ergo/nvidia/norm.py`_
- **2026-12-09** [`c170fbf5f9`](https://github.com/vllm-project/vllm/commit/c170fbf5f9) [#71020](https://github.com/vllm-project/vllm/pull/71020)
  [Bugfix][Tool Parser] Keep HYV3 parser alive on non-dict tool properties (#71020)
  _Files: `tests/tool_parsers/test_hy_v3_tool_parser.py`, `vllm/tool_parsers/hy_v3_tool_parser.py`_
- **2026-12-09** [`8b85e1f91e`](https://github.com/vllm-project/vllm/commit/8b85e1f91e) [#68569](https://github.com/vllm-project/vllm/pull/68569)
  [Bugfix][Batch Invariance] Make processed logprobs independent of the rest of the batch (#68569)
  _Files: `vllm/v1/worker/gpu/sample/sampler.py`_
- **2026-12-09** [`23207b7d67`](https://github.com/vllm-project/vllm/commit/23207b7d67) [#73009](https://github.com/vllm-project/vllm/pull/73009)
  [Rust Frontend] Decode compressed request bodies (#73009)
  _Files: `rust/Cargo.lock`, `rust/Cargo.toml`, `rust/src/server/Cargo.toml`, `rust/src/server/src/error.rs` _+7 more__
- **2026-12-09** [`86618bc5c0`](https://github.com/vllm-project/vllm/commit/86618bc5c0) [#68788](https://github.com/vllm-project/vllm/pull/68788)
  add LopezCastroRoberto to CODEOWNERS (#68788)
  _Files: `.github/CODEOWNERS`_
- **2026-12-09** [`0e8d6e6b39`](https://github.com/vllm-project/vllm/commit/0e8d6e6b39) [#73037](https://github.com/vllm-project/vllm/pull/73037)
  [Rust Frontend] Kimi K3: return a skipped think channel's reply as content (#73037)
  _Files: `rust/src/chat/tests/grammar_replay/Kimi-K3.json`, `rust/src/chat/tests/grammar_replay/Kimi-K3.txt`, `rust/src/parser/src/unified/kimi_k3.rs`, `rust/src/parser/src/unified/kimi_k3/grammar.rs`_
- **2026-12-09** [`f53bbf4803`](https://github.com/vllm-project/vllm/commit/f53bbf4803) [#73047](https://github.com/vllm-project/vllm/pull/73047)
  [Rust Frontend] Fix flaky `abort_by_request_id_between_beam_steps_ends_the_search` test (#73047)
  _Files: `rust/src/server/src/routes/tests.rs`_
- **2026-12-09** [`0cffb73da4`](https://github.com/vllm-project/vllm/commit/0cffb73da4) [#72779](https://github.com/vllm-project/vllm/pull/72779)
  [Rust Frontend] Keep tool calls of a final assistant turn on /v1/messages (#72779)
  _Files: `rust/src/server/src/routes/anthropic/convert.rs`, `rust/src/server/src/routes/tests/anthropic.rs`_
- **2026-12-09** [`6a9e595017`](https://github.com/vllm-project/vllm/commit/6a9e595017) [#72795](https://github.com/vllm-project/vllm/pull/72795)
  [Rust Frontend] Serve /metrics and HTTP metrics on the render server (#72795)
  _Files: `rust/src/server/src/routes/render.rs`, `rust/src/server/src/routes/tests.rs`_
- **2026-12-09** [`79ad9928c7`](https://github.com/vllm-project/vllm/commit/79ad9928c7) [#73012](https://github.com/vllm-project/vllm/pull/73012)
  [Recipe] Add Tencent WeVisOne-VL-4B on RTX 4090 (#73012)
  _Files: `recipes/models/tencent/WeVisOne-VL-4B.yaml`_
- **2026-12-09** [`77634d0ba6`](https://github.com/vllm-project/vllm/commit/77634d0ba6) [#72722](https://github.com/vllm-project/vllm/pull/72722)
  [Bugfix][Model Loader] Hold the direct reload cold-start modules weakly (#72722)
  _Files: `tests/model_executor/model_loader/test_direct_reload.py`, `vllm/model_executor/model_loader/reload/direct.py`, `vllm/model_executor/model_loader/utils.py`_
- **2026-12-09** [`1ec982504e`](https://github.com/vllm-project/vllm/commit/1ec982504e) [#72573](https://github.com/vllm-project/vllm/pull/72573)
  [Bugfix][Model Loader] Release the NCCL buffers fastsafetensors leaves behind after loading (#72573)
  _Files: `tests/model_executor/model_loader/fastsafetensors_loader/test_weight_utils.py`, `vllm/model_executor/model_loader/weight_utils.py`_
- **2026-12-08** [`1338105843`](https://github.com/vllm-project/vllm/commit/1338105843) [#61049](https://github.com/vllm-project/vllm/pull/61049)
  [Bugfix][Distributed] Prevent rendezvous hang in stateless DP on port collision (#61049) (#61102)
  _Files: `vllm/config/parallel.py`_
- **2026-12-08** [`2603341622`](https://github.com/vllm-project/vllm/commit/2603341622) [#54630](https://github.com/vllm-project/vllm/pull/54630)
  [MRV2][Sampler] Warm up seeded native top-k/top-p without PP deadlock (#54425, #62129) (#54630)
  _Files: `vllm/v1/worker/gpu/model_runner.py`_
- **2026-12-08** [`5446a98511`](https://github.com/vllm-project/vllm/commit/5446a98511) [#71657](https://github.com/vllm-project/vllm/pull/71657)
  [Bugfix][ToolParser] Deduplicate Kimi K3 tool arguments (#71657)
  _Files: `tests/tool_use/test_kimi_k3_tool_parser.py`, `vllm/tool_parsers/kimi_k3_tool_parser.py`_
- **2026-12-08** [`cf992d92d6`](https://github.com/vllm-project/vllm/commit/cf992d92d6) [#70393](https://github.com/vllm-project/vllm/pull/70393)
  [Bugfix] Fix DeepEP JIT kernel loading with CUDA 13.5 (#70393)
  _Files: `tools/ep_kernels/install_python_libraries.sh`, `tools/ep_kernels/patches/deepep-cuda135-symbol-parser.patch`_
- **2026-12-08** [`2b4f371e76`](https://github.com/vllm-project/vllm/commit/2b4f371e76) [#71713](https://github.com/vllm-project/vllm/pull/71713)
  [Rust Frontend] Accept null disable_parallel_tool_use on /v1/messages (#71713)
  _Files: `rust/src/server/src/routes/anthropic/convert.rs`, `rust/src/server/src/routes/anthropic/types.rs`, `rust/src/server/src/routes/tests/anthropic.rs`_
- **2026-12-08** [`0bd5e55eee`](https://github.com/vllm-project/vllm/commit/0bd5e55eee) [#72564](https://github.com/vllm-project/vllm/pull/72564)
  [Bugfix][Rust Frontend] Preserve decode options on /v1/*/render (#72564)
  _Files: `rust/src/server/src/routes/render.rs`, `rust/src/server/src/routes/tests.rs`, `rust/src/server/src/routes/tests/anthropic.rs`_
- **2026-12-08** [`5cff9138be`](https://github.com/vllm-project/vllm/commit/5cff9138be) [#72400](https://github.com/vllm-project/vllm/pull/72400)
  [Rust Frontend] Add `vllm-rs frontend --dry-run` to check whether the frontend can serve a configuration (#72400)
  _Files: `rust/src/cmd/src/cli.rs`, `rust/src/cmd/src/cli/tests.rs`, `rust/src/cmd/src/dry_run.rs`, `rust/src/cmd/src/main.rs` _+2 more__
- **2026-12-08** [`b1d86f8177`](https://github.com/vllm-project/vllm/commit/b1d86f8177) [#72399](https://github.com/vllm-project/vllm/pull/72399)
  [Rust Frontend] Name `--args-json` rejections as the user set them, and take logging out of it (#72399)
  _Files: `rust/Cargo.lock`, `rust/src/cmd/Cargo.toml`, `rust/src/cmd/src/cli.rs`, `rust/src/cmd/src/cli/args_json.rs` _+6 more__
- **2026-12-08** [`b57e6c4dfb`](https://github.com/vllm-project/vllm/commit/b57e6c4dfb) [#72337](https://github.com/vllm-project/vllm/pull/72337)
  [Bugfix][GDN] Order s_g_cu reads before the next chunk's stores in the CuteDSL O kernel (#72337)
  _Files: `vllm/model_executor/layers/mamba/ops/gdn_chunk_cutedsl/kernel_o.py`_

## KV Cache / Offload  (47 commits)

- **2026-12-15** [`f44aa3f3bc`](https://github.com/vllm-project/vllm/commit/f44aa3f3bc) [#74283](https://github.com/vllm-project/vllm/pull/74283)
  [Bugfix][KV Offload] Count a drain's declines only after a completed transfer (#74283)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/scheduler.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/store_triggers/base.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/store_triggers/on_compute.py`_
- **2026-12-15** [`eab04b9062`](https://github.com/vllm-project/vllm/commit/eab04b9062) [#74075](https://github.com/vllm-project/vllm/pull/74075)
  [Bugfix][KV Offload] Direct FS: remove a short block file so it is stored again (#74075)
  _Files: `tests/v1/kv_offload/fs/test_fs_worker.py`, `vllm/v1/kv_offload/fs/worker.py`_
- **2026-12-14** [`98589ebf58`](https://github.com/vllm-project/vllm/commit/98589ebf58) [#74021](https://github.com/vllm-project/vllm/pull/74021)
  [KV Offload] Add an opt-in store trigger for preemption (#74021)
  _Files: `docs/features/kv_offloading_usage.md`, `tests/v1/kv_connector/unit/offloading_connector/test_config.py`, `tests/v1/kv_connector/unit/offloading_connector/test_preemption_offload.py`, `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py` _+11 more__
- **2026-12-14** [`60478174fa`](https://github.com/vllm-project/vllm/commit/60478174fa) [#72818](https://github.com/vllm-project/vllm/pull/72818)
  [KV Offload] Split the CPU offload worker's CPU side into an endpoint (#72818)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_worker.py`, `tests/v1/kv_offload/cpu/endpoints/__init__.py`, `tests/v1/kv_offload/cpu/endpoints/test_local.py`, `tests/v1/kv_offload/cpu/helpers.py` _+14 more__
- **2026-12-14** [`d07cc57c9f`](https://github.com/vllm-project/vllm/commit/d07cc57c9f) [#74295](https://github.com/vllm-project/vllm/pull/74295)
  [CI][KV Offload] Fix the FS/obj eviction and restart promotion tests after #73187 (#74295)
  _Files: `tests/v1/kv_offload/tiering/conftest.py`_
- **2026-12-14** [`b57554f3f2`](https://github.com/vllm-project/vllm/commit/b57554f3f2) [#74190](https://github.com/vllm-project/vllm/pull/74190)
  [Tests][KV Offload] Add cross-TP isolation and eviction/restart promotion tests for FS and obj tiers (#74190)
  _Files: `tests/v1/kv_offload/tiering/conftest.py`, `tests/v1/kv_offload/tiering/test_fs_tier.py`, `tests/v1/kv_offload/tiering/test_obj_tier.py`_
- **2026-12-14** [`2ad1e9531b`](https://github.com/vllm-project/vllm/commit/2ad1e9531b) [#73187](https://github.com/vllm-project/vllm/pull/73187)
  [KV Offload] Move promotion into commit_hits and make lookup discovery-only (#73187)
  _Files: `docs/features/kv_offloading_usage.md`, `tests/v1/kv_offload/tiering/p2p/test_manager.py`, `tests/v1/kv_offload/tiering/p2p/test_sessions.py`, `tests/v1/kv_offload/tiering/test_backpressure.py` _+6 more__
- **2026-12-14** [`eb8aff0a4b`](https://github.com/vllm-project/vllm/commit/eb8aff0a4b) [#73139](https://github.com/vllm-project/vllm/pull/73139)
  [KV Offload] Contain fatal copy-engine errors in the worker (#73139)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py`, `tests/v1/kv_connector/unit/offloading_connector/test_worker.py`, `tests/v1/kv_offload/cpu/test_manager.py`, `tests/v1/kv_offload/cpu/test_worker.py` _+7 more__
- **2026-12-14** [`7ca9ce39b1`](https://github.com/vllm-project/vllm/commit/7ca9ce39b1) [#63747](https://github.com/vllm-project/vllm/pull/63747)
  [Bugfix][KV Offload] Reject unknown config keys in OffloadingConnector (#63747)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_config.py`, `tests/v1/kv_connector/unit/offloading_connector/utils.py`, `tests/v1/kv_connector/unit/test_offloading_connector.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/config.py` _+9 more__
- **2026-12-14** [`c18472ff5a`](https://github.com/vllm-project/vllm/commit/c18472ff5a) [#72682](https://github.com/vllm-project/vllm/pull/72682)
  [Bugfix][KV Offload] Assert on wrong async lookup result counts (#72682)
  _Files: `tests/v1/kv_offload/test_async_lookup.py`, `vllm/v1/kv_offload/async_lookup.py`_
- **2026-12-14** [`a5fa25151a`](https://github.com/vllm-project/vllm/commit/a5fa25151a) [#71176](https://github.com/vllm-project/vllm/pull/71176)
  [Core][PP] Plan the KV cache config across all pipeline stages (#71176)
  _Files: `tests/models/test_initialization.py`, `tests/v1/core/test_contiguous_kv_packing.py`, `tests/v1/core/test_kv_cache_config_builder.py`, `tests/v1/core/test_kv_cache_planning.py` _+43 more__
- **2026-12-14** [`b64e9a442e`](https://github.com/vllm-project/vllm/commit/b64e9a442e) [#71208](https://github.com/vllm-project/vllm/pull/71208)
  [CI][XPU][kv offload] Add Intel jobs for Extract Hidden States and EC Filesystem Tiering (#71208)
  _Files: `.buildkite/intel_jobs/misc_intel.yaml`, `tests/v1/ec_connector/integration/test_filesystem_tiering.py`_
- **2026-12-13** [`bb17cb24be`](https://github.com/vllm-project/vllm/commit/bb17cb24be) [#71308](https://github.com/vllm-project/vllm/pull/71308)
  [KV offload] Don't time CPU offload transfers under Confidential Computing (#71308)
  _Files: `tests/v1/kv_offload/cpu/test_worker.py`, `vllm/v1/kv_offload/cpu/engines/base.py`, `vllm/v1/kv_offload/cpu/engines/torch.py`, `vllm/v1/kv_offload/cpu/platforms/cuda.py` _+1 more__
- **2026-12-13** [`807e9d0be3`](https://github.com/vllm-project/vllm/commit/807e9d0be3) [#73862](https://github.com/vllm-project/vllm/pull/73862)
  [Bugfix][KV Offload] Don't leave the manager locked after a deferred async load (#73862)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/scheduler.py`_
- **2026-12-13** [`ef08cc2642`](https://github.com/vllm-project/vllm/commit/ef08cc2642) [#73835](https://github.com/vllm-project/vllm/pull/73835)
  [KV Offload] Count CPU-tier KV hint key outcomes (#73835)
  _Files: `docs/features/kv_offloading_usage.md`, `rust/src/metrics/src/scheduler/kv_connector/offloading.rs`, `tests/v1/kv_offload/cpu/test_retention.py`, `vllm/v1/kv_offload/cpu/common.py` _+3 more__
- **2026-12-13** [`800233cb6f`](https://github.com/vllm-project/vllm/commit/800233cb6f) [#73777](https://github.com/vllm-project/vllm/pull/73777)
  [Bugfix][KV Offload] Size a drain's partial store by the chunks it may evict (#73777)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py`, `tests/v1/kv_offload/cpu/test_manager.py`, `vllm/v1/kv_offload/cpu/manager.py`_
- **2026-12-13** [`fcdb8ddb8c`](https://github.com/vllm-project/vllm/commit/fcdb8ddb8c) [#73369](https://github.com/vllm-project/vllm/pull/73369)
  [KV Offload] Count CPU-tier KV hint action outcomes (#73369)
  _Files: `docs/features/kv_offloading_usage.md`, `tests/v1/kv_offload/cpu/test_retention.py`, `vllm/v1/kv_offload/cpu/common.py`, `vllm/v1/kv_offload/cpu/hints.py` _+3 more__
- **2026-12-13** [`936e5366cd`](https://github.com/vllm-project/vllm/commit/936e5366cd) [#71301](https://github.com/vllm-project/vllm/pull/71301)
  [Perf][KV Offload] Take store copies off the host critical path (#71301)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_worker.py`, `tests/v1/kv_connector/unit/offloading_connector/utils.py`, `tests/v1/kv_offload/cpu/test_worker.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/worker.py` _+5 more__
- **2026-12-13** [`8ea9c78e11`](https://github.com/vllm-project/vllm/commit/8ea9c78e11) [#56928](https://github.com/vllm-project/vllm/pull/56928)
  [Bugfix][KV Offload] Derive the namespace cache dtype from the KV cache specs (#56928)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_config.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/config.py`_
- **2026-12-13** [`fbf80a62a7`](https://github.com/vllm-project/vllm/commit/fbf80a62a7) [#73351](https://github.com/vllm-project/vllm/pull/73351)
  [Bugfix][KV Offload] Release prior pending commit when lookup returns zero hits (#73351)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/scheduler.py`_
- **2026-12-13** [`e2b8fd7e4f`](https://github.com/vllm-project/vllm/commit/e2b8fd7e4f) [#73321](https://github.com/vllm-project/vllm/pull/73321)
  [KV Cache] Revert #67941: refuse mixed page sizes in a multi-group layer-compact layout (#73321)
  _Files: `tests/v1/core/test_contiguous_kv_packing.py`, `vllm/v1/core/kv_cache_planning.py`_
- **2026-12-11** [`b940971320`](https://github.com/vllm-project/vllm/commit/b940971320) [#65280](https://github.com/vllm-project/vllm/pull/65280)
  [XPU] Support Extensible KV cache (#65280)
  _Files: `.buildkite/intel_jobs/engine_intel.yaml`, `.buildkite/intel_jobs/test-intel.yaml`, `tests/utils_/test_extensible_tensor.py`, `tests/v1/engine/test_engine_args.py` _+9 more__
- **2026-12-11** [`68c4247a7d`](https://github.com/vllm-project/vllm/commit/68c4247a7d) [#73333](https://github.com/vllm-project/vllm/pull/73333)
  [Bugfix][KV Offload] Release NIXL OBJ handles and fail job on submission exception (#73333)
  _Files: `tests/v1/kv_offload/tiering/test_obj_tier.py`, `vllm/v1/kv_offload/tiering/obj/manager.py`_
- **2026-12-11** [`479741e5b4`](https://github.com/vllm-project/vllm/commit/479741e5b4) [#73459](https://github.com/vllm-project/vllm/pull/73459)
  [Model][Hardware] Qwen4Exp: enable the NVFP4 KV cache on SM80/SM86 (#73459)
  _Files: `tests/models/qwen4_exp/test_qsa_prepare.py`, `tests/models/qwen4_exp/test_qsa_reference.py`, `vllm/models/qwen4_exp/nvidia/ops/qsa_nvfp4.py`, `vllm/models/qwen4_exp/nvidia/ops/qsa_prepare.py` _+1 more__
- **2026-12-10** [`831c63196f`](https://github.com/vllm-project/vllm/commit/831c63196f) [#70048](https://github.com/vllm-project/vllm/pull/70048)
  [KV Offload] Make ReqContext a frozen, call-scoped value (#70048)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_events.py`, `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py`, `tests/v1/kv_offload/cpu/policies/test_lru.py`, `tests/v1/kv_offload/cpu/test_manager.py` _+13 more__
- **2026-12-10** [`4e7be8730d`](https://github.com/vllm-project/vllm/commit/4e7be8730d) [#72608](https://github.com/vllm-project/vllm/pull/72608)
  [KV Offload] Default cpu hint lease ids to the request session id (#72608)
  _Files: `tests/v1/kv_offload/cpu/test_retention.py`, `vllm/v1/kv_offload/cpu/hints.py`, `vllm/v1/kv_offload/cpu/retention.py`_
- **2026-12-10** [`616e4b53d3`](https://github.com/vllm-project/vllm/commit/616e4b53d3) [#73152](https://github.com/vllm-project/vllm/pull/73152)
  [Bugfix][KV Offload] Measure tier store latency to completion, not to the next poll (#73152)
  _Files: `tests/v1/ec_connector/unit/tiering/test_executor.py`, `tests/v1/kv_offload/tiering/test_backpressure.py`, `tests/v1/kv_offload/tiering/test_fs_tier.py`, `tests/v1/kv_offload/tiering/test_tiering_offloading.py` _+6 more__
- **2026-12-10** [`62d07cb8a9`](https://github.com/vllm-project/vllm/commit/62d07cb8a9) [#71660](https://github.com/vllm-project/vllm/pull/71660)
  [KV Offload] Drain a finished request's unstored tail (#71660)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py`, `tests/v1/kv_connector/unit/offloading_connector/utils.py`, `tests/v1/kv_offload/cpu/test_manager.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/metrics.py` _+8 more__
- **2026-12-09** [`a1344da594`](https://github.com/vllm-project/vllm/commit/a1344da594) [#71362](https://github.com/vllm-project/vllm/pull/71362)
  [KV Offload] Commit hits with pending chunks instead of deferring the lookup (#71362)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_events.py`, `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/scheduler.py`, `vllm/v1/kv_offload/base.py` _+1 more__
- **2026-12-09** [`a0ca569f6f`](https://github.com/vllm-project/vllm/commit/a0ca569f6f) [#72638](https://github.com/vllm-project/vllm/pull/72638)
  [Bugfix][KV Offload][P2P] Fail symmetric fetch gracefully and isolate failed requests by req_id (#72638)
  _Files: `tests/v1/kv_offload/tiering/p2p/test_manager.py`, `tests/v1/kv_offload/tiering/p2p/test_sessions.py`, `vllm/v1/kv_offload/tiering/p2p/manager.py`, `vllm/v1/kv_offload/tiering/p2p/session/client.py` _+1 more__
- **2026-12-09** [`e49b97a318`](https://github.com/vllm-project/vllm/commit/e49b97a318) [#72834](https://github.com/vllm-project/vllm/pull/72834)
  Enable KV offloading for Qwen3.6-35B-A3B (#72834)
  _Files: `recipes/models/Qwen/Qwen3.6-35B-A3B.yaml`_
- **2026-12-09** [`d246b8ca76`](https://github.com/vllm-project/vllm/commit/d246b8ca76) [#73113](https://github.com/vllm-project/vllm/pull/73113)
  [KV Offload][P2P] Pin the P2P tier's host memory on Grace CPUs (#73113)
  _Files: `tests/v1/kv_offload/tiering/p2p/test_data_transport.py`, `vllm/v1/kv_offload/tiering/p2p/data/nixl.py`_
- **2026-12-09** [`d8f358c6be`](https://github.com/vllm-project/vllm/commit/d8f358c6be) [#73105](https://github.com/vllm-project/vllm/pull/73105)
  [Bugfix][KV Offload] Skip invalidated chunks when granting retention leases (#73105)
  _Files: `tests/v1/kv_offload/cpu/test_retention.py`, `vllm/v1/kv_offload/cpu/retention.py`_
- **2026-12-09** [`2b588cafb2`](https://github.com/vllm-project/vllm/commit/2b588cafb2) [#71244](https://github.com/vllm-project/vllm/pull/71244)
  [KV Offload] [OBJ] Add Infinia obj-store secondary tier (#71244)
  _Files: `docs/features/kv_offloading_usage.md`, `tests/v1/kv_offload/tiering/test_obj_tier.py`, `vllm/v1/kv_offload/tiering/obj/config.py`, `vllm/v1/kv_offload/tiering/obj/manager.py`_
- **2026-12-09** [`5b09aaec72`](https://github.com/vllm-project/vllm/commit/5b09aaec72) [#72873](https://github.com/vllm-project/vllm/pull/72873)
  [KV Offload] Build CPU manager arguments once for CPU and tiering specs (#72873)
  _Files: `tests/v1/kv_offload/test_factory.py`, `vllm/v1/kv_offload/cpu/spec.py`, `vllm/v1/kv_offload/tiering/manager.py`, `vllm/v1/kv_offload/tiering/spec.py`_
- **2026-12-09** [`fb1bf6895a`](https://github.com/vllm-project/vllm/commit/fb1bf6895a) [#72944](https://github.com/vllm-project/vllm/pull/72944)
  [Bugfix][KV Offload] Stop pinning uncommitted promotions in Tiering (#72944)
  _Files: `tests/v1/kv_offload/tiering/test_tiering_offloading.py`, `vllm/v1/kv_offload/tiering/manager.py`_
- **2026-12-09** [`91eb68a326`](https://github.com/vllm-project/vllm/commit/91eb68a326) [#72072](https://github.com/vllm-project/vllm/pull/72072)
  [Docs] Explain how to tune memory settings when the KV cache does not fit (#72072)
  _Files: `docs/usage/troubleshooting.md`_
- **2026-12-09** [`f1e5ce7ff1`](https://github.com/vllm-project/vllm/commit/f1e5ce7ff1) [#72908](https://github.com/vllm-project/vllm/pull/72908)
  [Bugfix][KV Offload] Release an unscheduled plan's pins when nothing is in flight (#72908)
  _Files: `tests/v1/kv_offload/tiering/test_tiering_offloading.py`, `vllm/v1/kv_offload/tiering/manager.py`_
- **2026-12-08** [`8d4732c9a1`](https://github.com/vllm-project/vllm/commit/8d4732c9a1) [#70047](https://github.com/vllm-project/vllm/pull/70047)
  [KV Offload] Make OffloadingEvent serializable without ReqContext (#70047)
  _Files: `docs/features/kv_offloading_usage.md`, `tests/v1/kv_connector/unit/offloading_connector/test_events.py`, `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py`, `tests/v1/kv_offload/cpu/test_manager.py` _+9 more__
- **2026-12-08** [`453d8e439d`](https://github.com/vllm-project/vllm/commit/453d8e439d) [#72778](https://github.com/vllm-project/vllm/pull/72778)
  [Bugfix][KV Offload] Descend past ineligible shared T1 chunks in ARC (#72778)
  _Files: `tests/v1/kv_offload/cpu/test_manager.py`, `vllm/v1/kv_offload/cpu/policies/arc.py`_
- **2026-12-08** [`5799338f25`](https://github.com/vllm-project/vllm/commit/5799338f25) [#71189](https://github.com/vllm-project/vllm/pull/71189)
  [KV Offload] Honor cpu.invalidate hints in the CPU offloading tier (#71189)
  _Files: `docs/features/kv_offloading_usage.md`, `rust/src/metrics/src/scheduler/kv_connector/offloading.rs`, `tests/v1/kv_offload/cpu/test_manager.py`, `tests/v1/kv_offload/cpu/test_retention.py` _+7 more__
- **2026-12-08** [`a55135a699`](https://github.com/vllm-project/vllm/commit/a55135a699) [#72259](https://github.com/vllm-project/vllm/pull/72259)
  [Bugfix][KV Offload] Direct FS: forget failed loads and require every rank's file (#72259)
  _Files: `tests/v1/kv_offload/fs/test_fs_manager.py`, `vllm/v1/kv_offload/file_mapper.py`, `vllm/v1/kv_offload/fs/lookup.py`, `vllm/v1/kv_offload/fs/manager.py`_
- **2026-12-08** [`fcb9846571`](https://github.com/vllm-project/vllm/commit/fcb9846571) [#72395](https://github.com/vllm-project/vllm/pull/72395)
  [Docs][KV Offload] Add component-role and code-principle guides (#72395)
  _Files: `AGENTS.md`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/AGENTS.md`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/CLAUDE.md`, `vllm/v1/kv_offload/AGENTS.md` _+3 more__
- **2026-12-08** [`eb9504410e`](https://github.com/vllm-project/vllm/commit/eb9504410e) [#71939](https://github.com/vllm-project/vllm/pull/71939)
  [XPU][Qwen4] NVFP4 KV cache, BLOCK_N 8 QSA launch config, pinned PLE and bf16 KV fixes, kernel tests (#71939)
  _Files: `.buildkite/intel_jobs/models_language_intel.yaml`, `docs/features/engram.md`, `docs/models/hardware_supported_models/xpu.md`, `tests/models/qwen4_exp/test_model_xpu.py` _+7 more__
- **2026-12-08** [`34de7d270d`](https://github.com/vllm-project/vllm/commit/34de7d270d) [#71646](https://github.com/vllm-project/vllm/pull/71646)
  [KV Offload][Tiering] Add Azure Blob backend to object storage tier (#71646)
  _Files: `docs/features/kv_offloading_usage.md`, `tests/v1/kv_offload/tiering/test_obj_tier.py`, `vllm/v1/kv_offload/tiering/obj/config.py`, `vllm/v1/kv_offload/tiering/obj/manager.py`_
- **2026-12-08** [`26cabc89c2`](https://github.com/vllm-project/vllm/commit/26cabc89c2) [#72419](https://github.com/vllm-project/vllm/pull/72419)
  [Bugfix][KV Offload] Record partial-tail and bridge event residency on HIT_PENDING (#72419)
  _Files: `tests/v1/kv_connector/unit/offloading_connector/test_events.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/events.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/scheduler.py`_
- **2026-12-08** [`03fe7609f0`](https://github.com/vllm-project/vllm/commit/03fe7609f0) [#48121](https://github.com/vllm-project/vllm/pull/48121)
  [Frontend] Expose canonical KV cache group metadata (#48121)
  _Files: `tests/v1/engine/test_engine_core_client.py`, `vllm/engine/protocol.py`, `vllm/v1/engine/__init__.py`, `vllm/v1/engine/async_llm.py` _+2 more__

## MoE / Expert Parallel  (37 commits)

- **2026-12-15** [`ea639809ba`](https://github.com/vllm-project/vllm/commit/ea639809ba) [#73030](https://github.com/vllm-project/vllm/pull/73030)
  [LoRA][DP] Support LoRA for MoE models with data parallelism (#73030)
  _Files: `docs/features/lora.md`, `tests/lora/test_olmoe_tp.py`, `tests/v1/engine/test_admission_control.py`, `tests/v1/engine/test_async_llm.py` _+6 more__
- **2026-12-15** [`fe86b0c8da`](https://github.com/vllm-project/vllm/commit/fe86b0c8da) [#73950](https://github.com/vllm-project/vllm/pull/73950)
  [Quantization] Support compressed-tensors MXFP6 MoE experts via Humming (#73950)
  _Files: `tests/kernels/moe/test_ocp_mx_moe.py`, `vllm/model_executor/layers/fused_moe/experts/fused_humming_moe.py`, `vllm/model_executor/layers/quantization/compressed_tensors/compressed_tensors_moe/compressed_tensors_moe.py`, `vllm/model_executor/layers/quantization/compressed_tensors/compressed_tensors_moe/compressed_tensors_moe_w6a8_mxfp6.py`_
- **2026-12-15** [`c344f8008d`](https://github.com/vllm-project/vllm/commit/c344f8008d) [#60779](https://github.com/vllm-project/vllm/pull/60779)
  [Perf][MoE] Avoid GPU synchronization in expert ID lookups (#60779)
  _Files: `tests/distributed/test_expert_placement.py`, `vllm/model_executor/layers/fused_moe/expert_map_manager.py`_
- **2026-12-14** [`5ebc2038b2`](https://github.com/vllm-project/vllm/commit/5ebc2038b2) [#74255](https://github.com/vllm-project/vllm/pull/74255)
  [Feature][AuxOutput] Return routed experts of MoE layers only with compact_layers (#74255)
  _Files: `docs/training/rollout_artifacts/routed_experts.md`, `tests/entrypoints/e2e/rl/return_routed_experts/test_openai_api.py`, `tests/model_executor/test_routed_experts_capture.py`, `vllm/config/aux_output.py` _+2 more__
- **2026-12-14** [`2a675107f6`](https://github.com/vllm-project/vllm/commit/2a675107f6) [#73933](https://github.com/vllm-project/vllm/pull/73933)
  [Perf][MoE] Skip nonlocal Nemotron Shortcut expert projections (#73933)
  _Files: `tests/models/nemotron_shortcut/moe/test_kernels.py`, `vllm/models/nemotron_shortcut/nvidia/moe/kernels.py`_
- **2026-12-14** [`e70e2c1516`](https://github.com/vllm-project/vllm/commit/e70e2c1516) [#67111](https://github.com/vllm-project/vllm/pull/67111)
  [Bugfix][Multimodal] Size multimodal profiling from the processor's effective kwargs (#67111)
  _Files: `tests/models/multimodal/generation/test_qwen2_5_vl.py`, `tests/models/multimodal/processing/test_muse_glimmer.py`, `tests/models/multimodal/processing/test_qwen2_5_omni.py`, `tests/models/multimodal/processing/test_qwen2_vl.py` _+13 more__
- **2026-12-14** [`4e2e45ff4f`](https://github.com/vllm-project/vllm/commit/4e2e45ff4f) [#72056](https://github.com/vllm-project/vllm/pull/72056)
  [Perf][Nemotron Shortcut] Speed up NVFP4 serving (#72056)
  _Files: `tests/models/nemotron_shortcut/moe/test_router.py`, `tests/models/nemotron_shortcut/sdsa/test_sdsa_backend.py`, `tests/models/nemotron_shortcut/sdsa/test_sdsa_dcp.py`, `tests/models/nemotron_shortcut/test_fc1_relu2q.py` _+33 more__
- **2026-12-14** [`8fde87b954`](https://github.com/vllm-project/vllm/commit/8fde87b954) [#73980](https://github.com/vllm-project/vllm/pull/73980)
  [Perf][LoRA][MoE] Size MoE-LoRA kernel configs to the (lora, expert) buckets (#73980)
  _Files: `tests/lora/test_fused_moe_lora_kernel.py`, `vllm/lora/layers/utils.py`, `vllm/lora/ops/triton_ops/fused_moe_lora_op.py`, `vllm/lora/ops/triton_ops/utils.py` _+2 more__
- **2026-12-14** [`641ff0456f`](https://github.com/vllm-project/vllm/commit/641ff0456f) [#74131](https://github.com/vllm-project/vllm/pull/74131)
  [Bugfix][Model] Inkling 2: back test_bmm operands like production (#74131)
  _Files: `tests/models/inkling2/test_moe.py`_
- **2026-12-14** [`bded28aa06`](https://github.com/vllm-project/vllm/commit/bded28aa06) [#72158](https://github.com/vllm-project/vllm/pull/72158)
  [Perf][Model] Ergo: fuse the TEP decode all-reduce with its boundary norms and MXFP8 quant (#72158)
  _Files: `CMakeLists.txt`, `csrc/ergo/allreduce_norm.cu`, `csrc/ops.h`, `csrc/torch_bindings.cpp` _+6 more__
- **2026-12-12** [`47ef7350bb`](https://github.com/vllm-project/vllm/commit/47ef7350bb) [#72578](https://github.com/vllm-project/vllm/pull/72578)
  [DeepSeek-V4] Stop runtime JIT of CombineTopkSwaIndicesKernel at offset prefill chunks (#72578)
  _Files: `vllm/models/deepseek_v4/common/ops/cache_utils.py`_
- **2026-12-12** [`80cb7043f6`](https://github.com/vllm-project/vllm/commit/80cb7043f6) [#71803](https://github.com/vllm-project/vllm/pull/71803)
  [Perf][Model] Inkling 2: add the vision linear bias in the SM12x K-group kernels (#71803)
  _Files: `tests/models/inkling2/test_moe.py`, `vllm/models/inkling2/nvidia/ops/linear.py`, `vllm/models/inkling2/nvidia/vision.py`_
- **2026-12-12** [`5f121cffb4`](https://github.com/vllm-project/vllm/commit/5f121cffb4) [#73712](https://github.com/vllm-project/vllm/pull/73712)
  [Perf][LoRA] Speed up MoE LoRA alignment and skip non-local experts under EP (#73712)
  _Files: `csrc/moe/moe_align_sum_kernels.cu`, `vllm/model_executor/layers/fused_moe/experts/triton_moe.py`_
- **2026-12-12** [`192e23a6ce`](https://github.com/vllm-project/vllm/commit/192e23a6ce) [#73101](https://github.com/vllm-project/vllm/pull/73101)
  [Perf][GLM-5.3-Flash] Use grouped CuTeDSL MoE for Hopper specialized decode, 4.2% E2E Throughput Improvement (#73101)
  _Files: `tests/models/glm5next/test_specialized_decode_ar_mhc.py`, `vllm/cute_utils/__init__.py`, `vllm/model_executor/kernels/attention/dsa/dcp_topk_pingpong_cutedsl.py`, `vllm/models/glm5next/nvidia/specialized_decode/cutedsl/hopper_grouped_moe.py` _+7 more__
- **2026-12-11** [`962c5de108`](https://github.com/vllm-project/vllm/commit/962c5de108) [#73682](https://github.com/vllm-project/vllm/pull/73682)
  [Bugfix][CI] Pass shared_spec to ErgoMegaMoEExperts in the MegaMoE ReLU² test (#73682)
  _Files: `.buildkite/test_areas/kernels.yaml`, `tests/kernels/moe/test_deep_gemm_mega_moe.py`_
- **2026-12-11** [`6f7845a963`](https://github.com/vllm-project/vllm/commit/6f7845a963) [#70394](https://github.com/vllm-project/vllm/pull/70394)
  [Perf] Tune cooperative TopK SM100/SM90: 8-CTA clusters for 9-15 rows (#70394)
  _Files: `csrc/attention/dsa/topk/cooperative_topk.cu`, `tests/kernels/test_top_k_per_row.py`_
- **2026-12-11** [`595f3236e5`](https://github.com/vllm-project/vllm/commit/595f3236e5) [#73607](https://github.com/vllm-project/vllm/pull/73607)
  [Bugfix][Kernel] Fix TMA and mbarrier synchronization in cooperative_topk (#73607)
  _Files: `csrc/attention/dsa/topk/cooperative_topk.cuh`_
- **2026-12-11** [`948d85a3e2`](https://github.com/vllm-project/vllm/commit/948d85a3e2) [#73564](https://github.com/vllm-project/vllm/pull/73564)
  [Model] Ergo: fuse the online MXFP8 shared expert into MegaMoE (#73564)
  _Files: `cmake/external_projects/deepgemm.cmake`, `tests/models/ergo/test_mega_moe.py`, `vllm/models/ergo/nvidia/mega_moe.py`_
- **2026-12-10** [`0a48cf7b82`](https://github.com/vllm-project/vllm/commit/0a48cf7b82) [#72928](https://github.com/vllm-project/vllm/pull/72928)
  [Performance] Ergo: run MXFP4xBlockFP8 experts with Humming on Hopper (#72928)
  _Files: `.buildkite/test_areas/quantization.yaml`, `recipes/models/Amazon-FMR/Ergo.yaml`, `tests/kernels/moe/test_moe.py`, `tests/quantization/test_humming_mxfp4_block_fp8.py` _+7 more__
- **2026-12-10** [`07791e1530`](https://github.com/vllm-project/vllm/commit/07791e1530) [#73402](https://github.com/vllm-project/vllm/pull/73402)
  [Bugfix] Update Ergo MegaMoE to the new MXFP4 weight conversion signature (#73402)
  _Files: `vllm/models/ergo/nvidia/mega_moe.py`_
- **2026-12-10** [`b651ad4592`](https://github.com/vllm-project/vllm/commit/b651ad4592) [#69499](https://github.com/vllm-project/vllm/pull/69499)
  [Bugfix][MoE] Allocate permute scratch buffers on the first reserve(0) (#69499)
  _Files: `tests/kernels/moe/test_moe_permute_unpermute.py`, `vllm/model_executor/layers/fused_moe/moe_permute_unpermute.py`_
- **2026-12-10** [`e6ff681e38`](https://github.com/vllm-project/vllm/commit/e6ff681e38) [#73244](https://github.com/vllm-project/vllm/pull/73244)
  [Bugfix][MoE][LoRA] Defer TritonExperts activation quant under DP without EP (#73244)
  _Files: `tests/kernels/moe/test_naive_dp_ep_dbo.py`, `vllm/model_executor/layers/fused_moe/experts/triton_moe.py`_
- **2026-12-10** [`d4167fa44d`](https://github.com/vllm-project/vllm/commit/d4167fa44d) [#69037](https://github.com/vllm-project/vllm/pull/69037)
  [Bugfix][Muse] Keep MegaMoE expert storage across direct weight reloads (#69037)
  _Files: `tests/kernels/moe/test_muse_spark_trtllm_moe.py`, `vllm/models/muse_spark/nvidia/hybrid_moe.py`, `vllm/models/muse_spark/nvidia/mega_moe.py`_
- **2026-12-10** [`38e6a73a76`](https://github.com/vllm-project/vllm/commit/38e6a73a76) [#72649](https://github.com/vllm-project/vllm/pull/72649)
  [Perf][Model] Ergo: TRT-LLM MoE below 288 tokens, MegaMoE on the same MXFP4 weights above (#72649)
  _Files: `.buildkite/test_areas/kernels.yaml`, `tests/kernels/moe/test_deep_gemm_mega_moe.py`, `tests/models/ergo/test_mega_moe.py`, `vllm/envs.py` _+6 more__
- **2026-12-10** [`07973b48b5`](https://github.com/vllm-project/vllm/commit/07973b48b5) [#52962](https://github.com/vllm-project/vllm/pull/52962)
  [Mamba] Add INT8/FP8 Mamba2 SSM cache dtypes for FlashInfer ReplaySSM (#52962)
  _Files: `.buildkite/test_areas/engine.yaml`, `docs/features/automatic_prefix_caching.md`, `tests/kernels/mamba/test_ssu_dispatch.py`, `tests/model_executor/test_replayssm_warmup.py` _+24 more__
- **2026-12-10** [`9fa3476929`](https://github.com/vllm-project/vllm/commit/9fa3476929) [#68147](https://github.com/vllm-project/vllm/pull/68147)
  [MoE] Support llm-compressor MoNE checkpoints with compact expert execution (#68147)
  _Files: `.buildkite/test_areas/kernels.yaml`, `.buildkite/test_areas/model_executor.yaml`, `docs/design/expert_substitution.md`, `docs/features/quantization/llm_compressor/README.md` _+24 more__
- **2026-12-10** [`2e18b62138`](https://github.com/vllm-project/vllm/commit/2e18b62138) [#73179](https://github.com/vllm-project/vllm/pull/73179)
  [MoE][Quantization] MXFP4 oracle follow-ups: reject explicit MXFP8 on Hopper Humming, validate AutoRound act_bits (#73179)
  _Files: `docs/features/quantization/README.md`, `tests/kernels/moe/test_ocp_mx_moe.py`, `tests/quantization/test_humming_mxfp4_block_fp8.py`, `vllm/model_executor/layers/fused_moe/oracle/mxfp4.py` _+3 more__
- **2026-12-09** [`0ff07263d1`](https://github.com/vllm-project/vllm/commit/0ff07263d1) [#72539](https://github.com/vllm-project/vllm/pull/72539)
  [Perf][Kernel] MegaMoE: pick the SM100 BLOCK_M from the mean tokens per EP rank (#72539)
  _Files: `cmake/external_projects/deepgemm.cmake`, `tests/kernels/moe/test_deep_gemm_mega_moe.py`, `vllm/model_executor/layers/fused_moe/deep_gemm_mega_moe.py`_
- **2026-12-09** [`9d86a6a392`](https://github.com/vllm-project/vllm/commit/9d86a6a392) [#69792](https://github.com/vllm-project/vllm/pull/69792)
  [MoE][FT] Add --all2all-timeout-seconds to set the all2all GPU kernel timeout (#69792)
  _Files: `docs/serving/expert_parallel_deployment.md`, `tests/config/test_config_utils.py`, `tests/distributed/test_mnnvl_alltoall.py`, `tests/test_config.py` _+5 more__
- **2026-12-09** [`e375d68183`](https://github.com/vllm-project/vllm/commit/e375d68183) [#73003](https://github.com/vllm-project/vllm/pull/73003)
  [Kernel][MoE] Add RTX 4090 FP8 fused MoE configs for Qwen3-30B-A3B (TP1/TP2) (#73003)
  _Files: `vllm/model_executor/layers/fused_moe/configs/E=128,N=384,device_name=NVIDIA_GeForce_RTX_4090,dtype=fp8_w8a8,block_shape=[128,128].json`, `vllm/model_executor/layers/fused_moe/configs/E=128,N=768,device_name=NVIDIA_GeForce_RTX_4090,dtype=fp8_w8a8,block_shape=[128,128].json`_
- **2026-12-09** [`3016170b09`](https://github.com/vllm-project/vllm/commit/3016170b09) [#70723](https://github.com/vllm-project/vllm/pull/70723)
  [Kimi K3][Bugfix] Register the MegaMoE layers with EPLB (#70723)
  _Files: `tests/models/kimi_k3/test_megamoe_eplb.py`, `vllm/models/kimi_k3/nvidia/model.py`_
- **2026-12-08** [`a51307ae9c`](https://github.com/vllm-project/vllm/commit/a51307ae9c) [#72887](https://github.com/vllm-project/vllm/pull/72887)
  [Bugfix][Kernel] Fix barrier_error in moe_align_block_size_small_batch_expert_kernel (#72887)
  _Files: `csrc/moe/moe_align_sum_kernels.cu`_
- **2026-12-08** [`e1917a5ebd`](https://github.com/vllm-project/vllm/commit/e1917a5ebd) [#72762](https://github.com/vllm-project/vllm/pull/72762)
  [Bugfix][LoRA] Honor target modules when selecting MoE backends (#72762)
  _Files: `tests/lora/test_lora_manager.py`, `vllm/lora/model_manager.py`, `vllm/model_executor/layers/fused_moe/layer.py`, `vllm/model_executor/layers/quantization/compressed_tensors/compressed_tensors_moe/compressed_tensors_moe.py`_
- **2026-12-08** [`4d9d33efaf`](https://github.com/vllm-project/vllm/commit/4d9d33efaf) [#72775](https://github.com/vllm-project/vllm/pull/72775)
  [Perf][MoE] Add tuned FP8 [32,32] fused_moe configs for H20-3e and RTX PRO 5000 (Qwen3.8-Flash-Next TP4) (#72775)
  _Files: `vllm/model_executor/layers/fused_moe/configs/E=512,N=160,device_name=NVIDIA_H20-3e,dtype=fp8_w8a8,block_shape=[32,32].json`, `vllm/model_executor/layers/fused_moe/configs/E=512,N=160,device_name=NVIDIA_RTX_PRO_5000_72GB_Blackwell,dtype=fp8_w8a8,block_shape=[32,32].json`_
- **2026-12-08** [`43d8e6f21f`](https://github.com/vllm-project/vllm/commit/43d8e6f21f) [#72418](https://github.com/vllm-project/vllm/pull/72418)
  [CPU] Support compressed-tensors W8A16 FP8 and MXFP4 W4A16 on CPU (#72418)
  _Files: `csrc/cpu/torch_bindings.cpp`, `tests/kernels/quantization/test_cpu_fp8_scaled_mm.py`, `tests/quantization/test_cpu_wna16.py`, `vllm/_cpu_ops.py` _+5 more__
- **2026-12-08** [`a02fdf5667`](https://github.com/vllm-project/vllm/commit/a02fdf5667) [#70150](https://github.com/vllm-project/vllm/pull/70150)
  [CPU][Sampler] Exact C++ top-k/top-p kernel for x86 (#70150)
  _Files: `cmake/cpu_extension.cmake`, `csrc/cpu/topk_topp_exact.cpp`, `csrc/cpu/torch_bindings.cpp`, `tests/kernels/test_cpu_fused_sampling.py` _+2 more__
- **2026-12-08** [`e099daf160`](https://github.com/vllm-project/vllm/commit/e099daf160) [#66733](https://github.com/vllm-project/vllm/pull/66733)
  [MORI] Run MORI EPv2 on Quark MXFP4 MoE models; stop passing the received-row count (#66733)
  _Files: `tests/kernels/moe/test_mori_epv2_prepare_finalize.py`, `vllm/model_executor/layers/fused_moe/prepare_finalize/mori_epv2.py`_

## Disaggregation / PD  (36 commits)

- **2026-12-15** [`41b6eb6911`](https://github.com/vllm-project/vllm/commit/41b6eb6911) [#72934](https://github.com/vllm-project/vllm/pull/72934)
  [KV Transfer] Add PCP and DCP context parallelism support to KV checksums (#72934)
  _Files: `benchmarks/kernels/benchmark_kv_checksum.py`, `docs/features/disagg_prefill.md`, `tests/v1/kv_connector/unit/test_kv_checksum.py`, `tests/v1/kv_connector/unit/test_kv_checksum_cuda.py` _+6 more__
- **2026-12-14** [`459c48f01b`](https://github.com/vllm-project/vllm/commit/459c48f01b) [#68132](https://github.com/vllm-project/vllm/pull/68132)
  [Bugfix][FT] Release stale NCCL communicators after scale-down (#68132)
  _Files: `tests/distributed/test_eplb_execute.py`, `tests/distributed/test_pynccl.py`, `tests/v1/fault_tolerance/test_fault_tolerance_e2e.py`, `vllm/distributed/device_communicators/all2all.py` _+8 more__
- **2026-12-14** [`71116a2628`](https://github.com/vllm-project/vllm/commit/71116a2628) [#59325](https://github.com/vllm-project/vllm/pull/59325)
  [Bugfix][NIXL] Stop clearing finished_sending for replicated-PCP producer ranks (#59325)
  _Files: `tests/v1/kv_connector/unit/test_nixl_connector.py`, `tests/v1/kv_connector/unit/test_nixl_push_connector.py`, `tests/v1/kv_connector/unit/utils.py`, `vllm/distributed/kv_transfer/kv_connector/v1/nixl/connector.py` _+2 more__
- **2026-12-14** [`d95f493fb7`](https://github.com/vllm-project/vllm/commit/d95f493fb7) [#71296](https://github.com/vllm-project/vllm/pull/71296)
  [Bugfix][AuxOutput][R3] Size the default routed-experts store for local CPU offload tiers (#71296)
  _Files: `docs/training/rollout_artifacts/routed_experts.md`, `tests/distributed/aux_output_connector/test_store.py`, `tests/v1/kv_connector/unit/offloading_connector/test_config.py`, `tests/v1/kv_connector/unit/test_offloading_connector.py` _+1 more__
- **2026-12-14** [`888a1e1ea8`](https://github.com/vllm-project/vllm/commit/888a1e1ea8) [#73834](https://github.com/vllm-project/vllm/pull/73834)
  [Refactor][Weight Transfer] Use torch.accelerator.current_stream directly (#73834)
  _Files: `tests/distributed/test_weight_transfer.py`, `tests/distributed/test_weight_transfer_m2n.py`, `vllm/distributed/weight_transfer/m2n_engine.py`, `vllm/distributed/weight_transfer/nccl_engine.py` _+3 more__
- **2026-12-14** [`d0f3b60b92`](https://github.com/vllm-project/vllm/commit/d0f3b60b92) [#74171](https://github.com/vllm-project/vllm/pull/74171)
  [Perf][UMBP] Avoid quadratic request ID lookups in build_connector_meta (#74171)
  _Files: `vllm/distributed/kv_transfer/kv_connector/v1/umbp/scheduler.py`_
- **2026-12-14** [`cf0b43a3c2`](https://github.com/vllm-project/vllm/commit/cf0b43a3c2) [#74150](https://github.com/vllm-project/vllm/pull/74150)
  [Bugfix][EC] Prevent stale filesystem encoder cache hits after reset (#74150)
  _Files: `tests/v1/ec_connector/integration/test_filesystem_tiering.py`, `tests/v1/ec_connector/unit/tiering/test_manager.py`, `vllm/distributed/ec_transfer/ec_connector/tiering/connector.py`, `vllm/distributed/ec_transfer/ec_connector/tiering/manager.py` _+1 more__
- **2026-12-14** [`18deedb990`](https://github.com/vllm-project/vllm/commit/18deedb990) [#74148](https://github.com/vllm-project/vllm/pull/74148)
  [Docs][KV Transfer] Clarify the block checksum formula and its detection limits (#74148)
  _Files: `vllm/distributed/kv_transfer/kv_checksum/checksum.py`_
- **2026-12-14** [`f177bf1fc4`](https://github.com/vllm-project/vllm/commit/f177bf1fc4) [#61974](https://github.com/vllm-project/vllm/pull/61974)
  [Feature][KV Connector][Mooncake] Add MooncakePullConnector for decode-side reads (#61974)
  _Files: `docs/features/mooncake_connector_usage.md`, `examples/disaggregated/mooncake_connector/run_mooncake_connector.sh`, `tests/v1/kv_connector/unit/test_mooncake_pull_connector.py`, `vllm/distributed/kv_transfer/kv_connector/factory.py` _+2 more__
- **2026-12-14** [`2af61a3e5a`](https://github.com/vllm-project/vllm/commit/2af61a3e5a) [#74104](https://github.com/vllm-project/vllm/pull/74104)
  [Bugfix][Mooncake] Preserve lookup hits after a late reply (#74104)
  _Files: `tests/v1/kv_connector/unit/test_mooncake_store_connector.py`, `vllm/distributed/kv_transfer/kv_connector/v1/mooncake_store/worker.py`_
- **2026-12-14** [`84987bf9e7`](https://github.com/vllm-project/vllm/commit/84987bf9e7) [#73558](https://github.com/vllm-project/vllm/pull/73558)
  [CI][Bugfix] Preserve unsigned KV checksum layer addresses (#73558)
  _Files: `vllm/distributed/kv_transfer/kv_checksum/worker.py`_
- **2026-12-13** [`916f7b0c41`](https://github.com/vllm-project/vllm/commit/916f7b0c41) [#54240](https://github.com/vllm-project/vllm/pull/54240)
  [KV Connector] Support piecewise prefix loading in MultiConnector (#54240)
  _Files: `docs/features/disagg_prefill.md`, `tests/v1/core/test_prefix_caching.py`, `tests/v1/core/test_scheduler.py`, `tests/v1/kv_connector/unit/test_mooncake_store_connector.py` _+9 more__
- **2026-12-13** [`5ce024b729`](https://github.com/vllm-project/vllm/commit/5ce024b729) [#73919](https://github.com/vllm-project/vllm/pull/73919)
  [Bugfix][EC] Fix KeyError when a filesystem read lands after an encoder cache reset (#73919)
  _Files: `tests/v1/ec_connector/integration/test_filesystem_tiering.py`, `tests/v1/ec_connector/unit/tiering/test_manager.py`, `vllm/distributed/ec_transfer/ec_connector/tiering/manager.py`_
- **2026-12-13** [`e1881041a3`](https://github.com/vllm-project/vllm/commit/e1881041a3) [#71547](https://github.com/vllm-project/vllm/pull/71547)
  [Bugfix][EC] Count load completion reports from every Ray rank (#71547)
  _Files: `tests/v1/ec_connector/unit/cpu/scheduler/test_scheduler.py`, `vllm/distributed/ec_transfer/ec_connector/cpu/scheduler/__init__.py`_
- **2026-12-13** [`7b5cc6c50a`](https://github.com/vllm-project/vllm/commit/7b5cc6c50a) [#71548](https://github.com/vllm-project/vllm/pull/71548)
  [Bugfix][EC] Fall back when a remote encoding exceeds the CPU region (#71548)
  _Files: `tests/v1/ec_connector/unit/cpu/scheduler/test_scheduler.py`, `vllm/distributed/ec_transfer/ec_connector/cpu/scheduler/__init__.py`_
- **2026-12-12** [`cb6e3b98db`](https://github.com/vllm-project/vllm/commit/cb6e3b98db) [#73753](https://github.com/vllm-project/vllm/pull/73753)
  [Refactor][KV Connector][Mooncake] Register Store tensors in local layer order (#73753)
  _Files: `tests/v1/kv_connector/unit/test_mooncake_store_hma_e2e.py`, `tests/v1/kv_connector/unit/test_mooncake_store_worker.py`, `vllm/distributed/kv_transfer/kv_connector/v1/mooncake_store/worker.py`_
- **2026-12-12** [`88e8042d43`](https://github.com/vllm-project/vllm/commit/88e8042d43) [#70371](https://github.com/vllm-project/vllm/pull/70371)
  [Bugfix][Batch Invariance] Make CUDA reduce-scatter independent of destination rank (#70371)
  _Files: `docs/features/batch_invariance.md`, `tests/distributed/test_comm_ops.py`, `tests/v1/determinism/test_batch_invariance.py`, `vllm/distributed/device_communicators/cuda_communicator.py` _+1 more__
- **2026-12-11** [`4739e0e6fc`](https://github.com/vllm-project/vllm/commit/4739e0e6fc) [#71722](https://github.com/vllm-project/vllm/pull/71722)
  [Refactor][KV Connector][Mooncake] Unify RankLocalStoreLayout and LayerRangeStoreLayout (#71722)
  _Files: `docs/features/mooncake_store_connector_usage.md`, `tests/v1/kv_connector/unit/test_mooncake_store_hma_e2e.py`, `tests/v1/kv_connector/unit/test_mooncake_store_layout.py`, `tests/v1/kv_connector/unit/test_mooncake_store_worker.py` _+3 more__
- **2026-12-11** [`cf60410fc0`](https://github.com/vllm-project/vllm/commit/cf60410fc0) [#72933](https://github.com/vllm-project/vllm/pull/72933)
  [KV Transfer] Add Mamba state support to KV checksums (#72933)
  _Files: `docs/features/disagg_prefill.md`, `tests/v1/kv_connector/unit/test_kv_checksum.py`, `tests/v1/kv_connector/unit/test_kv_checksum_scheduler.py`, `tests/v1/kv_connector/unit/test_tp_slicing.py` _+9 more__
- **2026-12-11** [`224442a86a`](https://github.com/vllm-project/vllm/commit/224442a86a) [#73434](https://github.com/vllm-project/vllm/pull/73434)
  [KV Transfer] Keep transfer polling with KV checksums (#73434)
  _Files: `tests/v1/kv_connector/unit/test_kv_checksum_cuda.py`, `tests/v1/worker/test_gpu_kv_connector.py`, `vllm/distributed/kv_transfer/kv_checksum/worker.py`, `vllm/v1/worker/gpu/async_utils.py` _+1 more__
- **2026-12-10** [`31ee9563f4`](https://github.com/vllm-project/vllm/commit/31ee9563f4) [#71685](https://github.com/vllm-project/vllm/pull/71685)
  [NIXL][PP] Allow Mamba/SSM hybrids under PP in pull mode (#71685)
  _Files: `docs/design/nixl_kv_push_connector.md`, `docs/features/nixl_connector_compatibility.md`, `tests/v1/kv_connector/nixl_integration/test_accuracy_core_sweep.py`, `tests/v1/kv_connector/unit/test_nixl_connector.py` _+3 more__
- **2026-12-10** [`c7de798964`](https://github.com/vllm-project/vllm/commit/c7de798964) [#64486](https://github.com/vllm-project/vllm/pull/64486)
  [Mooncake] Route KV transfers through a backend interface and support TENT (#64486)
  _Files: `docs/features/mooncake_connector_usage.md`, `tests/v1/kv_connector/unit/test_mooncake_connector.py`, `tests/v1/kv_connector/unit/test_mooncake_connector_hma.py`, `tests/v1/kv_connector/unit/test_mooncake_layerwise_connector.py` _+5 more__
- **2026-12-10** [`6486357269`](https://github.com/vllm-project/vllm/commit/6486357269) [#70504](https://github.com/vllm-project/vllm/pull/70504)
  [Bugfix][Distributed] Support generic PyTorch streams in PyNccl (#70504)
  _Files: `tests/distributed/test_eplb_execute.py`, `tests/distributed/test_pynccl.py`, `vllm/distributed/device_communicators/pynccl.py`_
- **2026-12-10** [`f86cb49c63`](https://github.com/vllm-project/vllm/commit/f86cb49c63) [#72296](https://github.com/vllm-project/vllm/pull/72296)
  [KV Transfer] Connector-agnostic KV checksums for P/D disaggregation (#72296)
  _Files: `benchmarks/kernels/benchmark_kv_checksum.py`, `docs/features/disagg_prefill.md`, `docs/features/nixl_connector_usage.md`, `tests/v1/core/prefix_cache/test_partial_prefix_cache_hits.py` _+35 more__
- **2026-12-10** [`302223bbe5`](https://github.com/vllm-project/vllm/commit/302223bbe5) [#72683](https://github.com/vllm-project/vllm/pull/72683)
  [Bugfix][EC] Drop the P2P keep-alive once engine shutdown is requested (#72683)
  _Files: `tests/v1/ec_connector/unit/cpu/scheduler/test_scheduler.py`, `tests/v1/ec_connector/unit/test_scheduler_nixl_consumer.py`, `tests/v1/ec_connector/unit/test_session.py`, `vllm/distributed/ec_transfer/ec_connector/base.py` _+4 more__
- **2026-12-10** [`72f3833ff4`](https://github.com/vllm-project/vllm/commit/72f3833ff4) [#72469](https://github.com/vllm-project/vllm/pull/72469)
  [Bugfix][KV Connector] Update LMCache MP connector imports (#72469)
  _Files: `vllm/distributed/kv_transfer/kv_connector/v1/lmcache_mp_connector.py`_
- **2026-12-09** [`f0fd50ae77`](https://github.com/vllm-project/vllm/commit/f0fd50ae77) [#71793](https://github.com/vllm-project/vllm/pull/71793)
  [Rust Frontend] Create KV connector and `vllm:kv_block_*` series at startup like Python (#71793)
  _Files: `rust/src/engine-core-client/src/metrics.rs`, `rust/src/engine-core-client/src/mock_engine.rs`, `rust/src/engine-core-client/src/protocol/handshake.rs`, `rust/src/engine-core-client/src/tests/client.rs` _+14 more__
- **2026-12-09** [`22a9260702`](https://github.com/vllm-project/vllm/commit/22a9260702) [#72741](https://github.com/vllm-project/vllm/pull/72741)
  [Bugfix][EC] Recompute filesystem entries exceeding CPU tier capacity (#72741)
  _Files: `tests/v1/ec_connector/unit/tiering/test_manager.py`, `vllm/distributed/ec_transfer/ec_connector/cpu/scheduler/__init__.py`, `vllm/distributed/ec_transfer/ec_connector/tiering/manager.py`, `vllm/distributed/ec_transfer/ec_connector/tiering/primary.py`_
- **2026-12-09** [`bf95372cc2`](https://github.com/vllm-project/vllm/commit/bf95372cc2) [#62853](https://github.com/vllm-project/vllm/pull/62853)
  [RL] Support partitioned trainer source groups for NCCL M2N (#62853)
  _Files: `docs/training/weight_updates/engines/m2n.md`, `examples/rl/rlhf_m2n.py`, `tests/distributed/test_utils.py`, `tests/distributed/test_weight_transfer_m2n.py` _+4 more__
- **2026-12-08** [`26b69837e5`](https://github.com/vllm-project/vllm/commit/26b69837e5) [#69271](https://github.com/vllm-project/vllm/pull/69271)
  [Bugfix][KV Connector] Finish HF3FS saves of preempted requests before reuse (#69271)
  _Files: `tests/v1/kv_connector/unit/test_hf3fs_preemption.py`, `vllm/distributed/kv_transfer/kv_connector/v1/hf3fs/hf3fs_connector.py`, `vllm/distributed/kv_transfer/kv_connector/v1/hf3fs/utils/common.py`_
- **2026-12-08** [`0d3ed249d5`](https://github.com/vllm-project/vllm/commit/0d3ed249d5) [#72696](https://github.com/vllm-project/vllm/pull/72696)
  [Bugfix][KV Connector] Disable sync loads for Mamba models in OffloadingConnector (#72696)
  _Files: `docs/features/kv_offloading_usage.md`, `tests/v1/kv_connector/unit/offloading_connector/test_config.py`, `tests/v1/kv_connector/unit/offloading_connector/test_scheduler.py`, `vllm/distributed/kv_transfer/kv_connector/v1/offloading/state.py`_
- **2026-12-08** [`def26c70c9`](https://github.com/vllm-project/vllm/commit/def26c70c9) [#72215](https://github.com/vllm-project/vllm/pull/72215)
  [Bugfix][KV Connector][Mooncake] Raise the ZMQ socket limit so many concurrent KV pulls don't fail with EMFILE (#72215)
  _Files: `tests/v1/kv_connector/unit/test_mooncake_connector.py`, `vllm/distributed/kv_transfer/kv_connector/v1/mooncake/mooncake_connector.py`_
- **2026-12-08** [`dc0702a045`](https://github.com/vllm-project/vllm/commit/dc0702a045) [#67329](https://github.com/vllm-project/vllm/pull/67329)
  [Bugfix][KV Connector] Fix handshake metadata key collision across PCP ranks (#67329)
  _Files: `tests/v1/kv_connector/unit/test_handshake_pp_aggregation.py`, `vllm/distributed/kv_transfer/kv_connector/v1/umbp/connector.py`, `vllm/v1/worker/gpu_worker.py`_
- **2026-12-08** [`712cd47af6`](https://github.com/vllm-project/vllm/commit/712cd47af6) [#68559](https://github.com/vllm-project/vllm/pull/68559)
  [KV Connector][UMBP] Support pipeline-parallel prefill producers (#68559)
  _Files: `docs/features/umbp_store_connector_usage.md`, `tests/v1/kv_connector/unit/test_umbp_core.py`, `vllm/distributed/kv_transfer/kv_connector/v1/umbp/connector.py`, `vllm/distributed/kv_transfer/kv_connector/v1/umbp/data.py` _+1 more__
- **2026-12-08** [`6315699291`](https://github.com/vllm-project/vllm/commit/6315699291) [#71880](https://github.com/vllm-project/vllm/pull/71880)
  [CI] Fix flaky encoder CUDA graph check in the Mooncake EC E2E test (#71880)
  _Files: `tests/v1/ec_connector/integration/run_epd_mooncake_ec_full_pipeline.sh`_
- **2026-12-08** [`3d9b063e66`](https://github.com/vllm-project/vllm/commit/3d9b063e66) [#70743](https://github.com/vllm-project/vllm/pull/70743)
  [Bugfix][Core] Count the external-hit state block in Mamba's allocation predictor (#70743)
  _Files: `tests/v1/core/test_prefix_caching.py`, `tests/v1/kv_connector/unit/test_decode_bench_connector.py`, `vllm/distributed/kv_transfer/kv_connector/v1/decode_bench_connector.py`, `vllm/v1/core/single_type_kv_cache_manager.py`_

## Serving / API  (33 commits)

- **2026-12-15** [`6711d47dcc`](https://github.com/vllm-project/vllm/commit/6711d47dcc) [#55980](https://github.com/vllm-project/vllm/pull/55980)
  [Rust Frontend][gRPC] Correct max_new_tokens default documentation (#55980)
  _Files: `rust/proto/inference.proto`_
- **2026-12-15** [`0e2881a998`](https://github.com/vllm-project/vllm/commit/0e2881a998) [#65301](https://github.com/vllm-project/vllm/pull/65301)
  [Bugfix][Rust Frontend] Fail incomplete and errored streams in vllm-bench (#65301)
  _Files: `rust/src/bench/README.md`, `rust/src/bench/src/backends/mod.rs`, `rust/src/bench/src/backends/openai_chat.rs`, `rust/src/bench/src/backends/openai_completions.rs` _+1 more__
- **2026-12-15** [`4560b0c9ea`](https://github.com/vllm-project/vllm/commit/4560b0c9ea) [#67538](https://github.com/vllm-project/vllm/pull/67538)
  [Benchmark] vllm-bench: accept SSE data lines without a space after the colon (#67538)
  _Files: `rust/src/bench/src/backends/openai_chat.rs`, `rust/src/bench/src/backends/openai_completions.rs`, `rust/src/bench/src/backends/openai_responses.rs`, `rust/src/bench/src/backends/streaming.rs` _+1 more__
- **2026-12-15** [`0a35d3d8c4`](https://github.com/vllm-project/vllm/commit/0a35d3d8c4) [#74338](https://github.com/vllm-project/vllm/pull/74338)
  [Bugfix][Frontend] Accept `agent_message` input items in the Responses API (#74338)
  _Files: `tests/entrypoints/e2e/openai/responses/test_basic.py`, `tests/entrypoints/unit_tests/openai/responses/test_protocol.py`, `vllm/entrypoints/openai/responses/protocol.py`_
- **2026-12-14** [`ccb6264321`](https://github.com/vllm-project/vllm/commit/ccb6264321) [#66157](https://github.com/vllm-project/vllm/pull/66157)
  [Frontend] Serve PelaAI/KnowLine-35B-A3B-Gen1.5 on /v1/systemone (#66157)
  _Files: `docs/models/structured_decisions_models.md`, `tests/entrypoints/e2e/generate/structured_decisions/test_knowline_e2e.py`, `tests/entrypoints/unit_tests/generate/structured_decisions/test_strategies.py`, `tests/entrypoints/unit_tests/launchers/api_server/test_api_server_process_manager.py` _+7 more__
- **2026-12-14** [`ed26676ef0`](https://github.com/vllm-project/vllm/commit/ed26676ef0) [#73844](https://github.com/vllm-project/vllm/pull/73844)
  [Bugfix][CI][Rust Frontend] Fix flaky remote_llm_http_routes_match_local (#73844)
  _Files: `rust/src/server/src/grpc/tests/remote_llm.rs`_
- **2026-12-12** [`156d117039`](https://github.com/vllm-project/vllm/commit/156d117039) [#73394](https://github.com/vllm-project/vllm/pull/73394)
  [Bugfix][Frontend] Keep the DP rank on Whisper temperature fallback requests (#73394)
  _Files: `tests/entrypoints/unit_tests/speech_to_text/test_speech_to_text_cancellation.py`, `vllm/entrypoints/speech_to_text/base/serving.py`_
- **2026-12-12** [`926d5b192c`](https://github.com/vllm-project/vllm/commit/926d5b192c) [#71180](https://github.com/vllm-project/vllm/pull/71180)
  [Bugfix][Frontend] Don't start structured outputs at the first token when include_reasoning=false (#71180)
  _Files: `tests/entrypoints/e2e/openai/chat_completion/test_include_reasoning.py`, `tests/entrypoints/e2e/scale_out/token_in_token_out/test_serving_tokens.py`, `vllm/entrypoints/openai/chat_completion/protocol.py`_
- **2026-12-12** [`f8e1e47a1d`](https://github.com/vllm-project/vllm/commit/f8e1e47a1d) [#47362](https://github.com/vllm-project/vllm/pull/47362)
  [Rust Frontend] Add TLS certificate hot-reload (`--enable-ssl-refresh`) (#47362)
  _Files: `rust/Cargo.lock`, `rust/Cargo.toml`, `rust/src/cmd/src/cli/ssl.rs`, `rust/src/cmd/src/cli/tests.rs` _+10 more__
- **2026-12-12** [`68ab797148`](https://github.com/vllm-project/vllm/commit/68ab797148) [#73441](https://github.com/vllm-project/vllm/pull/73441)
  [Feature][Frontend] Support grammar-based and namespaced custom tools in Python Responses API (#73441)
  _Files: `docs/features/tool_calling.md`, `tests/entrypoints/e2e/openai/responses/test_function_call.py`, `tests/entrypoints/unit_tests/openai/responses/test_protocol.py`, `tests/entrypoints/unit_tests/openai/responses/test_responses_utils.py` _+6 more__
- **2026-12-11** [`e0206c5e0c`](https://github.com/vllm-project/vllm/commit/e0206c5e0c) [#71350](https://github.com/vllm-project/vllm/pull/71350)
  [Frontend] Route structured-decisions (systemone) API through SageMaker /invocations (#71350)
  _Files: `tests/entrypoints/e2e/serve/sagemaker/test_sagemaker_invocation_validation.py`, `vllm/entrypoints/generate/structured_decisions/factories.py`, `vllm/entrypoints/serve/sagemaker/api_router.py`_
- **2026-12-11** [`566b244ac5`](https://github.com/vllm-project/vllm/commit/566b244ac5) [#72488](https://github.com/vllm-project/vllm/pull/72488)
  [Rust Frontend] Test Chat, Responses, Messages and cancellation over GrpcLlm (#72488)
  _Files: `rust/src/server/src/grpc/tests/remote_llm.rs`, `rust/src/server/src/routes.rs`, `rust/src/server/src/routes/tests.rs`_
- **2026-12-11** [`99f51c6364`](https://github.com/vllm-project/vllm/commit/99f51c6364) [#67043](https://github.com/vllm-project/vllm/pull/67043)
  [Benchmark] Share stream conformance cases between the Python and Rust bench clients (#67043)
  _Files: `.buildkite/test_areas/rust_frontend_cargo.yaml`, `rust/src/bench/README.md`, `rust/src/bench/src/backends/mod.rs`, `rust/src/bench/src/backends/openai_chat.rs` _+4 more__
- **2026-12-11** [`28c64c3363`](https://github.com/vllm-project/vllm/commit/28c64c3363) [#73591](https://github.com/vllm-project/vllm/pull/73591)
  [Rust Frontend] Report no output for echo-only completions like Python (#73591)
  _Files: `rust/src/server/src/routes/openai/completions.rs`_
- **2026-12-11** [`5e3e86e77e`](https://github.com/vllm-project/vllm/commit/5e3e86e77e) [#73590](https://github.com/vllm-project/vllm/pull/73590)
  [Rust Frontend] Log `/v1/responses` stream output as its frames are sent (#73590)
  _Files: `rust/src/server/src/routes/openai/responses.rs`, `rust/src/server/src/routes/openai/responses/streaming.rs`, `rust/src/server/src/routes/tests.rs`_
- **2026-12-11** [`e297852e0a`](https://github.com/vllm-project/vllm/commit/e297852e0a) [#72473](https://github.com/vllm-project/vllm/pull/72473)
  [Rust Frontend] Accept function role chat messages like Python (#72473)
  _Files: `rust/src/server/src/routes/openai/chat_completions/convert.rs`, `rust/src/server/src/routes/openai/utils/types.rs`, `rust/src/server/src/routes/tests.rs`_
- **2026-12-11** [`3d9929473f`](https://github.com/vllm-project/vllm/commit/3d9929473f) [#73112](https://github.com/vllm-project/vllm/pull/73112)
  [Perf][Frontend] Serialize /pooling float responses from ndarrays (#73112)
  _Files: `vllm/entrypoints/pooling/pooling/serving.py`, `vllm/entrypoints/pooling/utils.py`_
- **2026-12-11** [`d7530769bb`](https://github.com/vllm-project/vllm/commit/d7530769bb) [#73017](https://github.com/vllm-project/vllm/pull/73017)
  [CI] Run the API server tests on both frontends from `tests/entrypoints/e2e` (#73017)
- **2026-12-11** [`a553ed1152`](https://github.com/vllm-project/vllm/commit/a553ed1152) [#73015](https://github.com/vllm-project/vllm/pull/73015)
  [Bugfix][Frontend] Align echoed completion logprobs with the returned text when return_token_ids is set (#73015)
  _Files: `docs/serving/online_serving/openai_compatible_server.md`, `tests/entrypoints/openai/completion/test_completion.py`, `tests/entrypoints/openai/completion/test_completion_text_offset.py`, `tests/entrypoints/openai/test_return_token_ids.py` _+1 more__
- **2026-12-10** [`799a97cd4c`](https://github.com/vllm-project/vllm/commit/799a97cd4c) [#73310](https://github.com/vllm-project/vllm/pull/73310)
  [Rust Frontend] Log each streamed delta under its request on a client disconnect (#73310)
  _Files: `rust/Cargo.lock`, `rust/Cargo.toml`, `rust/src/chat/src/event.rs`, `rust/src/chat/src/output/default/unified.rs` _+14 more__
- **2026-12-10** [`9288f90b53`](https://github.com/vllm-project/vllm/commit/9288f90b53) [#72965](https://github.com/vllm-project/vllm/pull/72965)
  [Bugfix][Frontend] Stop reporting the internal sample of echo-only completions (#72965)
  _Files: `tests/entrypoints/openai/completion/test_completion_text_offset.py`, `vllm/entrypoints/openai/completion/serving.py`_
- **2026-12-09** [`77d55621fa`](https://github.com/vllm-project/vllm/commit/77d55621fa) [#62158](https://github.com/vllm-project/vllm/pull/62158)
  [Bugfix][Frontend] Fix missing input logging for systemone (#62158)
  _Files: `tests/entrypoints/generate/structured_decisions/test_strategies.py`, `vllm/entrypoints/generate/structured_decisions/serving.py`_
- **2026-12-09** [`a38bf9f32f`](https://github.com/vllm-project/vllm/commit/a38bf9f32f) [#72707](https://github.com/vllm-project/vllm/pull/72707)
  [Bugfix][Rust Frontend] Mark a Responses output item cut by a stream failure incomplete (#72707)
  _Files: `rust/src/server/src/routes/openai/responses/streaming.rs`_
- **2026-12-09** [`623d9a4c06`](https://github.com/vllm-project/vllm/commit/623d9a4c06) [#72708](https://github.com/vllm-project/vllm/pull/72708)
  [Rust Frontend] Reject response_format together with structured_outputs (#72708)
  _Files: `rust/src/server/src/routes/openai/utils/structured_outputs.rs`, `rust/src/server/src/routes/tests.rs`_
- **2026-12-09** [`250d3d485c`](https://github.com/vllm-project/vllm/commit/250d3d485c) [#72777](https://github.com/vllm-project/vllm/pull/72777)
  [Bugfix][Rust Frontend] Reject use_beam_search on /v1/*/render (#72777)
  _Files: `rust/src/server/src/routes/openai/chat_completions.rs`, `rust/src/server/src/routes/openai/completions.rs`, `rust/src/server/src/routes/tests.rs`_
- **2026-12-09** [`867c774e6d`](https://github.com/vllm-project/vllm/commit/867c774e6d) [#72862](https://github.com/vllm-project/vllm/pull/72862)
  [Bugfix][Rust Frontend] Serialize logprobs as their float64 widening, like Python (#72862)
  _Files: `rust/src/server/src/routes/inference/generate/types.rs`, `rust/src/server/src/routes/openai/completions.rs`, `rust/src/server/src/routes/openai/utils/logprobs.rs`, `rust/src/server/src/routes/openai/utils/types.rs` _+1 more__
- **2026-12-08** [`ee5ed66ae6`](https://github.com/vllm-project/vllm/commit/ee5ed66ae6) [#71624](https://github.com/vllm-project/vllm/pull/71624)
  [Rust Frontend] Forward structured outputs and stream_interval in GrpcLlm (#71624)
  _Files: `rust/src/remote-llm/src/convert.rs`, `rust/src/remote-llm/src/lib.rs`, `rust/src/server/src/grpc/tests/remote_llm.rs`_
- **2026-12-08** [`3d9a9d2735`](https://github.com/vllm-project/vllm/commit/3d9a9d2735) [#71886](https://github.com/vllm-project/vllm/pull/71886)
  [Bugfix] Fix NUMA bindings for external-LB child servers (#71886)
  _Files: `tests/entrypoints/launchers/test_dp_supervisor.py`, `vllm/entrypoints/launchers/dp_supervisor.py`_
- **2026-12-08** [`d81a40fe74`](https://github.com/vllm-project/vllm/commit/d81a40fe74) [#72236](https://github.com/vllm-project/vllm/pull/72236)
  [Rust Frontend] Serve /v1/responses/render (#72236)
  _Files: `rust/README.md`, `rust/src/server/src/routes.rs`, `rust/src/server/src/routes/openai/responses.rs`, `rust/src/server/src/routes/render.rs` _+3 more__
- **2026-12-08** [`3f4d556f21`](https://github.com/vllm-project/vllm/commit/3f4d556f21) [#72228](https://github.com/vllm-project/vllm/pull/72228)
  [Bugfix][Rust Frontend] Replay the assistant refusal field in chat history (#72228)
  _Files: `rust/src/server/src/routes/openai/chat_completions/convert.rs`, `rust/src/server/src/routes/openai/utils/types.rs`, `rust/src/server/src/routes/tests.rs`_
- **2026-12-08** [`25ab0b46dd`](https://github.com/vllm-project/vllm/commit/25ab0b46dd) [#72379](https://github.com/vllm-project/vllm/pull/72379)
  [Rust Frontend] Support output logging for /v1/responses (#72379)
  _Files: `rust/src/server/src/routes/openai/responses.rs`, `rust/src/server/src/routes/openai/responses/streaming.rs`, `rust/src/server/src/routes/tests/responses.rs`_
- **2026-12-08** [`d40e7e8722`](https://github.com/vllm-project/vllm/commit/d40e7e8722) [#71828](https://github.com/vllm-project/vllm/pull/71828)
  [Rust Frontend] Strip Claude Code billing header from system messages (#71828)
  _Files: `rust/src/server/src/routes/anthropic/convert.rs`, `rust/src/server/src/routes/openai/chat_completions/convert.rs`, `rust/src/server/src/routes/openai/responses/convert.rs`, `rust/src/server/src/routes/tests.rs` _+1 more__
- **2026-12-08** [`4aa07cdaec`](https://github.com/vllm-project/vllm/commit/4aa07cdaec) [#64862](https://github.com/vllm-project/vllm/pull/64862)
  [Rust Frontend] Support beam search (use_beam_search, length_penalty) (#64862)
  _Files: `.buildkite/test_areas/rust_frontend.yaml`, `rust/Cargo.lock`, `rust/src/chat/src/beam_search.rs`, `rust/src/chat/src/error.rs` _+18 more__

## Scheduler / Engine  (29 commits)

- **2026-12-15** [`d41056c730`](https://github.com/vllm-project/vllm/commit/d41056c730) [#74399](https://github.com/vllm-project/vllm/pull/74399)
  [Rust Frontend] Export HF3FSKVConnector metrics (#74399)
  _Files: `rust/src/engine-core-client/src/protocol/stats.rs`, `rust/src/engine-core-client/src/tests/client.rs`, `rust/src/engine-core-client/src/tests/python_compat.py`, `rust/src/metrics/src/scheduler/kv_connector/hf3fs.rs` _+2 more__
- **2026-12-15** [`2d1ba6fb20`](https://github.com/vllm-project/vllm/commit/2d1ba6fb20) [#65131](https://github.com/vllm-project/vllm/pull/65131)
  [Bugfix][Scheduler] Drain in-flight stale output on sync KV load-failure recovery (#65131) (#65159)
  _Files: `.buildkite/test_areas/misc.yaml`, `tests/v1/core/test_scheduler.py`, `tests/v1/kv_connector/unit/test_invalid_blocks_correctness.py`, `tests/v1/kv_connector/unit/test_kv_load_failure_recovery.py` _+3 more__
- **2026-12-14** [`281ab61ab7`](https://github.com/vllm-project/vllm/commit/281ab61ab7) [#73778](https://github.com/vllm-project/vllm/pull/73778)
  [Bugfix][Rust Frontend] Answer in-flight `/health_generate` requests before exiting on engine death (#73778)
  _Files: `rust/src/server/src/lib.rs`, `rust/src/server/src/serve_tests.rs`, `tests/entrypoints/e2e/serve/instrumentator/readiness/conftest.py`_
- **2026-12-14** [`2aed44e6b3`](https://github.com/vllm-project/vllm/commit/2aed44e6b3) [#73272](https://github.com/vllm-project/vllm/pull/73272)
  [Fast Start][1/N] Support direct engine-to-engine model share (#73272)
  _Files: `.buildkite/test_areas/distributed.yaml`, `docs/features/preload.md`, `tests/config/test_model_share_config.py`, `tests/model_executor/model_loader/test_weight_cache.py` _+15 more__
- **2026-12-12** [`b0632a4c08`](https://github.com/vllm-project/vllm/commit/b0632a4c08) [#66944](https://github.com/vllm-project/vllm/pull/66944)
  [Bugfix][RL] Stop sparse weight patches from storing NaN markers (#66944)
  _Files: `docs/training/weight_updates/engines/nccl.md`, `tests/model_executor/model_loader/test_checkpoint_weight_patch.py`, `vllm/model_executor/layers/mamba/mamba_mixer2.py`, `vllm/model_executor/model_loader/checkpoint_weight_patch.py` _+2 more__
- **2026-12-12** [`1b13e120ae`](https://github.com/vllm-project/vllm/commit/1b13e120ae) [#71073](https://github.com/vllm-project/vllm/pull/71073)
  [Bugfix][Core] Preserve deferred sampling before DP dummy forwards (#71073)
  _Files: `.buildkite/test_areas/distributed.yaml`, `tests/v1/distributed/test_pp_dp_v2.py`, `vllm/v1/engine/core.py`_
- **2026-12-12** [`f5f31fa185`](https://github.com/vllm-project/vllm/commit/f5f31fa185) [#73389](https://github.com/vllm-project/vllm/pull/73389)
  [Doc] Document peer-to-peer weight loading and RL rollout fault tolerance (#73389)
  _Files: `docs/features/initialized_snapshots.md`, `docs/features/peer_weight_loading.md`, `docs/training/README.md`, `docs/training/fault_tolerance.md` _+3 more__
- **2026-12-12** [`8498899ac1`](https://github.com/vllm-project/vllm/commit/8498899ac1) [#73751](https://github.com/vllm-project/vllm/pull/73751)
  [Bugfix][Parser] Scan JSON-wrapped tool arguments incrementally (#73751)
  _Files: `tests/parser/engine/test_ergo.py`, `tests/parser/engine/test_inkling.py`, `vllm/parser/engine/parser_engine.py`, `vllm/parser/engine/parser_engine_config.py` _+3 more__
- **2026-12-11** [`a86a7c0716`](https://github.com/vllm-project/vllm/commit/a86a7c0716) [#72841](https://github.com/vllm-project/vllm/pull/72841)
  [Bugfix][Parser] Stream Ergo tool-call arguments as generated (#72841)
  _Files: `tests/parser/engine/test_ergo.py`, `vllm/parser/engine/parser_engine.py`, `vllm/parser/ergo.py`, `vllm/parser/inkling.py` _+1 more__
- **2026-12-11** [`4f4a5148e5`](https://github.com/vllm-project/vllm/commit/4f4a5148e5) [#73589](https://github.com/vllm-project/vllm/pull/73589)
  [Rust Frontend] Export `vllm:kv_offload_dropped_chunks` (#73589)
  _Files: `rust/src/metrics/src/scheduler/kv_connector/offloading.rs`_
- **2026-12-11** [`2f83805275`](https://github.com/vllm-project/vllm/commit/2f83805275) [#73461](https://github.com/vllm-project/vllm/pull/73461)
  [Bugfix][CI] Stub vllm_config in test_process_input_sockets_waits_for_dp_coordinator_ready (#73461)
  _Files: `tests/v1/engine/test_startup_watch_processes.py`_
- **2026-12-10** [`3ec1978cc1`](https://github.com/vllm-project/vllm/commit/3ec1978cc1) [#73399](https://github.com/vllm-project/vllm/pull/73399)
  [Bugfix][CI] Wait for KV checksum copies in test_kv_checksum_scheduler (#73399)
  _Files: `tests/v1/kv_connector/unit/test_kv_checksum_scheduler.py`_
- **2026-12-10** [`088fc3a332`](https://github.com/vllm-project/vllm/commit/088fc3a332) [#72685](https://github.com/vllm-project/vllm/pull/72685)
  [Bugfix][Core] Read prompt embeddings from pinned host memory via UVA (#72685)
  _Files: `docs/features/prompt_embeds.md`, `tests/v1/core/test_output.py`, `tests/v1/core/test_scheduler.py`, `tests/v1/kv_connector/unit/test_kv_load_failure_recovery.py` _+7 more__
- **2026-12-10** [`e4d17f4cf3`](https://github.com/vllm-project/vllm/commit/e4d17f4cf3) [#73157](https://github.com/vllm-project/vllm/pull/73157)
  [Bugfix] Fail in-flight requests from AsyncLLM.shutdown() instead of the cancelled output handler (#73157)
  _Files: `tests/entrypoints/launchers/test_shutdown.py`, `tests/v1/engine/test_async_llm_shutdown_race.py`, `vllm/v1/engine/async_llm.py`_
- **2026-12-10** [`093d08a563`](https://github.com/vllm-project/vllm/commit/093d08a563) [#73196](https://github.com/vllm-project/vllm/pull/73196)
  [Bugfix][Core] Wait for DP coordinator READY before registering on input sockets (#73196)
  _Files: `tests/v1/engine/test_startup_watch_processes.py`, `vllm/v1/engine/core.py`_
- **2026-12-10** [`910d7541d8`](https://github.com/vllm-project/vllm/commit/910d7541d8) [#61733](https://github.com/vllm-project/vllm/pull/61733)
  [Bugfix] Reject prompts that cannot be scheduled without chunked prefill (#61733)
  _Files: `docs/configuration/optimization.md`, `tests/v1/core/test_scheduler.py`, `tests/v1/core/utils.py`, `tests/v1/engine/test_unchunked_prompt_limit.py` _+4 more__
- **2026-12-10** [`d6d5b9487f`](https://github.com/vllm-project/vllm/commit/d6d5b9487f) [#69091](https://github.com/vllm-project/vllm/pull/69091)
  [Recipes Tool][XPU] Enable Intel Arc Pro B70 with extensible hardware detection backends and sweep tuning (#69091)
  _Files: `docs/benchmarking/README.md`, `docs/configuration/serve_args.md`, `docs/deployment/docker.md`, `docs/getting_started/installation/cpu.x86.inc.md` _+36 more__
- **2026-12-09** [`c16f2af366`](https://github.com/vllm-project/vllm/commit/c16f2af366) [#66567](https://github.com/vllm-project/vllm/pull/66567)
  [Core] Share snapshot resource operations across sessions and checkpoints (#66567)
  _Files: `.buildkite/test_areas/entrypoints.yaml`, `docs/features/initialized_snapshots.md`, `tests/entrypoints/launchers/test_launch_cli.py`, `tests/v1/engine/test_engine_core.py` _+10 more__
- **2026-12-09** [`0948c8ddc1`](https://github.com/vllm-project/vllm/commit/0948c8ddc1) [#58625](https://github.com/vllm-project/vllm/pull/58625)
  [Core] Add --release-weight-page-cache to drop checkpoint pages after load (#58625)
  _Files: `tests/model_executor/model_loader/test_release_weight_page_cache.py`, `tests/v1/worker/test_gpu_worker.py`, `vllm/config/load.py`, `vllm/engine/arg_utils.py` _+3 more__
- **2026-12-09** [`dc7e38717f`](https://github.com/vllm-project/vllm/commit/dc7e38717f) [#70847](https://github.com/vllm-project/vllm/pull/70847)
  [Bugfix][Frontend] Preserve DP rank in generative scoring and decisions (#70847)
  _Files: `tests/entrypoints/generate/generative_scoring/test_generative_scoring.py`, `tests/entrypoints/generate/generative_scoring/test_generative_scoring_e2e.py`, `tests/entrypoints/generate/structured_decisions/test_slot_strategy.py`, `tests/entrypoints/generate/structured_decisions/test_strategies.py` _+7 more__
- **2026-12-09** [`d27e3d87f9`](https://github.com/vllm-project/vllm/commit/d27e3d87f9) [#73092](https://github.com/vllm-project/vllm/pull/73092)
  [Bugfix] Fail in-flight requests when shutdown cancels the AsyncLLM output handler (#73092)
  _Files: `tests/entrypoints/launchers/test_shutdown.py`, `vllm/v1/engine/async_llm.py`_
- **2026-12-09** [`5906334d0c`](https://github.com/vllm-project/vllm/commit/5906334d0c) [#73040](https://github.com/vllm-project/vllm/pull/73040)
  [Rust Frontend] Return aux object listings on /inference/v1/generate (#73040)
  _Files: `docs/training/rollout_artifacts/aux_outputs.md`, `rust/src/chat/src/output/default/mod.rs`, `rust/src/chat/src/output/default/unified.rs`, `rust/src/chat/src/renderer/ergo/tests.rs` _+23 more__
- **2026-12-09** [`61fa7debf5`](https://github.com/vllm-project/vllm/commit/61fa7debf5) [#72059](https://github.com/vllm-project/vllm/pull/72059)
  [Rust Frontend] Cut sample logprobs rows to each request's width in the engine-core client (#72059)
  _Files: `rust/src/engine-core-client/src/client.rs`, `rust/src/engine-core-client/src/client/imp.rs`, `rust/src/engine-core-client/src/client/stream.rs`, `rust/src/engine-core-client/src/protocol/sampling.rs` _+1 more__
- **2026-12-09** [`9dd9f1db84`](https://github.com/vllm-project/vllm/commit/9dd9f1db84) [#72530](https://github.com/vllm-project/vllm/pull/72530)
  [Rust Frontend][Bugfix] Install shutdown signal handlers before spawn and kill the engine's process group on exit (#72530)
  _Files: `rust/Cargo.lock`, `rust/src/cmd/Cargo.toml`, `rust/src/cmd/src/main.rs`, `rust/src/managed-engine/src/process.rs`_
- **2026-12-09** [`1785f8e0df`](https://github.com/vllm-project/vllm/commit/1785f8e0df) [#71259](https://github.com/vllm-project/vllm/pull/71259)
  [Rust Frontend][gRPC] Add prefix cache reset and profiling Control RPCs (#71259)
  _Files: `docs/contributing/profiling.md`, `docs/usage/security.md`, `rust/proto/control.proto`, `rust/src/engine-core-client/src/client.rs` _+5 more__
- **2026-12-09** [`6ebed46efd`](https://github.com/vllm-project/vllm/commit/6ebed46efd) [#72932](https://github.com/vllm-project/vllm/pull/72932)
  [Rust Frontend][gRPC] Report the hash lookahead in ServerInfo (#72932)
  _Files: `rust/proto/control.proto`, `rust/src/engine-core-client/src/client.rs`, `rust/src/server/src/grpc/control.rs`, `rust/src/server/src/grpc/tests.rs`_
- **2026-12-08** [`31e1946605`](https://github.com/vllm-project/vllm/commit/31e1946605) [#65200](https://github.com/vllm-project/vllm/pull/65200)
  [FT] Pause healthy engines for recovery (#65200)
  _Files: `docs/serving/expert_parallel_deployment.md`, `tests/v1/engine/test_engine_core.py`, `tests/v1/fault_tolerance/test_fault_tolerance_e2e.py`, `vllm/v1/engine/__init__.py` _+5 more__
- **2026-12-08** [`18c1a4a8bc`](https://github.com/vllm-project/vllm/commit/18c1a4a8bc) [#71714](https://github.com/vllm-project/vllm/pull/71714)
  [Bugfix][Rust Frontend] Default omitted repetition_detection fields (#71714)
  _Files: `rust/src/engine-core-client/src/protocol/sampling.rs`, `rust/src/server/src/routes/tests.rs`_
- **2026-12-08** [`92d2755296`](https://github.com/vllm-project/vllm/commit/92d2755296) [#72562](https://github.com/vllm-project/vllm/pull/72562)
  [Docs] Note that inproc trainers can pass an iterator to update_weights directly (#72562)
  _Files: `docs/training/weight_updates/engines/inproc.md`_

## CI / Build  (29 commits)

- **2026-12-15** [`7c10051c1c`](https://github.com/vllm-project/vllm/commit/7c10051c1c) [#74103](https://github.com/vllm-project/vllm/pull/74103)
  [XPU][CI] Use platform sleep-mode allocator in runtime-state test (#74103)
  _Files: `tests/basic_correctness/memory/sleep_mode/test_sleep_mode.py`, `vllm/device_allocator/__init__.py`_
- **2026-12-15** [`d07ace7e27`](https://github.com/vllm-project/vllm/commit/d07ace7e27) [#74270](https://github.com/vllm-project/vllm/pull/74270)
  [CI] Restore B200 GPU sampling and report HAMi memory per job (#74270)
  _Files: `.buildkite/scripts/ci-otel/README.md`, `.buildkite/scripts/ci-otel/ci_gpu.py`, `.buildkite/scripts/ci-otel/ci_otel.sh`, `.buildkite/scripts/ci-otel/tests/test_ci_otel.py`_
- **2026-12-14** [`8d441869e8`](https://github.com/vllm-project/vllm/commit/8d441869e8) [#73672](https://github.com/vllm-project/vllm/pull/73672)
  [Docker][Bugfix] Bump NCCL_VERSION to 2.32.3 for multi-segment VMM IPC fix (NCCL #2362) (#73672)
  _Files: `docker/Dockerfile`, `docker/versions.json`, `docs/usage/troubleshooting.md`_
- **2026-12-14** [`fde3f86681`](https://github.com/vllm-project/vllm/commit/fde3f86681) [#73054](https://github.com/vllm-project/vllm/pull/73054)
  [XPU][CI] Increase hybrid model timeout and remove redundant installs (#73054)
  _Files: `.buildkite/intel_jobs/misc_intel.yaml`, `.buildkite/intel_jobs/models_language_intel.yaml`, `.buildkite/scripts/hardware_ci/run-intel-ci-test.sh`_
- **2026-12-14** [`5de44da720`](https://github.com/vllm-project/vllm/commit/5de44da720) [#74108](https://github.com/vllm-project/vllm/pull/74108)
  [CI] Release libgomp workers before forking test processes (#74108)
  _Files: `tests/utils.py`, `tests/utils_/test_system_utils.py`_
- **2026-12-14** [`edc3932443`](https://github.com/vllm-project/vllm/commit/edc3932443) [#70719](https://github.com/vllm-project/vllm/pull/70719)
  [RL][Perf] Speed up compute_tensor_digests with threaded pinned chunked copies (#70719)
  _Files: `.buildkite/test_areas/model_executor.yaml`, `tests/model_executor/model_loader/test_weight_checksum.py`, `vllm/model_executor/model_loader/weight_checksum.py`_
- **2026-12-13** [`5a571ad7f7`](https://github.com/vllm-project/vllm/commit/5a571ad7f7) [#73381](https://github.com/vllm-project/vllm/pull/73381)
  [CI][CPU] Avoid deferred PP sampled-token broadcast deadlocks (#73381)
  _Files: `vllm/v1/worker/gpu/pp_utils.py`_
- **2026-12-12** [`df4f985074`](https://github.com/vllm-project/vllm/commit/df4f985074) [#61283](https://github.com/vllm-project/vllm/pull/61283)
  [Build] Tag wheels cp311-abi3 and look up release wheel URLs in install docs (#61283)
  _Files: `.buildkite/scripts/build-macos-wheel.sh`, `docker/Dockerfile`, `docker/Dockerfile.cpu`, `docker/Dockerfile.xpu` _+4 more__
- **2026-12-10** [`a6d9a283e4`](https://github.com/vllm-project/vllm/commit/a6d9a283e4) [#72963](https://github.com/vllm-project/vllm/pull/72963)
  [XPU][CI] Add retry for docker pull (#72963)
  _Files: `.buildkite/scripts/hardware_ci/run-intel-test.sh`_
- **2026-12-10** [`e46d2912c1`](https://github.com/vllm-project/vllm/commit/e46d2912c1) [#73234](https://github.com/vllm-project/vllm/pull/73234)
  [CI] Fix decode inputs in DCP routed-expert comparisons (#73234)
  _Files: `tests/distributed/test_context_parallel.py`_
- **2026-12-10** [`61e0533230`](https://github.com/vllm-project/vllm/commit/61e0533230) [#69938](https://github.com/vllm-project/vllm/pull/69938)
  [CPU] Honour a per-group weight in rms_norm (#69938)
  _Files: `.buildkite/hardware_tests/cpu.yaml`, `csrc/cpu/layernorm.cpp`, `tests/kernels/core/test_batched_weight_rms_norm.py`_
- **2026-12-10** [`2a25c627d7`](https://github.com/vllm-project/vllm/commit/2a25c627d7) [#71444](https://github.com/vllm-project/vllm/pull/71444)
  [Build] Make SM107-only builds work on Rubin (#71444)
  _Files: `.buildkite/release-pipeline.yaml`, `CMakeLists.txt`, `csrc/cutlass_extensions/sm107_compat.h`, `docker/Dockerfile` _+3 more__
- **2026-12-10** [`bb0f90db10`](https://github.com/vllm-project/vllm/commit/bb0f90db10) [#73043](https://github.com/vllm-project/vllm/pull/73043)
  [XPU][CI] Initialize checkpoint weights in the LiLiCorr loading test (#73043)
  _Files: `tests/v1/spec_decode/test_lilicorr.py`_
- **2026-12-10** [`68e4ce2719`](https://github.com/vllm-project/vllm/commit/68e4ce2719) [#73193](https://github.com/vllm-project/vllm/pull/73193)
  [CI] Run DGX Spark smoke and GSM8K steps from repository root (#73193)
  _Files: `.buildkite/test_areas/cuda.yaml`, `.buildkite/test_areas/lm_eval.yaml`_
- **2026-12-10** [`4edfe1eb21`](https://github.com/vllm-project/vllm/commit/4edfe1eb21) [#72620](https://github.com/vllm-project/vllm/pull/72620)
  [XPU][CI] Enable NixlConnector integration test scripts on XPU (#72620)
  _Files: `.buildkite/intel_jobs/misc_intel.yaml`, `tests/v1/kv_connector/nixl_integration/config_sweep_spec_decode_test.sh`, `tests/v1/kv_connector/nixl_integration/run_accuracy_test.sh`, `tests/v1/kv_connector/nixl_integration/run_edge_case_test.sh` _+3 more__
- **2026-12-10** [`746f1a2563`](https://github.com/vllm-project/vllm/commit/746f1a2563) [#73023](https://github.com/vllm-project/vllm/pull/73023)
  [XPU][CI] Run Intel Examples step on k8s B70 runners (#73023)
  _Files: `.buildkite/intel_jobs/misc_intel.yaml`_
- **2026-12-09** [`ff3b5efcd5`](https://github.com/vllm-project/vllm/commit/ff3b5efcd5) [#73086](https://github.com/vllm-project/vllm/pull/73086)
  [CI] Hold reserved test ports on the wildcard address (#73086)
  _Files: `tests/conftest.py`_
- **2026-12-09** [`4278984ee9`](https://github.com/vllm-project/vllm/commit/4278984ee9) [#73099](https://github.com/vllm-project/vllm/pull/73099)
  [CI] Auto-apply nemotron-shortcut label to PRs touching the model (#73099)
  _Files: `.github/mergify.yml`_
- **2026-12-09** [`836242cfe4`](https://github.com/vllm-project/vllm/commit/836242cfe4) [#66095](https://github.com/vllm-project/vllm/pull/66095)
  [Build] Rewrite CUDA arch selection per target and preserve plain arch coverage (#66095)
  _Files: `CMakeLists.txt`, `cmake/cuda_archs.cmake`, `cmake/utils.cmake`, `docs/getting_started/installation/gpu.cuda.inc.md` _+1 more__
- **2026-12-09** [`5c0925c5bb`](https://github.com/vllm-project/vllm/commit/5c0925c5bb) [#71229](https://github.com/vllm-project/vllm/pull/71229)
  [XPU][CI] Enable more misc jobs on Intel CI (tracing, lm_eval, determinism, examples) (#71229)
  _Files: `.buildkite/intel_jobs/misc_intel.yaml`, `tests/v1/determinism/test_batch_invariance.py`, `tests/v1/determinism/test_online_batch_invariance.py`, `tests/v1/determinism/test_rms_norm_batch_invariant.py`_
- **2026-12-08** [`886755e952`](https://github.com/vllm-project/vllm/commit/886755e952) [#72916](https://github.com/vllm-project/vllm/pull/72916)
  [Build] Search the CUDA PyTorch index before PyPI in Docker installs (#72916)
  _Files: `docker/Dockerfile`_
- **2026-12-08** [`42a82be1d7`](https://github.com/vllm-project/vllm/commit/42a82be1d7) [#72565](https://github.com/vllm-project/vllm/pull/72565)
  [Bugfix][Batch Invariance] Keep the sampler's FP32 logits copy contiguous (#72565)
  _Files: `.buildkite/test_areas/misc.yaml`, `tests/v1/determinism/test_batch_invariance.py`, `vllm/v1/worker/gpu/sample/sampler.py`_
- **2026-12-08** [`75b6ad67b2`](https://github.com/vllm-project/vllm/commit/75b6ad67b2) [#72504](https://github.com/vllm-project/vllm/pull/72504)
  [CI] Amend Automatic CPU labels (#72504)
  _Files: `.github/mergify.yml`_
- **2026-12-08** [`a3790f520d`](https://github.com/vllm-project/vllm/commit/a3790f520d) [#72794](https://github.com/vllm-project/vllm/pull/72794)
  [CI] Fix Kimi Linear generation test hang after CPU thread-pool initialization (#72794)
  _Files: `tests/models/language/generation/test_kimi_linear.py`_
- **2026-12-08** [`40eb744fbb`](https://github.com/vllm-project/vllm/commit/40eb744fbb) [#71720](https://github.com/vllm-project/vllm/pull/71720)
  [XPU][CI/Release] Remove find-links for vllm-xpu-kernels (#71720)
  _Files: `docs/getting_started/installation/gpu.xpu.inc.md`, `requirements/xpu.txt`_
- **2026-12-08** [`f038c5c4d9`](https://github.com/vllm-project/vllm/commit/f038c5c4d9) [#72654](https://github.com/vllm-project/vllm/pull/72654)
  [Kernel] Update DeepGEMM commit (#72654)
  _Files: `cmake/external_projects/deepgemm.cmake`_
- **2026-12-08** [`d0a10399e5`](https://github.com/vllm-project/vllm/commit/d0a10399e5) [#72706](https://github.com/vllm-project/vllm/pull/72706)
  [MISC] Enable nightly Docker and registry tests for MiniCPM5-15B-A2.5B (#72706)
  _Files: `recipes/models/openbmb/MiniCPM5-15B-A2.5B.yaml`, `tests/models/registry.py`_
- **2026-12-08** [`ec3d17cbb9`](https://github.com/vllm-project/vllm/commit/ec3d17cbb9) [#72412](https://github.com/vllm-project/vllm/pull/72412)
  [Perf][Ergo] Fuse strict thinking logits processor into a single Triton kernel (#72412)
  _Files: `.buildkite/test_areas/models_basic.yaml`, `tests/models/ergo/test_strict_thinking.py`, `vllm/models/ergo/strict_thinking.py`_
- **2026-12-08** [`d542fec1b2`](https://github.com/vllm-project/vllm/commit/d542fec1b2) [#69748](https://github.com/vllm-project/vllm/pull/69748)
  [Config] Skip compiler source hashing when compilation is disabled (#69748)
  _Files: `.buildkite/test_areas/misc.yaml`, `tests/config/test_config_utils.py`, `vllm/config/compilation.py`, `vllm/config/kernel.py` _+1 more__

## Models  (28 commits)

- **2026-12-15** [`f8ab9a96f6`](https://github.com/vllm-project/vllm/commit/f8ab9a96f6) [#73833](https://github.com/vllm-project/vllm/pull/73833)
  [Rust Frontend] Support `tool_addition` in Anthropic Messages (#73833)
  _Files: `rust/src/chat/src/renderer/deepseek.rs`, `rust/src/chat/src/renderer/deepseek_v32/encoding.rs`, `rust/src/chat/src/renderer/deepseek_v32/tests.rs`, `rust/src/chat/src/renderer/deepseek_v4/tests.rs` _+5 more__
- **2026-12-14** [`fdba215d14`](https://github.com/vllm-project/vllm/commit/fdba215d14) [#74141](https://github.com/vllm-project/vllm/pull/74141)
  [Doc] Describe Kanana-2-v-decide as its model card does (#74141)
  _Files: `docs/models/structured_decisions_models.md`, `vllm/model_executor/models/kanana_v_decide.py`_
- **2026-12-14** [`366f7b8a39`](https://github.com/vllm-project/vllm/commit/366f7b8a39) [#73782](https://github.com/vllm-project/vllm/pull/73782)
  [Rust Frontend] Support client-executed tool search on `/v1/responses` (#73782)
  _Files: `rust/src/chat/src/beam_search.rs`, `rust/src/chat/src/output/default/mod.rs`, `rust/src/chat/src/output/default/parsers.rs`, `rust/src/chat/src/renderer/deepseek.rs` _+24 more__
- **2026-12-14** [`964bec16b1`](https://github.com/vllm-project/vllm/commit/964bec16b1) [#73781](https://github.com/vllm-project/vllm/pull/73781)
  [Rust Frontend] Write `tool_reference` as schema lines where the model has no native form (#73781)
  _Files: `rust/src/chat/src/renderer/deepseek.rs`, `rust/src/chat/src/renderer/deepseek_v32/encoding.rs`, `rust/src/chat/src/renderer/deepseek_v32/tests.rs`, `rust/src/chat/src/renderer/deepseek_v4/tests.rs` _+18 more__
- **2026-12-14** [`9dc72775a5`](https://github.com/vllm-project/vllm/commit/9dc72775a5) [#72188](https://github.com/vllm-project/vllm/pull/72188)
  [Security] Bound nested checkpoint name matching (#72188)
  _Files: `vllm/model_executor/models/transformers/base.py`_
- **2026-12-14** [`c4c965a465`](https://github.com/vllm-project/vllm/commit/c4c965a465) [#73930](https://github.com/vllm-project/vllm/pull/73930)
  [Bugfix] Apply the RoPE scaling factor in proportional RoPE (#73930)
  _Files: `tests/model_executor/test_lfm3.py`, `vllm/model_executor/layers/rotary_embedding/__init__.py`, `vllm/model_executor/layers/rotary_embedding/gemma4_rope.py`_
- **2026-12-12** [`cd6fd0b567`](https://github.com/vllm-project/vllm/commit/cd6fd0b567) [#70304](https://github.com/vllm-project/vllm/pull/70304)
  [Bugfix][Parser] Return 400 for malformed Cohere tool schemas (#70304)
  _Files: `tests/entrypoints/e2e/scale_out/render/test_cohere_schema.py`, `tests/parser/cohere/test_structural_tags.py`, `vllm/parser/cohere_command.py`_
- **2026-12-12** [`c6a0f5563f`](https://github.com/vllm-project/vllm/commit/c6a0f5563f) [#62372](https://github.com/vllm-project/vllm/pull/62372)
  [Bugfix][Model] Preserve Dynamic NTK base below the trained context length (#62372)
  _Files: `tests/model_executor/layers/test_dynamic_ntk_rope.py`, `tests/models/language/pooling/test_nomic_max_model_len.py`, `vllm/model_executor/layers/rotary_embedding/dynamic_ntk_scaling_rope.py`_
- **2026-12-11** [`d97ac49964`](https://github.com/vllm-project/vllm/commit/d97ac49964) [#72911](https://github.com/vllm-project/vllm/pull/72911)
  [Bugfix][Frontend] Honor Cohere v2 thinking.token_budget (#72911)
  _Files: `tests/entrypoints/unit_tests/cohere/test_serving_conversion.py`, `vllm/entrypoints/cohere/serving.py`_
- **2026-12-11** [`91a41dbaa4`](https://github.com/vllm-project/vllm/commit/91a41dbaa4) [#71064](https://github.com/vllm-project/vllm/pull/71064)
  [Bugfix][CPU] Fix FP16 GDN prefill crash from CUDA-only state gather/scatter (#71064)
  _Files: `vllm/model_executor/layers/mamba/gdn/qwen_gdn_linear_attn.py`, `vllm/model_executor/layers/mamba/ops/gather_initial_states.py`, `vllm/model_executor/layers/mamba/ops/scatter_states.py`_
- **2026-12-11** [`2090bd371e`](https://github.com/vllm-project/vllm/commit/2090bd371e) [#73408](https://github.com/vllm-project/vllm/pull/73408)
  [Doc] Add tool calling sections for Ergo, DeepSeek-V3.2/V4/V4.1, Kimi-K3 and GLM-5 (#73408)
  _Files: `docs/features/tool_calling.md`_
- **2026-12-10** [`53d09200ea`](https://github.com/vllm-project/vllm/commit/53d09200ea) [#73338](https://github.com/vllm-project/vllm/pull/73338)
  [Rust Frontend] Fall back to the Python frontend for Mistral tokenizers under auto (#73338)
  _Files: `tests/entrypoints/launchers/test_frontend_selection.py`, `vllm/entrypoints/launchers/frontend_selection.py`_
- **2026-12-10** [`4d8cfab15c`](https://github.com/vllm-project/vllm/commit/4d8cfab15c) [#73348](https://github.com/vllm-project/vllm/pull/73348)
  [Perf][Qwen4Exp] Use the Triton HC up+gate-mix kernel on SM120 above 32 tokens (#73348)
  _Files: `vllm/models/qwen4_exp/nvidia/hyperconnection.py`_
- **2026-12-10** [`ff4ddcac3d`](https://github.com/vllm-project/vllm/commit/ff4ddcac3d) [#73313](https://github.com/vllm-project/vllm/pull/73313)
  [Rust Frontend] Refuse an answer constraint that needs calls without a tool grammar (#73313)
  _Files: `rust/src/chat/tests/grammar_replay/GLM-4.5.json`, `rust/src/chat/tests/grammar_replay/GLM-4.5.txt`, `rust/src/chat/tests/grammar_replay/MiniMax-M3.json`, `rust/src/chat/tests/grammar_replay/MiniMax-M3.txt` _+11 more__
- **2026-12-10** [`e6cb0014d5`](https://github.com/vllm-project/vllm/commit/e6cb0014d5) [#72919](https://github.com/vllm-project/vllm/pull/72919)
  [Rust Frontend] Support pre-v11 Mistral tool calling with Python parity (#72919)
  _Files: `rust/AGENTS.md`, `rust/Cargo.lock`, `rust/src/parser/Cargo.toml`, `rust/src/parser/src/tool/json/mistral.rs` _+3 more__
- **2026-12-10** [`2819718476`](https://github.com/vllm-project/vllm/commit/2819718476) [#73269](https://github.com/vllm-project/vllm/pull/73269)
  [Perf][Qwen4Exp] Add SM89 TP=1 skinny GEMM plans for Qwen4-35B-A3B (#73269)
  _Files: `tests/kernels/test_bf16_skinny_gemm.py`, `vllm/models/qwen4_exp/nvidia/low_latency_gemm.py`_
- **2026-12-10** [`b49cdb3249`](https://github.com/vllm-project/vllm/commit/b49cdb3249) [#72989](https://github.com/vllm-project/vllm/pull/72989)
  [Kernel] Tune batch-invariant matmul configs for Gemma-4 on Hopper (#72989)
  _Files: `.buildkite/test_areas/misc.yaml`, `tests/v1/determinism/test_matmul_batch_invariant.py`, `vllm/model_executor/determinism/batch_invariant_configs.py`_
- **2026-12-10** [`a7969e711d`](https://github.com/vllm-project/vllm/commit/a7969e711d) [#73057](https://github.com/vllm-project/vllm/pull/73057)
  [Perf][Qwen4Exp] Enable CuTe-DSL skinny GEMM on SM80 and add Qwen4-35B-A3B plans (#73057)
  _Files: `tests/kernels/test_bf16_skinny_gemm.py`, `vllm/model_executor/kernels/linear/cute_dsl/_skinny_gemm.py`, `vllm/model_executor/kernels/linear/cute_dsl/skinny_gemm.py`, `vllm/models/qwen4_exp/nvidia/low_latency_gemm.py`_
- **2026-12-09** [`2da238d170`](https://github.com/vllm-project/vllm/commit/2da238d170) [#48367](https://github.com/vllm-project/vllm/pull/48367)
  [Bugfix][Tool Parser] Keep unparsed DeepSeek V3 tool calls as content (#48367)
  _Files: `tests/tool_parsers/test_deepseekv3_tool_parser.py`, `vllm/tool_parsers/deepseekv3_tool_parser.py`_
- **2026-12-09** [`3f413d2445`](https://github.com/vllm-project/vllm/commit/3f413d2445) [#73094](https://github.com/vllm-project/vllm/pull/73094)
  [Model] Add Cohere Transcribe 2.0 (#73094)
  _Files: `docs/models/supported_models.md`, `docs/serving/online_serving/speech_to_text.md`, `tests/models/registry.py`, `vllm/config/speech_to_text.py` _+10 more__
- **2026-12-09** [`32f238dfd7`](https://github.com/vllm-project/vllm/commit/32f238dfd7) [#71035](https://github.com/vllm-project/vllm/pull/71035)
  [Model] Run Jina Embeddings v3 and GTE on the Transformers modeling backend (#71035)
  _Files: `docs/models/pooling_models/embed.md`, `tests/models/language/pooling_mteb_test/test_gte.py`, `tests/models/language/pooling_mteb_test/test_jina.py`, `tests/models/registry.py` _+4 more__
- **2026-12-09** [`a1f96766be`](https://github.com/vllm-project/vllm/commit/a1f96766be) [#72822](https://github.com/vllm-project/vllm/pull/72822)
  [Perf][Qwen4Exp] Enable fused hc_up_gate_mix_small_m on SM80 (#72822)
  _Files: `vllm/models/qwen4_exp/nvidia/hyperconnection.py`_
- **2026-12-09** [`3e8d2867b4`](https://github.com/vllm-project/vllm/commit/3e8d2867b4) [#69723](https://github.com/vllm-project/vllm/pull/69723)
  [Model] Add NemotronForDecision: bidirectional decision reads, one per question or packed (#69723)
  _Files: `.buildkite/test_areas/models_basic.yaml`, `docs/models/structured_decisions_models.md`, `docs/models/supported_models.md`, `tests/entrypoints/generate/structured_decisions/test_strategies.py` _+13 more__
- **2026-12-09** [`739ecfdaee`](https://github.com/vllm-project/vllm/commit/739ecfdaee) [#71425](https://github.com/vllm-project/vllm/pull/71425)
  [Spec Decode] Build LiLiCorr inference buffers in the post-load hook (#71425)
  _Files: `tests/v1/spec_decode/test_lilicorr.py`, `vllm/model_executor/models/lilicorr.py`, `vllm/models/deepseek_v4/xpu/dspark.py`_
- **2026-12-08** [`d817aa21aa`](https://github.com/vllm-project/vllm/commit/d817aa21aa) [#65687](https://github.com/vllm-project/vllm/pull/65687)
  [Recipe] Add Qwen recipes with IAXL KVShrink support (#65687)
  _Files: `recipes/models/Qwen/Qwen2.5-72B-Instruct.yaml`, `recipes/models/Qwen/Qwen3-8B.yaml`_
- **2026-12-08** [`f3f8f016d7`](https://github.com/vllm-project/vllm/commit/f3f8f016d7) [#72560](https://github.com/vllm-project/vllm/pull/72560)
  [Perf][Qwen4Exp] SM120 split-K plans for the fused HC down+SiLU kernel (#72560)
  _Files: `tests/models/qwen4_exp/test_hc_ops.py`, `vllm/models/qwen4_exp/nvidia/ops/cute_dsl/hc_down_silu.py`_
- **2026-12-08** [`88d02a4aaa`](https://github.com/vllm-project/vllm/commit/88d02a4aaa) [#72080](https://github.com/vllm-project/vllm/pull/72080)
  [Perf][Qwen4Exp] Split-K Triton HC down+SiLU for decode batches on SM8x (#72080)
  _Files: `tests/models/qwen4_exp/test_hc_ops.py`, `vllm/models/qwen4_exp/nvidia/hyperconnection.py`, `vllm/models/qwen4_exp/nvidia/ops/hc.py`_
- **2026-12-08** [`f656ef94f3`](https://github.com/vllm-project/vllm/commit/f656ef94f3) [#61363](https://github.com/vllm-project/vllm/pull/61363)
  [Bugfix][Frontend] Keep special tokens when truncating from an explicit side (#61363)
  _Files: `docs/serving/online_serving/openai_compatible_server.md`, `tests/entrypoints/scale_out/render/test_render.py`, `tests/renderers/test_completions.py`, `tests/renderers/test_mistral.py` _+6 more__

## Quantization  (21 commits)

- **2026-12-15** [`07f8c676b2`](https://github.com/vllm-project/vllm/commit/07f8c676b2) [#70446](https://github.com/vllm-project/vllm/pull/70446)
  [XPU][Bugfix] Repack ARK int4 weights into presized qweight storage (#70446)
  _Files: `tests/quantization/test_auto_round.py`, `vllm/model_executor/layers/quantization/inc/schemes/inc_wna16_linear.py`_
- **2026-12-15** [`43dc43aa39`](https://github.com/vllm-project/vllm/commit/43dc43aa39) [#71145](https://github.com/vllm-project/vllm/pull/71145)
  [Bugfix][XPU][Quantization] Honour UE8M0 activation scales in XPU block-FP8 linears (#71145)
  _Files: `.buildkite/intel_jobs/quantization_intel.yaml`, `tests/quantization/test_fp8.py`, `tests/transformers_utils/test_config.py`, `vllm/model_executor/kernels/linear/__init__.py` _+5 more__
- **2026-12-14** [`082951b789`](https://github.com/vllm-project/vllm/commit/082951b789) [#74366](https://github.com/vllm-project/vllm/pull/74366)
  [Model] Add RedHat NVFP4 Qwen4 recipe (#74366)
  _Files: `recipes/models/Qwen/Qwen4-35B-A3B.yaml`_
- **2026-12-14** [`6b299dc001`](https://github.com/vllm-project/vllm/commit/6b299dc001) [#68299](https://github.com/vllm-project/vllm/pull/68299)
  [Bugfix][Quantization] Dequantize ModelOpt FP8_PB_WO block scales in DequantLinearMethod (#68299)
  _Files: `tests/quantization/test_fp8_dequant.py`, `vllm/model_executor/layers/quantization/dequant_linear.py`, `vllm/model_executor/layers/quantization/modelopt.py`_
- **2026-12-14** [`dd91c4bab7`](https://github.com/vllm-project/vllm/commit/dd91c4bab7) [#60464](https://github.com/vllm-project/vllm/pull/60464)
  [Perf] Pick the SM90 block-FP8 CUTLASS kernel by M size, not M % 4 (#60464)
  _Files: `csrc/quantization/w8a8/cutlass/c3x/scaled_mm_blockwise_sm90_fp8_dispatch.cuh`, `tests/kernels/quantization/test_cutlass_scaled_mm.py`_
- **2026-12-14** [`1a0bdf95af`](https://github.com/vllm-project/vllm/commit/1a0bdf95af) [#68464](https://github.com/vllm-project/vllm/pull/68464)
  [Model] Mamba2: per-slice in_proj quantization, one fused linear per format (#68464)
  _Files: `tests/kernels/mamba/test_ssu_dispatch.py`, `tests/model_executor/test_nemotron_h_quantization.py`, `tests/quantization/test_modelopt.py`, `tests/quantization/test_modelopt_mamba2_in_proj.py` _+4 more__
- **2026-12-14** [`6a7917ef07`](https://github.com/vllm-project/vllm/commit/6a7917ef07) [#73784](https://github.com/vllm-project/vllm/pull/73784)
  [Recipe] Qwen4-35B-A3B: note the NVFP4 draft lm_head for RTX PRO 6000 (#73784)
  _Files: `recipes/models/Qwen/Qwen4-35B-A3B.yaml`_
- **2026-12-14** [`562f87f1a5`](https://github.com/vllm-project/vllm/commit/562f87f1a5) [#73519](https://github.com/vllm-project/vllm/pull/73519)
  [Recipe] Add Qwen4 SlimQuant W8A8 support on Hygon BW1100 (#73519)
  _Files: `recipes/models/Qwen/Qwen4-35B-A3B.yaml`_
- **2026-12-11** [`9facbe4a4f`](https://github.com/vllm-project/vllm/commit/9facbe4a4f) [#71870](https://github.com/vllm-project/vllm/pull/71870)
  [Model] Nemotron VL: load quantized vision tower and projector (#71870)
  _Files: `tests/models/multimodal/test_nano_nemotron_vl.py`, `vllm/model_executor/models/nano_nemotron_vl.py`_
- **2026-12-11** [`51df69b7fa`](https://github.com/vllm-project/vllm/commit/51df69b7fa) [#72798](https://github.com/vllm-project/vllm/pull/72798)
  [Model] Enable manual activation quantization fusion for LFM3 (#72798)
  _Files: `tests/model_executor/test_lfm3.py`, `vllm/model_executor/models/lfm3.py`_
- **2026-12-11** [`d6e4c6a516`](https://github.com/vllm-project/vllm/commit/d6e4c6a516) [#72635](https://github.com/vllm-project/vllm/pull/72635)
  [Test] Check FP8 scale count instead of layout in the MXFP8 requantiz… (#72635)
  _Files: `tests/quantization/test_online.py`_
- **2026-12-11** [`58af02e7f7`](https://github.com/vllm-project/vllm/commit/58af02e7f7) [#71875](https://github.com/vllm-project/vllm/pull/71875)
  [Quantization] ModelOpt: W8A16_FP8, FP8 weights with 16-bit activations (#71875)
  _Files: `docs/features/quantization/modelopt.md`, `tests/quantization/test_modelopt.py`, `vllm/model_executor/layers/quantization/modelopt.py`, `vllm/model_executor/layers/quantization/utils/marlin_utils_fp8.py` _+1 more__
- **2026-12-10** [`7c6755e473`](https://github.com/vllm-project/vllm/commit/7c6755e473) [#72753](https://github.com/vllm-project/vllm/pull/72753)
  [Quantization] Warn when online quantization targets match no layer (#72753)
  _Files: `docs/features/quantization/online.md`, `tests/quantization/test_online.py`, `vllm/model_executor/layers/quantization/online/base.py`, `vllm/model_executor/model_loader/base_loader.py`_
- **2026-12-10** [`41b501724f`](https://github.com/vllm-project/vllm/commit/41b501724f) [#73452](https://github.com/vllm-project/vllm/pull/73452)
  [Bugfix][CI] Pass experts_cls in the Humming MXFP4 QAT activation test (#73452)
  _Files: `tests/quantization/test_humming_mxfp4_block_fp8.py`_
- **2026-12-10** [`35db97c580`](https://github.com/vllm-project/vllm/commit/35db97c580) [#73255](https://github.com/vllm-project/vllm/pull/73255)
  [CI][Test] Allow fp32 accumulation error in the block Hadamard product test (#73255)
  _Files: `tests/quantization/test_input_hadamard.py`_
- **2026-12-10** [`5bd642bd42`](https://github.com/vllm-project/vllm/commit/5bd642bd42) [#72990](https://github.com/vllm-project/vllm/pull/72990)
  [Perf][Qwen3.5] Fuse dynamic per-token INT8 input quant into Gemma add-RMSNorm (#72990)
  _Files: `tests/models/qwen3_5/test_gemma_add_rms_norm_quant.py`, `vllm/model_executor/kernels/linear/int8/cutlass.py`, `vllm/model_executor/layers/quantization/compressed_tensors/schemes/compressed_tensors_w8a8_int8.py`, `vllm/models/qwen3_5/nvidia/model.py` _+2 more__
- **2026-12-09** [`2dc980f2ca`](https://github.com/vllm-project/vllm/commit/2dc980f2ca) [#65058](https://github.com/vllm-project/vllm/pull/65058)
  [Bugfix][Kernel] Fix two block-FP8 linear crashes on SM12x (#65058)
  _Files: `tests/kernels/quantization/test_block_fp8.py`, `tests/kernels/quantization/test_fp8_quant_group.py`, `tests/kernels/quantization/test_scaled_mm_kernel_selection.py`, `vllm/model_executor/kernels/linear/fp8/cutlass.py` _+1 more__
- **2026-12-09** [`1d5d9cac43`](https://github.com/vllm-project/vllm/commit/1d5d9cac43) [#72763](https://github.com/vllm-project/vllm/pull/72763)
  [Quantization] Apply --quantization-config to unquantized checkpoints (#72763)
  _Files: `docs/features/quantization/online.md`, `tests/quantization/test_online.py`, `vllm/config/model.py`_
- **2026-12-08** [`1c22d8158a`](https://github.com/vllm-project/vllm/commit/1c22d8158a) [#69834](https://github.com/vllm-project/vllm/pull/69834)
  [ZenCPU][CI] Re-land the zen5 CPU tests as optional steps (#69834)
  _Files: `.buildkite/hardware_tests/cpu.yaml`, `.buildkite/hardware_tests/zen.yaml`, `.buildkite/scripts/hardware_ci/run-zen-cpu-test.sh`, `tests/model_executor/test_cpu_unquantized_gemm_dispatch.py` _+1 more__
- **2026-12-08** [`34f5ee5388`](https://github.com/vllm-project/vllm/commit/34f5ee5388) [#72179](https://github.com/vllm-project/vllm/pull/72179)
  [XPU][CI] Add more case in Intel GPU nightly test (#72179)
  _Files: `.buildkite/intel_jobs/distributed_intel.yaml`, `.buildkite/intel_jobs/kernels_intel.yaml`, `.buildkite/intel_jobs/misc_intel.yaml`, `.buildkite/intel_jobs/model_executor_intel.yaml` _+3 more__
- **2026-12-08** [`c8fb7d12fc`](https://github.com/vllm-project/vllm/commit/c8fb7d12fc) [#72610](https://github.com/vllm-project/vllm/pull/72610)
  [Recipe] Qwen4-35B-A3B: support nightly wheels, NVFP4 K/V cache on DGX Spark (#72610)
  _Files: `recipes/models/Qwen/Qwen4-35B-A3B.yaml`_

## Perf / Benchmark  (15 commits)

- **2026-12-14** [`ea0952ab12`](https://github.com/vllm-project/vllm/commit/ea0952ab12) [#72290](https://github.com/vllm-project/vllm/pull/72290)
  [Perf][Kernel] Vectorize BF16/FP16 load_state4/store_state4 to 64-bit uint2 in GDN decode (#72290)
  _Files: `csrc/gdn/fused_gdn_decode_kernel.cu`_
- **2026-12-14** [`8e42421689`](https://github.com/vllm-project/vllm/commit/8e42421689) [#74170](https://github.com/vllm-project/vllm/pull/74170)
  [Bugfix][Benchmark] Pace bench serve probes from each probe's start (#74170)
  _Files: `tests/benchmarks/test_serve_probes.py`, `vllm/benchmarks/serve.py`_
- **2026-12-12** [`a38bef81d6`](https://github.com/vllm-project/vllm/commit/a38bef81d6) [#71490](https://github.com/vllm-project/vllm/pull/71490)
  [Perf][V1] Avoid filling ones tensor in single-token sampler count kernel (#71490)
  _Files: `tests/v1/worker/test_gpu_input_batch_v2.py`, `vllm/v1/worker/gpu/input_batch.py`, `vllm/v1/worker/gpu/sample/sampler.py`_
- **2026-12-12** [`a91cf05c7c`](https://github.com/vllm-project/vllm/commit/a91cf05c7c) [#67376](https://github.com/vllm-project/vllm/pull/67376)
  [Perf][BatchInvariant] Add generic Hopper matmul fallback (#67376)
  _Files: `docs/features/batch_invariance.md`, `tests/test_config.py`, `tests/v1/determinism/test_matmul_batch_invariant.py`, `vllm/config/vllm.py` _+1 more__
- **2026-12-10** [`f5c7d9f1c9`](https://github.com/vllm-project/vllm/commit/f5c7d9f1c9) [#70276](https://github.com/vllm-project/vllm/pull/70276)
  [Bugfix][Benchmark] Preserve structured prompts in custom JSONL datasets (#70276)
  _Files: `tests/benchmarks/test_custom_dataset_seed.py`, `tests/benchmarks/test_skip_tokenizer_init.py`, `vllm/benchmarks/datasets/datasets.py`_
- **2026-12-10** [`caa1f515b0`](https://github.com/vllm-project/vllm/commit/caa1f515b0) [#69655](https://github.com/vllm-project/vllm/pull/69655)
  [Perf][Batch Invariance] Optimize tiling and K-loop for batch-invariant BMM on CUDA (#69655)
  _Files: `tests/v1/determinism/test_matmul_batch_invariant.py`, `vllm/model_executor/determinism/batch_invariant.py`_
- **2026-12-10** [`7d68d76fe0`](https://github.com/vllm-project/vllm/commit/7d68d76fe0) [#70191](https://github.com/vllm-project/vllm/pull/70191)
  [Perf][Spec Decode] Refill DSpark verification budget after DP sync (#70191)
  _Files: `vllm/v1/worker/gpu/model_runner.py`, `vllm/v1/worker/gpu/spec_decode/adaptive_verification.py`_
- **2026-12-09** [`36ffefc5ab`](https://github.com/vllm-project/vllm/commit/36ffefc5ab) [#67504](https://github.com/vllm-project/vllm/pull/67504)
  [TieredOffloading][Benchmarks] Add benchmarks for TieredOffloading  (#67504)
  _Files: `benchmarks/kv_offload/benchmark_tiering.py`, `benchmarks/kv_offload/utils.py`_
- **2026-12-09** [`7eef24fee4`](https://github.com/vllm-project/vllm/commit/7eef24fee4) [#71295](https://github.com/vllm-project/vllm/pull/71295)
  [Perf][PP] Post the sampled-token receive when it is consumed (#71295)
  _Files: `tests/v1/worker/test_pp_utils.py`, `vllm/v1/worker/gpu/model_runner.py`, `vllm/v1/worker/gpu/pp_utils.py`_
- **2026-12-09** [`2dab6d98c4`](https://github.com/vllm-project/vllm/commit/2dab6d98c4) [#70753](https://github.com/vllm-project/vllm/pull/70753)
  [Perf][CPU] Only extract required history suffix in CPUBadWords (#70753)
  _Files: `tests/v1/worker/cpu/test_cpu_logits_processors.py`, `vllm/v1/worker/cpu/logits_processors.py`_
- **2026-12-09** [`650396c3f6`](https://github.com/vllm-project/vllm/commit/650396c3f6) [#70576](https://github.com/vllm-project/vllm/pull/70576)
  [Perf][CPU] Add fast path for frequency/presence-only penalties in CPUPenalties (#70576)
  _Files: `tests/v1/worker/cpu/test_cpu_logits_processors.py`, `vllm/v1/worker/cpu/logits_processors.py`_
- **2026-12-08** [`f07ca06331`](https://github.com/vllm-project/vllm/commit/f07ca06331) [#71920](https://github.com/vllm-project/vllm/pull/71920)
  [Perf][Inkling2] Use head-tail block distribution and _tanh_approx in _blend_rms_norm_kernel (2-3% E2E gains on Inkling2 Mini on B200) (#71920)
  _Files: `vllm/models/inkling2/nvidia/ops/loop.py`_
- **2026-12-08** [`544eea8663`](https://github.com/vllm-project/vllm/commit/544eea8663) [#72543](https://github.com/vllm-project/vllm/pull/72543)
  [Docs] Require a Python without the frame-stack bug for performance work (#72543)
  _Files: `.agents/skills/kernel-microbenchmark/SKILL.md`, `.agents/skills/pr-checklist/SKILL.md`, `AGENTS.md`, `docs/contributing/agent-workflow.md`_
- **2026-12-08** [`49042f1d19`](https://github.com/vllm-project/vllm/commit/49042f1d19) [#71717](https://github.com/vllm-project/vllm/pull/71717)
  [Perf][MRV2] Read grammar bitmasks over UVA (#71717)
  _Files: `vllm/v1/worker/gpu/model_runner.py`, `vllm/v1/worker/gpu/structured_outputs.py`_
- **2026-12-08** [`9b9723511f`](https://github.com/vllm-project/vllm/commit/9b9723511f) [#72570](https://github.com/vllm-project/vllm/pull/72570)
  [Bugfix][Bench] Fix spurious graph_vs_eager at TP>1 with custom all-reduce (#72570)
  _Files: `vllm/benchmarks/forward/capture.py`_

## Speculative Decoding  (13 commits)

- **2026-12-14** [`bac5848f5a`](https://github.com/vllm-project/vllm/commit/bac5848f5a) [#69111](https://github.com/vllm-project/vllm/pull/69111)
  [Spec Decode] Reload in-checkpoint draft weights on reload_weights (#69111)
  _Files: `tests/v1/worker/test_gpu_model_runner.py`, `vllm/model_executor/model_loader/base_loader.py`, `vllm/model_executor/model_loader/reload/inplace.py`, `vllm/v1/worker/gpu/model_runner.py` _+1 more__
- **2026-12-12** [`cf8d44537c`](https://github.com/vllm-project/vllm/commit/cf8d44537c) [#73681](https://github.com/vllm-project/vllm/pull/73681)
  [Bugfix][Transformers] Preserve EAGLE3 auxiliary hidden states (#73681)
  _Files: `vllm/model_executor/models/transformers/base.py`_
- **2026-12-11** [`46d586a3fd`](https://github.com/vllm-project/vllm/commit/46d586a3fd) [#73722](https://github.com/vllm-project/vllm/pull/73722)
  [Bugfix][Spec Decode] Fix refill_draft_budget crash on array batch budgets (#73722)
  _Files: `tests/v1/spec_decode/test_adaptive_verification.py`, `vllm/v1/worker/gpu/spec_decode/adaptive_verification.py`_
- **2026-12-11** [`d37875e236`](https://github.com/vllm-project/vllm/commit/d37875e236) [#73407](https://github.com/vllm-project/vllm/pull/73407)
  [Bugfix][MM] Match HF image tiling for Eagle2.5-VL and Llama-Nemotron-Nano-VL (#73407)
  _Files: `tests/models/multimodal/generation/test_vit_cudagraph.py`, `tests/models/multimodal/generation_ppl_test/test_internvl.py`, `tests/models/multimodal/processing/test_nemotron_vl.py`, `vllm/model_executor/models/eagle2_5_vl.py` _+2 more__
- **2026-12-11** [`080618df55`](https://github.com/vllm-project/vllm/commit/080618df55) [#72624](https://github.com/vllm-project/vllm/pull/72624)
  [Bugfix][XPU] Fix draft step routing and local argmax for Qwen3.5 MTP (#72624)
  _Files: `vllm/models/qwen3_5/xpu/mtp.py`_
- **2026-12-11** [`c10037c814`](https://github.com/vllm-project/vllm/commit/c10037c814) [#73540](https://github.com/vllm-project/vllm/pull/73540)
  [Bugfix][Config] Treat draft runner_type as generate in resolve_unchunked_prefill (#73540)
  _Files: `tests/v1/engine/test_unchunked_prompt_limit.py`, `vllm/config/vllm.py`_
- **2026-12-10** [`88e210375e`](https://github.com/vllm-project/vllm/commit/88e210375e) [#68199](https://github.com/vllm-project/vllm/pull/68199)
  [Spec Decode] Exclude invalid draft logits from the acceptance estimator (#68199)
  _Files: `tests/v1/e2e/spec_decode/draft_model/test_draft_model.py`, `tests/v1/spec_decode/test_acceptance_estimator.py`, `vllm/v1/worker/gpu/spec_decode/acceptance_estimator.py`_
- **2026-12-10** [`f1e010219a`](https://github.com/vllm-project/vllm/commit/f1e010219a) [#72703](https://github.com/vllm-project/vllm/pull/72703)
  [MM] Support mm_device_do_normalize for the InternVL family (#72703)
  _Files: `docs/design/mm_processing.md`, `tests/models/multimodal/generation_ppl_test/ppl_utils.py`, `tests/models/multimodal/generation_ppl_test/test_internvl.py`, `tests/models/utils.py` _+6 more__
- **2026-12-10** [`5518b85794`](https://github.com/vllm-project/vllm/commit/5518b85794) [#59848](https://github.com/vllm-project/vllm/pull/59848)
  [Bugfix][Qwen4Exp] Pin the offloaded PLE table at its exact size (#59848)
  _Files: `tests/models/qwen4_exp/test_ple.py`, `vllm/models/qwen4_exp/common/ngram_embedding.py`_
- **2026-12-09** [`6926f5e08d`](https://github.com/vllm-project/vllm/commit/6926f5e08d) [#72824](https://github.com/vllm-project/vllm/pull/72824)
  [Doc] Granite Docling V2: released checkpoint names and MTP example (#72824)
  _Files: `docs/features/speculative_decoding/eagle.md`, `docs/models/supported_models.md`, `examples/generate/multimodal/granite_docling_density_router_online.py`, `tests/models/registry.py`_
- **2026-12-09** [`700f104e33`](https://github.com/vllm-project/vllm/commit/700f104e33) [#72766](https://github.com/vllm-project/vllm/pull/72766)
  [CI] Trim draft model speculative decoding tests (#72766)
  _Files: `tests/v1/e2e/spec_decode/acceptance_rates/xpress/test_xpress.py`, `tests/v1/e2e/spec_decode/draft_model/test_draft_model.py`, `tests/v1/e2e/spec_decode/draft_model/test_structured_output_pp.py`, `tests/v1/e2e/spec_decode/mtp/qwen3_5/test_mtp.py` _+1 more__
- **2026-12-08** [`33fcfc6d22`](https://github.com/vllm-project/vllm/commit/33fcfc6d22) [#72238](https://github.com/vllm-project/vllm/pull/72238)
  [Perf][Model] Ergo: NVIDIA specialized decode (#72238)
  _Files: `tests/models/ergo/__init__.py`, `tests/models/ergo/nvidia/__init__.py`, `tests/models/ergo/nvidia/specialized_decode/__init__.py`, `tests/models/ergo/nvidia/specialized_decode/test_collectives.py` _+13 more__
- **2026-12-08** [`52c991bb36`](https://github.com/vllm-project/vllm/commit/52c991bb36) [#72131](https://github.com/vllm-project/vllm/pull/72131)
  [PP] Send sequence-parallel shards between stages for DeepSeek-V3.2/V4/V4.1, MiniMax-M3 and Step5 (#72131)
  _Files: `tests/v1/worker/test_eagle3_aux_hidden_states_pp.py`, `vllm/models/deepseek_v32/nvidia/model.py`, `vllm/models/deepseek_v4/nvidia/model.py`, `vllm/models/deepseek_v41/nvidia/model.py` _+2 more__

## LoRA  (12 commits)

- **2026-12-10** [`124981bc1a`](https://github.com/vllm-project/vllm/commit/124981bc1a) [#73274](https://github.com/vllm-project/vllm/pull/73274)
  [LoRA][Model] Enable LoRA for Kimi K2.5 and K2.6 (#73274)
  _Files: `docs/models/supported_models.md`, `vllm/model_executor/models/kimi_k25.py`_
- **2026-12-10** [`bb6fca2c4f`](https://github.com/vllm-project/vllm/commit/bb6fca2c4f) [#73325](https://github.com/vllm-project/vllm/pull/73325)
  [Rust Frontend] Locate malformed fields behind flattened request members (#73325)
  _Files: `rust/Cargo.lock`, `rust/Cargo.toml`, `rust/clippy.toml`, `rust/src/server/Cargo.toml` _+37 more__
- **2026-12-09** [`65f7fda815`](https://github.com/vllm-project/vllm/commit/65f7fda815) [#73075](https://github.com/vllm-project/vllm/pull/73075)
  [LoRA] Automatically enable LoRA with --enable-tower-connector-lora (#73075)
  _Files: `docs/features/lora.md`, `tests/lora/test_gemma4_tp.py`, `vllm/benchmarks/throughput.py`, `vllm/config/lora.py` _+1 more__
- **2026-12-09** [`c974e21a37`](https://github.com/vllm-project/vllm/commit/c974e21a37) [#73078](https://github.com/vllm-project/vllm/pull/73078)
  [Bugfix][LoRA] Support LoRA on embeddings smaller than the vocab (#73078)
  _Files: `tests/lora/test_layers.py`, `vllm/lora/layers/vocab_parallel_embedding.py`, `vllm/lora/lora_model.py`, `vllm/lora/punica_wrapper/punica_base.py` _+4 more__
- **2026-12-09** [`f540f85790`](https://github.com/vllm-project/vllm/commit/f540f85790) [#73095](https://github.com/vllm-project/vllm/pull/73095)
  [Bugfix][LoRA] Propagate adapter loading failures (#73095)
  _Files: `vllm/entrypoints/openai/models/serving.py`, `vllm/v1/engine/core_client.py`_
- **2026-12-09** [`34eee532af`](https://github.com/vllm-project/vllm/commit/34eee532af) [#72726](https://github.com/vllm-project/vllm/pull/72726)
  [MM][LoRA] Support tower and connector LoRA for Mistral3 (#72726)
  _Files: `vllm/model_executor/models/lightonocr.py`, `vllm/model_executor/models/mistral3.py`_
- **2026-12-09** [`a74a87aa08`](https://github.com/vllm-project/vllm/commit/a74a87aa08) [#72712](https://github.com/vllm-project/vllm/pull/72712)
  [Bugfix][LoRA] Accept classification adapters with an unused pre_classifier entry (#72712)
  _Files: `tests/lora/test_sequence_classification.py`, `vllm/lora/peft_helper.py`_
- **2026-12-08** [`05a3e0ef24`](https://github.com/vllm-project/vllm/commit/05a3e0ef24) [#72405](https://github.com/vllm-project/vllm/pull/72405)
  [LoRA] Consolidate startup compatibility checks in LoRAConfig (#72405)
  _Files: `tests/test_config.py`, `vllm/config/lora.py`, `vllm/config/vllm.py`, `vllm/engine/arg_utils.py`_
- **2026-12-08** [`0f5452dd0c`](https://github.com/vllm-project/vllm/commit/0f5452dd0c) [#72360](https://github.com/vllm-project/vllm/pull/72360)
  [Perf][LoRA] Clear variable-slice LoRA slots once (#72360)
  _Files: `tests/lora/test_layers.py`, `vllm/lora/layers/column_parallel_linear.py`_
- **2026-12-08** [`43315b3408`](https://github.com/vllm-project/vllm/commit/43315b3408) [#71819](https://github.com/vllm-project/vllm/pull/71819)
  [LoRA][Perf] Use grouped LoRA for DeepSeek-V4 wo_a (#71819)
  _Files: `vllm/lora/layers/custom_layer.py`, `vllm/lora/ops/triton_ops/lora_grouped_linear_op.py`_
- **2026-12-08** [`ed3a5210ce`](https://github.com/vllm-project/vllm/commit/ed3a5210ce) [#71177](https://github.com/vllm-project/vllm/pull/71177)
  [Bugfix][LoRA] Fix adapter initialization for packed embeddings (#71177)
  _Files: `tests/lora/test_layers.py`, `vllm/lora/layers/vocab_parallel_embedding.py`_
- **2026-12-08** [`230b80709e`](https://github.com/vllm-project/vllm/commit/230b80709e) [#71881](https://github.com/vllm-project/vllm/pull/71881)
  [Bugfix][LoRA] Fix embedding adapter routing for Transformers inputs (#71881)
  _Files: `tests/lora/test_layers.py`, `vllm/lora/layers/vocab_parallel_embedding.py`_

## Docs  (3 commits)

- **2026-12-14** [`ea9301bd52`](https://github.com/vllm-project/vllm/commit/ea9301bd52) [#70920](https://github.com/vllm-project/vllm/pull/70920)
  [Bugfix][Batch Invariance] Sum logprobs over FP32 logits on every path (#70920)
  _Files: `docs/features/batch_invariance.md`, `tests/v1/determinism/test_batch_invariance.py`, `tests/v1/sample/test_logprobs.py`, `vllm/v1/worker/gpu/sample/logprob.py`_
- **2026-12-11** [`01aeb8a505`](https://github.com/vllm-project/vllm/commit/01aeb8a505) [#73345](https://github.com/vllm-project/vllm/pull/73345)
  [Docs] Add Phi-4-mini to batch invariance tested models (#73345)
  _Files: `docs/features/batch_invariance.md`_
- **2026-12-11** [`092c946bd7`](https://github.com/vllm-project/vllm/commit/092c946bd7) [#73424](https://github.com/vllm-project/vllm/pull/73424)
  [Governance] Add @gcanlin to reviewers and CODEOWNERS (#73424)
  _Files: `.github/CODEOWNERS`, `docs/community/reviewers.md`_

## Compilation / CUDA Graph  (2 commits)

- **2026-12-08** [`17bcbd30e4`](https://github.com/vllm-project/vllm/commit/17bcbd30e4) [#54209](https://github.com/vllm-project/vllm/pull/54209)
  [Bugfix] Exclude the compilation peak from memory profiling (#54209)
  _Files: `tests/utils_/test_mem_utils.py`, `tests/v1/worker/test_extensible_kv_cache.py`, `vllm/compilation/decorators.py`, `vllm/compilation/monitor.py` _+3 more__
- **2026-12-08** [`66b9129877`](https://github.com/vllm-project/vllm/commit/66b9129877) [#72294](https://github.com/vllm-project/vllm/pull/72294)
  [Bugfix][MRV2] Honor DP CUDA graph agreement during redispatch (#72294)
  _Files: `tests/v1/cudagraph/test_cudagraph_manager.py`, `vllm/v1/worker/gpu/dp_utils.py`_

---
_Generated 2026-12-15 04:59 UTC_