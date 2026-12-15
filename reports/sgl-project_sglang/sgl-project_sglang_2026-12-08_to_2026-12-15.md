# sgl-project/sglang — Weekly Change Report
**Period:** 2026-12-08 → 2026-12-15  |  **Total commits:** 658

## ✨ New Features This Week

- **2026-12-15** [#56952](https://github.com/sgl-project/sglang/pull/56952) — [Feat] router: Add adaptive TTFT-aware load_based scheduling with L3 telemetry (#56952)
- **2026-12-15** [#58246](https://github.com/sgl-project/sglang/pull/58246) — [Test] [NPU] HiCache: add Mooncake L2/L3 hit-rate cases (#58246)
- **2026-12-15** [#56963](https://github.com/sgl-project/sglang/pull/56963) — [Feat] super_node_sharing: add SupernodeLinker peer L1/L3 KV sharing backend (5/N) (#56963)
- **2026-12-15** [#56370](https://github.com/sgl-project/sglang/pull/56370) — [Doc] [CPU] cookbook: add Intel Xeon CPU recipes for GLM-4.5V/4.6V, DeepSeek-V3.1, Kimi-K2, and MiMo-V2-Flash (#56370)
- **2026-12-15** [#51203](https://github.com/sgl-project/sglang/pull/51203) — [Feat] [NPU] dsv4: Support prefill graph context limits (#51203)
- **2026-12-15** [#55177](https://github.com/sgl-project/sglang/pull/55177) — [Feat] diffusion: support HunyuanVideo-1.5 text-to-video and image-to-video (#55177)
- **2026-12-15** [#55684](https://github.com/sgl-project/sglang/pull/55684) — [Feat] kv-cache: Add the fp4_e4m3_block16 KV cache for Qwen4 QSA (#55684)
- **2026-12-14** [#57952](https://github.com/sgl-project/sglang/pull/57952) — [Perf] diffusion/LingBot-VLA-2.0: Enable per-request quality control and optimize RoboTwin MoE with grouped GEMM (#57952)
- **2026-12-14** [#55468](https://github.com/sgl-project/sglang/pull/55468) — [Feat] spec: DMTP (native MTP T1 + dual-anchor DFlash2) for Qwen4 (#55468)
- **2026-12-14** [#57916](https://github.com/sgl-project/sglang/pull/57916) — [Doc] cookbook: Add CUDA IPC transport to GLM-5.3-Flash with its measured TTFT and KV cost (#57916)
- _…and 151 more_

## 🔴 ROCm / AMD Spotlight

### Commits touching ROCm

- **2026-12-15** [`d0a6574550`](https://github.com/sgl-project/sglang/commit/d0a6574550) [#54445](https://github.com/sgl-project/sglang/pull/54445) — [Fix] VLM: Retry Qwen-VL video decode and resize on CPU after GPU OOM (#54445)
- **2026-12-15** [`b47f830814`](https://github.com/sgl-project/sglang/commit/b47f830814) [#51742](https://github.com/sgl-project/sglang/pull/51742) — [Fix] disaggregation: Refuse a PD peer with another metadata buffer layout (#51742)
- **2026-12-15** [`3ba83160c5`](https://github.com/sgl-project/sglang/commit/3ba83160c5) [#58162](https://github.com/sgl-project/sglang/pull/58162) — [Fix] disaggregation: Digest the state rows the PD transfer ships (#58162)
- **2026-12-15** [`ee97de25a6`](https://github.com/sgl-project/sglang/commit/ee97de25a6) [#58153](https://github.com/sgl-project/sglang/pull/58153) — [Test] [AMD] muse-spark: Fix test_muse_moe_tile_bounds after #58147 reverted #52816 (#58153)
- **2026-12-14** [`8858d86a86`](https://github.com/sgl-project/sglang/commit/8858d86a86) [#55486](https://github.com/sgl-project/sglang/pull/55486) — [CI] pr-test: Skip remaining hardware CI workflows for Cookbook command JSON changes (#55486)
- **2026-12-14** [`6edb8e0787`](https://github.com/sgl-project/sglang/commit/6edb8e0787) [#46323](https://github.com/sgl-project/sglang/pull/46323) — [Perf] [AMD] deterministic: Faster Triton MoE config above 64 tokens on gfx950 (#46323)
- **2026-12-14** [`704c3301f3`](https://github.com/sgl-project/sglang/commit/704c3301f3) [#58147](https://github.com/sgl-project/sglang/pull/58147) — Revert "[Perf] [AMD] muse-spark: Faster dense GEMMs and less per-layer overhead in the decode / verify step" (#58147)
- **2026-12-14** [`f78939950d`](https://github.com/sgl-project/sglang/commit/f78939950d) [#54128](https://github.com/sgl-project/sglang/pull/54128) — [Perf] [AMD] MiniMax-M3: Run the vision tower's unquantized linear with F.linear (#54128)
- **2026-12-14** [`ffa9da9355`](https://github.com/sgl-project/sglang/commit/ffa9da9355) [#54200](https://github.com/sgl-project/sglang/pull/54200) — [Fix] [AMD] minimax: Stop the qk-norm/RoPE cache kernel from compiling per batch shape (#54200)
- **2026-12-14** [`b5778536c5`](https://github.com/sgl-project/sglang/commit/b5778536c5) [#52061](https://github.com/sgl-project/sglang/pull/52061) — [Fix] triton: Add constexpr wrapping for next_power_of_2 and avoid double wrapping (#52061)
- **2026-12-14** [`6f79e0f5d0`](https://github.com/sgl-project/sglang/commit/6f79e0f5d0) [#52816](https://github.com/sgl-project/sglang/pull/52816) — [Perf] [AMD] muse-spark: Faster dense GEMMs and less per-layer overhead in the decode / verify step (#52816)
- **2026-12-14** [`39b7ca9f00`](https://github.com/sgl-project/sglang/commit/39b7ca9f00) [#52812](https://github.com/sgl-project/sglang/pull/52812) — [Perf] [AMD] muse-spark: Faster prefill-width QKV/O, pooler/unpooler and BF16 expert GEMMs (#52812)
- **2026-12-14** [`2f6d46189c`](https://github.com/sgl-project/sglang/commit/2f6d46189c) [#52811](https://github.com/sgl-project/sglang/pull/52811) — [Perf] [AMD] muse-spark: Expert placement for the gfx950 MXFP4 experts (#52811)
- **2026-12-14** [`ec787dfbcc`](https://github.com/sgl-project/sglang/commit/ec787dfbcc) [#57054](https://github.com/sgl-project/sglang/pull/57054) — [Fix] [AMD] deterministic: Keep the causal conv1d prefill on Triton in batch-invariant mode (#57054)
- **2026-12-13** [`578933c1fc`](https://github.com/sgl-project/sglang/commit/578933c1fc) [#57359](https://github.com/sgl-project/sglang/pull/57359) — [Doc] [AMD] glm-5.2: PD disaggregation on MI355X with the SGLang router (#57359)
- **2026-12-13** [`9b03b2505d`](https://github.com/sgl-project/sglang/commit/9b03b2505d) [#55921](https://github.com/sgl-project/sglang/pull/55921) — [Feat] pd: Speak a versioned control-plane wire format on Mori (#55921)
- **2026-12-13** [`261b6a9738`](https://github.com/sgl-project/sglang/commit/261b6a9738) [#56165](https://github.com/sgl-project/sglang/pull/56165) — [Fix] VLM: Keep Kimi-K2.5/K3 image preprocessing on the GPU on ROCm (#56165)
- **2026-12-13** [`5cabdacefb`](https://github.com/sgl-project/sglang/commit/5cabdacefb) [#54178](https://github.com/sgl-project/sglang/pull/54178) — [Feat] [AMD] dsa: Add MXFP4 latent KV encoder and Triton sparse MLA readers (#54178)
- **2026-12-13** [`a8b7e35016`](https://github.com/sgl-project/sglang/commit/a8b7e35016) [#49283](https://github.com/sgl-project/sglang/pull/49283) — [Perf] [AMD] deepseek-v4.1: Run the closed mHC seams through Mega-mHC in prefill (#49283)
- **2026-12-13** [`fd7ccc0005`](https://github.com/sgl-project/sglang/commit/fd7ccc0005) [#56874](https://github.com/sgl-project/sglang/pull/56874) — [Feat] mistral-large-4: Model fast paths, tiled SSMax, KV-sharing PP stages and mixed NVFP4/FP8 experts (#56874)
- **2026-12-13** [`40bb7c23fd`](https://github.com/sgl-project/sglang/commit/40bb7c23fd) [#57401](https://github.com/sgl-project/sglang/pull/57401) — [Fix] deps: Replace orjson with meteorjson to avoid its unpatched RCE (#57401)
- **2026-12-13** [`937059aa24`](https://github.com/sgl-project/sglang/commit/937059aa24) [#57451](https://github.com/sgl-project/sglang/pull/57451) — [Feat] [AMD] profiler: Support rocprofv3 --selected-regions via roctxProfilerResume/Pause (#57451)
- **2026-12-13** [`2b868ee863`](https://github.com/sgl-project/sglang/commit/2b868ee863) [#57182](https://github.com/sgl-project/sglang/pull/57182) — [Refactor] kvcache: Keep linear-attention verify scratch in request entries (#57182)
- **2026-12-12** [`f157ba0e4b`](https://github.com/sgl-project/sglang/commit/f157ba0e4b) [#56131](https://github.com/sgl-project/sglang/pull/56131) — [Refactor] pd: Parse Mori legacy control messages into typed structs (#56131)
- **2026-12-12** [`3224819f6d`](https://github.com/sgl-project/sglang/commit/3224819f6d) [#50797](https://github.com/sgl-project/sglang/pull/50797) — [Fix] [AMD] quark: enable MiniMax-M3.1-Flash-Quark-MXFP4 on gfx942 (#50797)
- **2026-12-12** [`419849d390`](https://github.com/sgl-project/sglang/commit/419849d390) [#44103](https://github.com/sgl-project/sglang/pull/44103) — [Perf] [AMD] linear-attn: Add a fused FlyDSL GDN prefill backend (#44103)
- **2026-12-12** [`494ac2d62d`](https://github.com/sgl-project/sglang/commit/494ac2d62d) [#57422](https://github.com/sgl-project/sglang/pull/57422) — [Refactor] benchmark: Split server_traffic and pass its options as TrafficArgs (#57422)
- **2026-12-12** [`1338c00c09`](https://github.com/sgl-project/sglang/commit/1338c00c09) [#57374](https://github.com/sgl-project/sglang/pull/57374) — [Fix] ci: Install NIXL 1.5.2, which ships a Torch 2.15 NixlEP build (#57374)
- **2026-12-12** [`10190bf3cd`](https://github.com/sgl-project/sglang/commit/10190bf3cd) [#51401](https://github.com/sgl-project/sglang/pull/51401) — [Fix] disaggregation: Allow destination-side state elision only for DSA in the NIXL and Mori backends (#51401)
- **2026-12-12** [`5b7e0b17a0`](https://github.com/sgl-project/sglang/commit/5b7e0b17a0) [#56443](https://github.com/sgl-project/sglang/pull/56443) — [Perf] [AMD] dsa: Prefill indexer top-k without the logits matrix on gfx950 (#56443)
- **2026-12-11** [`d8fff3be2b`](https://github.com/sgl-project/sglang/commit/d8fff3be2b) [#49506](https://github.com/sgl-project/sglang/pull/49506) — [Perf] [AMD] carv2: Fused all-reduce + add + RMSNorm for custom all-reduce v2 (#49506)
- **2026-12-11** [`2bff9ed863`](https://github.com/sgl-project/sglang/commit/2bff9ed863) [#54692](https://github.com/sgl-project/sglang/pull/54692) — [Feat] model: Add core Day-0 support for Amazon Ergo (#54692)
- **2026-12-11** [`4d61ebf5d6`](https://github.com/sgl-project/sglang/commit/4d61ebf5d6) [#56750](https://github.com/sgl-project/sglang/pull/56750) — [Fix] [AMD] linear-attn: Reject aiter verify for ReplaySSM spec before the Mamba2 model check (#56750)
- **2026-12-11** [`dfa21bf934`](https://github.com/sgl-project/sglang/commit/dfa21bf934) [#55822](https://github.com/sgl-project/sglang/pull/55822) — [Test] [AMD] lingbot-vla: Expect the CI step override in the LingBot-VLA-2.0 test (#55822)
- **2026-12-11** [`dc392032c2`](https://github.com/sgl-project/sglang/commit/dc392032c2) [#57247](https://github.com/sgl-project/sglang/pull/57247) — [Fix] [AMD] dflash: Skip the SWA draft verify path for MLA drafts (#57247)
- **2026-12-11** [`1658bf8ec6`](https://github.com/sgl-project/sglang/commit/1658bf8ec6) [#56551](https://github.com/sgl-project/sglang/pull/56551) — [Perf] [AMD] moe: Sort Kimi-K3 A8W4 routes with an in-tree counting sort on gfx950 (#56551)
- **2026-12-11** [`07404dbaa1`](https://github.com/sgl-project/sglang/commit/07404dbaa1) [#56812](https://github.com/sgl-project/sglang/pull/56812) — [CI] [AMD] agentx: Translate options removed in SGLang 1.0 from InferenceX recipes (#56812)
- **2026-12-11** [`23288252ab`](https://github.com/sgl-project/sglang/commit/23288252ab) [#57025](https://github.com/sgl-project/sglang/pull/57025) — [CI] [AMD] agentx: Sync nightly recipes with InferenceX main (#57025)
- **2026-12-11** [`9f2ac72f7e`](https://github.com/sgl-project/sglang/commit/9f2ac72f7e) [#56813](https://github.com/sgl-project/sglang/pull/56813) — [CI] [AMD] qwen3.5: Expect BF16 GDN in_proj packing for qwen4_exp on ROCm (#56813)
- **2026-12-11** [`1af5a28fe1`](https://github.com/sgl-project/sglang/commit/1af5a28fe1) [#56200](https://github.com/sgl-project/sglang/pull/56200) — [Test] [AMD] multimodal-gen: Patch the real DiffGenerator in ComfyUI tests so the CLI prompt tests stay isolated (#56200)
- **2026-12-11** [`1d29967a41`](https://github.com/sgl-project/sglang/commit/1d29967a41) [#55634](https://github.com/sgl-project/sglang/pull/55634) — [CI] [AMD] nightly-benchmark: Add DeepSeek-V4-Pro to the fixed-length bench on MI35x (#55634)
- **2026-12-10** [`c969aeb255`](https://github.com/sgl-project/sglang/commit/c969aeb255) [#55432](https://github.com/sgl-project/sglang/pull/55432) — [CI] docker: Make docker/Dockerfile the CUDA 13.4 image and remove Dockerfile.cu134 (#55432)
- **2026-12-10** [`67e6fd6d6e`](https://github.com/sgl-project/sglang/commit/67e6fd6d6e) [#31604](https://github.com/sgl-project/sglang/pull/31604) — [Feat] [AMD] deepseek: Add SGLANG_USE_MLA_ABSORB_BF16 to keep MLA-absorb weights in BF16 (#31604)
- **2026-12-10** [`882576b31b`](https://github.com/sgl-project/sglang/commit/882576b31b) [#51372](https://github.com/sgl-project/sglang/pull/51372) — [Chore] deps: Upgrade to Torch 2.15 and CUDA 13.4 (#51372)
- **2026-12-10** [`a2aee1455e`](https://github.com/sgl-project/sglang/commit/a2aee1455e) [#57096](https://github.com/sgl-project/sglang/pull/57096) — [Fix] [AMD] test: Stub model_config_of in test_replayssm_spec_rejects_aiter_verify (#57096)
- **2026-12-10** [`e93799b164`](https://github.com/sgl-project/sglang/commit/e93799b164) [#56537](https://github.com/sgl-project/sglang/pull/56537) — [Perf] [AMD] dsa: fold the DCP top-k localize-compact into the global select on gfx950 (#56537)
- **2026-12-10** [`7cf4c3056b`](https://github.com/sgl-project/sglang/commit/7cf4c3056b) [#57101](https://github.com/sgl-project/sglang/pull/57101) — [Fix] [AMD] dsa: Pass hidden states on the ROCm fused-fp8 prefill graph path (#57101)
- **2026-12-10** [`3eb140dada`](https://github.com/sgl-project/sglang/commit/3eb140dada) [#56547](https://github.com/sgl-project/sglang/pull/56547) — [Perf] [AMD] dsa: Address gfx950 sparse MLA KV rows with 64-bit offsets (#56547)
- **2026-12-10** [`616596fc52`](https://github.com/sgl-project/sglang/commit/616596fc52) [#55894](https://github.com/sgl-project/sglang/pull/55894) — [CI] [AMD] nightly-benchmark: Run AgentX on even days and the fixed-length bench on odd days (#55894)
- **2026-12-10** [`a67e24ca8e`](https://github.com/sgl-project/sglang/commit/a67e24ca8e) [#52590](https://github.com/sgl-project/sglang/pull/52590) — [Feat] ernie55: Add FlashIndexer head selection and a HALOps prefill indexer top-k (#52590)
- **2026-12-10** [`d72de41a25`](https://github.com/sgl-project/sglang/commit/d72de41a25) [#41573](https://github.com/sgl-project/sglang/pull/41573) — [Fix] [AMD] mimo-v2.6: Enable MXFP4 on ROCm (#41573)
- **2026-12-10** [`2491bea7e1`](https://github.com/sgl-project/sglang/commit/2491bea7e1) [#53042](https://github.com/sgl-project/sglang/pull/53042) — [Perf] [AMD] diffusion: Run ROCm Wan VAE Conv3d as native BF16 conv3d behind SGLANG_ROCM_VAE_NATIVE_CONV3D (#53042)
- **2026-12-10** [`6b8d7abc8f`](https://github.com/sgl-project/sglang/commit/6b8d7abc8f) [#53047](https://github.com/sgl-project/sglang/pull/53047) — [Perf] [AMD] diffusion: Route Wan BF16 head-dim-128 attention to MHA v4 on ROCm behind SGLANG_ROCM_MHA_V4 (#53047)
- **2026-12-10** [`77f984935d`](https://github.com/sgl-project/sglang/commit/77f984935d) [#53044](https://github.com/sgl-project/sglang/pull/53044) — [Perf] [AMD] diffusion: Add opt-in FP32 Triton LayerNorm scale/shift for Wan on ROCm behind SGLANG_ROCM_TRITON_NORM_SCALE_SHIFT (#53044)
- **2026-12-10** [`a9dfc0254f`](https://github.com/sgl-project/sglang/commit/a9dfc0254f) [#55629](https://github.com/sgl-project/sglang/pull/55629) — [CI] [AMD] amd-ci: Print pip freeze in every job log (#55629)
- **2026-12-10** [`57ef52f8e4`](https://github.com/sgl-project/sglang/commit/57ef52f8e4) [#56967](https://github.com/sgl-project/sglang/pull/56967) — [Doc] [AMD] cookbook: Align DeepSeek-V4.1-Flash MI355X AgentX with InferenceX #5503 (#56967)
- **2026-12-10** [`223c101b9f`](https://github.com/sgl-project/sglang/commit/223c101b9f) [#46648](https://github.com/sgl-project/sglang/pull/46648) — [Perf] [AMD] DFlash: draft split-KV sliding-window verify kernel (#46648)
- **2026-12-10** [`4014bb8b69`](https://github.com/sgl-project/sglang/commit/4014bb8b69) [#48173](https://github.com/sgl-project/sglang/pull/48173) — [Feat] [AMD] diffusion: Add MXFP6 and A6W4 online GEMM quantization (#48173)
- **2026-12-10** [`8cdbb83329`](https://github.com/sgl-project/sglang/commit/8cdbb83329) [#47477](https://github.com/sgl-project/sglang/pull/47477) — [Perf] [AMD] diffusion: Use the AITER one-sequence batch path on gfx942 (#47477)
- **2026-12-10** [`c00c79d25e`](https://github.com/sgl-project/sglang/commit/c00c79d25e) [#53424](https://github.com/sgl-project/sglang/pull/53424) — [Perf] [AMD] dsa: Enable --enable-dsa-fp4-indexer on DCP1 for gfx950 (#53424)
- **2026-12-10** [`c869218db4`](https://github.com/sgl-project/sglang/commit/c869218db4) [#56590](https://github.com/sgl-project/sglang/pull/56590) — [Fix] disaggregation: Keep MHA KV on its layers when prefill PP stages are uneven (#56590)
- **2026-12-10** [`fc493fa195`](https://github.com/sgl-project/sglang/commit/fc493fa195) [#54413](https://github.com/sgl-project/sglang/pull/54413) — [Fix] [AMD] disaggregation: Reject mismatched QSA pending-ring layouts in MORI (#54413)
- **2026-12-10** [`3079fec214`](https://github.com/sgl-project/sglang/commit/3079fec214) [#56828](https://github.com/sgl-project/sglang/pull/56828) — [CI] docker: Build the blackwell CI image for amd64 as well as arm64 (#56828)
- **2026-12-10** [`1238600b4d`](https://github.com/sgl-project/sglang/commit/1238600b4d) [#56564](https://github.com/sgl-project/sglang/pull/56564) — [Fix] [AMD] muse-spark: Serve Muse Spark on MI455X (gfx1250) without launch-script environment (#56564)
- **2026-12-09** [`ed0996eca6`](https://github.com/sgl-project/sglang/commit/ed0996eca6) [#55475](https://github.com/sgl-project/sglang/pull/55475) — [Fix] [AMD] jit: Fall back to rocminfo for compile targets (#55475)
- **2026-12-09** [`a7771e894d`](https://github.com/sgl-project/sglang/commit/a7771e894d) [#55088](https://github.com/sgl-project/sglang/pull/55088) — [Perf] [AMD] deepseek-v4.1: Default decoder SWA bounded replay on for PD prefill on ROCm (#55088)
- **2026-12-09** [`eb0cca77ce`](https://github.com/sgl-project/sglang/commit/eb0cca77ce) [#56770](https://github.com/sgl-project/sglang/pull/56770) — [Doc] [AMD] cookbook: Move the GLM-5.2 MI355X AgentX recipe to the rocm724-mi35x-20261202 and put DCP4 on HiCache (#56770)
- **2026-12-09** [`2814608a6c`](https://github.com/sgl-project/sglang/commit/2814608a6c) [#56689](https://github.com/sgl-project/sglang/pull/56689) — [Fix] qwen4_exp: Read the AITER switch through use_aiter() (#56689)
- **2026-12-09** [`ab364a0258`](https://github.com/sgl-project/sglang/commit/ab364a0258) [#49286](https://github.com/sgl-project/sglang/pull/49286) — [Fix] [AMD] quark: do not declare the MiniMax-M3 TP8 MoE pad to CK-Tile (#49286)
- **2026-12-09** [`e2eceb4f8c`](https://github.com/sgl-project/sglang/commit/e2eceb4f8c) [#56638](https://github.com/sgl-project/sglang/pull/56638) — [Fix] hyperconnection: Import is_hip (#56638)
- **2026-12-09** [`8e172904b7`](https://github.com/sgl-project/sglang/commit/8e172904b7) [#55193](https://github.com/sgl-project/sglang/pull/55193) — [Perf] [AMD] qwen4-exp: Qwen4 Day0-4 Pack the BF16 GDN input projections and take tuned row-major small-M GEMMs on gfx950 (#55193)
- **2026-12-09** [`1ad788da80`](https://github.com/sgl-project/sglang/commit/1ad788da80) [#55192](https://github.com/sgl-project/sglang/pull/55192) — [Perf] [AMD] mrope: Qwen4 Day0-3 Rotate 1-D text positions with the fused M-RoPE kernel on HIP (#55192)
- **2026-12-09** [`6dbf1218c6`](https://github.com/sgl-project/sglang/commit/6dbf1218c6) [#55191](https://github.com/sgl-project/sglang/pull/55191) — [Perf] [AMD] hyperconnection: Qwen4 Day0-2 Fuse the HC combine with the next per-branch norm, and a BLAS prefill mix, on HIP (#55191)
- **2026-12-09** [`77efa09113`](https://github.com/sgl-project/sglang/commit/77efa09113) [#55190](https://github.com/sgl-project/sglang/pull/55190) — [Perf] [AMD] qsa: Qwen4 Day0-1 Split-K sparse decode and verify attention that reads the KV pool in place on HIP (#55190)
- **2026-12-09** [`170a88755a`](https://github.com/sgl-project/sglang/commit/170a88755a) [#55412](https://github.com/sgl-project/sglang/pull/55412) — [Fix] [AMD] docker: Bump TileLang to v0.1.14 for its HIP stub device-properties fix (#55412)
- **2026-12-09** [`e27e2328d7`](https://github.com/sgl-project/sglang/commit/e27e2328d7) [#48893](https://github.com/sgl-project/sglang/pull/48893) — [Perf] [AMD] attention: fused prefix K and FP8 MLA prefill attention via ASM FMHA on gfx1250 (#48893)
- **2026-12-09** [`93b812f0df`](https://github.com/sgl-project/sglang/commit/93b812f0df) [#56364](https://github.com/sgl-project/sglang/pull/56364) — [Doc] cookbook: Restore the Qwen3.8-Flash-Next Mintlify preview (#56364)
- **2026-12-09** [`9936ae103f`](https://github.com/sgl-project/sglang/commit/9936ae103f) [#55848](https://github.com/sgl-project/sglang/pull/55848) — [CI] [AMD] nightly: Drop the MI35x Qwen3.5 FP8 perf step covered by the fixed-length bench (#55848)
- **2026-12-09** [`5e2f86e180`](https://github.com/sgl-project/sglang/commit/5e2f86e180) [#55133](https://github.com/sgl-project/sglang/pull/55133) — [Perf] [AMD] muse-spark: Use the BM32 BN64 verify tile for the BF16 MoE layers up to 320 rows (#55133)
- **2026-12-08** [`b547666ddf`](https://github.com/sgl-project/sglang/commit/b547666ddf) [#50272](https://github.com/sgl-project/sglang/pull/50272) — [Fix] DSV4: count folded encoder-SWA replay rows in the prefill-graph DP vote (#50272)
- **2026-12-08** [`09cd93015a`](https://github.com/sgl-project/sglang/commit/09cd93015a) [#56287](https://github.com/sgl-project/sglang/pull/56287) — [Chore] [AMD] monokernels: Pin sgl-amd-mono at db7d6606 (#56287)
- **2026-12-08** [`9ac41e0a05`](https://github.com/sgl-project/sglang/commit/9ac41e0a05) [#53054](https://github.com/sgl-project/sglang/pull/53054) — [Fix] [AMD] attention: guard None custom_mask in aiter CUDA-graph verify (DSpark MLA+TP) (#53054)
- **2026-12-08** [`9dc135a266`](https://github.com/sgl-project/sglang/commit/9dc135a266) [#55243](https://github.com/sgl-project/sglang/pull/55243) — [Doc] [AMD] cookbook: Fix the Qwen4-35B-A3B AMD image tag and Docker launch notes (#55243)
- **2026-12-08** [`a058e010f8`](https://github.com/sgl-project/sglang/commit/a058e010f8) [#55520](https://github.com/sgl-project/sglang/pull/55520) — [Fix] [AMD] dsa: Use two pipeline stages for DCP sparse MLA decode on Triton 3.9 (#55520)
- **2026-12-08** [`f83de775b3`](https://github.com/sgl-project/sglang/commit/f83de775b3) [#49563](https://github.com/sgl-project/sglang/pull/49563) — [Perf] [AMD] dsv4: Decoder tail graphs and any-context breakable prefill graph for V4.1 on HIP (#49563)
- **2026-12-08** [`83f2bd6a54`](https://github.com/sgl-project/sglang/commit/83f2bd6a54) [#56171](https://github.com/sgl-project/sglang/pull/56171) — [Doc] [AMD] cookbook: Add single-GPU Qwen3.8-Flash-Next FP8 AgentX recipe on MI355X (#56171)
- **2026-12-08** [`8e7ea124dd`](https://github.com/sgl-project/sglang/commit/8e7ea124dd) [#53023](https://github.com/sgl-project/sglang/pull/53023) — [Perf] [AMD] dsv41: Faster prefill small kernels (SwiGLU MXFP8, indexer top-k, MXFP8 quant) (#53023)
- **2026-12-08** [`17cd3ac37d`](https://github.com/sgl-project/sglang/commit/17cd3ac37d) [#52770](https://github.com/sgl-project/sglang/pull/52770) — [Perf] [AMD] dsv41: Scheduler-side engram row staging on HIP (#52770)
- **2026-12-08** [`eca8f5490d`](https://github.com/sgl-project/sglang/commit/eca8f5490d) [#51268](https://github.com/sgl-project/sglang/pull/51268) — [Perf] [AMD] dsv41: Sparse attention on aiter opus for the V41_NEW KV layout (4/5) (#51268)
- **2026-12-08** [`220ab4cbb3`](https://github.com/sgl-project/sglang/commit/220ab4cbb3) [#51267](https://github.com/sgl-project/sglang/pull/51267) — [Perf] [AMD] dsv41: Run the gfx950 mHC boundary as one aiter FlyDSL mega-mHC launch (3/5) (#51267)
- **2026-12-08** [`e17d12107e`](https://github.com/sgl-project/sglang/commit/e17d12107e) [#46786](https://github.com/sgl-project/sglang/pull/46786) — [Fix] [AMD] deterministic: Use one partition in the MiniMax Gluon sparse prefill (#46786)
- **2026-12-08** [`0d040b10b6`](https://github.com/sgl-project/sglang/commit/0d040b10b6) [#50099](https://github.com/sgl-project/sglang/pull/50099) — [Perf] [AMD] deterministic: Allow AITER MLA decode on gfx950 with a fixed KV split count (#50099)
- **2026-12-08** [`878e6f1f43`](https://github.com/sgl-project/sglang/commit/878e6f1f43) [#54921](https://github.com/sgl-project/sglang/pull/54921) — [Perf] [AMD] muse-spark/moe: Pick faster routed-expert MoE tiles for EP4 verify and BF16 prefill on gfx950 (Hyperloom) (#54921)
- **2026-12-08** [`9241f85d05`](https://github.com/sgl-project/sglang/commit/9241f85d05) [#55633](https://github.com/sgl-project/sglang/pull/55633) — [CI] [AMD] nightly-benchmark: Add MiniMax-M3 to the fixed-length bench on MI35x (#55633)
- **2026-12-08** [`da2ffad944`](https://github.com/sgl-project/sglang/commit/da2ffad944) [#56102](https://github.com/sgl-project/sglang/pull/56102) — [Chore] srt: Remove unread module variables and fix test patches that reach nothing (#56102)
- **2026-12-08** [`51d9f3de38`](https://github.com/sgl-project/sglang/commit/51d9f3de38) [#56104](https://github.com/sgl-project/sglang/pull/56104) — [Doc] [AMD] cookbook: Update Muse Spark Open MI355X AgentX recipe to the 1205 image (#56104)

### Open Issues mentioning ROCm / AMD

| # | Title | Labels | Updated |
|---|-------|--------|---------|
| [#42752](https://github.com/sgl-project/sglang/issues/42752) | [CI] Flaky tests and CI infrastructure failures seen while babysitting | — | 2026-12-15 |
| [#17050](https://github.com/sgl-project/sglang/issues/17050) | [Tracking] CI Test Failures and Fixes | — | 2026-12-15 |
| [#45847](https://github.com/sgl-project/sglang/issues/45847) | [Failure Tracker] PR Test (AMD) | ci-failure-tracker | 2026-12-15 |
| [#53151](https://github.com/sgl-project/sglang/issues/53151) | [Feature] Ahead-of-Time (AOT) Pinned Prefix Caching via KV-Cartridges  | — | 2026-12-15 |
| [#52982](https://github.com/sgl-project/sglang/issues/52982) | [RFC] Upstream reusable SGLang changes from slime's rollout patches | — | 2026-12-15 |
| [#57311](https://github.com/sgl-project/sglang/issues/57311) | [NVIDIA] Qwen4-35B-A3B Blackwell Perf Tracking | — | 2026-12-15 |
| [#58193](https://github.com/sgl-project/sglang/issues/58193) | [Bug] Signed int32 pointer-offset overflow in _silu_and_mul_clamp_kern | — | 2026-12-15 |
| [#58192](https://github.com/sgl-project/sglang/issues/58192) | [Bug] Signed int32 pointer-offset overflow in _gemma_rmsnorm_kernel an | — | 2026-12-15 |
| [#58190](https://github.com/sgl-project/sglang/issues/58190) | [Bug] Signed int32 pointer-offset overflow in _qk_norm_kernel (rocm_mu | — | 2026-12-15 |
| [#58178](https://github.com/sgl-project/sglang/issues/58178) | [Bug] Signed int32 pointer-offset overflow in concat_and_cast_mha_k_ke | — | 2026-12-14 |
| [#58140](https://github.com/sgl-project/sglang/issues/58140) | [Bug] Signed int32 pointer-offset overflow in fused QK Gemma RMSNorm T | — | 2026-12-14 |
| [#50083](https://github.com/sgl-project/sglang/issues/50083) | [Tracking] Deterministic inference for GLM-5.3 on AMD MI350X / MI355X | — | 2026-12-14 |
| [#50241](https://github.com/sgl-project/sglang/issues/50241) | [Tracking] Deterministic inference on AMD Instinct MI350X / MI355X (gf | — | 2026-12-14 |
| [#58049](https://github.com/sgl-project/sglang/issues/58049) | [NPU] Follow-up: align FP8 SwiGLU clamp-before-SiLU and move npu_clipp | — | 2026-12-14 |
| [#42508](https://github.com/sgl-project/sglang/issues/42508) | [Bug] Scheduler aborts with `double free or corruption` inside the idl | — | 2026-12-14 |
| [#37519](https://github.com/sgl-project/sglang/issues/37519) | [Roadmap][Feature] Support T-Head PPU | highest-priority | 2026-12-14 |
| [#57944](https://github.com/sgl-project/sglang/issues/57944) | [Bug] hicache/kvcr: use-after-close race between close() and in-flight | — | 2026-12-14 |
| [#50943](https://github.com/sgl-project/sglang/issues/50943) | [Roadmap] Unified weight snapshot loading: weight cache, R-Fork and st | — | 2026-12-14 |
| [#50336](https://github.com/sgl-project/sglang/issues/50336) | [RFC] Optimizing Large-Scale MoE Inference with Multi-GPU Partial Expe | — | 2026-12-14 |
| [#57333](https://github.com/sgl-project/sglang/issues/57333) | [Perf] cookbook: SM120 MTP recipes omit --linear-attn-verify-backend t | — | 2026-12-14 |

## Summary by Component

| Component | Commits |
|-----------|:-------:|
| Attention / FlashInfer | 170 |
| Multimodal | 95 |
| MoE / Expert Parallel | 74 |
| Prefill / Decode Disaggregation | 64 |
| KV Cache / Memory | 45 |
| Other | 43 |
| Scheduler / Batching | 22 |
| Tensor / Data Parallel | 21 |
| ROCm / AMD | 20 |
| Quantization | 18 |
| Models | 17 |
| Triton / Kernels | 17 |
| CI / Build | 16 |
| Speculative Decoding | 9 |
| Docs / Examples | 8 |
| LoRA | 7 |
| Serving / API | 7 |
| Structured Output | 5 |

## Attention / FlashInfer  (170 commits)

- **2026-12-15** [`0080846696`](https://github.com/sgl-project/sglang/commit/0080846696) [#57726](https://github.com/sgl-project/sglang/pull/57726)
  [Fix] ci: Give each FlashInfer version its own stable source directory (#57726)
  _Files: `scripts/ci/cuda/ci_install_dependency.sh`_
- **2026-12-15** [`1a2e9b562a`](https://github.com/sgl-project/sglang/commit/1a2e9b562a) [#56370](https://github.com/sgl-project/sglang/pull/56370)
  [Doc] [CPU] cookbook: add Intel Xeon CPU recipes for GLM-4.5V/4.6V, DeepSeek-V3.1, Kimi-K2, and MiMo-V2-Flash (#56370)
  _Files: `docs/src/snippets/autoregressive/deepseek-v31-deployment.jsx`, `docs/src/snippets/autoregressive/glm-45v-deployment.jsx`, `docs/src/snippets/autoregressive/glm-46v-deployment.jsx`, `docs/src/snippets/autoregressive/glm-glyph-deployment.jsx` _+3 more__
- **2026-12-15** [`c03fd0a80e`](https://github.com/sgl-project/sglang/commit/c03fd0a80e) [#51203](https://github.com/sgl-project/sglang/pull/51203)
  [Feat] [NPU] dsv4: Support prefill graph context limits (#51203)
  _Files: `python/sglang/srt/hardware_backend/npu/attention/ascend_dsv4_backend.py`, `python/sglang/srt/hardware_backend/npu/attention/dsv4_prefill_graph.py`, `test/registered/unit/npu/graph_runner/test_dsv4_prefill_graph_metadata.py`, `test/registered/unit/npu/test_dsv4_prefill_max_context.py`_
- **2026-12-15** [`4852556f65`](https://github.com/sgl-project/sglang/commit/4852556f65) [#51984](https://github.com/sgl-project/sglang/pull/51984)
  [Perf] nemotron_h: Precompile Mamba2 prefill kernels before serving (#51984)
  _Files: `python/sglang/srt/layers/attention/mamba/mamba2_precompile.py`, `python/sglang/srt/models/nano_nemotron_vl.py`, `python/sglang/srt/models/nemotron_h.py`, `test/registered/unit/layers/attention/mamba/test_mamba2_precompile.py`_
- **2026-12-15** [`27b19af58a`](https://github.com/sgl-project/sglang/commit/27b19af58a) [#58038](https://github.com/sgl-project/sglang/pull/58038)
  [Fix] [NPU] logits: Skip the fused attention TP logits cast on Ascend (#58038)
  _Files: `python/sglang/srt/layers/logits_processor.py`_
- **2026-12-15** [`01f789fa27`](https://github.com/sgl-project/sglang/commit/01f789fa27) [#58214](https://github.com/sgl-project/sglang/pull/58214)
  [Fix] spec: Default DFlash use_hc so __init__-free test models load and forward (#58214)
  _Files: `python/sglang/srt/models/dflash.py`_
- **2026-12-15** [`a793c21eef`](https://github.com/sgl-project/sglang/commit/a793c21eef) [#55684](https://github.com/sgl-project/sglang/pull/55684)
  [Feat] kv-cache: Add the fp4_e4m3_block16 KV cache for Qwen4 QSA (#55684)
  _Files: `docs/src/snippets/configs/Qwen/qwen4.jsx`, `python/sglang/kernels/ops/attention/dsv4/fp4_rope_fake_quant.py`, `python/sglang/kernels/ops/elementwise/elementwise.py`, `python/sglang/kernels/ops/quantization/fp4_compressed_kv.py` _+19 more__
- **2026-12-14** [`7b666974be`](https://github.com/sgl-project/sglang/commit/7b666974be) [#55468](https://github.com/sgl-project/sglang/pull/55468)
  [Feat] spec: DMTP (native MTP T1 + dual-anchor DFlash2) for Qwen4 (#55468)
  _Files: `python/sglang/srt/arg_groups/speculative_hook.py`, `python/sglang/srt/model_executor/pool_configurator.py`, `python/sglang/srt/models/dflash.py`, `python/sglang/srt/models/qwen4_exp.py` _+9 more__
- **2026-12-14** [`028699542e`](https://github.com/sgl-project/sglang/commit/028699542e) [#57916](https://github.com/sgl-project/sglang/pull/57916)
  [Doc] cookbook: Add CUDA IPC transport to GLM-5.3-Flash with its measured TTFT and KV cost (#57916)
  _Files: `docs/cookbook/autoregressive/GLM/GLM-5.3-Flash.mdx`, `docs/src/snippets/configs/zai-org/glm-5.3-flash.jsx`_
- **2026-12-14** [`ffa9da9355`](https://github.com/sgl-project/sglang/commit/ffa9da9355) [#54200](https://github.com/sgl-project/sglang/pull/54200)
  [Fix] [AMD] minimax: Stop the qk-norm/RoPE cache kernel from compiling per batch shape (#54200)
  _Files: `python/sglang/kernels/ops/attention/minimax_m3_qk_norm_rope.py`, `test/registered/kernels/ops/attention/test_minimax_m3_qk_norm_rope.py`_
- **2026-12-14** [`951b58708b`](https://github.com/sgl-project/sglang/commit/951b58708b) [#58108](https://github.com/sgl-project/sglang/pull/58108)
  [Doc] cookbook: Add DeepSeek V4.1 Flash 1214 variant (#58108)
  _Files: `docs/src/snippets/configs/deepseek-ai/deepseek-v4_1.jsx`, `python/sglang/cli/_commands/deepseek-ai--DeepSeek-V4.1-Flash-1214.json`_
- **2026-12-14** [`47b86404ae`](https://github.com/sgl-project/sglang/commit/47b86404ae) [#57555](https://github.com/sgl-project/sglang/pull/57555)
  [Perf] diffusion: Overlap Qwen-Image 2.1 projections with two-rank Ulysses exchanges on SM120 (#57555)
  _Files: `python/sglang/multimodal_gen/runtime/layers/attention/layer.py`, `python/sglang/multimodal_gen/runtime/models/dits/qwen_image21.py`, `python/sglang/multimodal_gen/test/single_test_file/test_usp_replicated_parity_2_gpu.py`_
- **2026-12-14** [`19ce722510`](https://github.com/sgl-project/sglang/commit/19ce722510) [#49469](https://github.com/sgl-project/sglang/pull/49469)
  [Perf] SANA-Video: Compact Masked Cross Attention tokens with Dual Width BCG capture (#49469)
  _Files: `python/sglang/multimodal_gen/configs/pipeline_configs/sana_video.py`, `python/sglang/multimodal_gen/runtime/breakable_cuda_graph/model_padders/sana_video.py`, `python/sglang/multimodal_gen/runtime/breakable_cuda_graph/prompt_padding.py`, `python/sglang/multimodal_gen/runtime/pipelines/sana_video.py` _+3 more__
- **2026-12-14** [`18453132a0`](https://github.com/sgl-project/sglang/commit/18453132a0) [#57882](https://github.com/sgl-project/sglang/pull/57882)
  [Test] inkling: Fix the request-unit verify commit test after #57830 (#57882)
  _Files: `test/registered/kernels/ops/attention/test_inkling_checkpoint_indices.py`_
- **2026-12-14** [`1b2eb5b151`](https://github.com/sgl-project/sglang/commit/1b2eb5b151) [#54194](https://github.com/sgl-project/sglang/pull/54194)
  [Feat] sglang-processor: Render MiniMax-M3 image chats with one placeholder per image (#54194)
  _Files: `.agents/skills/processor-model-parity/SKILL.md`, `rust/sglang-processor/README.md`, `rust/sglang-processor/src/render/mod.rs`, `rust/sglang-processor/src/render/models/minimax_m3.rs` _+6 more__
- **2026-12-14** [`739cd531e4`](https://github.com/sgl-project/sglang/commit/739cd531e4) [#57621](https://github.com/sgl-project/sglang/pull/57621)
  [Refactor] mem_cache: Lay out fused drafts from their declared parts (#57621)
  _Files: `python/sglang/srt/mem_cache/kv/build.py`, `python/sglang/srt/mem_cache/kv/layout/base.py`, `python/sglang/srt/mem_cache/kv/layout/mha.py`, `python/sglang/srt/mem_cache/kv/layout/mla.py` _+31 more__
- **2026-12-14** [`b7d2241eeb`](https://github.com/sgl-project/sglang/commit/b7d2241eeb) [#57653](https://github.com/sgl-project/sglang/pull/57653)
  [Fix] attention: Launch linear-attention kernels with sequence-heads on grid axis 0 (#57653)
  _Files: `python/sglang/kernels/ops/attention/fla/chunk_delta_h.py`, `python/sglang/kernels/ops/attention/fla/fused_recurrent.py`, `python/sglang/kernels/ops/attention/fla/kda.py`, `python/sglang/kernels/ops/attention/linear/fused_kda_conv_recurrent_verify.py` _+2 more__
- **2026-12-14** [`f5d107c81d`](https://github.com/sgl-project/sglang/commit/f5d107c81d) [#53989](https://github.com/sgl-project/sglang/pull/53989)
  [Perf] vision: Prefer FA4 over the fused kernel on consumer Blackwell (SM120) (#53989)
  _Files: `docs/cookbook/autoregressive/Qwen/Qwen3-VL.mdx`, `python/sglang/srt/layers/attention/vision.py`, `test/registered/unit/layers/attention/test_vision_backend_selection.py`_
- **2026-12-14** [`1699a939fa`](https://github.com/sgl-project/sglang/commit/1699a939fa) [#56906](https://github.com/sgl-project/sglang/pull/56906)
  [Chore] deps: Bump FlashInfer to 0.7.7 (#56906)
  _Files: `docker/Dockerfile`, `python/pyproject.toml`, `python/sglang/srt/entrypoints/engine.py`, `test/registered/kernels/ops/attention/test_dsa_prims_ts.py`_
- **2026-12-14** [`f6828b43ce`](https://github.com/sgl-project/sglang/commit/f6828b43ce) [#46906](https://github.com/sgl-project/sglang/pull/46906)
  [Feat] dflash: Support Bolt E4B NVFP4 DFlash checkpoints (#46906)
  _Files: `python/sglang/srt/models/dflash.py`, `python/sglang/srt/speculative/dflash_utils.py`, `python/sglang/srt/speculative/dflash_worker_v2.py`, `test/registered/unit/spec/test_dflash_config.py` _+3 more__
- **2026-12-14** [`efdd36da64`](https://github.com/sgl-project/sglang/commit/efdd36da64) [#57830](https://github.com/sgl-project/sglang/pull/57830)
  [Fix] mem_cache: Keep padded verify scratch off the other sub-pools' sink rows (#57830)
  _Files: `python/sglang/srt/layers/attention/hybrid_linear_attn_backend.py`, `python/sglang/srt/layers/attention/linear/inkling_sconv_backend.py`, `python/sglang/srt/layers/attention/linear/utils.py`, `python/sglang/srt/mem_cache/kv/alloc/band.py` _+9 more__
- **2026-12-14** [`26628be03e`](https://github.com/sgl-project/sglang/commit/26628be03e) [#54381](https://github.com/sgl-project/sglang/pull/54381)
  [Refactor] dspark: Remove optimizations owned by the NVIDIA megakernel (#54381)
  _Files: `docs/src/snippets/agentx/deepseek-ai/deepseek-v4_1.jsx`, `python/sglang/kernels/ops/speculative/dspark/stage_commit.py`, `python/sglang/kernels/ops/speculative/dspark/static_accept_tail.py`, `python/sglang/srt/environ.py` _+26 more__
- **2026-12-13** [`42783e2dfa`](https://github.com/sgl-project/sglang/commit/42783e2dfa) [#51604](https://github.com/sgl-project/sglang/pull/51604)
  [Perf] dspark: Split the eager verify accept over a TP2 group, keep verify logits as vocab shards (#51604)
  _Files: `python/sglang/kernels/ops/speculative/dspark/dspark_accept.py`, `python/sglang/srt/layers/logits_processor.py`, `python/sglang/srt/speculative/dflash_utils.py`, `test/registered/unit/spec/test_dspark_greedy_draft_accept.py`_
- **2026-12-13** [`3bf34c4c2a`](https://github.com/sgl-project/sglang/commit/3bf34c4c2a) [#51053](https://github.com/sgl-project/sglang/pull/51053)
  [Perf] spec: add a tiled GDN ReplaySSM compact commit (#51053)
  _Files: `python/sglang/kernels/ops/attention/linear/gdn_replayssm_spec_decode.py`, `test/registered/attention/unittests/gdn/test_gdn_replayssm_tiled_commit.py`, `test/registered/unit/spec/test_ngram_mamba_verify_update.py`_
- **2026-12-13** [`4e27c7564d`](https://github.com/sgl-project/sglang/commit/4e27c7564d) [#51062](https://github.com/sgl-project/sglang/pull/51062)
  [Perf] hicache: run the per-layer HiCache KV load on a configurable CTA quota (#51062)
  _Files: `python/sglang/kernels/ops/kvcache/hicache.py`, `python/sglang/srt/environ.py`, `python/sglang/srt/mem_cache/pool_host/mha.py`, `test/registered/unit/mem_cache/test_hicache_staged_write_back_dispatch.py`_
- **2026-12-13** [`151b85ded4`](https://github.com/sgl-project/sglang/commit/151b85ded4) [#57689](https://github.com/sgl-project/sglang/pull/57689)
  [Fix] server-args: Preserve eager prefill headroom with DP attention (#57689)
  _Files: `python/sglang/srt/arg_groups/memory_hook.py`, `test/registered/unit/server_args/test_attn_dp_size.py`_
- **2026-12-13** [`2625ee05a9`](https://github.com/sgl-project/sglang/commit/2625ee05a9) [#57045](https://github.com/sgl-project/sglang/pull/57045)
  [Fix] kvcache: Skip reserved slot 0 writes in fused_fp8_qkv_kv_cache (#57045)
  _Files: `python/sglang/kernels/jit/csrc/attention/fused_fp8_qkv_kv_cache.cuh`, `python/sglang/kernels/ops/kvcache/fused_fp8_qkv_kv_cache.py`, `test/registered/kernels/benchmark/kvcache/bench_fused_fp8_qkv_kv_cache.py`, `test/registered/kernels/ops/kvcache/test_fused_fp8_qkv_kv_cache.py`_
- **2026-12-13** [`1b5b534b96`](https://github.com/sgl-project/sglang/commit/1b5b534b96) [#45554](https://github.com/sgl-project/sglang/pull/45554)
  [Doc] [NPU] deepseek-v4-flash/v4.1-flash: Document DSpark Compact and HiCache deployment (#45554)
  _Files: `docs/docs/hardware-platforms/ascend-npus/model-deployment/tutorials/deepseek_v4.1_flash.mdx`, `docs/docs/hardware-platforms/ascend-npus/model-deployment/tutorials/deepseek_v4_flash.mdx`_
- **2026-12-13** [`552113fe29`](https://github.com/sgl-project/sglang/commit/552113fe29) [#56818](https://github.com/sgl-project/sglang/pull/56818)
  [Perf] attention: Use constant split-loop bounds in Triton grouped decode when the loop runs once (#56818)
  _Files: `python/sglang/kernels/ops/attention/decode_attention.py`, `test/registered/attention/test_triton_attention_kernels.py`_
- **2026-12-13** [`a381ae1897`](https://github.com/sgl-project/sglang/commit/a381ae1897) [#56899](https://github.com/sgl-project/sglang/pull/56899)
  [Feat] deepseek-v4: Add compressor_ops plugin binding to low-ratio compression (#56899)
  _Files: `python/sglang/srt/layers/attention/deepseek_v4_backend.py`, `test/registered/attention/unittests/dsv4/test_dsv41_fused_compress.py`_
- **2026-12-13** [`5cabdacefb`](https://github.com/sgl-project/sglang/commit/5cabdacefb) [#54178](https://github.com/sgl-project/sglang/pull/54178)
  [Feat] [AMD] dsa: Add MXFP4 latent KV encoder and Triton sparse MLA readers (#54178)
  _Files: `python/sglang/kernels/ops/attention/dsa/triton_sparse_mla.py`, `python/sglang/kernels/ops/attention/dsa/triton_sparse_mla_decode.py`, `python/sglang/kernels/ops/kvcache/__init__.py`, `python/sglang/kernels/ops/kvcache/dsa_quant_mxfp4.py` _+1 more__
- **2026-12-13** [`c203e3963c`](https://github.com/sgl-project/sglang/commit/c203e3963c) [#57484](https://github.com/sgl-project/sglang/pull/57484)
  [Fix] [NPU] deterministic: Align flash attention import with renamed operator package (#57484)
  _Files: `python/sglang/srt/hardware_backend/npu/attention/ascend_backend.py`_
- **2026-12-13** [`073f64c318`](https://github.com/sgl-project/sglang/commit/073f64c318) [#52625](https://github.com/sgl-project/sglang/pull/52625)
  [Perf] [NVIDIA] nemotron_decision: Speed up packed reads on Blackwell (#52625)
  _Files: `python/sglang/srt/models/nemotron_decision.py`, `test/registered/kernels/ops/attention/test_nemotron_decision_packing.py`_
- **2026-12-13** [`bc7a52bfd9`](https://github.com/sgl-project/sglang/commit/bc7a52bfd9) [#51884](https://github.com/sgl-project/sglang/pull/51884)
  [Fix] gemma4: Scope FA4 image masks to sliding-window layers (#51884)
  _Files: `python/sglang/srt/layers/attention/flashattention_backend.py`, `python/sglang/srt/models/gemma4_mm.py`, `test/registered/attention/unittests/dense/test_fa3_fa4_hybrid.py`_
- **2026-12-13** [`af6ffb87aa`](https://github.com/sgl-project/sglang/commit/af6ffb87aa) [#55304](https://github.com/sgl-project/sglang/pull/55304)
  [Feat] cuda_graph: Capture MLA prefill graphs up to chunked_prefill_size under post-capture KV sizing (3/6) (#55304)
  _Files: `python/sglang/srt/arg_groups/memory_hook.py`, `test/registered/unit/server_args/test_server_args.py`_
- **2026-12-13** [`61ad57d8f5`](https://github.com/sgl-project/sglang/commit/61ad57d8f5) [#57585](https://github.com/sgl-project/sglang/pull/57585)
  [Refactor] mem_cache: Declare fused-draft layers as draft parts (#57585)
  _Files: `python/sglang/srt/mem_cache/kv/alloc/runner_ids.py`, `python/sglang/srt/mem_cache/kv/decl.py`, `python/sglang/srt/mem_cache/kv/layout/base.py`, `python/sglang/srt/mem_cache/kv/layout/mha.py` _+25 more__
- **2026-12-13** [`3be05b0654`](https://github.com/sgl-project/sglang/commit/3be05b0654) [#55303](https://github.com/sgl-project/sglang/pull/55303)
  [Feat] mem_cache: Support post-capture KV sizing for MLA and DSA KV pools (2/6) (#55303)
  _Files: `python/sglang/srt/arg_groups/overrides.py`, `python/sglang/srt/mem_cache/index_key_cache.py`, `python/sglang/srt/mem_cache/kv_cache_configurator.py`, `python/sglang/srt/mem_cache/memory_pool.py` _+9 more__
- **2026-12-13** [`50334f152d`](https://github.com/sgl-project/sglang/commit/50334f152d) [#55301](https://github.com/sgl-project/sglang/pull/55301)
  [Feat] mem_cache: Size post-capture KV headroom from a measured worst-shape replay (1/6) (#55301)
  _Files: `python/sglang/srt/arg_groups/attention_hook.py`, `python/sglang/srt/arg_groups/memory_hook.py`, `python/sglang/srt/arg_groups/overrides.py`, `python/sglang/srt/arg_groups/pipeline.py` _+12 more__
- **2026-12-13** [`2b868ee863`](https://github.com/sgl-project/sglang/commit/2b868ee863) [#57182](https://github.com/sgl-project/sglang/pull/57182)
  [Refactor] kvcache: Keep linear-attention verify scratch in request entries (#57182)
  _Files: `python/sglang/srt/kernel_plugins/nvidia/binding.py`, `python/sglang/srt/layers/attention/hybrid_linear_attn_backend.py`, `python/sglang/srt/layers/attention/linear/gdn_backend.py`, `python/sglang/srt/layers/attention/linear/inkling_sconv_backend.py` _+56 more__
- **2026-12-13** [`1cb57d9681`](https://github.com/sgl-project/sglang/commit/1cb57d9681) [#56903](https://github.com/sgl-project/sglang/pull/56903)
  [Refactor] logits: Introduce unified LogitsLayout contract (#56903)
  _Files: `python/sglang/srt/distributed/device_communicators/vocab_exchange.py`, `python/sglang/srt/kernel_plugins/nvidia/kimi_k31_dflash_binding.py`, `python/sglang/srt/layers/logits_layout.py`, `python/sglang/srt/layers/logits_processor.py` _+12 more__
- **2026-12-12** [`6bc65fea5a`](https://github.com/sgl-project/sglang/commit/6bc65fea5a) [#55671](https://github.com/sgl-project/sglang/pull/55671)
  [Perf] vision: Batch equal short segments in per-segment SDPA (#55671)
  _Files: `python/sglang/multimodal_gen/runtime/layers/attention/backends/sdpa.py`, `python/sglang/multimodal_gen/runtime/managers/memory_managers/memory_occupation_controller.py`, `python/sglang/srt/layers/attention/vision.py`, `python/sglang/srt/layers/attention/vision_utils.py` _+3 more__
- **2026-12-12** [`c1aa17786d`](https://github.com/sgl-project/sglang/commit/c1aa17786d) [#55584](https://github.com/sgl-project/sglang/pull/55584)
  [Perf] diffusion: Run whole-image Qwen-VL vision attention on FA3 on Hopper (#55584)
  _Files: `python/sglang/multimodal_gen/runtime/models/encoders/qwen3vl_vision.py`, `python/sglang/multimodal_gen/runtime/models/encoders/qwen_vl_vision.py`, `python/sglang/multimodal_gen/test/unit/test_minimax_h3_vision_tower.py`, `python/sglang/multimodal_gen/test/unit/test_qwen_vision_parallel_groups.py`_
- **2026-12-12** [`9759145300`](https://github.com/sgl-project/sglang/commit/9759145300) [#57474](https://github.com/sgl-project/sglang/pull/57474)
  [Perf] dsv41-flash: Reuse Indexer key tiles for masked verification scoring on Hopper (#57474)
  _Files: `python/sglang/kernels/ops/attention/dsv4/fp4_indexer.py`, `test/registered/kernels/ops/attention/test_fp4_indexer.py`_
- **2026-12-12** [`c062b3f132`](https://github.com/sgl-project/sglang/commit/c062b3f132) [#57464](https://github.com/sgl-project/sglang/pull/57464)
  [Test] [NPU] deepseek_v4_flash: Keep the W8A8 16P GPQA KV pool above max_tokens (#57464)
  _Files: `test/registered/npu/accuracy/deepseek_v4_flash/test_npu_deepseek_v4_flash_w8a8_8p_gpqa.py`_
- **2026-12-12** [`cf80aabbd2`](https://github.com/sgl-project/sglang/commit/cf80aabbd2) [#53637](https://github.com/sgl-project/sglang/pull/53637)
  [Fix] kda: Launch KDA Triton kernels on contiguous storage under torch.compile (#53637)
  _Files: `python/sglang/kernels/ops/attention/fla/kda.py`, `python/sglang/kernels/ops/attention/linear/fused_sigmoid_gating_recurrent.py`, `python/sglang/kernels/ops/mamba/causal_conv1d_triton.py`, `test/registered/kernels/ops/mamba/test_causal_conv1d_compiled_views.py` _+1 more__
- **2026-12-12** [`2ef7bff656`](https://github.com/sgl-project/sglang/commit/2ef7bff656) [#52291](https://github.com/sgl-project/sglang/pull/52291)
  [Fix] [NVIDIA] vision: Keep padded image batches aligned with cu_seqlens in Triton and FA3 (#52291)
  _Files: `python/sglang/srt/layers/attention/vision.py`, `test/registered/unit/layers/attention/test_vision_padded_batch.py`_
- **2026-12-12** [`419849d390`](https://github.com/sgl-project/sglang/commit/419849d390) [#44103](https://github.com/sgl-project/sglang/pull/44103)
  [Perf] [AMD] linear-attn: Add a fused FlyDSL GDN prefill backend (#44103)
  _Files: `python/sglang/srt/layers/attention/linear/gdn_backend.py`, `python/sglang/srt/layers/attention/linear/kernels/gdn_flydsl.py`, `test/registered/attention/test_gdn_flydsl_fused_fallback.py`, `test/registered/unit/layers/attention/test_gdn_prefill_backend_policy.py`_
- **2026-12-12** [`6803bbc289`](https://github.com/sgl-project/sglang/commit/6803bbc289) [#52589](https://github.com/sgl-project/sglang/pull/52589)
  [Perf] [NVIDIA] fla: Skip padded chunks in chunk_o and recompute_w_u (#52589)
  _Files: `python/sglang/kernels/ops/attention/fla/chunk_o.py`, `python/sglang/kernels/ops/attention/fla/wy_fast.py`, `test/registered/attention/test_fla_padded_chunk_tables.py`_
- **2026-12-12** [`d5aeb9b78c`](https://github.com/sgl-project/sglang/commit/d5aeb9b78c) [#54373](https://github.com/sgl-project/sglang/pull/54373)
  [Fix] dsv4: Fence CompressorPrefillPlan pinned host buffer lifetime until H2D copy completes (#54373)
  _Files: `python/sglang/kernels/ops/attention/dsv4/compress.py`, `test/registered/kernels/ops/attention/test_deepseek_v4_compress_plan_pin_lifetime.py`_
- **2026-12-12** [`2e7db4e19f`](https://github.com/sgl-project/sglang/commit/2e7db4e19f) [#56044](https://github.com/sgl-project/sglang/pull/56044)
  [Fix] kernels: use out_lse strides in dcp_lse_combine_triton (#56044) (#56057)
  _Files: `python/sglang/kernels/ops/attention/dcp_kernels.py`, `test/registered/kernels/ops/attention/test_dcp_lse_combine.py`_
- **2026-12-12** [`e31adc2c50`](https://github.com/sgl-project/sglang/commit/e31adc2c50) [#57164](https://github.com/sgl-project/sglang/pull/57164)
  [Perf] dsa: Use four warps for Hopper BF16 TileLang prefill (#57164)
  _Files: `python/sglang/kernels/ops/attention/dsa/tilelang_kernel.py`, `test/registered/kernels/ops/attention/test_tilelang_dsa_zero_rope.py`_
- **2026-12-12** [`9583316f64`](https://github.com/sgl-project/sglang/commit/9583316f64) [#51732](https://github.com/sgl-project/sglang/pull/51732)
  [Feat] nemotron-decision: Add shared-state packing (#51732)
  _Files: `docs/cookbook/autoregressive/NVIDIA/Nemotron3.5-Decision.mdx`, `docs/docs/supported-models/decision_models.mdx`, `python/sglang/srt/arg_groups/model_overrides/nemotron_decision.py`, `python/sglang/srt/configs/nemotron_decision.py` _+22 more__
- **2026-12-12** [`81faa210fd`](https://github.com/sgl-project/sglang/commit/81faa210fd) [#57254](https://github.com/sgl-project/sglang/pull/57254)
  [Perf] vision: Batch equal-length SDPA segments and skip the per-block readback (#57254)
  _Files: `python/sglang/srt/layers/attention/vision.py`, `python/sglang/srt/models/qwen3_vl.py`, `test/registered/unit/layers/attention/test_vision_backend_selection.py`, `test/registered/unit/layers/attention/test_vision_sdpa_equal_segments.py`_
- **2026-12-12** [`2cb8104370`](https://github.com/sgl-project/sglang/commit/2cb8104370) [#57264](https://github.com/sgl-project/sglang/pull/57264)
  [Fix] ci: Rebuild the stable FlashInfer source cache when it is missing packaged files (#57264)
  _Files: `scripts/ci/cuda/ci_install_dependency.sh`_
- **2026-12-12** [`494ac2d62d`](https://github.com/sgl-project/sglang/commit/494ac2d62d) [#57422](https://github.com/sgl-project/sglang/pull/57422)
  [Refactor] benchmark: Split server_traffic and pass its options as TrafficArgs (#57422)
  _Files: `benchmark/deepseek_v3/README.md`, `benchmark/hicache/bench_mix.py`, `benchmark/hicache/bench_multiturn.py`, `benchmark/lora/lora_bench.py` _+31 more__
- **2026-12-12** [`b181abb38d`](https://github.com/sgl-project/sglang/commit/b181abb38d) [#56438](https://github.com/sgl-project/sglang/pull/56438)
  [Feat] flashinfer-autotune: Use the per-rank managed v2 stores with pipeline stages (#56438)
  _Files: `docs/docs/references/environment_variables.mdx`, `python/sglang/srt/model_executor/runner/flashinfer_autotune.py`, `test/registered/unit/model_executor/runner/test_flashinfer_managed_autotune_cache.py`_
- **2026-12-12** [`bde7bdab06`](https://github.com/sgl-project/sglang/commit/bde7bdab06) [#54633](https://github.com/sgl-project/sglang/pull/54633)
  [Perf] flashinfer-autotune: Keep profile captures off the stream pool and allow decode profile replays (#54633)
  _Files: `python/sglang/srt/environ.py`, `python/sglang/srt/model_executor/runner/flashinfer_autotune.py`, `test/registered/unit/model_executor/runner/test_flashinfer_autotune_sync.py`, `test/registered/unit/model_executor/runner/test_flashinfer_capture_replay.py`_
- **2026-12-12** [`5b7e0b17a0`](https://github.com/sgl-project/sglang/commit/5b7e0b17a0) [#56443](https://github.com/sgl-project/sglang/pull/56443)
  [Perf] [AMD] dsa: Prefill indexer top-k without the logits matrix on gfx950 (#56443)
  _Files: `python/sglang/kernels/jit/csrc/dsa/prefill_filter_topk_hip.cuh`, `python/sglang/kernels/ops/attention/dsa/prefill_filter_topk_hip.py`, `python/sglang/srt/layers/attention/dsa/dsa_indexer.py`, `python/sglang/srt/layers/attention/dsa/dsa_indexer_hip.py` _+1 more__
- **2026-12-12** [`cc5b4430ec`](https://github.com/sgl-project/sglang/commit/cc5b4430ec) [#54253](https://github.com/sgl-project/sglang/pull/54253)
  [Perf] speculative: DFlash draft graph tail hook for the megakernel runtime (#54253)
  _Files: `python/sglang/srt/kernel_plugins/nvidia/kimi_k31_dflash_binding.py`, `python/sglang/srt/speculative/dflash_worker_v2.py`, `test/registered/unit/kernel_plugins/nvidia/_fakes.py`, `test/registered/unit/model_executor/test_cuda_graph_buffer_registry.py`_
- **2026-12-12** [`dcdf5f2cda`](https://github.com/sgl-project/sglang/commit/dcdf5f2cda) [#53971](https://github.com/sgl-project/sglang/pull/53971)
  [Feat] kernel_plugins: K3.1 DFlash binding entry points for corrector rounds (#53971)
  _Files: `python/sglang/srt/kernel_plugins/nvidia/kimi_k31_dflash_binding.py`, `python/sglang/srt/speculative/dflash_worker_v2.py`, `test/registered/unit/kernel_plugins/nvidia/test_megakernel_runtime.py`, `test/registered/unit/spec/test_dflash_logits.py`_
- **2026-12-11** [`ba5561fb89`](https://github.com/sgl-project/sglang/commit/ba5561fb89) [#54252](https://github.com/sgl-project/sglang/pull/54252)
  [Perf] speculative: Domino corrector host work beside the draft graph (#54252)
  _Files: `python/sglang/srt/models/dflash.py`, `python/sglang/srt/speculative/dflash_worker_v2.py`, `python/sglang/srt/speculative/domino_corrector.py`, `test/registered/unit/spec/test_dflash_domino.py` _+1 more__
- **2026-12-11** [`5988c19314`](https://github.com/sgl-project/sglang/commit/5988c19314) [#54251](https://github.com/sgl-project/sglang/pull/54251)
  [Perf] speculative: Domino corrector rollout in one launch (#54251)
  _Files: `python/sglang/kernels/jit/csrc/speculative/corrector_rollout.cuh`, `python/sglang/kernels/ops/speculative/corrector_rollout.py`, `python/sglang/srt/kernel_plugins/nvidia/kimi_k31_dflash_binding.py`, `python/sglang/srt/speculative/domino_corrector.py` _+4 more__
- **2026-12-11** [`85d46f4a7e`](https://github.com/sgl-project/sglang/commit/85d46f4a7e) [#57105](https://github.com/sgl-project/sglang/pull/57105)
  [Fix] spec/dflash: Keep captured fused KV materialize off the reallocatable workspace (#57105)
  _Files: `python/sglang/kernels/ops/speculative/fused_kv_materialize.py`_
- **2026-12-11** [`6c72621981`](https://github.com/sgl-project/sglang/commit/6c72621981) [#57137](https://github.com/sgl-project/sglang/pull/57137)
  [Fix] mem_cache: Price a PD decode server's SWA request cap from the rows its window retirement keeps (#57137)
  _Files: `python/sglang/srt/mem_cache/allocation_sizing.py`, `python/sglang/srt/model_executor/pool_configurator.py`, `python/sglang/srt/speculative/dflash_info_v2.py`, `test/registered/unit/mem_cache/test_swa_eviction_interval.py`_
- **2026-12-11** [`dc4c38dbd2`](https://github.com/sgl-project/sglang/commit/dc4c38dbd2) [#49784](https://github.com/sgl-project/sglang/pull/49784)
  [Fix] dsv4: Turn the V4.1 candidate scheme off when candidate_topk_blocks is 0 (#49784)
  _Files: `python/sglang/srt/hardware_backend/npu/attention/ascend_dsv4_backend.py`, `python/sglang/srt/layers/attention/dsv4/dsv41_sparse.py`, `test/registered/unit/layers/test_dsv41_candidate_blocks.py`, `test/registered/unit/npu/attention/test_npu_dsv41_low_ratio_backend.py`_
- **2026-12-11** [`ddaf816108`](https://github.com/sgl-project/sglang/commit/ddaf816108) [#57304](https://github.com/sgl-project/sglang/pull/57304)
  [Doc] cookbook: Refresh SemiAnalysis AgentX launches (GLM-5.3-Flash GB300 megakernel, MiniMax-M3.1-Flash GB300 Dynamo, Qwen3.8 B200 Dynamo agg) (#57304)
  _Files: `docs/src/snippets/agentx/MiniMaxAI/minimax-m3.1.jsx`, `docs/src/snippets/agentx/Qwen/qwen3.8-flash-next.jsx`, `docs/src/snippets/agentx/deepseek-ai/deepseek-v4_1.jsx`, `docs/src/snippets/agentx/meta-models/muse-spark-open.jsx` _+4 more__
- **2026-12-11** [`01cd8bc72e`](https://github.com/sgl-project/sglang/commit/01cd8bc72e) [#57181](https://github.com/sgl-project/sglang/pull/57181)
  [Refactor] inkling: Write and commit verify conv windows at request-unit scratch rows (#57181)
  _Files: `python/sglang/kernels/jit/csrc/inkling/inkling_ar_fused_decode.cuh`, `python/sglang/kernels/jit/csrc/inkling/inkling_attn_prologue_fused.cuh`, `python/sglang/kernels/jit/csrc/inkling2/prologue.cuh`, `python/sglang/kernels/jit/csrc/inkling2/sconv.cuh` _+14 more__
- **2026-12-11** [`70bc9b16ff`](https://github.com/sgl-project/sglang/commit/70bc9b16ff) [#55224](https://github.com/sgl-project/sglang/pull/55224)
  [Fix] GLM-5.3-Flash: Relay image embeddings across MTP prefill stages (#55224)
  _Files: `python/sglang/srt/models/glm5_next.py`_
- **2026-12-11** [`69a52d5723`](https://github.com/sgl-project/sglang/commit/69a52d5723) [#52849](https://github.com/sgl-project/sglang/pull/52849)
  [Feat] [NPU] DSpark: Enable DeepSeek V4.1 compact verify on Ascend A3 and A5 (#52849)
  _Files: `python/sglang/kernels/ops/speculative/dspark/dspark_verify_window.py`, `python/sglang/srt/hardware_backend/npu/attention/ascend_dsv4_backend.py`, `test/registered/unit/npu/attention/test_npu_ascend_dsv4_backend_unit.py`, `test/registered/unit/npu/attention/test_npu_dsv41_low_ratio_backend.py`_
- **2026-12-11** [`4d61ebf5d6`](https://github.com/sgl-project/sglang/commit/4d61ebf5d6) [#56750](https://github.com/sgl-project/sglang/pull/56750)
  [Fix] [AMD] linear-attn: Reject aiter verify for ReplaySSM spec before the Mamba2 model check (#56750)
  _Files: `python/sglang/srt/arg_groups/attention_hook.py`_
- **2026-12-11** [`dc392032c2`](https://github.com/sgl-project/sglang/commit/dc392032c2) [#57247](https://github.com/sgl-project/sglang/pull/57247)
  [Fix] [AMD] dflash: Skip the SWA draft verify path for MLA drafts (#57247)
  _Files: `python/sglang/srt/layers/attention/triton_backend.py`_
- **2026-12-11** [`dd2cf551dc`](https://github.com/sgl-project/sglang/commit/dd2cf551dc) [#49082](https://github.com/sgl-project/sglang/pull/49082)
  [Perf] [NVIDIA] kda: Use 8-row value tiles for the FP32-state packed decode on SM90 and SM10x (#49082)
  _Files: `python/sglang/kernels/ops/attention/fla/fused_recurrent.py`, `test/registered/attention/test_kda_kernels.py`_
- **2026-12-11** [`36691e6afd`](https://github.com/sgl-project/sglang/commit/36691e6afd) [#56399](https://github.com/sgl-project/sglang/pull/56399)
  [Fix] attention: Guard FA3 scheduler metadata for bidirectional decode (#56399)
  _Files: `python/sglang/srt/layers/attention/flashattention_backend.py`, `test/registered/unit/layers/attention/test_flashattention_return_lse.py`_
- **2026-12-11** [`466bf12fc4`](https://github.com/sgl-project/sglang/commit/466bf12fc4) [#46754](https://github.com/sgl-project/sglang/pull/46754)
  [Fix] scoring: Correct GDN delimiter state and empty MIS readouts (#46754)
  _Files: `python/sglang/srt/layers/attention/linear/gdn_backend.py`, `python/sglang/test/kits/attention_unittest/attention_methods/gdn_attention.py`, `test/registered/attention/unittests/gdn/test_triton.py`, `test/registered/unit/layers/test_gdn_mis_metadata.py`_
- **2026-12-11** [`f0f54b1870`](https://github.com/sgl-project/sglang/commit/f0f54b1870) [#54581](https://github.com/sgl-project/sglang/pull/54581)
  [Feat] [SM80] deepseek_v4: Decode e4m3 bytes in the KV dequant and Engram gather (#54581)
  _Files: `python/sglang/kernels/ops/attention/dsv4/dequant_k_cache.py`, `python/sglang/kernels/ops/communication/engram_gather_peer.py`, `python/sglang/kernels/ops/embeddings/engram_gather.py`, `python/sglang/kernels/ops/quantization/fp8_bytes.py` _+2 more__
- **2026-12-11** [`d4841bce5a`](https://github.com/sgl-project/sglang/commit/d4841bce5a) [#57072](https://github.com/sgl-project/sglang/pull/57072)
  [Fix] kda: Give the fused verify backend test's forward metadata verify_scratch_rows (#57072)
  _Files: `test/registered/kernels/ops/attention/test_kda_fused_verify_backend.py`_
- **2026-12-11** [`880073fee8`](https://github.com/sgl-project/sglang/commit/880073fee8) [#55564](https://github.com/sgl-project/sglang/pull/55564)
  [Refactor] diffusion: Build Qwen-VL vision attention on SRT VisionAttention (#55564)
  _Files: `python/sglang/multimodal_gen/runtime/models/encoders/qwen2_5vl_vision.py`, `python/sglang/multimodal_gen/runtime/models/encoders/qwen3vl_vision.py`, `python/sglang/multimodal_gen/runtime/models/encoders/qwen_vl_vision.py`, `python/sglang/multimodal_gen/test/unit/test_minimax_h3_vision_tower.py` _+5 more__
- **2026-12-11** [`1deec4cda8`](https://github.com/sgl-project/sglang/commit/1deec4cda8) [#56969](https://github.com/sgl-project/sglang/pull/56969)
  [Test] [NPU] deepseek_v4_flash: Restore breakable prefill graph for the W8A8 16P accuracy case (#56969)
  _Files: `test/registered/npu/accuracy/deepseek_v4_flash/test_npu_deepseek_v4_flash_w8a8_8p_gpqa.py`_
- **2026-12-11** [`c54f69e493`](https://github.com/sgl-project/sglang/commit/c54f69e493) [#55213](https://github.com/sgl-project/sglang/pull/55213)
  [Fix] [NPU] hicache: Preserve MLA draft indexes across L2 offload and reload (#55213)
  _Files: `python/sglang/srt/mem_cache/pool_host/mla.py`, `python/sglang/srt/mem_cache/pool_host/npu_host_memory.py`, `test/registered/unit/mem_cache/test_mem_pool_host.py`_
- **2026-12-11** [`fb33f033d9`](https://github.com/sgl-project/sglang/commit/fb33f033d9) [#56933](https://github.com/sgl-project/sglang/pull/56933)
  [Fix] ci: mamba1 TypeError and muse test __main__ entry breaking CI (#56933)
  _Files: `python/sglang/srt/layers/attention/mamba/mamba1.py`_
- **2026-12-11** [`cdc46a7366`](https://github.com/sgl-project/sglang/commit/cdc46a7366) [#49547](https://github.com/sgl-project/sglang/pull/49547)
  [Feat] [NPU] DSpark: GLM-5.2 support DSpark compact mode (#49547)
  _Files: `python/sglang/srt/hardware_backend/npu/attention/ascend_backend.py`, `python/sglang/srt/managers/overlap_utils.py`, `python/sglang/srt/speculative/dspark_components/dspark_worker_v2.py`, `test/registered/unit/npu/attention/test_npu_flash_mla.py` _+6 more__
- **2026-12-11** [`6c0dea45db`](https://github.com/sgl-project/sglang/commit/6c0dea45db) [#45115](https://github.com/sgl-project/sglang/pull/45115)
  [Fix] spec: Keep a DSA target's page size under a trtllm_mha draft (#45115)
  _Files: `python/sglang/srt/arg_groups/overrides.py`, `python/sglang/srt/layers/attention/trtllm_mha_backend.py`_
- **2026-12-11** [`2c2b93c759`](https://github.com/sgl-project/sglang/commit/2c2b93c759) [#50120](https://github.com/sgl-project/sglang/pull/50120)
  [Perf] MiniMax-H3: overlap SubBlock attention with Ulysses communication (#50120)
  _Files: `docs/docs/sglang-diffusion/attention_backends.mdx`, `python/sglang/multimodal_gen/runtime/layers/attention/backends/subblock_sparse_attn.py`, `python/sglang/multimodal_gen/runtime/layers/attention/layer.py`, `python/sglang/multimodal_gen/runtime/models/dits/minimax_h3.py` _+5 more__
- **2026-12-11** [`867d892a8d`](https://github.com/sgl-project/sglang/commit/867d892a8d) [#52082](https://github.com/sgl-project/sglang/pull/52082)
  [Fix] [NVIDIA] mem_cache: Keep the fp8 KV cache for DFLASH fa4 drafts on SM90 (#52082)
  _Files: `python/sglang/srt/layers/attention/flashattention_backend.py`, `python/sglang/srt/mem_cache/kv_cache_dtype.py`, `test/registered/unit/model_executor/test_model_runner_kv_cache_dtype.py`_
- **2026-12-10** [`c969aeb255`](https://github.com/sgl-project/sglang/commit/c969aeb255) [#55432](https://github.com/sgl-project/sglang/pull/55432)
  [CI] docker: Make docker/Dockerfile the CUDA 13.4 image and remove Dockerfile.cu134 (#55432)
  _Files: `.github/workflows/_diffusion-pr-test-stage.yml`, `.github/workflows/diffusion-ci-gt-gen.yml`, `.github/workflows/release-docker-cu134-nightly.yml`, `.github/workflows/release-docker-dev.yml` _+9 more__
- **2026-12-10** [`67e6fd6d6e`](https://github.com/sgl-project/sglang/commit/67e6fd6d6e) [#31604](https://github.com/sgl-project/sglang/pull/31604)
  [Feat] [AMD] deepseek: Add SGLANG_USE_MLA_ABSORB_BF16 to keep MLA-absorb weights in BF16 (#31604)
  _Files: `python/sglang/srt/environ.py`, `python/sglang/srt/layers/quantization/quark/utils.py`, `test/registered/unit/layers/quantization/test_quark_mla_absorb_bf16.py`_
- **2026-12-10** [`29781401fc`](https://github.com/sgl-project/sglang/commit/29781401fc) [#57103](https://github.com/sgl-project/sglang/pull/57103)
  [Perf] dsa: Build the FlashIndexer gate at construction so HALOps warms up once (#57103)
  _Files: `python/sglang/srt/layers/attention/dsa/dsa_indexer.py`, `python/sglang/srt/models/deepseek_v2.py`, `python/sglang/srt/models/ernie55.py`, `python/sglang/srt/models/ernie55_dspark.py` _+2 more__
- **2026-12-10** [`a998c6c9e1`](https://github.com/sgl-project/sglang/commit/a998c6c9e1) [#57106](https://github.com/sgl-project/sglang/pull/57106)
  [Perf] dsa: Retune HALOps prefill top-k thresholds from B300 timings (#57106)
  _Files: `python/sglang/srt/layers/attention/dsa/halops_prefill_topk.py`, `test/registered/unit/layers/attention/test_dsa_sampled_prefill_topk.py`_
- **2026-12-10** [`68f86806ee`](https://github.com/sgl-project/sglang/commit/68f86806ee) [#57104](https://github.com/sgl-project/sglang/pull/57104)
  [Perf] dsa: Estimate HALOps prefill top-k work over the rank's ShardQ rows (#57104)
  _Files: `python/sglang/srt/layers/attention/dsa/dsa_indexer.py`, `python/sglang/srt/layers/attention/dsa/halops_prefill_topk.py`, `test/registered/unit/layers/attention/test_dsa_sampled_prefill_topk.py`_
- **2026-12-10** [`a2aee1455e`](https://github.com/sgl-project/sglang/commit/a2aee1455e) [#57096](https://github.com/sgl-project/sglang/pull/57096)
  [Fix] [AMD] test: Stub model_config_of in test_replayssm_spec_rejects_aiter_verify (#57096)
  _Files: `test/registered/attention/unittests/gdn/test_aiter.py`_
- **2026-12-10** [`e93799b164`](https://github.com/sgl-project/sglang/commit/e93799b164) [#56537](https://github.com/sgl-project/sglang/pull/56537)
  [Perf] [AMD] dsa: fold the DCP top-k localize-compact into the global select on gfx950 (#56537)
  _Files: `python/sglang/kernels/jit/csrc/dsa/dcp_topk_hip.cuh`, `python/sglang/kernels/ops/attention/dsa/dcp_topk_hip.py`, `python/sglang/srt/layers/attention/dsa/dsa_dcp_sharded_hip.py`, `test/registered/kernels/ops/attention/test_dcp_topk_hip.py`_
- **2026-12-10** [`17a988679c`](https://github.com/sgl-project/sglang/commit/17a988679c) [#57102](https://github.com/sgl-project/sglang/pull/57102)
  [Doc] kernels: State where the HALOps indexer top-k differs from the in-repo ops (#57102)
  _Files: `python/sglang/kernels/ops/attention/dsa/litetopk_prefill/halops_indexer_topk.py`_
- **2026-12-10** [`7cf4c3056b`](https://github.com/sgl-project/sglang/commit/7cf4c3056b) [#57101](https://github.com/sgl-project/sglang/pull/57101)
  [Fix] [AMD] dsa: Pass hidden states on the ROCm fused-fp8 prefill graph path (#57101)
  _Files: `python/sglang/srt/layers/attention/dsa/dsa_prefill_cuda_graph.py`_
- **2026-12-10** [`3eb140dada`](https://github.com/sgl-project/sglang/commit/3eb140dada) [#56547](https://github.com/sgl-project/sglang/pull/56547)
  [Perf] [AMD] dsa: Address gfx950 sparse MLA KV rows with 64-bit offsets (#56547)
  _Files: `python/sglang/kernels/jit/csrc/attention/sparse_mla_prefill_gfx950.cuh`, `python/sglang/kernels/ops/attention/dsa/sparse_mla_prefill_gfx950.py`, `python/sglang/kernels/ops/attention/dsa/triton_sparse_mla.py`, `test/registered/kernels/ops/attention/test_triton_sparse_mla_hip.py`_
- **2026-12-10** [`ad696e4279`](https://github.com/sgl-project/sglang/commit/ad696e4279) [#57088](https://github.com/sgl-project/sglang/pull/57088)
  [Fix] qsa: Seed q and relax atol in `test_qsa_fa3_paged_decode` (#57088)
  _Files: `test/registered/kernels/ops/attention/qsa/test_qsa_fa3_paged_decode.py`_
- **2026-12-10** [`4d7bf2a501`](https://github.com/sgl-project/sglang/commit/4d7bf2a501) [#55046](https://github.com/sgl-project/sglang/pull/55046)
  [Perf] [NVIDIA] gdn: Add SM100 tcgen05 kernel for ReplaySSM verify (#55046)
  _Files: `docs/docs/references/environment_variables.mdx`, `python/sglang/kernels/jit/csrc/attention/gdn_replayssm_verify.cuh`, `python/sglang/kernels/ops/attention/__init__.py`, `python/sglang/kernels/ops/attention/linear/gdn_replayssm_verify_cuda.py` _+3 more__
- **2026-12-10** [`a67e24ca8e`](https://github.com/sgl-project/sglang/commit/a67e24ca8e) [#52590](https://github.com/sgl-project/sglang/pull/52590)
  [Feat] ernie55: Add FlashIndexer head selection and a HALOps prefill indexer top-k (#52590)
  _Files: `docker/Dockerfile`, `docker/Dockerfile.cu134`, `docs/docs/advanced_features/quantization.mdx`, `docs/docs/advanced_features/server_arguments.mdx` _+24 more__
- **2026-12-10** [`9562cf59e1`](https://github.com/sgl-project/sglang/commit/9562cf59e1) [#57056](https://github.com/sgl-project/sglang/pull/57056)
  [Test] ling-3.2: Trim unit tests introduced in #52593 (#57056)
  _Files: `test/registered/kernels/ops/attention/test_kda_prefill_graph.py`, `test/registered/rotary/test_bailing_dspark_kv.py`, `test/registered/unit/configs/test_model_config.py`, `test/registered/unit/layers/attention/linear/kernels/test_kda_flashinfer_prefill.py` _+11 more__
- **2026-12-10** [`3603a5f635`](https://github.com/sgl-project/sglang/commit/3603a5f635) [#55025](https://github.com/sgl-project/sglang/pull/55025)
  [Perf] lm_head: Add NVLink subgroup vocab-parallel LM head (#55025)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `python/sglang/kernels/ops/activation/softcap.py`, `python/sglang/srt/arg_groups/field_order.py`, `python/sglang/srt/arg_groups/fields/parallel.py` _+17 more__
- **2026-12-10** [`be2cd8ae43`](https://github.com/sgl-project/sglang/commit/be2cd8ae43) [#56376](https://github.com/sgl-project/sglang/pull/56376)
  [Feat] flashinfer-autotune: Use the per-rank managed v2 stores across nodes (#56376)
  _Files: `docs/docs/references/environment_variables.mdx`, `python/sglang/srt/model_executor/runner/flashinfer_autotune.py`, `test/registered/unit/model_executor/runner/test_flashinfer_managed_autotune_cache.py`_
- **2026-12-10** [`30012a2e24`](https://github.com/sgl-project/sglang/commit/30012a2e24) [#56852](https://github.com/sgl-project/sglang/pull/56852)
  [Refactor] mem_cache: Match fused-draft sharing to target lifetimes (#56852)
  _Files: `python/sglang/srt/mem_cache/kv/decl.py`, `python/sglang/srt/mem_cache/kv/plan.py`, `python/sglang/srt/mem_cache/kv_cache_configurator.py`, `python/sglang/srt/mem_cache/layout/fused_draft.py` _+11 more__
- **2026-12-10** [`39dd493094`](https://github.com/sgl-project/sglang/commit/39dd493094) [#56861](https://github.com/sgl-project/sglang/pull/56861)
  [Refactor] linear-attn: Select verify writer rows by the commit's scratch source (#56861)
  _Files: `python/sglang/kernels/ops/attention/kda_decode_mtp.py`, `python/sglang/kernels/ops/attention/linear/seg_la.py`, `python/sglang/srt/layers/attention/hybrid_linear_attn_backend.py`, `python/sglang/srt/layers/attention/linear/gdn_backend.py` _+9 more__
- **2026-12-10** [`2d95a0ab3c`](https://github.com/sgl-project/sglang/commit/2d95a0ab3c) [#56698](https://github.com/sgl-project/sglang/pull/56698)
  [Fix] kda: Reject state pools FlashInfer KDA cannot address (#56698)
  _Files: `python/sglang/srt/arg_groups/attention_hook.py`, `python/sglang/srt/arg_groups/kv_cache_hook.py`, `python/sglang/srt/layers/attention/linear/kda_backend.py`, `test/registered/unit/layers/attention/linear/test_kda_flashinfer_state_offsets.py` _+1 more__
- **2026-12-10** [`35a67c1c0e`](https://github.com/sgl-project/sglang/commit/35a67c1c0e) [#56955](https://github.com/sgl-project/sglang/pull/56955)
  [Test] [NPU] npu: Only retain accuracy tests for the deepseek-v4-pro model and remove disabled off-CP/off-DSpark variants (#56955)
  _Files: `.github/workflows/nightly-test-npu.yml`, `test/registered/npu/accuracy/deepseek_v4_flash/test_npu_deepseek_v4_flash_0731_w8a8_1p1d_16p_gpqa_off_cp.py`, `test/registered/npu/accuracy/deepseek_v4_flash/test_npu_deepseek_v4_flash_0731_w8a8_1p1d_16p_gpqa_off_dspark.py`, `test/registered/npu/accuracy/deepseek_v4_pro/test_npu_deepseek_v4_pro_0813_w4a8_1p1d_32p_gpqa.py` _+3 more__
- **2026-12-10** [`6b8d7abc8f`](https://github.com/sgl-project/sglang/commit/6b8d7abc8f) [#53047](https://github.com/sgl-project/sglang/pull/53047)
  [Perf] [AMD] diffusion: Route Wan BF16 head-dim-128 attention to MHA v4 on ROCm behind SGLANG_ROCM_MHA_V4 (#53047)
  _Files: `python/sglang/multimodal_gen/runtime/layers/attention/backends/aiter.py`, `test/registered/unit/multimodal_gen/test_rocm_mha_v4_dispatch.py`_
- **2026-12-10** [`9c329d9989`](https://github.com/sgl-project/sglang/commit/9c329d9989) [#47973](https://github.com/sgl-project/sglang/pull/47973)
  [Fix] attention: Use int64 token offsets in layernorm_gated and fused_qk_rmsnorm_rope_gate (#47973)
  _Files: `python/sglang/kernels/ops/attention/fla/layernorm_gated.py`, `python/sglang/kernels/ops/attention/fused_qk_rmsnorm_rope_gate.py`, `test/registered/attention/test_gdn_prefill_layout.py`, `test/registered/kernels/ops/attention/test_fused_qk_rmsnorm_rope_gate.py`_
- **2026-12-10** [`57ef52f8e4`](https://github.com/sgl-project/sglang/commit/57ef52f8e4) [#56967](https://github.com/sgl-project/sglang/pull/56967)
  [Doc] [AMD] cookbook: Align DeepSeek-V4.1-Flash MI355X AgentX with InferenceX #5503 (#56967)
  _Files: `docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4_1.mdx`, `docs/src/snippets/agentx/deepseek-ai/deepseek-v4_1-mi355x.jsx`_
- **2026-12-10** [`223c101b9f`](https://github.com/sgl-project/sglang/commit/223c101b9f) [#46648](https://github.com/sgl-project/sglang/pull/46648)
  [Perf] [AMD] DFlash: draft split-KV sliding-window verify kernel (#46648)
  _Files: `python/sglang/kernels/ops/attention/__init__.py`, `python/sglang/kernels/ops/attention/dflash_draft_swa_verify.py`, `python/sglang/kernels/ops/attention/dflash_draft_verify_metadata.py`, `python/sglang/srt/layers/attention/triton_backend.py` _+5 more__
- **2026-12-10** [`8cdbb83329`](https://github.com/sgl-project/sglang/commit/8cdbb83329) [#47477](https://github.com/sgl-project/sglang/pull/47477)
  [Perf] [AMD] diffusion: Use the AITER one-sequence batch path on gfx942 (#47477)
  _Files: `python/sglang/multimodal_gen/runtime/layers/attention/backends/aiter.py`, `python/sglang/multimodal_gen/runtime/platforms/aiter.py`, `python/sglang/multimodal_gen/test/unit/test_aiter_attention_impl.py`_
- **2026-12-10** [`c00c79d25e`](https://github.com/sgl-project/sglang/commit/c00c79d25e) [#53424](https://github.com/sgl-project/sglang/pull/53424)
  [Perf] [AMD] dsa: Enable --enable-dsa-fp4-indexer on DCP1 for gfx950 (#53424)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `python/sglang/kernels/ops/attention/dsa/fp4_index_hip.py`, `python/sglang/srt/arg_groups/fields/exec_.py`, `python/sglang/srt/arg_groups/serving_hook.py` _+5 more__
- **2026-12-10** [`05ee83667f`](https://github.com/sgl-project/sglang/commit/05ee83667f) [#56447](https://github.com/sgl-project/sglang/pull/56447)
  [Refactor] batch-invariant: Read FlashInfer's batch-invariant arch lists instead of copying them (#56447)
  _Files: `python/sglang/srt/batch_invariant_ops/batch_invariant_ops.py`, `python/sglang/srt/batch_invariant_ops/flashinfer_support.py`, `python/sglang/srt/layers/quantization/batch_invariant_quant.py`_
- **2026-12-10** [`732169252c`](https://github.com/sgl-project/sglang/commit/732169252c) [#56278](https://github.com/sgl-project/sglang/pull/56278)
  [Fix] dflash: Pick the Domino candidate pool with a stable sort (#56278)
  _Files: `python/sglang/srt/speculative/domino_utils.py`, `test/registered/unit/spec/test_dflash_logits.py`_
- **2026-12-10** [`a23259ca4d`](https://github.com/sgl-project/sglang/commit/a23259ca4d) [#56836](https://github.com/sgl-project/sglang/pull/56836)
  [Test] basic_perf: Raise the VLM flashinfer TTFT limit to clear its measured range (#56836)
  _Files: `test/registered/basic_perf/test_vlm_serving_flashinfer.py`_
- **2026-12-10** [`de7d59fc93`](https://github.com/sgl-project/sglang/commit/de7d59fc93) [#51282](https://github.com/sgl-project/sglang/pull/51282)
  [Feat] Step5: Add Step-5-Preview model support (#51282)
  _Files: `docs/cookbook/autoregressive/StepFun/Step-5-Preview.mdx`, `docs/src/snippets/configs/stepfun-ai/step-5-preview.jsx`, `python/sglang/cli/_commands/stepfun-ai--Step-5-Preview.json`, `python/sglang/srt/arg_groups/model_overrides/__init__.py` _+12 more__
- **2026-12-10** [`d800c3c2e5`](https://github.com/sgl-project/sglang/commit/d800c3c2e5) [#53968](https://github.com/sgl-project/sglang/pull/53968)
  [Feat] kernel_plugins: K3.1 sparse-verify binding and topk_v2 PDL entry trigger (#53968)
  _Files: `python/sglang/kernels/jit/csrc/deepseek_v4/topk_v2.cuh`, `python/sglang/kernels/jit/include/sgl_kernel/deepseek_v4/topk_impl.cuh`, `python/sglang/kernels/ops/attention/dsv4/topk.py`, `python/sglang/srt/kernel_plugins/nvidia/kimi_k31_verify_binding.py` _+2 more__
- **2026-12-10** [`886c17fe24`](https://github.com/sgl-project/sglang/commit/886c17fe24) [#56601](https://github.com/sgl-project/sglang/pull/56601)
  [Perf] trtllm_mla: Refresh decode and verify CUDA graph metadata inside the graph (#56601)
  _Files: `python/sglang/srt/layers/attention/trtllm_mla_backend.py`, `test/registered/dcp/test_trtllm_mla_family_dcp_metadata.py`, `test/registered/unit/layers/attention/test_attention_graph_metadata_reuse.py`_
- **2026-12-10** [`c44cb15e3f`](https://github.com/sgl-project/sglang/commit/c44cb15e3f) [#56614](https://github.com/sgl-project/sglang/pull/56614)
  [Refactor] linear-attn: Resolve request units for verify scratch and select commit sources in one place (#56614)
  _Files: `python/sglang/srt/layers/attention/hybrid_linear_attn_backend.py`, `python/sglang/srt/layers/attention/linear/gdn_backend.py`, `python/sglang/srt/layers/attention/linear/kda_backend.py`, `python/sglang/srt/layers/attention/linear/utils.py` _+16 more__
- **2026-12-10** [`1238600b4d`](https://github.com/sgl-project/sglang/commit/1238600b4d) [#56564](https://github.com/sgl-project/sglang/pull/56564)
  [Fix] [AMD] muse-spark: Serve Muse Spark on MI455X (gfx1250) without launch-script environment (#56564)
  _Files: `docker/muse_gfx1250/launch.sh`, `docs/cookbook/autoregressive/Meta/MuseSparkOpen.mdx`, `docs/src/snippets/cookbook/model-index.jsx`, `python/sglang/srt/environ.py` _+1 more__
- **2026-12-09** [`0f853ba642`](https://github.com/sgl-project/sglang/commit/0f853ba642) [#55681](https://github.com/sgl-project/sglang/pull/55681)
  [Feat] qwen4: Capture aux hidden states for EAGLE3 and DFlash drafts (#55681)
  _Files: `python/sglang/srt/models/qwen4_exp.py`, `python/sglang/srt/models/qwen4_exp_mtp.py`_
- **2026-12-09** [`d6d3bbaa41`](https://github.com/sgl-project/sglang/commit/d6d3bbaa41) [#56623](https://github.com/sgl-project/sglang/pull/56623)
  [Fix] linear-attn: Write verify scratch at PP-stable rows in Mamba2, LFM2 and Lightning (#56623)
  _Files: `python/sglang/srt/layers/attention/hybrid_linear_attn_backend.py`, `python/sglang/srt/layers/attention/linear/lightning_backend.py`, `python/sglang/srt/layers/attention/linear/short_conv_backend.py`, `python/sglang/srt/layers/attention/mamba/mamba.py` _+2 more__
- **2026-12-09** [`9bdc40d917`](https://github.com/sgl-project/sglang/commit/9bdc40d917) [#56609](https://github.com/sgl-project/sglang/pull/56609)
  [Refactor] linear-attn: Let verify kernels write strided request scratch (#56609)
  _Files: `python/sglang/kernels/ops/attention/linear/fused_sigmoid_gating_recurrent.py`, `python/sglang/kernels/ops/mamba/mamba_state_scatter_triton.py`, `python/sglang/srt/layers/attention/linear/kernels/gdn_flashinfer.py`, `python/sglang/srt/layers/attention/linear/kernels/state_pool_io.py` _+9 more__
- **2026-12-09** [`f5a48c88b9`](https://github.com/sgl-project/sglang/commit/f5a48c88b9) [#55679](https://github.com/sgl-project/sglang/pull/55679)
  [Fix] qsa: Fall back from the SM121 KDA varlen kernel and allow the FP8 indexer on SM120 (#55679)
  _Files: `python/sglang/srt/arg_groups/model_overrides/qwen4_exp.py`, `python/sglang/srt/layers/attention/qwen_sparse_attn_backend.py`, `test/registered/kernels/ops/attention/qsa/test_qsa.py`_
- **2026-12-09** [`83076a04f0`](https://github.com/sgl-project/sglang/commit/83076a04f0) [#56472](https://github.com/sgl-project/sglang/pull/56472)
  [Feat] spec: --load-url for PD decode and count attention-DP ranks in dspark_sps_profiler (#56472)
  _Files: `python/sglang/benchmark/dspark_sps_profiler.py`_
- **2026-12-09** [`a745bafa90`](https://github.com/sgl-project/sglang/commit/a745bafa90) [#55462](https://github.com/sgl-project/sglang/pull/55462)
  [Perf] DFlash: Capture aux draft-KV append graphs at startup over decode buckets (#55462)
  _Files: `python/sglang/srt/environ.py`, `python/sglang/srt/model_executor/model_runner.py`, `python/sglang/srt/models/dflash.py`, `python/sglang/srt/models/dspark_minimax.py` _+4 more__
- **2026-12-09** [`351ae68f0d`](https://github.com/sgl-project/sglang/commit/351ae68f0d) [#55234](https://github.com/sgl-project/sglang/pull/55234)
  [Perf] [NVIDIA] minimax-m3: SM90 FP8-KV sparse prefill block selection kernels (#55234)
  _Files: `python/sglang/kernels/ops/attention/minimax_sparse/prefill/_union_tile_fp8_sm90_kernels.py`, `python/sglang/kernels/ops/attention/minimax_sparse/prefill/union_tile_fp8_sm90.py`, `test/registered/kernels/ops/attention/test_minimax_sm90_sparse_attn.py`_
- **2026-12-09** [`3796891e0b`](https://github.com/sgl-project/sglang/commit/3796891e0b) [#53685](https://github.com/sgl-project/sglang/pull/53685)
  [Perf] [NVIDIA] hunyuan_v4_flash: Run small-batch iHC post + pre + RMSNorm in a cluster CUDA kernel on SM90 (#53685)
  _Files: `python/sglang/kernels/jit/csrc/hunyuan/ihc_cluster.cuh`, `python/sglang/kernels/ops/layernorm/__init__.py`, `python/sglang/kernels/ops/layernorm/hy4_ihc.py`, `python/sglang/kernels/ops/layernorm/hy4_ihc_cluster.py` _+3 more__
- **2026-12-09** [`3d3b189704`](https://github.com/sgl-project/sglang/commit/3d3b189704) [#56672](https://github.com/sgl-project/sglang/pull/56672)
  [Doc] cookbook: Refresh SemiAnalysis AgentX launches (Qwen3.8 H200 concurrency points, Muse Spark GB300 on main) (#56672)
  _Files: `docs/src/snippets/agentx/MiniMaxAI/minimax-m3.1.jsx`, `docs/src/snippets/agentx/Qwen/qwen3.8-flash-next.jsx`, `docs/src/snippets/agentx/deepseek-ai/deepseek-v4_1.jsx`, `docs/src/snippets/agentx/meta-models/muse-spark-open.jsx` _+4 more__
- **2026-12-09** [`5efb435ac5`](https://github.com/sgl-project/sglang/commit/5efb435ac5) [#54660](https://github.com/sgl-project/sglang/pull/54660)
  [Perf] [NVIDIA] inkling2: Run far keys unmasked and prefetch the bias in Hopper DSpark verify on an MXFP8 KV cache (#54660)
  _Files: `python/sglang/kernels/ops/attention/inkling2_decode_attention_sm90.py`, `test/registered/kernels/ops/attention/test_inkling2_decode_partials_sm90.py`, `test/registered/kernels/ops/attention/test_inkling2_rel_verify_mxfp8_sm120.py`, `test/registered/unit/models/test_inkling2_sm90.py`_
- **2026-12-09** [`77efa09113`](https://github.com/sgl-project/sglang/commit/77efa09113) [#55190](https://github.com/sgl-project/sglang/pull/55190)
  [Perf] [AMD] qsa: Qwen4 Day0-1 Split-K sparse decode and verify attention that reads the KV pool in place on HIP (#55190)
  _Files: `python/sglang/srt/environ.py`, `python/sglang/srt/layers/attention/qsa/sparse_attn.py`, `python/sglang/srt/layers/attention/qwen_sparse_attn_backend.py`, `test/registered/kernels/ops/attention/qsa/test_qsa_hip_splitk_decode.py`_
- **2026-12-09** [`e27e2328d7`](https://github.com/sgl-project/sglang/commit/e27e2328d7) [#48893](https://github.com/sgl-project/sglang/pull/48893)
  [Perf] [AMD] attention: fused prefix K and FP8 MLA prefill attention via ASM FMHA on gfx1250 (#48893)
  _Files: `python/sglang/srt/layers/attention/aiter_backend.py`, `test/registered/attention/test_aiter_mla_prefix_fused_k.py`_
- **2026-12-09** [`2118303b0a`](https://github.com/sgl-project/sglang/commit/2118303b0a) [#55134](https://github.com/sgl-project/sglang/pull/55134)
  [Feat] session: A streaming session can share its history on every turn (#55134)
  _Files: `python/sglang/kernels/ops/mamba/sconv_tracking.py`, `python/sglang/srt/configs/hybrid_arch.py`, `python/sglang/srt/layers/attention/linear/inkling_sconv_backend.py`, `python/sglang/srt/managers/io_struct.py` _+21 more__
- **2026-12-09** [`aedbce50b7`](https://github.com/sgl-project/sglang/commit/aedbce50b7) [#55095](https://github.com/sgl-project/sglang/pull/55095)
  [Fix] [NVIDIA] minimax_m3: Run MSA-v1 NVFP4 decode on SM107 (Rubin) (#55095)
  _Files: `python/sglang/kernels/jit/csrc/minimax/msa_v1/attn/dequant.cuh`, `python/sglang/kernels/ops/kvcache/msa_v1_compact_dequant.py`, `python/sglang/srt/layers/attention/minimax_sparse/msa_v1_backend.py`, `python/sglang/srt/layers/attention/minimax_sparse_ops/msa_plan.py` _+3 more__
- **2026-12-09** [`85a254cbd2`](https://github.com/sgl-project/sglang/commit/85a254cbd2) [#51313](https://github.com/sgl-project/sglang/pull/51313)
  [Fix] dsa: Read paged MQA logits schedule after griddepcontrol_wait (#51313)
  _Files: `python/sglang/kernels/ops/attention/dsa/cutedsl_fp8_paged_mqa_logits.py`, `test/registered/kernels/ops/attention/test_cute_dsl_fp8_paged_mqa_logits.py`_
- **2026-12-09** [`93b812f0df`](https://github.com/sgl-project/sglang/commit/93b812f0df) [#56364](https://github.com/sgl-project/sglang/pull/56364)
  [Doc] cookbook: Restore the Qwen3.8-Flash-Next Mintlify preview (#56364)
  _Files: `docs/src/snippets/agentx/Qwen/qwen3.8-flash-next-mi355x.jsx`_
- **2026-12-09** [`353bb3364f`](https://github.com/sgl-project/sglang/commit/353bb3364f) [#56491](https://github.com/sgl-project/sglang/pull/56491)
  [Perf] qsa: Use in-place paged sparse prefill for cached-prefix extend (#56491)
  _Files: `python/sglang/srt/layers/attention/qwen_sparse_attn_backend.py`, `test/registered/kernels/ops/attention/qsa/test_qsa.py`, `test/registered/unit/layers/attention/test_qsa_paged_prefill_dispatch.py`_
- **2026-12-09** [`7f62ae7725`](https://github.com/sgl-project/sglang/commit/7f62ae7725) [#56514](https://github.com/sgl-project/sglang/pull/56514)
  [Test] [NPU] deepseek_v4: temporarily disable prefill graph in A3 16P accuracy case (#56514)
  _Files: `test/registered/npu/accuracy/deepseek_v4_flash/test_npu_deepseek_v4_flash_w8a8_8p_gpqa.py`_
- **2026-12-09** [`38bf6eff1c`](https://github.com/sgl-project/sglang/commit/38bf6eff1c) [#56450](https://github.com/sgl-project/sglang/pull/56450)
  [Perf] dsa: Score the prefill lite top-k on this rank's ShardQ rows only (#56450)
  _Files: `python/sglang/srt/layers/attention/dsa/dsa_indexer.py`, `test/registered/kernels/ops/attention/test_dsa_prefill_fp8_indexer.py`_
- **2026-12-09** [`fcf19e481c`](https://github.com/sgl-project/sglang/commit/fcf19e481c) [#53919](https://github.com/sgl-project/sglang/pull/53919)
  [Perf] beam-search: Replay beam decode graphs for any mix of beam widths (#53919)
  _Files: `docs/docs/references/environment_variables.mdx`, `python/sglang/kernels/ops/attention/__init__.py`, `python/sglang/kernels/ops/attention/beam_shared_context_split_kv.py`, `python/sglang/kernels/ops/attention/beam_shared_context_variable_width.py` _+11 more__
- **2026-12-09** [`020a303bfe`](https://github.com/sgl-project/sglang/commit/020a303bfe) [#56415](https://github.com/sgl-project/sglang/pull/56415)
  [Perf] diffusion: Pipeline Ulysses head groups down to two waves of attention tiles (#56415)
  _Files: `python/sglang/multimodal_gen/runtime/distributed/device_communicators/ipc_a2a_multi.py`, `python/sglang/multimodal_gen/test/single_test_file/test_ipc_a2a_multi_gpu.py`_
- **2026-12-09** [`3517ced116`](https://github.com/sgl-project/sglang/commit/3517ced116) [#56455](https://github.com/sgl-project/sglang/pull/56455)
  [Fix] qsa: Keep MTP draft-decode rows valid-first so packed decode attends the drafted tokens (#56455)
  _Files: `python/sglang/srt/layers/attention/qsa/sparse_attn.py`, `python/sglang/srt/layers/attention/qwen_sparse_attn_backend.py`, `test/registered/kernels/ops/attention/qsa/test_qsa.py`_
- **2026-12-08** [`b547666ddf`](https://github.com/sgl-project/sglang/commit/b547666ddf) [#50272](https://github.com/sgl-project/sglang/pull/50272)
  [Fix] DSV4: count folded encoder-SWA replay rows in the prefill-graph DP vote (#50272)
  _Files: `python/sglang/srt/layers/attention/deepseek_v4_backend.py`, `python/sglang/srt/model_executor/encoder_swa_replay.py`, `test/registered/unit/layers/test_dsv41_hip_prefill_graph_tail.py`, `test/registered/unit/layers/test_dsv41_late_layer_tail_readers.py`_
- **2026-12-08** [`0b82e7b5aa`](https://github.com/sgl-project/sglang/commit/0b82e7b5aa) [#55443](https://github.com/sgl-project/sglang/pull/55443)
  [Perf] [NVIDIA] qsa: Run SM90 sparse decode through FA3 paged attention over the KV pool (#55443)
  _Files: `python/sglang/srt/layers/attention/qsa/sparse_attn.py`, `python/sglang/srt/layers/attention/qwen_sparse_attn_backend.py`, `test/registered/kernels/ops/attention/qsa/test_qsa_fa3_paged_decode.py`_
- **2026-12-08** [`97cbe93cbf`](https://github.com/sgl-project/sglang/commit/97cbe93cbf) [#56015](https://github.com/sgl-project/sglang/pull/56015)
  [Fix] linear-attn: Keep padded verify entries off a request's scratch row (#56015)
  _Files: `python/sglang/srt/layers/attention/linear/utils.py`, `test/registered/kernels/ops/attention/test_fused_verify_triton_gdn.py`, `test/registered/unit/spec/test_ngram_mamba_verify_update.py`_
- **2026-12-08** [`9ac41e0a05`](https://github.com/sgl-project/sglang/commit/9ac41e0a05) [#53054](https://github.com/sgl-project/sglang/pull/53054)
  [Fix] [AMD] attention: guard None custom_mask in aiter CUDA-graph verify (DSpark MLA+TP) (#53054)
  _Files: `python/sglang/srt/layers/attention/aiter_backend.py`_
- **2026-12-08** [`371a13af3d`](https://github.com/sgl-project/sglang/commit/371a13af3d) [#56062](https://github.com/sgl-project/sglang/pull/56062)
  [Doc] [NVIDIA] cookbook: Add Vera Rubin recipe for DeepSeek-V4.1-Flash-1017 (#56062)
  _Files: `docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4_1.mdx`, `docs/scripts/tests/deepseek-v4_1-playground.test.mjs`, `docs/src/snippets/configs/deepseek-ai/deepseek-v4_1.jsx`, `docs/src/snippets/cookbook/model-index.jsx`_
- **2026-12-08** [`291657290b`](https://github.com/sgl-project/sglang/commit/291657290b) [#55249](https://github.com/sgl-project/sglang/pull/55249)
  [Perf] kimi_k3: Overlap attention-TP shared-expert collectives on a side stream (#55249)
  _Files: `python/sglang/srt/layers/communication/k3_sp_collective.py`, `python/sglang/srt/models/kimi_k3.py`_
- **2026-12-08** [`3d4f0658d1`](https://github.com/sgl-project/sglang/commit/3d4f0658d1) [#56157](https://github.com/sgl-project/sglang/pull/56157)
  [Fix] linear-attn: Key KDA fused-accept scratch by request row (#56157)
  _Files: `python/sglang/srt/layers/attention/hybrid_linear_attn_backend.py`, `python/sglang/srt/layers/attention/linear/kda_backend.py`, `python/sglang/srt/layers/attention/linear/kernels/kda_flashinfer.py`, `python/sglang/srt/layers/attention/mamba/mamba2_metadata.py` _+3 more__
- **2026-12-08** [`91f40b144d`](https://github.com/sgl-project/sglang/commit/91f40b144d) [#56347](https://github.com/sgl-project/sglang/pull/56347)
  [Doc] [NPU] cookbook: update npu cookbooks (#56347)
  _Files: `docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4.mdx`, `docs/cookbook/autoregressive/GLM/GLM-5.1.mdx`, `docs/cookbook/autoregressive/GLM/GLM-5.2.mdx`, `docs/cookbook/autoregressive/MiniMax/MiniMax-M2.5.mdx` _+18 more__
- **2026-12-08** [`6d6b760f80`](https://github.com/sgl-project/sglang/commit/6d6b760f80) [#56160](https://github.com/sgl-project/sglang/pull/56160)
  [Fix] linear-attn: Pass contiguous q/k/v to the FlashInfer KDA verify kernel (#56160)
  _Files: `python/sglang/srt/layers/attention/linear/kernels/kda_flashinfer.py`, `test/registered/attention/test_kda_decode_flashinfer.py`_
- **2026-12-08** [`7f61bb6e62`](https://github.com/sgl-project/sglang/commit/7f61bb6e62) [#56356](https://github.com/sgl-project/sglang/pull/56356)
  [Doc] cookbook: Refresh SemiAnalysis AgentX launches (Qwen3.8 RTX PRO 6000, GLM-5.3 B300 / H200) (#56356)
  _Files: `docs/src/snippets/agentx/MiniMaxAI/minimax-m3.1.jsx`, `docs/src/snippets/agentx/Qwen/qwen3.8-flash-next.jsx`, `docs/src/snippets/agentx/deepseek-ai/deepseek-v4_1.jsx`, `docs/src/snippets/agentx/meta-models/muse-spark-open.jsx` _+4 more__
- **2026-12-08** [`293c6208a7`](https://github.com/sgl-project/sglang/commit/293c6208a7) [#53219](https://github.com/sgl-project/sglang/pull/53219)
  [Fix] minimax-m3: Build the MSA-v1 page table with one 2-D gather (#53219)
  _Files: `python/sglang/srt/layers/attention/minimax_sparse_ops/msa_plan.py`_
- **2026-12-08** [`d38c3eca8d`](https://github.com/sgl-project/sglang/commit/d38c3eca8d) [#53523](https://github.com/sgl-project/sglang/pull/53523)
  [Fix] multimodal: Load GLM-5.3-Flash media processors with a separate tokenizer (#53523)
  _Files: `python/sglang/srt/hf_transformers/processor.py`, `test/registered/unit/utils/test_hf_transformers.py`_
- **2026-12-08** [`79ad62bcfb`](https://github.com/sgl-project/sglang/commit/79ad62bcfb) [#42688](https://github.com/sgl-project/sglang/pull/42688)
  [Fix] GDN: Mask unused ReplaySSM history before checkpoint arithmetic (#42688)
  _Files: `python/sglang/kernels/ops/attention/linear/gdn_replayssm_spec_decode.py`, `test/registered/attention/unittests/gdn/test_gdn_replayssm_compact_commit.py`_
- **2026-12-08** [`6a3986496a`](https://github.com/sgl-project/sglang/commit/6a3986496a) [#48600](https://github.com/sgl-project/sglang/pull/48600)
  [Feat] [Intel] HiCache: Support unified-memory HiCache on XPU (#48600)
  _Files: `docs/docs/hardware-platforms/xpu.mdx`, `python/sglang/srt/mem_cache/kv/alloc/band.py`, `python/sglang/srt/mem_cache/kv/memory/host_backing.py`, `python/sglang/srt/mem_cache/memory_pool.py` _+12 more__
- **2026-12-08** [`ced7b28436`](https://github.com/sgl-project/sglang/commit/ced7b28436) [#56151](https://github.com/sgl-project/sglang/pull/56151)
  [CI] [NPU] npu-nightly: Fix GLM-5.3-Flash router policy and Kimi-K3 32P warmup timeout (#56151)
  _Files: `test/registered/npu/accuracy/glm5_3/test_npu_glm_5_3_flash_w8a8_1p1d_16p_gpqa.py`, `test/registered/npu/accuracy/kimi_k3/test_npu_kimi_k3_w4a8_32p_gpqa.py`, `test/registered/npu/performance/glm5_3/test_npu_glm_5_3_flash_w8a8_1p1d_16p_in128k_out1k_prefix100_20ms.py`_
- **2026-12-08** [`1123916839`](https://github.com/sgl-project/sglang/commit/1123916839) [#54322](https://github.com/sgl-project/sglang/pull/54322)
  [Perf] [SM80] deepseek_v4: Fuse the indexer head scores into one kernel on SM80 (#54322)
  _Files: `python/sglang/kernels/ops/attention/dsv4/index_score_reduce.py`, `python/sglang/srt/layers/attention/dsv4/dsv41_sparse.py`, `test/registered/kernels/ops/attention/dsv4/test_index_score_reduce.py`_
- **2026-12-08** [`36db012c3e`](https://github.com/sgl-project/sglang/commit/36db012c3e) [#54733](https://github.com/sgl-project/sglang/pull/54733)
  [Perf] [NVIDIA] minimax-m3: Add an early-release instantiation of the decode radix top-k (#54733)
  _Files: `python/sglang/kernels/jit/csrc/minimax/minimax_decode_topk.cuh`, `python/sglang/kernels/ops/attention/minimax_decode_topk.py`, `test/registered/kernels/ops/attention/test_minimax_decode_topk.py`_
- **2026-12-08** [`a058e010f8`](https://github.com/sgl-project/sglang/commit/a058e010f8) [#55520](https://github.com/sgl-project/sglang/pull/55520)
  [Fix] [AMD] dsa: Use two pipeline stages for DCP sparse MLA decode on Triton 3.9 (#55520)
  _Files: `python/sglang/kernels/ops/attention/dsa/triton_sparse_mla_decode.py`_
- **2026-12-08** [`f83de775b3`](https://github.com/sgl-project/sglang/commit/f83de775b3) [#49563](https://github.com/sgl-project/sglang/pull/49563)
  [Perf] [AMD] dsv4: Decoder tail graphs and any-context breakable prefill graph for V4.1 on HIP (#49563)
  _Files: `python/sglang/srt/layers/attention/deepseek_v4_backend_hip_radix.py`, `python/sglang/srt/models/deepseek_v4.py`, `python/sglang/srt/models/deepseek_v4_replay_tail.py`, `test/registered/attention/unittests/dsv4/test_dsv41_bcg_hip.py` _+1 more__
- **2026-12-08** [`83f2bd6a54`](https://github.com/sgl-project/sglang/commit/83f2bd6a54) [#56171](https://github.com/sgl-project/sglang/pull/56171)
  [Doc] [AMD] cookbook: Add single-GPU Qwen3.8-Flash-Next FP8 AgentX recipe on MI355X (#56171)
  _Files: `docs/cookbook/autoregressive/Qwen/Qwen3.8-Flash-Next.mdx`, `docs/src/snippets/agentx/Qwen/qwen3.8-flash-next-mi355x.jsx`_
- **2026-12-08** [`8e7ea124dd`](https://github.com/sgl-project/sglang/commit/8e7ea124dd) [#53023](https://github.com/sgl-project/sglang/pull/53023)
  [Perf] [AMD] dsv41: Faster prefill small kernels (SwiGLU MXFP8, indexer top-k, MXFP8 quant) (#53023)
  _Files: `python/sglang/kernels/ops/activation/silu_and_mul_clamp_hip.py`, `python/sglang/kernels/ops/activation/silu_and_mul_clamp_mxfp8_flydsl.py`, `python/sglang/kernels/ops/attention/dsv4/candidate_blocks_hip.py`, `python/sglang/kernels/ops/quantization/mxfp8_amd_gfx95.py` _+1 more__
- **2026-12-08** [`536dd58d5d`](https://github.com/sgl-project/sglang/commit/536dd58d5d) [#51069](https://github.com/sgl-project/sglang/pull/51069)
  [Fix] [NPU] multimodal_gen: Fix LLaDA-Image support for NPU backend (#51069)
  _Files: `python/sglang/multimodal_gen/runtime/layers/layernorm.py`, `python/sglang/multimodal_gen/runtime/models/dits/llada_image.py`, `python/sglang/multimodal_gen/runtime/pipelines_core/stages/model_specific_stages/llada_image/conditioning.py`, `python/sglang/srt/configs/model_config.py` _+2 more__
- **2026-12-08** [`eca8f5490d`](https://github.com/sgl-project/sglang/commit/eca8f5490d) [#51268](https://github.com/sgl-project/sglang/pull/51268)
  [Perf] [AMD] dsv41: Sparse attention on aiter opus for the V41_NEW KV layout (4/5) (#51268)
  _Files: `python/sglang/kernels/ops/attention/dsv4/opus_v41_attention_hip.py`, `python/sglang/kernels/ops/attention/dsv4/q_rope_quant_hip.py`, `python/sglang/srt/environ.py`, `python/sglang/srt/layers/attention/deepseek_v4_backend_hip_radix.py` _+4 more__
- **2026-12-08** [`e17d12107e`](https://github.com/sgl-project/sglang/commit/e17d12107e) [#46786](https://github.com/sgl-project/sglang/pull/46786)
  [Fix] [AMD] deterministic: Use one partition in the MiniMax Gluon sparse prefill (#46786)
  _Files: `python/sglang/kernels/ops/attention/minimax_sparse/common/utils.py`, `python/sglang/kernels/ops/attention/minimax_sparse/prefill/gluon_prefill.py`, `test/registered/unit/layers/attention/test_minimax_gluon_prefill_splits.py`_
- **2026-12-08** [`3a796eaf66`](https://github.com/sgl-project/sglang/commit/3a796eaf66) [#48426](https://github.com/sgl-project/sglang/pull/48426)
  [Fix] deterministic: Size the MQA-logits chunks without free memory (#48426)
  _Files: `python/sglang/srt/layers/attention/mqa_logits_utils.py`, `test/registered/unit/layers/attention/test_dsa_mqa_logits_chunking.py`_
- **2026-12-08** [`0d040b10b6`](https://github.com/sgl-project/sglang/commit/0d040b10b6) [#50099](https://github.com/sgl-project/sglang/pull/50099)
  [Perf] [AMD] deterministic: Allow AITER MLA decode on gfx950 with a fixed KV split count (#50099)
  _Files: `python/sglang/srt/arg_groups/overrides.py`, `python/sglang/srt/layers/attention/aiter_backend.py`, `test/registered/attention/test_aiter_mla_decode_deterministic.py`, `test/registered/unit/layers/attention/test_aiter_verify_metadata.py` _+1 more__
- **2026-12-08** [`6759201afa`](https://github.com/sgl-project/sglang/commit/6759201afa) [#56126](https://github.com/sgl-project/sglang/pull/56126)
  [Refactor] kernel_plugins: Give the Kimi K3.1 DFlash runtime round methods in its binding (#56126)
  _Files: `python/sglang/srt/kernel_plugins/nvidia/kimi_k31_dflash_binding.py`, `test/registered/unit/kernel_plugins/nvidia/test_megakernel_runtime.py`_
- **2026-12-08** [`12a4308443`](https://github.com/sgl-project/sglang/commit/12a4308443) [#56117](https://github.com/sgl-project/sglang/pull/56117)
  [Refactor] gdn: Replace FlashInferGDNKernel.use_state_pool with per-use conditions (#56117)
  _Files: `python/sglang/srt/layers/attention/linear/kernels/gdn_flashinfer.py`, `test/registered/attention/test_gdn_flashinfer_post_capture.py`, `test/registered/attention/unittests/gdn/test_flashinfer.py`, `test/registered/unit/layers/attention/test_gdn_flashinfer_alignment.py` _+2 more__
- **2026-12-08** [`de96b60a74`](https://github.com/sgl-project/sglang/commit/de96b60a74) [#56112](https://github.com/sgl-project/sglang/pull/56112)
  [Test] layer-boundary: Give the Qwen4-Exp test configs num_experts (#56112)
  _Files: `test/registered/unit/layer_boundary/test_gated_residual_ops.py`, `test/registered/unit/layer_boundary/test_token_order_attention.py`_
- **2026-12-08** [`4a498f4680`](https://github.com/sgl-project/sglang/commit/4a498f4680) [#55288](https://github.com/sgl-project/sglang/pull/55288)
  [Perf] [NVIDIA] gdn: Run the FlashInfer GDN decode in place on the state pool on SM90 (#55288)
  _Files: `python/sglang/srt/layers/attention/linear/kernels/gdn_flashinfer.py`, `test/registered/attention/test_gdn_flashinfer_post_capture.py`, `test/registered/unit/layers/attention/test_linear_state_pool_padding.py`_

## Multimodal  (95 commits)

- **2026-12-15** [`6dd48fb054`](https://github.com/sgl-project/sglang/commit/6dd48fb054) [#58167](https://github.com/sgl-project/sglang/pull/58167)
  [Fix] diffusion: Create runtime LoRA adapter parameters without requires_grad (#58167)
  _Files: `python/sglang/multimodal_gen/runtime/layers/lora/linear.py`, `python/sglang/multimodal_gen/test/unit/test_lora_inference_mode.py`_
- **2026-12-15** [`4cd4e036cc`](https://github.com/sgl-project/sglang/commit/4cd4e036cc) [#51354](https://github.com/sgl-project/sglang/pull/51354)
  [Refactor] multimodal_gen: Move Wan T2V and Wan2.2 TI2V onto the shared request-size alignment (#51354)
  _Files: `python/sglang/multimodal_gen/configs/sample/wan.py`, `python/sglang/multimodal_gen/test/unit/test_sampling_params.py`_
- **2026-12-15** [`d0a6574550`](https://github.com/sgl-project/sglang/commit/d0a6574550) [#54445](https://github.com/sgl-project/sglang/pull/54445)
  [Fix] VLM: Retry Qwen-VL video decode and resize on CPU after GPU OOM (#54445)
  _Files: `.github/workflows/_pr-test-detect-changes.yml`, `.github/workflows/pr-test-amd.yml`, `python/sglang/srt/multimodal/processors/interns1pro.py`, `python/sglang/srt/multimodal/processors/qwen_vl.py` _+7 more__
- **2026-12-15** [`f300978e81`](https://github.com/sgl-project/sglang/commit/f300978e81) [#58164](https://github.com/sgl-project/sglang/pull/58164)
  [Fix] diffusion: Log DMD timesteps before copying them to the device (#58164)
  _Files: `python/sglang/multimodal_gen/runtime/pipelines_core/stages/timestep_preparation.py`_
- **2026-12-15** [`aed05b7c5a`](https://github.com/sgl-project/sglang/commit/aed05b7c5a) [#55177](https://github.com/sgl-project/sglang/pull/55177)
  [Feat] diffusion: support HunyuanVideo-1.5 text-to-video and image-to-video (#55177)
  _Files: `docs/cookbook/diffusion/Tencent/HunyuanVideo-1.5.mdx`, `docs/docs.json`, `docs/src/snippets/configs/tencent/hunyuanvideo-1.5.jsx`, `docs/src/snippets/cookbook/model-index.jsx` _+21 more__
- **2026-12-15** [`5e7414fd6b`](https://github.com/sgl-project/sglang/commit/5e7414fd6b) [#54293](https://github.com/sgl-project/sglang/pull/54293)
  [Fix] diffusion: Fall back to native norm without CPU sgl-kernel ops (#54293)
  _Files: `python/sglang/kernels/ops/diffusion/modulate/scale_shift_triton.py`, `python/sglang/multimodal_gen/runtime/layers/layernorm.py`, `python/sglang/multimodal_gen/test/unit/test_layernorm_cpu_op_fallback.py`_
- **2026-12-14** [`2e64d25d13`](https://github.com/sgl-project/sglang/commit/2e64d25d13) [#54560](https://github.com/sgl-project/sglang/pull/54560)
  [Perf] tokenizer_manager: Strip unused multimodal pixel tensors on PD decode dispatch (#54560)
  _Files: `python/sglang/srt/managers/tokenizer_manager.py`, `python/sglang/srt/model_loader/utils.py`, `python/sglang/srt/models/glm5_next.py`, `python/sglang/srt/models/glm5_next_nextn.py` _+1 more__
- **2026-12-14** [`0f3830f544`](https://github.com/sgl-project/sglang/commit/0f3830f544) [#55516](https://github.com/sgl-project/sglang/pull/55516)
  [Perf] multimodal: Reuse the fast-processor CUDA pool and release it when idle (#55516)
  _Files: `python/sglang/srt/multimodal/multimodal_processor_mixin.py`, `python/sglang/srt/multimodal/processors/base_processor.py`, `test/registered/unit/multimodal/test_fast_processor_cuda_pool.py`, `test/registered/unit/multimodal/test_processor_device_selection.py`_
- **2026-12-14** [`87dc239990`](https://github.com/sgl-project/sglang/commit/87dc239990) [#57572](https://github.com/sgl-project/sglang/pull/57572)
  [Feat] diffusion/action: Commit Praxis sessions only after successful inference (#57572)
  _Files: `docs/docs/sglang-diffusion/api/openai_api.mdx`, `python/sglang/multimodal_gen/configs/sample/action.py`, `python/sglang/multimodal_gen/configs/sample/praxis.py`, `python/sglang/multimodal_gen/runtime/entrypoints/action/api.py` _+8 more__
- **2026-12-14** [`ff34db9057`](https://github.com/sgl-project/sglang/commit/ff34db9057) [#57968](https://github.com/sgl-project/sglang/pull/57968)
  [Fix] diffusion/vidu_s3: Keep the folded text encoder resident when its shard fits (#57968)
  _Files: `python/sglang/multimodal_gen/configs/pipeline_configs/base.py`, `python/sglang/multimodal_gen/configs/pipeline_configs/vidu_s3.py`, `python/sglang/multimodal_gen/runtime/server_args/auto_tune.py`, `python/sglang/multimodal_gen/test/unit/test_vidu_s3.py`_
- **2026-12-14** [`eb6e9b06eb`](https://github.com/sgl-project/sglang/commit/eb6e9b06eb) [#55562](https://github.com/sgl-project/sglang/pull/55562)
  [Fix] openai: Align native Qwen4 tool-result media with prompt order (#55562)
  _Files: `python/sglang/srt/entrypoints/openai/serving_chat.py`, `python/sglang/srt/multimodal/processors/base_processor.py`, `python/sglang/srt/multimodal/processors/qwen_vl.py`, `python/sglang/srt/multimodal/qwen_vl_media_processing.py` _+7 more__
- **2026-12-14** [`db37836dec`](https://github.com/sgl-project/sglang/commit/db37836dec) [#57594](https://github.com/sgl-project/sglang/pull/57594)
  [Perf] diffusion/sensenova: Replay both CFG branches for a single high-quality image (#57594)
  _Files: `docs/cookbook/diffusion/SenseNova/SenseNova-U1.5-8B-MoT.mdx`, `python/sglang/multimodal_gen/runtime/models/sensenova_u1/neo_unify/generation_graph.py`, `python/sglang/multimodal_gen/runtime/models/sensenova_u1/neo_unify/modeling_neo_chat.py`, `python/sglang/multimodal_gen/runtime/models/sensenova_u1/neo_unify/modeling_qwen3.py` _+2 more__
- **2026-12-14** [`efb1220eb4`](https://github.com/sgl-project/sglang/commit/efb1220eb4) [#51418](https://github.com/sgl-project/sglang/pull/51418)
  [Fix] diffusion/ltx2: Round num_frames to 8k+1 so the audio matches the decoded video (#51418)
  _Files: `python/sglang/multimodal_gen/configs/pipeline_configs/ltx_2.py`, `python/sglang/multimodal_gen/test/test_utils.py`, `python/sglang/multimodal_gen/test/unit/test_ltx2_num_frames.py`_
- **2026-12-14** [`c91a64dc3a`](https://github.com/sgl-project/sglang/commit/c91a64dc3a) [#57665](https://github.com/sgl-project/sglang/pull/57665)
  [Perf] diffusion: Share the MOSS-Image FFN across CFG branches (#57665)
  _Files: `docs/cookbook/diffusion/OpenMOSS/MOSS-Image.mdx`, `python/sglang/multimodal_gen/runtime/models/dits/moss_image.py`, `python/sglang/multimodal_gen/runtime/pipelines_core/stages/model_specific_stages/moss_image.py`, `python/sglang/multimodal_gen/test/unit/test_moss_image.py`_
- **2026-12-14** [`e3397d9b9d`](https://github.com/sgl-project/sglang/commit/e3397d9b9d) [#56285](https://github.com/sgl-project/sglang/pull/56285)
  [Fix] diffusion: Index the caller's modulation tensors in select01 and drop the zero scale-shift fast path (#56285)
  _Files: `python/sglang/kernels/ops/diffusion/modulate/scale_shift_triton.py`, `test/registered/kernels/ops/diffusion/test_modulate.py`_
- **2026-12-14** [`0c636b6d7e`](https://github.com/sgl-project/sglang/commit/0c636b6d7e) [#57570](https://github.com/sgl-project/sglang/pull/57570)
  [Perf] diffusion: Reuse Qwen-Image 2.1 prefix K/V across cached graph steps (#57570)
  _Files: `python/sglang/multimodal_gen/runtime/breakable_cuda_graph/model_padders/qwen_image21.py`, `python/sglang/multimodal_gen/runtime/breakable_cuda_graph/runner.py`, `python/sglang/multimodal_gen/runtime/models/dits/qwen_image21.py`, `python/sglang/multimodal_gen/test/unit/test_diffusion_bcg_padding.py` _+1 more__
- **2026-12-14** [`6f663bc296`](https://github.com/sgl-project/sglang/commit/6f663bc296) [#57637](https://github.com/sgl-project/sglang/pull/57637)
  [Perf] diffusion/sensenova: Replay text prefill for single-image generation (#57637)
  _Files: `docs/cookbook/diffusion/SenseNova/SenseNova-U1.5-8B-MoT.mdx`, `python/sglang/multimodal_gen/runtime/models/sensenova_u1/neo_unify/generation_graph.py`, `python/sglang/multimodal_gen/runtime/models/sensenova_u1/neo_unify/modeling_neo_chat.py`, `python/sglang/multimodal_gen/test/unit/test_sensenova_u1_backbone.py`_
- **2026-12-14** [`43e0de9b04`](https://github.com/sgl-project/sglang/commit/43e0de9b04) [#57511](https://github.com/sgl-project/sglang/pull/57511)
  [Perf] diffusion/anima: Fuse BF16 Q/K RMSNorm with FP32 RoPE on SM103 (#57511)
  _Files: `python/sglang/kernels/ops/diffusion/README.md`, `python/sglang/kernels/ops/diffusion/__init__.py`, `python/sglang/kernels/ops/diffusion/rope/rope_rotate_half_fp32.py`, `python/sglang/multimodal_gen/runtime/models/dits/anima.py` _+1 more__
- **2026-12-14** [`e64bd2a5ff`](https://github.com/sgl-project/sglang/commit/e64bd2a5ff) [#57536](https://github.com/sgl-project/sglang/pull/57536)
  [Perf] diffusion/sensenova: Replay image generation for paired requests (#57536)
  _Files: `docs/cookbook/diffusion/SenseNova/SenseNova-U1.5-8B-MoT.mdx`, `python/sglang/multimodal_gen/runtime/pipelines_core/stages/model_specific_stages/sensenova_u1/stages/generation.py`, `python/sglang/multimodal_gen/test/unit/test_sensenova_u1.py`, `python/sglang/multimodal_gen/test/unit/test_sensenova_u1_backbone.py`_
- **2026-12-14** [`8e4fe8b74c`](https://github.com/sgl-project/sglang/commit/8e4fe8b74c) [#57565](https://github.com/sgl-project/sglang/pull/57565)
  [Perf] diffusion: Skip Vidu-S3 Editing Mini source upsampling on VAE cache hits (#57565)
  _Files: `python/sglang/multimodal_gen/runtime/pipelines_core/stages/model_specific_stages/vidu_s3.py`, `python/sglang/multimodal_gen/runtime/pipelines_core/stages/model_specific_stages/vidu_s3_media.py`, `python/sglang/multimodal_gen/test/unit/test_vidu_s3.py`_
- **2026-12-14** [`f53985e210`](https://github.com/sgl-project/sglang/commit/f53985e210) [#55589](https://github.com/sgl-project/sglang/pull/55589)
  [Perf] [NVIDIA] diffusion: Pipeline TP2 PCIe peer partials via copy-engine push (MiniMax-H3,Qwen-Image-2.1, Z-Image) (#55589)
  _Files: `python/sglang/multimodal_gen/runtime/distributed/device_communicators/tp_peer_partial.py`, `python/sglang/multimodal_gen/runtime/platforms/cuda.py`, `python/sglang/multimodal_gen/test/unit/test_ipc_a2a_lifecycle.py`_
- **2026-12-14** [`004827c913`](https://github.com/sgl-project/sglang/commit/004827c913) [#52205](https://github.com/sgl-project/sglang/pull/52205)
  [Fix] multimodal: Remove unnecessary pin_memory() in CPU video decoding and preprocessing (#52205)
  _Files: `python/sglang/srt/multimodal/processors/ernie45_vl.py`, `python/sglang/srt/multimodal/qwen_vl_media_processing.py`, `python/sglang/srt/utils/video_decoder.py`, `test/registered/unit/multimodal/test_qwen3_vl_video.py` _+3 more__
- **2026-12-14** [`fa236d1292`](https://github.com/sgl-project/sglang/commit/fa236d1292) [#57375](https://github.com/sgl-project/sglang/pull/57375)
  [Perf] VLM: Stage shared-memory features through pinned memory on their way to the GPU (#57375)
  _Files: `python/sglang/srt/managers/mm_utils.py`, `python/sglang/srt/multimodal/mm_utils.py`, `python/sglang/srt/multimodal/transport/host_copy.py`, `test/registered/unit/multimodal/test_host_copy.py`_
- **2026-12-14** [`1bbbc0f215`](https://github.com/sgl-project/sglang/commit/1bbbc0f215) [#53459](https://github.com/sgl-project/sglang/pull/53459)
  [Feat] diffusion/pi05: Schedule segmented actions by deadline (#53459)
  _Files: `docs/cookbook/diffusion/OpenPI/Pi0.5.mdx`, `python/sglang/multimodal_gen/configs/sample/action.py`, `python/sglang/multimodal_gen/runtime/entrypoints/action/api.py`, `python/sglang/multimodal_gen/runtime/entrypoints/action/protocol.py` _+5 more__
- **2026-12-14** [`b3197c99ef`](https://github.com/sgl-project/sglang/commit/b3197c99ef) [#51222](https://github.com/sgl-project/sglang/pull/51222)
  [Feat] zimage: Add opt-in joint sequence parallelism (#51222)
  _Files: `python/sglang/multimodal_gen/runtime/models/dits/zimage.py`, `python/sglang/multimodal_gen/runtime/models/dits/zimage_joint_sp.py`, `python/sglang/multimodal_gen/test/unit/test_sp_shard.py`_
- **2026-12-14** [`901c9c6bc2`](https://github.com/sgl-project/sglang/commit/901c9c6bc2) [#49933](https://github.com/sgl-project/sglang/pull/49933)
  [Perf] multimodal: Vectorize the placeholder-token scan in pad_mm_token_pairs (#49933)
  _Files: `python/sglang/srt/managers/mm_utils.py`, `test/registered/unit/managers/test_mm_utils_split.py`_
- **2026-12-14** [`833eee79c3`](https://github.com/sgl-project/sglang/commit/833eee79c3) [#55504](https://github.com/sgl-project/sglang/pull/55504)
  [Fix] VLM: Decode on the serving GPU in legacy io threads (#55504)
  _Files: `python/sglang/srt/multimodal/media_budget.py`, `python/sglang/srt/multimodal/multimodal_processor_mixin.py`, `python/sglang/srt/multimodal/processors/base_processor.py`, `python/sglang/srt/multimodal/processors/executor.py` _+5 more__
- **2026-12-13** [`ee864f1505`](https://github.com/sgl-project/sglang/commit/ee864f1505) [#54704](https://github.com/sgl-project/sglang/pull/54704)
  [Feat] diffusion/pi05: Accept RTC guidance in action requests (#54704)
  _Files: `python/sglang/multimodal_gen/configs/sample/pi05.py`, `python/sglang/multimodal_gen/runtime/entrypoints/action/protocol.py`, `python/sglang/multimodal_gen/runtime/models/vlas/pi05_policy.py`, `python/sglang/multimodal_gen/runtime/pipelines_core/stages/vla.py` _+3 more__
- **2026-12-13** [`868c44b461`](https://github.com/sgl-project/sglang/commit/868c44b461) [#55145](https://github.com/sgl-project/sglang/pull/55145)
  [Fix] Diffusion: Keep auto residency consistent on cold Hub caches (#55145)
  _Files: `docs/docs/sglang-diffusion/deployment_cookbook.mdx`, `python/sglang/multimodal_gen/runtime/loader/component_loaders/vae_loader.py`, `python/sglang/multimodal_gen/runtime/loader/utils.py`, `python/sglang/multimodal_gen/runtime/pipelines/minimax_h3_pipeline.py` _+7 more__
- **2026-12-13** [`1701a43de0`](https://github.com/sgl-project/sglang/commit/1701a43de0) [#57139](https://github.com/sgl-project/sglang/pull/57139)
  [Fix] diffusion: Enforce local media paths and action image budgets (#57139)
  _Files: `docs/docs/sglang-diffusion/api/cli.mdx`, `python/sglang/multimodal_gen/README.md`, `python/sglang/multimodal_gen/runtime/entrypoints/action/cosmos3.py`, `python/sglang/multimodal_gen/runtime/entrypoints/action/motubrain2.py` _+14 more__
- **2026-12-13** [`f72400b109`](https://github.com/sgl-project/sglang/commit/f72400b109) [#57424](https://github.com/sgl-project/sglang/pull/57424)
  [Fix] diffusion: Run mixed-dtype component uses on dtype copies (#57424)
  _Files: `python/sglang/multimodal_gen/runtime/managers/memory_managers/component_manager.py`, `python/sglang/multimodal_gen/runtime/managers/memory_managers/component_residency_strategies.py`, `python/sglang/multimodal_gen/runtime/managers/memory_managers/layerwise_offload.py`, `python/sglang/multimodal_gen/runtime/managers/memory_managers/memory_occupation_controller.py` _+5 more__
- **2026-12-13** [`f1509bb953`](https://github.com/sgl-project/sglang/commit/f1509bb953) [#57558](https://github.com/sgl-project/sglang/pull/57558)
  [Fix] diffusion: Keep permanent layerwise layers on the device when parking (#57558)
  _Files: `docs/docs/sglang-diffusion/api/cli.mdx`, `docs/docs/sglang-diffusion/deployment_cookbook.mdx`, `python/sglang/multimodal_gen/runtime/managers/memory_managers/layerwise_offload.py`, `python/sglang/multimodal_gen/runtime/managers/memory_managers/layerwise_offload_components.py` _+3 more__
- **2026-12-13** [`d9d4eabbdb`](https://github.com/sgl-project/sglang/commit/d9d4eabbdb) [#57586](https://github.com/sgl-project/sglang/pull/57586)
  [Fix] diffusion: Gate the Ulysses copy-engine transport on a delivered peer write (#57586)
  _Files: `python/sglang/multimodal_gen/runtime/distributed/device_communicators/ipc_a2a_multi.py`, `python/sglang/multimodal_gen/test/unit/test_ipc_a2a_lifecycle.py`_
- **2026-12-13** [`261b6a9738`](https://github.com/sgl-project/sglang/commit/261b6a9738) [#56165](https://github.com/sgl-project/sglang/pull/56165)
  [Fix] VLM: Keep Kimi-K2.5/K3 image preprocessing on the GPU on ROCm (#56165)
  _Files: `python/sglang/srt/models/kimi_k3.py`, `python/sglang/srt/multimodal/cache/preprocess_cache.py`, `python/sglang/srt/multimodal/kimi_float_image_preprocess.py`, `python/sglang/srt/multimodal/kimi_k3_image_processing.py` _+7 more__
- **2026-12-13** [`34561f72e2`](https://github.com/sgl-project/sglang/commit/34561f72e2) [#57334](https://github.com/sgl-project/sglang/pull/57334)
  [Fix] multimodal: Release a deferred CUDA IPC feature on data-parallel encoder ranks that do not encode it (#57334)
  _Files: `python/sglang/srt/managers/req_types.py`, `python/sglang/srt/models/kimi_k25.py`, `python/sglang/srt/models/kimi_k3.py`, `python/sglang/srt/models/qwen3_vl.py` _+3 more__
- **2026-12-13** [`f036414a4e`](https://github.com/sgl-project/sglang/commit/f036414a4e) [#51353](https://github.com/sgl-project/sglang/pull/51353)
  [Refactor] multimodal_gen: Move Qwen-Image 2.1 onto the shared request-size alignment (#51353)
  _Files: `python/sglang/multimodal_gen/configs/sample/qwenimage21.py`, `python/sglang/multimodal_gen/configs/sample/sampling_params.py`, `python/sglang/multimodal_gen/test/unit/test_sampling_params.py`_
- **2026-12-13** [`51cfbe19aa`](https://github.com/sgl-project/sglang/commit/51cfbe19aa) [#57176](https://github.com/sgl-project/sglang/pull/57176)
  [Fix] diffusion: Stop the head-group pipeline's output waits from holding an SM while later groups attend (#57176)
  _Files: `python/sglang/kernels/jit/csrc/distributed/ipc_a2a.cuh`, `python/sglang/multimodal_gen/runtime/distributed/device_communicators/ipc_a2a_multi.py`, `python/sglang/multimodal_gen/test/single_test_file/test_ipc_a2a_multi_gpu.py`_
- **2026-12-13** [`a864ac7985`](https://github.com/sgl-project/sglang/commit/a864ac7985) [#57559](https://github.com/sgl-project/sglang/pull/57559)
  [Fix] diffusion: Release both experts when Cache-DiT is disabled on a dual-transformer model (#57559)
  _Files: `python/sglang/multimodal_gen/runtime/cache/cache_dit_integration.py`, `python/sglang/multimodal_gen/test/unit/test_cache_dit_integration.py`_
- **2026-12-13** [`798fd914dd`](https://github.com/sgl-project/sglang/commit/798fd914dd) [#57398](https://github.com/sgl-project/sglang/pull/57398)
  [Fix] diffusion: Cast layerwise components to their declared use dtype (#57398)
  _Files: `python/sglang/multimodal_gen/runtime/managers/gpu_worker.py`, `python/sglang/multimodal_gen/runtime/managers/memory_managers/component_manager.py`, `python/sglang/multimodal_gen/runtime/managers/memory_managers/layerwise_offload.py`, `python/sglang/multimodal_gen/test/unit/test_component_residency.py` _+1 more__
- **2026-12-13** [`8a785ff4e1`](https://github.com/sgl-project/sglang/commit/8a785ff4e1) [#57384](https://github.com/sgl-project/sglang/pull/57384)
  [Fix] ci: Keep the diffusion cache on the shared model-cache mount (#57384)
  _Files: `python/sglang/multimodal_gen/runtime/utils/model_overlay.py`, `python/sglang/multimodal_gen/test/unit/test_model_overlay.py`, `scripts/ci/cuda/ci_install_dependency.sh`_
- **2026-12-12** [`9ef85ae5dc`](https://github.com/sgl-project/sglang/commit/9ef85ae5dc) [#57225](https://github.com/sgl-project/sglang/pull/57225)
  [Fix] diffusion: Drop causal VAE frame caches when an encode or decode fails (#57225)
  _Files: `python/sglang/multimodal_gen/runtime/models/vaes/autoencoder_kl_qwenimage.py`, `python/sglang/multimodal_gen/runtime/models/vaes/wanvae.py`, `python/sglang/multimodal_gen/test/unit/test_cosmos_dreams_transfer.py`, `python/sglang/multimodal_gen/test/unit/test_vae_feature_cache_on_error.py`_
- **2026-12-12** [`5b2afdb638`](https://github.com/sgl-project/sglang/commit/5b2afdb638) [#55650](https://github.com/sgl-project/sglang/pull/55650)
  [Fix] kimi: Retry Kimi-K2.5/K3 image preprocessing on CPU after a GPU OOM (#55650)
  _Files: `python/sglang/srt/multimodal/kimi_k3_image_processing.py`, `python/sglang/srt/multimodal/processors/kimi_k25.py`, `python/sglang/srt/multimodal/processors/kimi_k3.py`, `test/registered/unit/models/test_kimi_k25.py`_
- **2026-12-12** [`d7ed8b9892`](https://github.com/sgl-project/sglang/commit/d7ed8b9892) [#57246](https://github.com/sgl-project/sglang/pull/57246)
  [Perf] VLM: Send token-space Qwen-VL pixel values in the model dtype (#57246)
  _Files: `python/sglang/srt/managers/multimodal_processor.py`, `python/sglang/srt/multimodal/token_space_mm_process/models/qwen_vl.py`, `python/sglang/srt/multimodal/token_space_mm_process/serving_processor.py`, `python/sglang/srt/multimodal/token_space_mm_process/serving_spec.py` _+2 more__
- **2026-12-12** [`3f43c61045`](https://github.com/sgl-project/sglang/commit/3f43c61045) [#57363](https://github.com/sgl-project/sglang/pull/57363)
  [Fix] VLM: Copy the ViT CUDA graph output before the next replay can overwrite it (#57363)
  _Files: `python/sglang/srt/multimodal/vit_cuda_graph_runner.py`, `test/registered/unit/multimodal/test_vit_cuda_graph_metadata_cuda.py`_
- **2026-12-12** [`3fa06972cc`](https://github.com/sgl-project/sglang/commit/3fa06972cc) [#57454](https://github.com/sgl-project/sglang/pull/57454)
  [Fix] diffusion: Let speed place like auto where its weights cannot fit the card (#57454)
  _Files: `docs/docs/sglang-diffusion/deployment_cookbook.mdx`, `python/sglang/multimodal_gen/configs/pipeline_configs/base.py`, `python/sglang/multimodal_gen/configs/pipeline_configs/minimax_h3.py`, `python/sglang/multimodal_gen/runtime/loader/utils.py` _+3 more__
- **2026-12-12** [`becf4828b3`](https://github.com/sgl-project/sglang/commit/becf4828b3) [#57133](https://github.com/sgl-project/sglang/pull/57133)
  [CI] diffusion: Distinguish missing nightly baselines from stable performance (#57133)
  _Files: `python/sglang/multimodal_gen/test/unit/test_diffusion_nightly_comparison.py`, `scripts/ci/utils/diffusion/generate_diffusion_dashboard.py`_
- **2026-12-12** [`cca962c9e7`](https://github.com/sgl-project/sglang/commit/cca962c9e7) [#55966](https://github.com/sgl-project/sglang/pull/55966)
  [Feat] diffusion/loader: Add an opt-in parallel_safetensors reader for direct-GPU loads (#55966)
  _Files: `docs/docs/sglang-diffusion/environment_variables.mdx`, `python/sglang/multimodal_gen/envs.py`, `python/sglang/multimodal_gen/runtime/loader/component_loaders/transformer_loader.py`, `python/sglang/multimodal_gen/runtime/loader/fsdp_load.py` _+9 more__
- **2026-12-12** [`da75d152e4`](https://github.com/sgl-project/sglang/commit/da75d152e4) [#55683](https://github.com/sgl-project/sglang/pull/55683)
  [Feat] openai: Serve Qwen4 thinking kwargs, control-token text and tool-call errors (#55683)
  _Files: `python/sglang/srt/entrypoints/openai/protocol.py`, `python/sglang/srt/entrypoints/openai/serving_chat.py`, `python/sglang/srt/entrypoints/openai/serving_responses.py`, `python/sglang/srt/function_call/function_call_parser.py` _+4 more__
- **2026-12-12** [`19746b225a`](https://github.com/sgl-project/sglang/commit/19746b225a) [#55706](https://github.com/sgl-project/sglang/pull/55706)
  [Refactor] vision: Share the Qwen-VL patch layout helpers between SRT and diffusion (#55706)
  _Files: `python/sglang/multimodal_gen/runtime/models/encoders/qwen2_5vl_vision.py`, `python/sglang/multimodal_gen/runtime/models/encoders/qwen3vl_vision.py`, `python/sglang/multimodal_gen/runtime/models/encoders/qwen_vl_vision.py`, `python/sglang/multimodal_gen/test/unit/test_qwen2_5vl_generation.py` _+6 more__
- **2026-12-12** [`719c00d0ec`](https://github.com/sgl-project/sglang/commit/719c00d0ec) [#57399](https://github.com/sgl-project/sglang/pull/57399)
  [Fix] diffusion: Keep size-one-dim strides on reload for layerwise-offload(#57399)
  _Files: `python/sglang/multimodal_gen/runtime/managers/memory_managers/layerwise_offload.py`, `python/sglang/multimodal_gen/test/unit/test_layerwise_offload.py`_
- **2026-12-12** [`0ac21fb46a`](https://github.com/sgl-project/sglang/commit/0ac21fb46a) [#57265](https://github.com/sgl-project/sglang/pull/57265)
  [Perf] scheduler: Agree on multimodal materialization failures with one flag before gathering messages (#57265)
  _Files: `python/sglang/srt/managers/scheduler.py`, `test/registered/unit/managers/test_multimodal_abort_cleanup.py`, `test/registered/unit/managers/test_vmm_error_consensus.py`, `test/registered/unit/multimodal/test_gpu_feature_transport.py`_
- **2026-12-12** [`afa090e64f`](https://github.com/sgl-project/sglang/commit/afa090e64f) [#57124](https://github.com/sgl-project/sglang/pull/57124)
  [CI] diffusion: Summarize video status polls in nightly console logs (#57124)
  _Files: `python/sglang/multimodal_gen/test/unit/test_diffusion_nightly_comparison.py`, `scripts/ci/utils/diffusion/run_comparison.py`_
- **2026-12-11** [`075e2b377f`](https://github.com/sgl-project/sglang/commit/075e2b377f) [#55646](https://github.com/sgl-project/sglang/pull/55646)
  [Perf] multimodal: Resume the tokenizer once per request's media loads (#55646)
  _Files: `python/sglang/srt/multimodal/media_artifacts/base.py`, `python/sglang/srt/multimodal/media_budget.py`, `python/sglang/srt/multimodal/multimodal_processor_mixin.py`, `python/sglang/srt/multimodal/processors/base_processor.py` _+3 more__
- **2026-12-11** [`13e05b5400`](https://github.com/sgl-project/sglang/commit/13e05b5400) [#56847](https://github.com/sgl-project/sglang/pull/56847)
  [Perf] mm: Build Qwen-VL image position ids without torch's intra-op thread pool (#56847)
  _Files: `python/sglang/srt/multimodal/processors/qwen_vl.py`_
- **2026-12-11** [`a9e4548768`](https://github.com/sgl-project/sglang/commit/a9e4548768) [#57276](https://github.com/sgl-project/sglang/pull/57276)
  [Test] diffusion: Hold the bit-exact RMSNorm tests to ATen's F.rms_norm under Torch 2.15 (#57276)
  _Files: `test/registered/kernels/ops/diffusion/test_norm.py`_
- **2026-12-11** [`26df98e11f`](https://github.com/sgl-project/sglang/commit/26df98e11f) [#56814](https://github.com/sgl-project/sglang/pull/56814)
  [Fix] rust-server: Count a dropped call's speculative verify steps with its tokens (#56814)
  _Files: `python/sglang/srt/rust_server/server.py`, `rust/sglang-server/src/api_server/core/frame.rs`, `rust/sglang-server/src/api_server/core/metrics.rs`, `rust/sglang-server/src/api_server/grpc/service.rs` _+3 more__
- **2026-12-11** [`dfa21bf934`](https://github.com/sgl-project/sglang/commit/dfa21bf934) [#55822](https://github.com/sgl-project/sglang/pull/55822)
  [Test] [AMD] lingbot-vla: Expect the CI step override in the LingBot-VLA-2.0 test (#55822)
  _Files: `python/sglang/multimodal_gen/test/single_test_file/test_lingbot_vla_v2.py`_
- **2026-12-11** [`71bb569289`](https://github.com/sgl-project/sglang/commit/71bb569289) [#54357](https://github.com/sgl-project/sglang/pull/54357)
  [Perf] MiniMax-M3: Run the vision patch embedding through Conv3dLayer (#54357)
  _Files: `python/sglang/srt/models/minimax_vl_common.py`_
- **2026-12-11** [`17f7565022`](https://github.com/sgl-project/sglang/commit/17f7565022) [#57128](https://github.com/sgl-project/sglang/pull/57128)
  [Perf] diffusion: fix bugs from upgrading torch to 2.15 (#57128)
  _Files: `python/sglang/multimodal_gen/runtime/cache/conditioning.py`, `python/sglang/multimodal_gen/runtime/models/encoders/base.py`, `python/sglang/multimodal_gen/runtime/models/encoders/minimax_h3_qwen3vl.py`, `python/sglang/multimodal_gen/test/test_utils.py` _+1 more__
- **2026-12-11** [`e8b3825a25`](https://github.com/sgl-project/sglang/commit/e8b3825a25) [#57126](https://github.com/sgl-project/sglang/pull/57126)
  [Doc] diffusion: Clarify multi-quality CUDA graph warmup (#57126)
  _Files: `docs/cookbook/diffusion/FLUX/FLUX.mdx`, `docs/cookbook/diffusion/JoyEcho/JoyEcho.mdx`, `docs/docs/sglang-diffusion/fused_kernels.mdx`, `docs/docs/sglang-diffusion/performance-optimization.mdx`_
- **2026-12-11** [`c7d1815611`](https://github.com/sgl-project/sglang/commit/c7d1815611) [#57130](https://github.com/sgl-project/sglang/pull/57130)
  [CI] diffusion: Test the Rust gate against the current CUDA installer (#57130)
  _Files: `scripts/ci/test_diffusion_rust_gate.py`_
- **2026-12-11** [`1af5a28fe1`](https://github.com/sgl-project/sglang/commit/1af5a28fe1) [#56200](https://github.com/sgl-project/sglang/pull/56200)
  [Test] [AMD] multimodal-gen: Patch the real DiffGenerator in ComfyUI tests so the CLI prompt tests stay isolated (#56200)
- **2026-12-11** [`a7f1d9dd68`](https://github.com/sgl-project/sglang/commit/a7f1d9dd68) [#51352](https://github.com/sgl-project/sglang/pull/51352)
  [Refactor] multimodal_gen: Move MOSS-Image, Z-Image, Cosmos3 and FLUX.3 onto the shared request-size alignment (#51352)
  _Files: `python/sglang/multimodal_gen/configs/pipeline_configs/flux3_image.py`, `python/sglang/multimodal_gen/configs/sample/cosmos3.py`, `python/sglang/multimodal_gen/configs/sample/moss_image.py`, `python/sglang/multimodal_gen/configs/sample/sampling_params.py` _+2 more__
- **2026-12-11** [`49ae3778bd`](https://github.com/sgl-project/sglang/commit/49ae3778bd) [#57131](https://github.com/sgl-project/sglang/pull/57131)
  [Doc] cookbook: install Ideogram from upstream main (#57131)
  _Files: `docs/cookbook/diffusion/Ideogram/Ideogram4.mdx`_
- **2026-12-10** [`2473643354`](https://github.com/sgl-project/sglang/commit/2473643354) [#55550](https://github.com/sgl-project/sglang/pull/55550)
  [Perf] VLM: Stage large feature copies to host through pinned memory (#55550)
  _Files: `python/sglang/srt/multimodal/multimodal_processor_mixin.py`, `python/sglang/srt/multimodal/processors/kimi_k3.py`, `python/sglang/srt/multimodal/processors/qwen_vl.py`, `python/sglang/srt/multimodal/transport/feature_transport.py` _+3 more__
- **2026-12-10** [`d6e3b72242`](https://github.com/sgl-project/sglang/commit/d6e3b72242) [#57038](https://github.com/sgl-project/sglang/pull/57038)
  [Doc] mm: Clarify when VLM image preprocessing uses native CUDA kernels (#57038)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `docs/docs/supported-models/multimodal_language_models.mdx`_
- **2026-12-10** [`2491bea7e1`](https://github.com/sgl-project/sglang/commit/2491bea7e1) [#53042](https://github.com/sgl-project/sglang/pull/53042)
  [Perf] [AMD] diffusion: Run ROCm Wan VAE Conv3d as native BF16 conv3d behind SGLANG_ROCM_VAE_NATIVE_CONV3D (#53042)
  _Files: `python/sglang/multimodal_gen/runtime/platforms/rocm.py`, `python/sglang/multimodal_gen/test/unit/test_rocm_vae_native_conv3d.py`_
- **2026-12-10** [`77f984935d`](https://github.com/sgl-project/sglang/commit/77f984935d) [#53044](https://github.com/sgl-project/sglang/pull/53044)
  [Perf] [AMD] diffusion: Add opt-in FP32 Triton LayerNorm scale/shift for Wan on ROCm behind SGLANG_ROCM_TRITON_NORM_SCALE_SHIFT (#53044)
  _Files: `python/sglang/kernels/ops/diffusion/norm/rocm_norm_scale_shift_triton.py`, `python/sglang/multimodal_gen/runtime/layers/layernorm.py`, `test/registered/unit/multimodal_gen/test_rocm_triton_norm_scale_shift.py`_
- **2026-12-10** [`fdcff396d8`](https://github.com/sgl-project/sglang/commit/fdcff396d8) [#55826](https://github.com/sgl-project/sglang/pull/55826)
  [Fix] [NVIDIA] gemm: Call quack gemm(out=) instead of the removed gemm_out (#55826)
  _Files: `python/sglang/kernels/ops/gemm/sm120_bf16.py`, `test/registered/kernels/ops/gemm/test_linear_bf16_quack.py`, `test/registered/unit/multimodal_gen/test_sm120_bf16_linear_dispatch.py`_
- **2026-12-10** [`0c8bab90cb`](https://github.com/sgl-project/sglang/commit/0c8bab90cb) [#55127](https://github.com/sgl-project/sglang/pull/55127)
  [Fix] diffusion/loader: Load safetensors onto out-of-tree devices (#55127)
  _Files: `docs/docs/hardware-platforms/plugin.mdx`, `python/sglang/multimodal_gen/runtime/loader/weight_readers/safetensors_mmap.py`, `python/sglang/multimodal_gen/runtime/loader/weight_utils.py`, `python/sglang/multimodal_gen/runtime/models/dits/minimax_h3_adaln_cache.py` _+4 more__
- **2026-12-10** [`2838562eb5`](https://github.com/sgl-project/sglang/commit/2838562eb5) [#53536](https://github.com/sgl-project/sglang/pull/53536)
  [Fix] diffusion/cache: Propagate runtime CFG mode to Cache-DiT (#53536)
  _Files: `python/sglang/multimodal_gen/runtime/cache/cache_dit_integration.py`, `python/sglang/multimodal_gen/test/unit/test_cache_dit_integration.py`_
- **2026-12-10** [`dae718efa0`](https://github.com/sgl-project/sglang/commit/dae718efa0) [#54062](https://github.com/sgl-project/sglang/pull/54062)
  [Fix] diffusion/ltx2: Stream the LTX-2 DiT in auto mode when it does not fit the GPU (#54062)
  _Files: `python/sglang/multimodal_gen/configs/pipeline_configs/ltx_2.py`, `python/sglang/multimodal_gen/test/unit/test_server_args.py`_
- **2026-12-10** [`b9c7e46589`](https://github.com/sgl-project/sglang/commit/b9c7e46589) [#56984](https://github.com/sgl-project/sglang/pull/56984)
  [CI] npu: Add artifact relay for multimodal diffusion coverage data (#56984)
  _Files: `.github/workflows/pr-test-npu.yml`_
- **2026-12-10** [`d74498f80f`](https://github.com/sgl-project/sglang/commit/d74498f80f) [#55252](https://github.com/sgl-project/sglang/pull/55252)
  [Fix] mm: Stop n>1 samples from reading another request's image under CUDA IPC (#55252)
  _Files: `python/sglang/srt/managers/tokenizer_manager.py`, `python/sglang/srt/multimodal/transport/cuda_ipc.py`, `python/sglang/srt/multimodal/transport/feature_transport.py`, `python/sglang/srt/multimodal/transport/memory_pool.py` _+2 more__
- **2026-12-10** [`85cd04fee1`](https://github.com/sgl-project/sglang/commit/85cd04fee1) [#56375](https://github.com/sgl-project/sglang/pull/56375)
  [Doc] [CPU] cookbook: Add Intel Xeon CPU recipes for FireRed-Image-Edit and Hunyuan3D-2 (#56375)
  _Files: `docs/src/snippets/configs/CircleStone/anima.jsx`, `docs/src/snippets/configs/FireRedTeam/firered-image-edit.jsx`, `docs/src/snippets/configs/IFM/jais-3.jsx`, `docs/src/snippets/configs/Ideogram/ideogram4.jsx` _+7 more__
- **2026-12-10** [`371db3c1e1`](https://github.com/sgl-project/sglang/commit/371db3c1e1) [#56145](https://github.com/sgl-project/sglang/pull/56145)
  [Fix] VLM: Keep HF's CUDA path for images the exact resize does not cover (#56145)
  _Files: `python/sglang/srt/multimodal/exact_gpu_image_preprocess.py`, `test/registered/rl/test_fp32_lm_head.py`, `test/registered/unit/multimodal/test_exact_gpu_image_preprocess.py`_
- **2026-12-10** [`31607c5191`](https://github.com/sgl-project/sglang/commit/31607c5191) [#56373](https://github.com/sgl-project/sglang/pull/56373)
  [Fix] multimodal: Stop a request from failing with another request's media error (#56373)
  _Files: `python/sglang/srt/multimodal/cache/__init__.py`, `python/sglang/srt/multimodal/cache/preprocess_cache.py`, `python/sglang/srt/multimodal/media_artifacts/base.py`, `test/registered/unit/multimodal/test_media_artifact_processor.py` _+1 more__
- **2026-12-10** [`326799dc73`](https://github.com/sgl-project/sglang/commit/326799dc73) [#56193](https://github.com/sgl-project/sglang/pull/56193)
  [Perf] VLM: Keep resize_rgb tables on the device across calls (#56193)
  _Files: `python/sglang/kernels/ops/mm/process/resize.py`, `test/registered/kernels/ops/mm/test_resize_rgb.py`_
- **2026-12-10** [`93fb38bc67`](https://github.com/sgl-project/sglang/commit/93fb38bc67) [#56857](https://github.com/sgl-project/sglang/pull/56857)
  [Doc] cookbook: add cookbook for ideogram-4.6 (#56857)
  _Files: `docs/cookbook/diffusion/Ideogram/Ideogram4.mdx`, `docs/scripts/tests/diffusion-builders.test.mjs`, `docs/src/snippets/configs/Ideogram/ideogram4.jsx`, `docs/src/snippets/cookbook/model-index.jsx` _+1 more__
- **2026-12-10** [`3079fec214`](https://github.com/sgl-project/sglang/commit/3079fec214) [#56828](https://github.com/sgl-project/sglang/pull/56828)
  [CI] docker: Build the blackwell CI image for amd64 as well as arm64 (#56828)
  _Files: `.github/workflows/release-docker-ci.yml`_
- **2026-12-09** [`b6ca1dbcd2`](https://github.com/sgl-project/sglang/commit/b6ca1dbcd2) [#56273](https://github.com/sgl-project/sglang/pull/56273)
  [CI] pr-test: Run only the cli tests for Cookbook command JSON changes (#56273)
  _Files: `.agents/skills/ci-workflow-guide/SKILL.md`, `.github/workflows/_pr-test-check-changes.yml`, `.github/workflows/_pr-test-detect-changes.yml`, `.github/workflows/_pr-test-stage-cpu.yml` _+5 more__
- **2026-12-09** [`e12f061f3a`](https://github.com/sgl-project/sglang/commit/e12f061f3a) [#53295](https://github.com/sgl-project/sglang/pull/53295)
  [Perf] diffusion: Build the package-distributions mapping once per worker (#53295)
  _Files: `python/sglang/multimodal_gen/runtime/managers/worker_bootstrap.py`, `python/sglang/multimodal_gen/runtime/utils/process.py`, `python/sglang/multimodal_gen/test/unit/test_worker_bootstrap.py`_
- **2026-12-09** [`4b966fdb0e`](https://github.com/sgl-project/sglang/commit/4b966fdb0e) [#55957](https://github.com/sgl-project/sglang/pull/55957)
  [Doc] [Intel] Cookbook: add BMG deployment recipes for diffusion models (#55957)
  _Files: `docs/src/snippets/configs/CircleStone/anima.jsx`, `docs/src/snippets/configs/Ideogram/ideogram4.jsx`, `docs/src/snippets/configs/Kandinsky/kandinsky6-sr.jsx`, `docs/src/snippets/configs/SANA/sana-video.jsx` _+2 more__
- **2026-12-09** [`f35b8b9cd2`](https://github.com/sgl-project/sglang/commit/f35b8b9cd2) [#54980](https://github.com/sgl-project/sglang/pull/54980)
  [Doc] [Intel] cookbook: add validated Xeon recipes for 10 autoregressive and VLA models (#54980)
  _Files: `docs/cookbook/diffusion/FLUX/FLUX-3-Action.mdx`, `docs/cookbook/diffusion/OpenPI/Pi0.5.mdx`, `docs/src/snippets/configs/IFM/jais-3.jsx`, `docs/src/snippets/configs/IFM/k2-horizon.jsx` _+9 more__
- **2026-12-09** [`4235e7b0e6`](https://github.com/sgl-project/sglang/commit/4235e7b0e6) [#56471](https://github.com/sgl-project/sglang/pull/56471)
  [Feat] rust-server: Carry an HTTP layer's per-request data to the scheduler as an ext buffer (#56471)
  _Files: `python/sglang/srt/rust_server/server.py`, `rust/sglang-server/src/api_server/http/native_api.rs`, `rust/sglang-server/src/lib.rs`, `rust/sglang-server/src/message/request.rs` _+1 more__
- **2026-12-09** [`10030d218c`](https://github.com/sgl-project/sglang/commit/10030d218c) [#56293](https://github.com/sgl-project/sglang/pull/56293)
  [Doc] [CPU] Cookbook: add Intel Xeon CPU recipes for Qwen-Image-2.1, MOSS-Image, LongCat-Image, and HiDream-O1-Image (#56293)
  _Files: `docs/cookbook/diffusion/Qwen-Image/Qwen-Image-2.1.mdx`, `docs/src/snippets/configs/HiDream/hidream-o1-image.jsx`, `docs/src/snippets/configs/LongCat/longcat-image.jsx`, `docs/src/snippets/configs/OpenMOSS/moss-image.jsx` _+1 more__
- **2026-12-08** [`a3564f7209`](https://github.com/sgl-project/sglang/commit/a3564f7209) [#55159](https://github.com/sgl-project/sglang/pull/55159)
  [Feat] diffusion: Stream latent previews of video jobs (#55159)
  _Files: `docs/docs/sglang-diffusion/api/openai_api.mdx`, `python/sglang/multimodal_gen/configs/sample/sampling_params.py`, `python/sglang/multimodal_gen/runtime/entrypoints/openai/protocol.py`, `python/sglang/multimodal_gen/runtime/entrypoints/openai/stores.py` _+11 more__
- **2026-12-08** [`70a304dcfd`](https://github.com/sgl-project/sglang/commit/70a304dcfd) [#44018](https://github.com/sgl-project/sglang/pull/44018)
  [Feat] diffusion/model: support Light decoders (TAESD/TAEHV) which are chosen per request (#44018)
  _Files: `docs/docs/sglang-diffusion/api/cli.mdx`, `python/sglang/multimodal_gen/configs/pipeline_configs/base.py`, `python/sglang/multimodal_gen/configs/pipeline_configs/flux.py`, `python/sglang/multimodal_gen/configs/pipeline_configs/hunyuan.py` _+16 more__
- **2026-12-08** [`442a2f47b7`](https://github.com/sgl-project/sglang/commit/442a2f47b7) [#56064](https://github.com/sgl-project/sglang/pull/56064)
  [Refactor] diffusion: Resize MiniMax-H3 image outputs with mm.resize_rgb (#56064)
  _Files: `python/sglang/multimodal_gen/runtime/pipelines_core/stages/model_specific_stages/minimax_h3/image_canvas.py`, `python/sglang/multimodal_gen/test/unit/test_minimax_h3_image_resize.py`_
- **2026-12-08** [`e5fd474dd5`](https://github.com/sgl-project/sglang/commit/e5fd474dd5) [#54076](https://github.com/sgl-project/sglang/pull/54076)
  [Fix] multimodal: Reject GLM5.3 images without a prompt placeholder (#54076)
  _Files: `python/sglang/srt/multimodal/processors/glm4v.py`, `test/registered/unit/multimodal/test_base_processor_bad_input.py`_
- **2026-12-08** [`0003562b6e`](https://github.com/sgl-project/sglang/commit/0003562b6e) [#55956](https://github.com/sgl-project/sglang/pull/55956)
  [Doc] [CPU] Cookbook: add Intel Xeon CPU recipes for Anima and SANA-Video (#55956)
  _Files: `docs/src/snippets/configs/CircleStone/anima.jsx`, `docs/src/snippets/configs/SANA/sana-video.jsx`_
- **2026-12-08** [`87f661d56d`](https://github.com/sgl-project/sglang/commit/87f661d56d) [#45769](https://github.com/sgl-project/sglang/pull/45769)
  [Feat] checkpoint: Process checkpoint lifecycle with prepare/status/restore routes (#45769)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `python/sglang/srt/arg_groups/field_order.py`, `python/sglang/srt/arg_groups/fields/serving.py`, `python/sglang/srt/arg_groups/validation_hook.py` _+14 more__
- **2026-12-08** [`887cb7b36e`](https://github.com/sgl-project/sglang/commit/887cb7b36e) [#56236](https://github.com/sgl-project/sglang/pull/56236)
  [Fix] multimodal: Define the dots video regexes in flatten_runner (#56236)
  _Files: `python/sglang/srt/multimodal/processors/dots_note_omni_video_core/flatten_runner.py`_
- **2026-12-08** [`9dc135a266`](https://github.com/sgl-project/sglang/commit/9dc135a266) [#55243](https://github.com/sgl-project/sglang/pull/55243)
  [Doc] [AMD] cookbook: Fix the Qwen4-35B-A3B AMD image tag and Docker launch notes (#55243)
  _Files: `docs/cookbook/autoregressive/Qwen/Qwen4-35B-A3B.mdx`, `docs/src/snippets/configs/Qwen/qwen4.jsx`_
- **2026-12-08** [`51d9f3de38`](https://github.com/sgl-project/sglang/commit/51d9f3de38) [#56104](https://github.com/sgl-project/sglang/pull/56104)
  [Doc] [AMD] cookbook: Update Muse Spark Open MI355X AgentX recipe to the 1205 image (#56104)
  _Files: `docs/cookbook/autoregressive/Meta/MuseSparkOpen.mdx`_

## MoE / Expert Parallel  (74 commits)

- **2026-12-15** [`65f0306ea0`](https://github.com/sgl-project/sglang/commit/65f0306ea0) [#58165](https://github.com/sgl-project/sglang/pull/58165)
  [Test] spec: Build DFlash and DSpark test drafts through their constructors and drop the Muse MoE tile pin (#58165)
  _Files: `test/registered/unit/layers/moe/test_muse_moe_tile_bounds.py`, `test/registered/unit/spec/test_dflash_domino.py`, `test/registered/unit/spec/test_dflash_weights.py`, `test/registered/unit/spec/test_dspark_quarot_embedding_dispatch.py`_
- **2026-12-15** [`ee97de25a6`](https://github.com/sgl-project/sglang/commit/ee97de25a6) [#58153](https://github.com/sgl-project/sglang/pull/58153)
  [Test] [AMD] muse-spark: Fix test_muse_moe_tile_bounds after #58147 reverted #52816 (#58153)
  _Files: `test/registered/unit/layers/moe/test_muse_moe_tile_bounds.py`_
- **2026-12-14** [`29e515d875`](https://github.com/sgl-project/sglang/commit/29e515d875) [#53620](https://github.com/sgl-project/sglang/pull/53620)
  [CI] xing4_0: Move test_xing4_0_model from base-b to nightly (#53620)
  _Files: `test/registered/moe/test_xing4_0_model.py`_
- **2026-12-14** [`6d3b39e41e`](https://github.com/sgl-project/sglang/commit/6d3b39e41e) [#57952](https://github.com/sgl-project/sglang/pull/57952)
  [Perf] diffusion/LingBot-VLA-2.0: Enable per-request quality control and optimize RoboTwin MoE with grouped GEMM (#57952)
  _Files: `docs/cookbook/diffusion/LingBot-VLA/LingBot-VLA-2.0.mdx`, `python/sglang/multimodal_gen/configs/sample/lingbot_vla_v2.py`, `python/sglang/multimodal_gen/runtime/entrypoints/action/protocol.py`, `python/sglang/multimodal_gen/runtime/models/vlas/lingbot_vla_v2_core.py` _+5 more__
- **2026-12-14** [`6edb8e0787`](https://github.com/sgl-project/sglang/commit/6edb8e0787) [#46323](https://github.com/sgl-project/sglang/pull/46323)
  [Perf] [AMD] deterministic: Faster Triton MoE config above 64 tokens on gfx950 (#46323)
  _Files: `python/sglang/srt/layers/moe/moe_runner/triton_utils/fused_moe_triton_config.py`, `test/registered/amd/test_deterministic_moe_config_gfx950.py`, `test/registered/unit/layers/moe/test_deterministic_moe_config.py`_
- **2026-12-14** [`704c3301f3`](https://github.com/sgl-project/sglang/commit/704c3301f3) [#58147](https://github.com/sgl-project/sglang/pull/58147)
  Revert "[Perf] [AMD] muse-spark: Faster dense GEMMs and less per-layer overhead in the decode / verify step" (#58147)
  _Files: `python/sglang/kernels/ops/attention/muse_verify_balanced.py`, `python/sglang/kernels/ops/attention/muse_verify_flydsl.py`, `python/sglang/kernels/ops/attention/qk_norm_rope_cache.py`, `python/sglang/kernels/ops/gemm/fp8w_small_m_gemm.py` _+8 more__
- **2026-12-14** [`e644b3ed39`](https://github.com/sgl-project/sglang/commit/e644b3ed39) [#58128](https://github.com/sgl-project/sglang/pull/58128)
  [Doc] diffusion: Consolidate model discovery in the Cookbook (#58128)
  _Files: `.agents/skills/cookbook-add-model/SKILL.md`, `docs/cookbook/diffusion/FLUX/FLUX.mdx`, `docs/cookbook/diffusion/Kandinsky/Kandinsky6-SR.mdx`, `docs/cookbook/diffusion/Kandinsky/Kandinsky6.mdx` _+26 more__
- **2026-12-14** [`4aeca41a54`](https://github.com/sgl-project/sglang/commit/4aeca41a54) [#57317](https://github.com/sgl-project/sglang/pull/57317)
  [Fix] VLM: Warm every DP replica and every data-parallel encoder rank at startup (#57317)
  _Files: `python/sglang/srt/model_executor/runner/base_runner.py`, `python/sglang/srt/models/muse_spark_omni.py`, `python/sglang/srt/models/qwen2_5_vl.py`, `python/sglang/srt/models/qwen3_vl.py` _+3 more__
- **2026-12-14** [`b5778536c5`](https://github.com/sgl-project/sglang/commit/b5778536c5) [#52061](https://github.com/sgl-project/sglang/pull/52061)
  [Fix] triton: Add constexpr wrapping for next_power_of_2 and avoid double wrapping (#52061)
  _Files: `python/sglang/kernels/ops/moe/gluon_moe_gfx950/fused_moe_tp4_m128_4192.py`, `python/sglang/kernels/ops/moe/gluon_moe_gfx950/fused_moe_tp8_m1024_4192.py`, `python/sglang/kernels/ops/moe/gluon_moe_gfx950/fused_moe_tp8_m1024_4192_mtp.py`, `python/sglang/kernels/ops/moe/gluon_moe_gfx950/fused_moe_tp8_m32_128.py` _+2 more__
- **2026-12-14** [`4006e9cbb8`](https://github.com/sgl-project/sglang/commit/4006e9cbb8) [#56011](https://github.com/sgl-project/sglang/pull/56011)
  [Perf] [NVIDIA] kimi-k3: Autotune the routed MoE at the PD-prefill token ceiling (#56011)
  _Files: `python/sglang/srt/layers/moe/moe_runner/flashinfer_trtllm.py`, `python/sglang/srt/layers/quantization/mxfp4.py`, `python/sglang/srt/model_executor/runner/flashinfer_autotune.py`, `python/sglang/srt/models/kimi_k3.py` _+2 more__
- **2026-12-14** [`4ab3db3b57`](https://github.com/sgl-project/sglang/commit/4ab3db3b57) [#55074](https://github.com/sgl-project/sglang/pull/55074)
  [Feat] model: Add DeepGEMM MegaMoE adapter for Amazon Ergo (#55074)
  _Files: `python/sglang/srt/arg_groups/model_overrides/ergo.py`, `python/sglang/srt/layers/moe/ergo_mega_moe.py`, `python/sglang/srt/layers/moe/mega_moe.py`, `python/sglang/srt/layers/quantization/fp8.py` _+4 more__
- **2026-12-14** [`6f79e0f5d0`](https://github.com/sgl-project/sglang/commit/6f79e0f5d0) [#52816](https://github.com/sgl-project/sglang/pull/52816)
  [Perf] [AMD] muse-spark: Faster dense GEMMs and less per-layer overhead in the decode / verify step (#52816)
  _Files: `python/sglang/kernels/ops/attention/muse_verify_balanced.py`, `python/sglang/kernels/ops/attention/muse_verify_flydsl.py`, `python/sglang/kernels/ops/attention/qk_norm_rope_cache.py`, `python/sglang/kernels/ops/gemm/fp8w_small_m_gemm.py` _+8 more__
- **2026-12-14** [`39b7ca9f00`](https://github.com/sgl-project/sglang/commit/39b7ca9f00) [#52812](https://github.com/sgl-project/sglang/pull/52812)
  [Perf] [AMD] muse-spark: Faster prefill-width QKV/O, pooler/unpooler and BF16 expert GEMMs (#52812)
  _Files: `python/sglang/kernels/ops/gemm/fp8_prefill_gemm.py`, `python/sglang/kernels/ops/gemm/fp8w_small_m_gemm.py`, `python/sglang/srt/environ.py`, `python/sglang/srt/rocm_muse_spark/model.py` _+2 more__
- **2026-12-14** [`2f6d46189c`](https://github.com/sgl-project/sglang/commit/2f6d46189c) [#52811](https://github.com/sgl-project/sglang/pull/52811)
  [Perf] [AMD] muse-spark: Expert placement for the gfx950 MXFP4 experts (#52811)
  _Files: `python/sglang/kernels/ops/moe/mxfp4_compact_a4_moe.py`, `python/sglang/srt/environ.py`, `python/sglang/srt/rocm_muse_spark/expert_placement.py`, `python/sglang/srt/rocm_muse_spark/finalize_allreduce.py` _+2 more__
- **2026-12-14** [`4dfbb353d5`](https://github.com/sgl-project/sglang/commit/4dfbb353d5) [#56981](https://github.com/sgl-project/sglang/pull/56981)
  [Perf] [NVIDIA] moe: Add H20-3e Triton 3.8.0 MoE configs for Qwen4-35B-A3B (FP8 TP1/2/4, BF16 TP2/4) (#56981)
  _Files: `python/sglang/srt/layers/moe/moe_runner/triton_utils/configs/triton_3_8_0/E=256,N=128,device_name=NVIDIA_H20-3e,dtype=fp8_w8a8,block_shape=[128, 128].json`, `python/sglang/srt/layers/moe/moe_runner/triton_utils/configs/triton_3_8_0/E=256,N=128,device_name=NVIDIA_H20-3e,dtype=fp8_w8a8,block_shape=[128, 128]_down.json`, `python/sglang/srt/layers/moe/moe_runner/triton_utils/configs/triton_3_8_0/E=256,N=128,device_name=NVIDIA_H20-3e.json`, `python/sglang/srt/layers/moe/moe_runner/triton_utils/configs/triton_3_8_0/E=256,N=128,device_name=NVIDIA_H20-3e_down.json` _+6 more__
- **2026-12-14** [`900b5d7b00`](https://github.com/sgl-project/sglang/commit/900b5d7b00) [#54787](https://github.com/sgl-project/sglang/pull/54787)
  [Feat] model/ergo: Add explicit all-reduce EP, BF16 router GEMM, and breakable prefill CUDA graphs (#54787)
  _Files: `python/sglang/kernels/ops/moe/__init__.py`, `python/sglang/kernels/ops/moe/ep_moe_kernels.py`, `python/sglang/kernels/ops/moe/ergo.py`, `python/sglang/srt/arg_groups/cuda_graph_hook.py` _+18 more__
- **2026-12-14** [`b048bac1e1`](https://github.com/sgl-project/sglang/commit/b048bac1e1) [#57496](https://github.com/sgl-project/sglang/pull/57496)
  [Feat] model: Add Zaya1.5 AR support, zyphra_xml parser, and cookbook (#57496)
  _Files: `docs/cookbook/autoregressive/Zyphra/Zaya1.5.mdx`, `docs/cookbook/autoregressive/intro.mdx`, `docs/docs.json`, `docs/src/snippets/configs/Zyphra/zaya1.5.jsx` _+23 more__
- **2026-12-14** [`1953facf84`](https://github.com/sgl-project/sglang/commit/1953facf84) [#57021](https://github.com/sgl-project/sglang/pull/57021)
  [Fix] [NPU] moe: Avoid full-stack NZ allocations per MegaMoE expert (#57021)
  _Files: `python/sglang/srt/hardware_backend/npu/moe/mega_moe.py`, `python/sglang/srt/hardware_backend/npu/quantization/moe_methods.py`, `test/registered/unit/npu/quantization/test_npu_moe_methods_w4.py`_
- **2026-12-14** [`09277dadfb`](https://github.com/sgl-project/sglang/commit/09277dadfb) [#57259](https://github.com/sgl-project/sglang/pull/57259)
  [Doc] [NPU] moe: document ascend_ops and moe-ascend-ops-config (#57259)
  _Files: `docs/docs/advanced_features/expert_parallelism.mdx`, `docs/docs/hardware-platforms/ascend-npus/reference/support_features.mdx`_
- **2026-12-13** [`8dfdf30cb3`](https://github.com/sgl-project/sglang/commit/8dfdf30cb3) [#46632](https://github.com/sgl-project/sglang/pull/46632)
  [Perf] [NVIDIA] qwen3.8: Fuse MoE finalize with the shared-expert gate (#46632)
  _Files: `python/sglang/kernels/ops/moe/__init__.py`, `python/sglang/kernels/ops/moe/moe_finalize_gate_add.py`, `python/sglang/srt/environ.py`, `python/sglang/srt/models/qwen2_moe.py` _+1 more__
- **2026-12-13** [`ab05fea254`](https://github.com/sgl-project/sglang/commit/ab05fea254) [#56354](https://github.com/sgl-project/sglang/pull/56354)
  [Perf] [NVIDIA] minimax_m3: Route and stage the NVFP4 MegaMoE inputs in one launch (#56354)
  _Files: `python/sglang/kernels/jit/csrc/moe/megamoe_route_stage.cuh`, `python/sglang/kernels/jit/csrc/moe/route_warp.cuh`, `python/sglang/kernels/ops/moe/__init__.py`, `python/sglang/kernels/ops/moe/megamoe_route_stage.py` _+4 more__
- **2026-12-13** [`4a2dd7dff5`](https://github.com/sgl-project/sglang/commit/4a2dd7dff5) [#55712](https://github.com/sgl-project/sglang/pull/55712)
  [Fix] quant: Serve the DSpark draft's MXFP4 experts of NVFP4 DeepSeek-V4.1 on SM90 and SM120 (#55712)
  _Files: `python/sglang/srt/layers/quantization/modelopt_quant.py`, `python/sglang/srt/layers/quantization/mxfp4_flashinfer_cutlass_moe.py`, `test/registered/unit/layers/quantization/test_modelopt_nvfp4_moe_dispatch.py`_
- **2026-12-13** [`d4aac9d9d2`](https://github.com/sgl-project/sglang/commit/d4aac9d9d2) [#54663](https://github.com/sgl-project/sglang/pull/54663)
  [Perf] kimi-k3: Add --shared-experts-dwdp-size for shared-expert DWDP on pure-TP prefill (#54663)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `python/sglang/srt/arg_groups/field_order.py`, `python/sglang/srt/arg_groups/fields/parallel.py`, `python/sglang/srt/arg_groups/parallel_hook.py` _+9 more__
- **2026-12-13** [`fd7ccc0005`](https://github.com/sgl-project/sglang/commit/fd7ccc0005) [#56874](https://github.com/sgl-project/sglang/pull/56874)
  [Feat] mistral-large-4: Model fast paths, tiled SSMax, KV-sharing PP stages and mixed NVFP4/FP8 experts (#56874)
  _Files: `python/sglang/kernels/ops/attention/__init__.py`, `python/sglang/kernels/ops/attention/ssmax.py`, `python/sglang/srt/arg_groups/attention_hook.py`, `python/sglang/srt/arg_groups/overrides.py` _+22 more__
- **2026-12-13** [`f66768fc42`](https://github.com/sgl-project/sglang/commit/f66768fc42) [#56573](https://github.com/sgl-project/sglang/pull/56573)
  [Perf] [NVIDIA] moe: Add H20 Triton 3.8.0 MoE configs for Qwen4-35B-A3B (FP8 TP1/2/4, BF16 TP2/4) (#56573)
  _Files: `python/sglang/kernels/ops/lora/moe/trtllm_lora_temp/virtual_experts.py`, `python/sglang/kernels/ops/lora/moe/virtual_experts.py`, `python/sglang/kernels/ops/moe/fused_moe_triton_kernels.py`, `python/sglang/srt/layers/moe/moe_runner/triton_utils/configs/triton_3_8_0/E=256,N=128,device_name=NVIDIA_H20,dtype=fp8_w8a8,block_shape=[128, 128].json` _+11 more__
- **2026-12-13** [`fc621a0fe9`](https://github.com/sgl-project/sglang/commit/fc621a0fe9) [#57493](https://github.com/sgl-project/sglang/pull/57493)
  [Fix] moe: Allow hybrid EP and TP for FlashInfer CuTe DSL with standard dispatch (#57493)
  _Files: `python/sglang/srt/arg_groups/moe_hook.py`, `test/registered/rl/test_update_weights_from_disk_blackwell.py`_
- **2026-12-12** [`244c62eea2`](https://github.com/sgl-project/sglang/commit/244c62eea2) [#54709](https://github.com/sgl-project/sglang/pull/54709)
  [Perf] lora: Direct read-modify-write in fused_moe_lora_expand to drop b_intermediate_cache1 (#54709)
  _Files: `python/sglang/kernels/ops/lora/moe/fused_moe_lora_kernel.py`, `test/registered/kernels/ops/lora/test_fused_moe_lora_kernel.py`_
- **2026-12-12** [`3224819f6d`](https://github.com/sgl-project/sglang/commit/3224819f6d) [#50797](https://github.com/sgl-project/sglang/pull/50797)
  [Fix] [AMD] quark: enable MiniMax-M3.1-Flash-Quark-MXFP4 on gfx942 (#50797)
  _Files: `python/sglang/srt/layers/quantization/quark/schemes/quark_w4a4_mxfp4_moe.py`, `test/registered/unit/layers/quantization/test_quark_mxfp4_w4a16_swiglu.py`, `test/registered/unit/layers/quantization/test_quark_w4a4_mxfp4_moe_w4a16.py`_
- **2026-12-12** [`06130b9f20`](https://github.com/sgl-project/sglang/commit/06130b9f20) [#53317](https://github.com/sgl-project/sglang/pull/53317)
  [Fix] attention: Wait for HiCache loads before DSA KV prefetch and avoid MegaMoE deadlocks (#53317)
  _Files: `python/sglang/srt/layers/moe/utils.py`, `python/sglang/srt/mem_cache/dsa_cache_layer_split.py`, `python/sglang/srt/model_executor/runner/prefill_cuda_graph_runner.py`, `python/sglang/srt/models/deepseek_v2.py` _+2 more__
- **2026-12-12** [`d939f424d8`](https://github.com/sgl-project/sglang/commit/d939f424d8) [#53575](https://github.com/sgl-project/sglang/pull/53575)
  [Fix] quantization: Preserve routed scaling for compressed-tensors MXFP4 MoE (#53575)
  _Files: `python/sglang/srt/layers/quantization/compressed_tensors/compressed_tensors.py`, `python/sglang/srt/layers/quantization/compressed_tensors/schemes/compressed_tensors_w4a16_mxfp4_moe.py`, `python/sglang/srt/layers/quantization/mxfp4.py`, `test/registered/unit/layers/quantization/test_compressed_tensors_fp4_schemes.py`_
- **2026-12-12** [`7516d355ce`](https://github.com/sgl-project/sglang/commit/7516d355ce) [#46776](https://github.com/sgl-project/sglang/pull/46776)
  [Perf] deepgemm: Fuse SwiGLU activation and FP8 quantization (#46776)
  _Files: `python/sglang/kernels/jit/csrc/deepseek_v4/silu_and_mul_masked_post_quant.cuh`, `python/sglang/kernels/jit/include/sgl_kernel/quantization/fp8.cuh`, `python/sglang/kernels/ops/activation/silu_and_mul_clamp.py`, `python/sglang/srt/layers/moe/moe_runner/deep_gemm.py` _+2 more__
- **2026-12-12** [`a385d9eb0a`](https://github.com/sgl-project/sglang/commit/a385d9eb0a) [#57425](https://github.com/sgl-project/sglang/pull/57425)
  [CI] [NPU] nightly: Run the PR test every 12 hours and make NPU spec unit tests reachable (#57425)
  _Files: `.github/workflows/nightly-pr-test-npu.yml`, `test/registered/unit/npu/attention/test_npu_dsv41_low_ratio_backend.py`, `test/registered/unit/npu/quantization/test_fp4_moe_methods.py`, `test/registered/unit/npu/spec/test_dspark_npu_compact.py` _+3 more__
- **2026-12-12** [`dd93fc66f7`](https://github.com/sgl-project/sglang/commit/dd93fc66f7) [#47633](https://github.com/sgl-project/sglang/pull/47633)
  [Feat] minimax-m3: Serve M3.1 NVFP4 MoE with DeepEP low-latency NVFP4 dispatch and CuteDSL masked GEMM (#47633)
  _Files: `docs/cookbook/autoregressive/MiniMax/MiniMax-M3.1.mdx`, `python/sglang/srt/arg_groups/model_overrides/minimax_m3.py`, `python/sglang/srt/arg_groups/moe_hook.py`, `python/sglang/srt/hardware_backend/sail/moe/permute.py` _+12 more__
- **2026-12-12** [`f74f942098`](https://github.com/sgl-project/sglang/commit/f74f942098) [#52276](https://github.com/sgl-project/sglang/pull/52276)
  [Feat] nemotron_shortcut: Support Nemotron Shortcut models (#52276)
  _Files: `python/sglang/srt/arg_groups/choices.py`, `python/sglang/srt/arg_groups/moe_hook.py`, `python/sglang/srt/arg_groups/nemotron_shortcut_hook.py`, `python/sglang/srt/arg_groups/pipeline.py` _+27 more__
- **2026-12-12** [`73d2556836`](https://github.com/sgl-project/sglang/commit/73d2556836) [#57406](https://github.com/sgl-project/sglang/pull/57406)
  [Refactor] benchmark: Share option groups across the entries and record streams as token curves (#57406)
  _Files: `docs/docs/developer_guide/server_traffic.mdx`, `python/sglang/benchmark/endpoint.py`, `python/sglang/benchmark/model_batch.py`, `python/sglang/benchmark/options.py` _+15 more__
- **2026-12-11** [`ce1f3401a7`](https://github.com/sgl-project/sglang/commit/ce1f3401a7) [#56169](https://github.com/sgl-project/sglang/pull/56169)
  [Perf] lora: Build MoE LoRA routes beside the base gate/up stage for SM90 and SM100 decode (#56169)
  _Files: `python/sglang/srt/lora/moe/base_gemm_provider/base.py`, `python/sglang/srt/lora/moe/base_gemm_provider/cutedsl_blockscaled.py`, `python/sglang/srt/lora/moe/base_gemm_provider/cutedsl_fp8.py`, `python/sglang/srt/lora/moe/base_gemm_provider/marlin.py` _+11 more__
- **2026-12-11** [`c77a837242`](https://github.com/sgl-project/sglang/commit/c77a837242) [#57195](https://github.com/sgl-project/sglang/pull/57195)
  [Feat] kimi_k3: Support EPLB redundant experts (#57195)
  _Files: `python/sglang/srt/models/kimi_k3.py`_
- **2026-12-11** [`fd09960d5c`](https://github.com/sgl-project/sglang/commit/fd09960d5c) [#56656](https://github.com/sgl-project/sglang/pull/56656)
  [Feat] moe: Allow FlashInfer one-sided A2A with attention TP inside DP attention (#56656)
  _Files: `python/sglang/srt/arg_groups/moe_hook.py`, `test/registered/unit/server_args/test_server_args.py`_
- **2026-12-11** [`3682a165c8`](https://github.com/sgl-project/sglang/commit/3682a165c8) [#56840](https://github.com/sgl-project/sglang/pull/56840)
  [Feat] flashinfer-autotune: Keep MegaMoE tuning in the managed v2 store (#56840)
  _Files: `python/sglang/srt/layers/moe/flashinfer_megamoe_autotune.py`, `python/sglang/srt/model_executor/runner/flashinfer_autotune.py`, `test/registered/unit/model_executor/runner/test_flashinfer_managed_autotune_cache.py`_
- **2026-12-11** [`349b33f8eb`](https://github.com/sgl-project/sglang/commit/349b33f8eb) [#44359](https://github.com/sgl-project/sglang/pull/44359)
  [Feat] [NVIDIA] flashinfer_megamoe: SM120 prefill support with FlashInfer's cake MegaMoE backend (DeepSeek-V4-Flash) (#44359)
  _Files: `docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4.mdx`, `python/sglang/srt/arg_groups/moe_hook.py`, `python/sglang/srt/environ.py`, `python/sglang/srt/layers/moe/flashinfer_megamoe.py`_
- **2026-12-11** [`2bff9ed863`](https://github.com/sgl-project/sglang/commit/2bff9ed863) [#54692](https://github.com/sgl-project/sglang/pull/54692)
  [Feat] model: Add core Day-0 support for Amazon Ergo (#54692)
  _Files: `docs/src/snippets/configs/amazon/ergo.jsx`, `python/sglang/cli/_commands/Amazon-FMR--Ergo-mxfp8.json`, `python/sglang/cli/_commands/Amazon-FMR--Ergo.json`, `python/sglang/kernels/ops/layernorm/ergo_norm_residual.py` _+48 more__
- **2026-12-11** [`1658bf8ec6`](https://github.com/sgl-project/sglang/commit/1658bf8ec6) [#56551](https://github.com/sgl-project/sglang/pull/56551)
  [Perf] [AMD] moe: Sort Kimi-K3 A8W4 routes with an in-tree counting sort on gfx950 (#56551)
  _Files: `python/sglang/kernels/jit/csrc/moe/k3_a8w4_gfx950.cuh`, `python/sglang/kernels/ops/moe/k3_a8w4_gfx950.py`, `test/registered/kernels/ops/moe/test_k3_a8w4_moe_gfx950.py`_
- **2026-12-11** [`f0ef2f7b0f`](https://github.com/sgl-project/sglang/commit/f0ef2f7b0f) [#56783](https://github.com/sgl-project/sglang/pull/56783)
  [Fix] [NVIDIA] modelopt: Release replaced MoE blocks after NVFP4 intermediate padding (#56783)
  _Files: `python/sglang/srt/layers/quantization/modelopt_quant.py`_
- **2026-12-11** [`721fa4c200`](https://github.com/sgl-project/sglang/commit/721fa4c200) [#55606](https://github.com/sgl-project/sglang/pull/55606)
  [Perf] [NVIDIA] inkling2: Add SM90 grouped prefill and compact decode MoE kernels (#55606)
  _Files: `python/sglang/kernels/jit/csrc/gemm/marlin_moe/marlin_moe_decode_sm90.cuh`, `python/sglang/kernels/jit/csrc/gemm/marlin_moe/marlin_moe_dequant.cuh`, `python/sglang/kernels/jit/csrc/gemm/marlin_moe/marlin_moe_ops_sm90.cuh`, `python/sglang/kernels/ops/gemm/inkling2_marlin_sm90.py` _+2 more__
- **2026-12-11** [`12e875b746`](https://github.com/sgl-project/sglang/commit/12e875b746) [#55607](https://github.com/sgl-project/sglang/pull/55607)
  [Perf] [NVIDIA] moe: Skip inactive EP routes in SM90 MXFP4 Marlin MoE (#55607)
  _Files: `python/sglang/kernels/jit/csrc/moe/topk_sum.cuh`, `python/sglang/kernels/ops/moe/moe_topk_sum.py`, `python/sglang/srt/layers/moe/fused_moe_triton/fused_marlin_moe.py`, `test/registered/kernels/ops/moe/test_marlin_moe.py` _+1 more__
- **2026-12-11** [`b98ec870b8`](https://github.com/sgl-project/sglang/commit/b98ec870b8) [#44702](https://github.com/sgl-project/sglang/pull/44702)
  [Feat] model-loader: Add model-aware checkpoint shard selection for Qwen MTP (#44702)
  _Files: `docs/docs/advanced_features/model_loading.mdx`, `python/sglang/srt/model_loader/loader.py`, `python/sglang/srt/model_loader/weight_utils.py`, `python/sglang/srt/models/qwen3_5.py` _+11 more__
- **2026-12-11** [`6ce45ee30a`](https://github.com/sgl-project/sglang/commit/6ce45ee30a) [#50734](https://github.com/sgl-project/sglang/pull/50734)
  [Fix] moe: Tune fused MoE up configs against the down config the server pairs them with (#50734)
  _Files: `benchmark/kernels/fused_moe_triton/common_utils.py`, `benchmark/kernels/fused_moe_triton/tuning_fused_moe_triton.py`, `benchmark/kernels/fused_moe_triton/tuning_fused_moe_triton_sep.py`, `python/sglang/srt/layers/moe/moe_runner/triton_utils/__init__.py` _+2 more__
- **2026-12-10** [`3e9682ce27`](https://github.com/sgl-project/sglang/commit/3e9682ce27) [#56518](https://github.com/sgl-project/sglang/pull/56518)
  [Perf] lora: Cut MoE LoRA workspace GPU memory with one packed stage slab per stream (#56518)
  _Files: `python/sglang/srt/lora/backend/triton_v2_backend.py`, `python/sglang/srt/lora/layers.py`, `python/sglang/srt/lora/lora_manager.py`, `python/sglang/srt/lora/moe/base_gemm_provider/base.py` _+19 more__
- **2026-12-10** [`882576b31b`](https://github.com/sgl-project/sglang/commit/882576b31b) [#51372](https://github.com/sgl-project/sglang/pull/51372)
  [Chore] deps: Upgrade to Torch 2.15 and CUDA 13.4 (#51372)
  _Files: `.github/workflows/_diffusion-pr-test-stage.yml`, `.github/workflows/_docker-build-and-publish.yml`, `.github/workflows/_pr-test-rust-ext-build.yml`, `.github/workflows/_pr-test-simulator-gpu.yml` _+74 more__
- **2026-12-10** [`8f56630496`](https://github.com/sgl-project/sglang/commit/8f56630496) [#56850](https://github.com/sgl-project/sglang/pull/56850)
  [Fix] kimi-k3: Bind LayerNorm-SP symmetric buffers at load and fall back to NCCL (#56850)
  _Files: `python/sglang/srt/distributed/device_communicators/symm_workspace.py`, `python/sglang/srt/layers/communication/k3_ar_fusion.py`, `python/sglang/srt/layers/communication/k3_moe_front_partials.py`, `python/sglang/srt/layers/communication/k3_sp_collective.py` _+3 more__
- **2026-12-10** [`3051a62e87`](https://github.com/sgl-project/sglang/commit/3051a62e87) [#52593](https://github.com/sgl-project/sglang/pull/52593)
  [Feat] models: Support Ling-3.2 VLM with native MTP and DSpark (#52593)
  _Files: `docs/docs/advanced_features/speculative_decoding.mdx`, `python/sglang/kernels/ops/attention/rotary_triton.py`, `python/sglang/kernels/ops/moe/ep_moe_kernels.py`, `python/sglang/srt/arg_groups/boundary_reduction.py` _+66 more__
- **2026-12-10** [`d72de41a25`](https://github.com/sgl-project/sglang/commit/d72de41a25) [#41573](https://github.com/sgl-project/sglang/pull/41573)
  [Fix] [AMD] mimo-v2.6: Enable MXFP4 on ROCm (#41573)
  _Files: `python/sglang/srt/layers/moe/moe_runner/aiter.py`, `python/sglang/srt/layers/quantization/fp8.py`, `test/registered/unit/layers/moe/test_aiter_runner.py`, `test/registered/unit/layers/quantization/test_fp8_moe_runner_ownership.py`_
- **2026-12-10** [`99b6dbf498`](https://github.com/sgl-project/sglang/commit/99b6dbf498) [#54858](https://github.com/sgl-project/sglang/pull/54858)
  [Doc] cookbook: Use marlin MoE runner for Qwen3.6-35B-A3B NVFP4 on RTX Spark (#54858)
  _Files: `docs/cookbook/autoregressive/Qwen/Qwen3.6.mdx`, `docs/src/snippets/autoregressive/qwen36-deployment.jsx`_
- **2026-12-10** [`762f164919`](https://github.com/sgl-project/sglang/commit/762f164919) [#50718](https://github.com/sgl-project/sglang/pull/50718)
  [Perf] [NVIDIA] moe: Reduce Marlin alignment launches for medium decode batches (#50718)
  _Files: `python/sglang/kernels/jit/csrc/moe/moe_align_kernel.cu`, `python/sglang/kernels/ops/moe/__init__.py`, `python/sglang/kernels/ops/moe/moe_align.py`, `python/sglang/kernels/ops/moe/moe_align_small_numel.py` _+4 more__
- **2026-12-10** [`09ea967c06`](https://github.com/sgl-project/sglang/commit/09ea967c06) [#53607](https://github.com/sgl-project/sglang/pull/53607)
  [Fix] moe: Write the route-quant padded-rows flag only when it is set (#53607)
  _Files: `python/sglang/srt/layers/moe/route_quant_handoff.py`, `test/registered/unit/layers/moe/test_route_quant_handoff.py`_
- **2026-12-10** [`3e966530a8`](https://github.com/sgl-project/sglang/commit/3e966530a8) [#53474](https://github.com/sgl-project/sglang/pull/53474)
  [Perf] [NPU] dsv4.1: Fuse clipped INT8 MoE activation on A3- #20 (#53474)
  _Files: `python/sglang/srt/hardware_backend/npu/moe/activation.py`, `python/sglang/srt/hardware_backend/npu/utils.py`, `test/registered/unit/npu/test_clipped_swiglu_quant.py`_
- **2026-12-10** [`ada39966f1`](https://github.com/sgl-project/sglang/commit/ada39966f1) [#56385](https://github.com/sgl-project/sglang/pull/56385)
  [Fix] [NPU] moe: Require fused GMM1 when enabled for W4A8 and W8A8 experts (#56385)
  _Files: `python/sglang/srt/hardware_backend/npu/quantization/moe_methods.py`, `python/sglang/srt/layers/moe/moe_runner/ascend.py`, `python/sglang/srt/layers/moe/moe_runner/runner.py`, `test/registered/unit/npu/quantization/test_int8_moe_gmm_swiglu_quant.py`_
- **2026-12-10** [`d97c4b8f7f`](https://github.com/sgl-project/sglang/commit/d97c4b8f7f) [#55682](https://github.com/sgl-project/sglang/pull/55682)
  [Feat] paged-experts: Support the Qwen4 NEXTN draft (#55682)
  _Files: `docs/docs/advanced_features/paged_experts.mdx`, `python/sglang/srt/layers/moe/paged_experts/disk_tier.py`, `python/sglang/srt/layers/moe/paged_experts/method.py`, `test/registered/unit/layers/moe/paged_experts/test_paged_experts.py`_
- **2026-12-09** [`ab364a0258`](https://github.com/sgl-project/sglang/commit/ab364a0258) [#49286](https://github.com/sgl-project/sglang/pull/49286)
  [Fix] [AMD] quark: do not declare the MiniMax-M3 TP8 MoE pad to CK-Tile (#49286)
  _Files: `python/sglang/srt/layers/quantization/quark/schemes/quark_w4a4_mxfp4_moe.py`_
- **2026-12-09** [`eb4c5fc3f7`](https://github.com/sgl-project/sglang/commit/eb4c5fc3f7) [#52989](https://github.com/sgl-project/sglang/pull/52989)
  [Perf] models: Skip redundant hidden_states.clone() in Qwen2Moe dual-stream when experts are non-inplace (#52989)
  _Files: `python/sglang/srt/models/qwen2_moe.py`_
- **2026-12-09** [`c8a0c0108d`](https://github.com/sgl-project/sglang/commit/c8a0c0108d) [#55785](https://github.com/sgl-project/sglang/pull/55785)
  [Chore] model-execution: Trim redundant comments and tests (#55785)
  _Files: `python/sglang/srt/arg_groups/fields/model.py`, `python/sglang/srt/model_executor/model_runner.py`, `python/sglang/srt/model_executor/model_runner_components/load_model_utils.py`, `python/sglang/srt/models/qwen3_5.py` _+13 more__
- **2026-12-09** [`6603c1ae8a`](https://github.com/sgl-project/sglang/commit/6603c1ae8a) [#56047](https://github.com/sgl-project/sglang/pull/56047)
  [Fix] moe: Drop the unreachable BF16-routing SiTU branch from the SM100 MXFP4 runner (#56047)
  _Files: `python/sglang/srt/layers/moe/moe_runner/flashinfer_trtllm.py`, `python/sglang/srt/layers/quantization/mxfp4.py`_
- **2026-12-09** [`11b7753961`](https://github.com/sgl-project/sglang/commit/11b7753961) [#55756](https://github.com/sgl-project/sglang/pull/55756)
  [Perf] lora: Speed up NVFP4 W4A16 MoE LoRA on Blackwell and cut lora_cutedsl block-scale memory (#55756)
  _Files: `docs/docs/references/environment_variables.mdx`, `python/sglang/srt/arg_groups/model_overrides/nemotron_h.py`, `python/sglang/srt/arg_groups/model_overrides/qwen3_moe.py`, `python/sglang/srt/environ.py` _+14 more__
- **2026-12-09** [`da36edc74a`](https://github.com/sgl-project/sglang/commit/da36edc74a) [#54827](https://github.com/sgl-project/sglang/pull/54827)
  [Perf] kda-dwdp: Shard Kimi-K3 MLA, latent projections, and MoE gate (#54827)
  _Files: `python/sglang/srt/layers/communication/kda_dwdp/manager.py`, `python/sglang/srt/models/kimi_k3.py`, `test/registered/unit/models/test_kimi_k3_bfa_overlap.py`_
- **2026-12-09** [`5e2f86e180`](https://github.com/sgl-project/sglang/commit/5e2f86e180) [#55133](https://github.com/sgl-project/sglang/pull/55133)
  [Perf] [AMD] muse-spark: Use the BM32 BN64 verify tile for the BF16 MoE layers up to 320 rows (#55133)
  _Files: `python/sglang/srt/rocm_muse_spark/muse_moe_flydsl.py`, `test/registered/amd/test_muse_moe_flydsl_bf16_tiles_gfx950.py`, `test/registered/unit/layers/moe/test_muse_moe_tile_bounds.py`_
- **2026-12-08** [`c9ea3c90a7`](https://github.com/sgl-project/sglang/commit/c9ea3c90a7) [#53205](https://github.com/sgl-project/sglang/pull/53205)
  [Feat] nemotron_h: Add ReplaySSM spec verify for Mamba2 layers on FlashInfer (#53205)
  _Files: `python/sglang/kernels/ops/mamba/__init__.py`, `python/sglang/kernels/ops/mamba/mamba2_replayssm_spec.py`, `python/sglang/kernels/ops/mamba/mamba_state_scatter_triton.py`, `python/sglang/srt/arg_groups/attention_hook.py` _+19 more__
- **2026-12-08** [`f6038cc426`](https://github.com/sgl-project/sglang/commit/f6038cc426) [#53081](https://github.com/sgl-project/sglang/pull/53081)
  [Feat] WeightCache: Define the weight snapshot protocol, schema, and config (#53081)
  _Files: `python/sglang/srt/arg_groups/model_path_hook.py`, `python/sglang/srt/distributed/utils.py`, `python/sglang/srt/eplb/expert_location_updater.py`, `python/sglang/srt/managers/scheduler_components/weight_updater.py` _+26 more__
- **2026-12-08** [`d94fc7c363`](https://github.com/sgl-project/sglang/commit/d94fc7c363) [#53732](https://github.com/sgl-project/sglang/pull/53732)
  [Fix] [NPU] prefill-graph: Match kernel metadata ABI and AllGather rank widths (#53732)
  _Files: `python/sglang/srt/hardware_backend/npu/attention/dsv4_prefill_graph.py`, `python/sglang/srt/hardware_backend/npu/graph_runner/breakable_npu_graph_backend.py`, `python/sglang/srt/layers/attention/dsa/dsa_npu_indexer.py`, `python/sglang/srt/layers/attention/dsa/dsa_token_shard.py` _+5 more__
- **2026-12-08** [`3d43092f8f`](https://github.com/sgl-project/sglang/commit/3d43092f8f) [#54069](https://github.com/sgl-project/sglang/pull/54069)
  [Perf] [B200] moe: Add Triton 3.8.0 TMA FP8 MoE configs for DeepSeek-V3/R1 & Qwen3-MoE (#54069)
  _Files: `python/sglang/srt/layers/moe/moe_runner/triton_utils/configs/triton_3_8_0/E=128,N=384,device_name=NVIDIA_B200,dtype=fp8_w8a8,block_shape=[128, 128].json`, `python/sglang/srt/layers/moe/moe_runner/triton_utils/configs/triton_3_8_0/E=128,N=384,device_name=NVIDIA_B200,dtype=fp8_w8a8,block_shape=[128, 128]_down.json`, `python/sglang/srt/layers/moe/moe_runner/triton_utils/configs/triton_3_8_0/E=128,N=768,device_name=NVIDIA_B200,dtype=fp8_w8a8,block_shape=[128, 128].json`, `python/sglang/srt/layers/moe/moe_runner/triton_utils/configs/triton_3_8_0/E=128,N=768,device_name=NVIDIA_B200,dtype=fp8_w8a8,block_shape=[128, 128]_down.json` _+6 more__
- **2026-12-08** [`fba287ba36`](https://github.com/sgl-project/sglang/commit/fba287ba36) [#55987](https://github.com/sgl-project/sglang/pull/55987)
  [Feat] diffusion/model: support Vidu S3 Avatar and Editing (#55987)
  _Files: `docs/cookbook/diffusion/GensPI/Vidu-S3.mdx`, `docs/cookbook/diffusion/intro.mdx`, `docs/docs.json`, `docs/docs/sglang-diffusion/caching-acceleration.mdx` _+78 more__
- **2026-12-08** [`878e6f1f43`](https://github.com/sgl-project/sglang/commit/878e6f1f43) [#54921](https://github.com/sgl-project/sglang/pull/54921)
  [Perf] [AMD] muse-spark/moe: Pick faster routed-expert MoE tiles for EP4 verify and BF16 prefill on gfx950 (Hyperloom) (#54921)
  _Files: `python/sglang/kernels/ops/moe/mxfp4_compact_a4_moe.py`, `python/sglang/srt/rocm_muse_spark/muse_moe_flydsl.py`, `test/registered/unit/layers/moe/test_muse_moe_tile_bounds.py`_
- **2026-12-08** [`03f22dbf07`](https://github.com/sgl-project/sglang/commit/03f22dbf07) [#51888](https://github.com/sgl-project/sglang/pull/51888)
  [Perf] Inkling2: add small tiles for routed NVFP4 GEMMs (#51888)
  _Files: `python/sglang/kernels/ops/gemm/inkling2_cute_grouped_nvfp4.py`, `python/sglang/kernels/ops/gemm/inkling2_nvfp4.py`, `python/sglang/srt/models/inkling_common/inkling2_moe.py`, `test/registered/unit/models/test_inkling2_moe_kernels.py`_
- **2026-12-08** [`68ba032835`](https://github.com/sgl-project/sglang/commit/68ba032835) [#56022](https://github.com/sgl-project/sglang/pull/56022)
  [Fix] moe: Keep FP32 router logits for DeepSeekV3 routing on the FlashInfer TRT-LLM FP8 per-tensor path (#56022)
  _Files: `python/sglang/srt/layers/moe/moe_runner/flashinfer_trtllm.py`, `test/registered/unit/models/test_native_moe_routing_policy.py`_
- **2026-12-08** [`be94dd16ec`](https://github.com/sgl-project/sglang/commit/be94dd16ec) [#52696](https://github.com/sgl-project/sglang/pull/52696)
  [Fix] [NVIDIA] deterministic: Make the MXFP8 dense path batch-invariant on SM107 with FlashInfer's batch-invariant quantizer and GEMM (#52696)
  _Files: `docs/docs/advanced_features/deterministic_inference.mdx`, `python/sglang/srt/environ.py`, `python/sglang/srt/layers/moe/moe_runner/flashinfer_cutlass.py`, `python/sglang/srt/layers/moe/moe_runner/flashinfer_trtllm.py` _+14 more__

## Prefill / Decode Disaggregation  (64 commits)

- **2026-12-15** [`4c7f0dc775`](https://github.com/sgl-project/sglang/commit/4c7f0dc775) [#56952](https://github.com/sgl-project/sglang/pull/56952)
  [Feat] router: Add adaptive TTFT-aware load_based scheduling with L3 telemetry (#56952)
  _Files: `python/sglang/srt/managers/load_snapshot.py`, `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/managers/scheduler_components/load_inquirer.py`, `python/sglang/srt/managers/scheduler_components/load_publisher.py` _+26 more__
- **2026-12-15** [`8f7faaf147`](https://github.com/sgl-project/sglang/commit/8f7faaf147) [#56684](https://github.com/sgl-project/sglang/pull/56684)
  [Fix] encoder: Fix premature EmbeddingPool slot reuse under concurrent requests (#56684)
  _Files: `python/sglang/srt/disaggregation/encoder/receiver.py`, `python/sglang/srt/managers/mm_utils.py`, `python/sglang/srt/managers/req_types.py`, `python/sglang/srt/managers/scheduler.py` _+2 more__
- **2026-12-15** [`933ebc8e5a`](https://github.com/sgl-project/sglang/commit/933ebc8e5a) [#58246](https://github.com/sgl-project/sglang/pull/58246)
  [Test] [NPU] HiCache: add Mooncake L2/L3 hit-rate cases (#58246)
  _Files: `.github/workflows/nightly-test-npu.yml`, `python/sglang/test/ascend/e2e/test_npu_performance_utils.py`, `test/registered/npu/basic_function/HiCache/mooncake/test_npu_deepseek_v4_1_flash_1017_w4a8_1p1d_16p_mooncake.py`, `test/registered/npu/basic_function/HiCache/mooncake/test_npu_glm_5_3_flash_w8a8_1p1d_16p_mooncake.py` _+2 more__
- **2026-12-15** [`b47f830814`](https://github.com/sgl-project/sglang/commit/b47f830814) [#51742](https://github.com/sgl-project/sglang/pull/51742)
  [Fix] disaggregation: Refuse a PD peer with another metadata buffer layout (#51742)
  _Files: `python/sglang/srt/disaggregation/common/conn.py`, `python/sglang/srt/disaggregation/common/utils.py`, `python/sglang/srt/disaggregation/mooncake/conn.py`, `python/sglang/srt/disaggregation/mori/conn.py` _+8 more__
- **2026-12-15** [`8225506aae`](https://github.com/sgl-project/sglang/commit/8225506aae) [#56963](https://github.com/sgl-project/sglang/pull/56963)
  [Feat] super_node_sharing: add SupernodeLinker peer L1/L3 KV sharing backend (5/N) (#56963)
  _Files: `python/sglang/srt/arg_groups/fields/memory.py`, `python/sglang/srt/entrypoints/openai/serving_chat.py`, `python/sglang/srt/mem_cache/storage/mooncake_store/mooncake_direct_linker.py`, `python/sglang/srt/mem_cache/storage/supernode/__init__.py` _+10 more__
- **2026-12-15** [`7fb74a8d47`](https://github.com/sgl-project/sglang/commit/7fb74a8d47) [#58218](https://github.com/sgl-project/sglang/pull/58218)
  [Test] scheduler: Drop Scheduler.__new__ stub tests that guard nothing uncovered (#58218)
  _Files: `test/registered/hicache/test_hicache_l3_object_layout.py`, `test/registered/spec/eagle/test_spec_eagle_stress.py`, `test/registered/unit/constrained/test_reasoner_grammar_backend.py`, `test/registered/unit/managers/test_data_parallel_controller.py` _+13 more__
- **2026-12-15** [`3ba83160c5`](https://github.com/sgl-project/sglang/commit/3ba83160c5) [#58162](https://github.com/sgl-project/sglang/pull/58162)
  [Fix] disaggregation: Digest the state rows the PD transfer ships (#58162)
  _Files: `python/sglang/srt/disaggregation/checksum.py`, `python/sglang/srt/disaggregation/decode.py`, `python/sglang/srt/disaggregation/prefill.py`, `python/sglang/srt/disaggregation/utils.py` _+5 more__
- **2026-12-14** [`5e8689c982`](https://github.com/sgl-project/sglang/commit/5e8689c982) [#42163](https://github.com/sgl-project/sglang/pull/42163)
  [Perf] disaggregation: Shard Mooncake transfers by bootstrap room (#42163)
  _Files: `benchmark/simulator/pd_bench_runner.py`, `docs/docs/advanced_features/pd_disaggregation.mdx`, `python/sglang/srt/disaggregation/mooncake/conn.py`, `python/sglang/srt/disaggregation/nixl/conn.py` _+4 more__
- **2026-12-14** [`40ed760b14`](https://github.com/sgl-project/sglang/commit/40ed760b14) [#55935](https://github.com/sgl-project/sglang/pull/55935)
  [Perf] kv-shard: Free tree-held KV pages by their rotation phase (#55935)
  _Files: `python/sglang/srt/mem_cache/kv/storage.py`, `python/sglang/srt/mem_cache/static_kv_storage.py`, `python/sglang/srt/mem_cache/unified_cache/cache_action.py`, `python/sglang/srt/mem_cache/unified_cache/components/full.py` _+17 more__
- **2026-12-14** [`dd2767d939`](https://github.com/sgl-project/sglang/commit/dd2767d939) [#56602](https://github.com/sgl-project/sglang/pull/56602)
  [Feat] disagg: Free a failed or aborted prefill request's KV after its transfer drains (#56602)
  _Files: `docs/docs/references/environment_variables.mdx`, `python/sglang/srt/disaggregation/common/conn.py`, `python/sglang/srt/disaggregation/prefill.py`, `python/sglang/srt/environ.py` _+5 more__
- **2026-12-14** [`a9ba3b3014`](https://github.com/sgl-project/sglang/commit/a9ba3b3014) [#53821](https://github.com/sgl-project/sglang/pull/53821)
  [Perf] disagg: Allow PP prefill early last-chunk send on MLA models (#53821)
  _Files: `python/sglang/srt/managers/scheduler_pp_mixin.py`, `test/registered/unit/disaggregation/test_prefill_result_polling.py`_
- **2026-12-14** [`4b6833dca6`](https://github.com/sgl-project/sglang/commit/4b6833dca6) [#57834](https://github.com/sgl-project/sglang/pull/57834)
  [Feat] scheduler: Add a running-request cap adjustable at runtime (#57834)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `docs/docs/hardware-platforms/ascend-npus/optimization/parameter_tuning.mdx`, `proto/sglang/api/v1/control.proto`, `python/sglang/srt/arg_groups/field_order.py` _+24 more__
- **2026-12-14** [`802d54ca3c`](https://github.com/sgl-project/sglang/commit/802d54ca3c) [#57252](https://github.com/sgl-project/sglang/pull/57252)
  [Feat] simulator: Support BLOCKING prefill/decode serving with sgl-router (#57252)
  _Files: `.github/workflows/_pr-test-simulator-cpu.yml`, `.github/workflows/pr-test-extra.yml`, `tools/sglang-simulator/README.md`, `tools/sglang-simulator/bindings/python/Cargo.lock` _+11 more__
- **2026-12-14** [`4e7e837706`](https://github.com/sgl-project/sglang/commit/4e7e837706) [#52586](https://github.com/sgl-project/sglang/pull/52586)
  [Test] [NPU] disaggregation: Cover configurable top-logprobs capacity (#52586)
  _Files: `test/registered/npu/basic_function/pd_disaggregation/test_npu_pd_top_logprobs.py`_
- **2026-12-13** [`578933c1fc`](https://github.com/sgl-project/sglang/commit/578933c1fc) [#57359](https://github.com/sgl-project/sglang/pull/57359)
  [Doc] [AMD] glm-5.2: PD disaggregation on MI355X with the SGLang router (#57359)
  _Files: `docs/cookbook/autoregressive/GLM/GLM-5.2.mdx`_
- **2026-12-13** [`75fada637f`](https://github.com/sgl-project/sglang/commit/75fada637f) [#50953](https://github.com/sgl-project/sglang/pull/50953)
  [Perf] disagg: Build PD DCP Mooncake descriptors from NumPy runs (#50953)
  _Files: `python/sglang/srt/disaggregation/common/utils.py`, `python/sglang/srt/disaggregation/mooncake/conn.py`, `test/registered/unit/disaggregation/test_mooncake_transfer_batching.py`_
- **2026-12-13** [`9b03b2505d`](https://github.com/sgl-project/sglang/commit/9b03b2505d) [#55921](https://github.com/sgl-project/sglang/pull/55921)
  [Feat] pd: Speak a versioned control-plane wire format on Mori (#55921)
  _Files: `python/sglang/srt/disaggregation/mori/conn.py`, `python/sglang/srt/disaggregation/mori/peer_info.py`, `python/sglang/srt/disaggregation/mori/wire/v1.py`, `test/registered/unit/disaggregation/test_disaggregation_wire.py`_
- **2026-12-13** [`d11d491649`](https://github.com/sgl-project/sglang/commit/d11d491649) [#52741](https://github.com/sgl-project/sglang/pull/52741)
  [Fix] disaggregation: Stage a PP prefill's KV by position when the peers report no layer ids (#52741)
  _Files: `python/sglang/srt/disaggregation/mooncake/conn.py`, `test/registered/disaggregation/test_disaggregation_pp.py`, `test/registered/unit/disaggregation/test_disaggregation_wire.py`_
- **2026-12-13** [`1ced85459b`](https://github.com/sgl-project/sglang/commit/1ced85459b) [#55560](https://github.com/sgl-project/sglang/pull/55560)
  [Fix] [NPU] Mooncake: Set the Ascend device in the Mooncake initialization thread (#55560)
  _Files: `python/sglang/srt/distributed/device_communicators/mooncake_transfer_engine.py`_
- **2026-12-13** [`40bb7c23fd`](https://github.com/sgl-project/sglang/commit/40bb7c23fd) [#57401](https://github.com/sgl-project/sglang/pull/57401)
  [Fix] deps: Replace orjson with meteorjson to avoid its unpatched RCE (#57401)
  _Files: `.pre-commit-config.yaml`, `3rdparty/amd/wheel/sglang/pyproject.toml`, `docker/rocm.Dockerfile`, `python/pyproject.toml` _+49 more__
- **2026-12-13** [`dd8b5932d5`](https://github.com/sgl-project/sglang/commit/dd8b5932d5) [#57475](https://github.com/sgl-project/sglang/pull/57475)
  [Refactor] benchmark: Pass the options objects down and remove dead paths (#57475)
  _Files: `docs/cookbook/base/benchmarks/autoregressive_model_benchmark.mdx`, `docs/docs/developer_guide/server_traffic.mdx`, `python/sglang/benchmark/datasets/mooncake.py`, `python/sglang/benchmark/dspark_sps_profiler.py` _+17 more__
- **2026-12-12** [`f157ba0e4b`](https://github.com/sgl-project/sglang/commit/f157ba0e4b) [#56131](https://github.com/sgl-project/sglang/pull/56131)
  [Refactor] pd: Parse Mori legacy control messages into typed structs (#56131)
  _Files: `python/sglang/srt/disaggregation/mori/conn.py`, `python/sglang/srt/disaggregation/mori/peer_info.py`, `python/sglang/srt/disaggregation/mori/transport.py`, `python/sglang/srt/disaggregation/mori/wire/__init__.py` _+3 more__
- **2026-12-12** [`83298ce530`](https://github.com/sgl-project/sglang/commit/83298ce530) [#57467](https://github.com/sgl-project/sglang/pull/57467)
  [Doc] [NPU] hicache: Align the A5 Mooncake Store example (#57467)
  _Files: `docs/docs/advanced_features/hicache_best_practices.mdx`, `docs/docs/hardware-platforms/ascend-npus/model-deployment/tutorials/deepseek_v4.1_flash.mdx`_
- **2026-12-12** [`8335816313`](https://github.com/sgl-project/sglang/commit/8335816313) [#56980](https://github.com/sgl-project/sglang/pull/56980)
  [Doc] [NPU] hicache: Document Ascend Mooncake L3 deployment (#56980)
  _Files: `docs/docs/advanced_features/hicache_best_practices.mdx`, `docs/docs/advanced_features/pd_disaggregation.mdx`, `docs/docs/hardware-platforms/ascend-npus/reference/environment_variables.mdx`, `docs/docs/hardware-platforms/ascend-npus/reference/support_features.mdx`_
- **2026-12-12** [`10190bf3cd`](https://github.com/sgl-project/sglang/commit/10190bf3cd) [#51401](https://github.com/sgl-project/sglang/pull/51401)
  [Fix] disaggregation: Allow destination-side state elision only for DSA in the NIXL and Mori backends (#51401)
  _Files: `python/sglang/srt/disaggregation/mori/conn.py`, `python/sglang/srt/disaggregation/nixl/conn.py`_
- **2026-12-12** [`63e039ea8f`](https://github.com/sgl-project/sglang/commit/63e039ea8f) [#51394](https://github.com/sgl-project/sglang/pull/51394)
  [Fix] disaggregation: Ignore a late rebootstrap HTTP error for a room that already succeeded under early allocation (#51394)
  _Files: `python/sglang/srt/disaggregation/common/conn.py`, `test/registered/unit/disaggregation/test_prefill_complete_integration.py`_
- **2026-12-12** [`9a04d6d667`](https://github.com/sgl-project/sglang/commit/9a04d6d667) [#57260](https://github.com/sgl-project/sglang/pull/57260)
  [Feat] rust-server: Let a package check or edit a /generate body on the server's own parse (#57260)
  _Files: `python/sglang/srt/rust_server/server.py`, `rust/sglang-server/src/api_server/core/request_log.rs`, `rust/sglang-server/src/api_server/disaggregation/bootstrap.rs`, `rust/sglang-server/src/api_server/handlers/generate.rs` _+19 more__
- **2026-12-11** [`2c7af48623`](https://github.com/sgl-project/sglang/commit/2c7af48623) [#55381](https://github.com/sgl-project/sglang/pull/55381)
  [Fix] pd: Transfer FP4 KV cache scales (#55381)
  _Files: `python/sglang/srt/disaggregation/checksum.py`, `python/sglang/srt/disaggregation/common/conn.py`, `python/sglang/srt/disaggregation/utils.py`, `python/sglang/srt/mem_cache/kv_cache_builder.py` _+3 more__
- **2026-12-11** [`7c53bda54b`](https://github.com/sgl-project/sglang/commit/7c53bda54b) [#57389](https://github.com/sgl-project/sglang/pull/57389)
  [CI] disagg: Move test_disaggregation_pp back to the 8-gpu-h20 runner (#57389)
  _Files: `test/registered/disaggregation/test_disaggregation_pp.py`_
- **2026-12-11** [`637dc47b90`](https://github.com/sgl-project/sglang/commit/637dc47b90) [#56839](https://github.com/sgl-project/sglang/pull/56839)
  [Fix] disaggregation: End a unified-memory page-move wait with the transfer, not a deadline of its own (#56839)
  _Files: `docs/docs/advanced_features/unified_memory_design.mdx`, `python/sglang/srt/disaggregation/utils.py`, `python/sglang/srt/environ.py`, `test/registered/unit/disaggregation/test_unified_transfer_bookkeeping.py`_
- **2026-12-11** [`fd746f6a56`](https://github.com/sgl-project/sglang/commit/fd746f6a56) [#56462](https://github.com/sgl-project/sglang/pull/56462)
  [Fix] disaggregation: Give each decode request its own prefill parallel-info retry budget (#56462)
  _Files: `python/sglang/srt/disaggregation/base/conn.py`, `python/sglang/srt/disaggregation/decode.py`, `test/registered/unit/disaggregation/test_decode_queue_cleanup.py`_
- **2026-12-11** [`a26963f96a`](https://github.com/sgl-project/sglang/commit/a26963f96a) [#47859](https://github.com/sgl-project/sglang/pull/47859)
  [Feat] moe: Add Mooncake Elastic EP scale-up support (#47859)
  _Files: `python/sglang/srt/arg_groups/parallel_hook.py`, `python/sglang/srt/distributed/bootstrap.py`, `python/sglang/srt/distributed/parallel_state.py`, `python/sglang/srt/elastic_ep/elastic_ep.py` _+7 more__
- **2026-12-11** [`a6e5cbc5c6`](https://github.com/sgl-project/sglang/commit/a6e5cbc5c6) [#56651](https://github.com/sgl-project/sglang/pull/56651)
  [Perf] disagg: Admit Mamba state to the PP prefill early send (#56651)
  _Files: `python/sglang/srt/disaggregation/prefill.py`, `python/sglang/srt/managers/scheduler_pp_mixin.py`, `test/registered/disaggregation/test_disaggregation_pp.py`, `test/registered/unit/disaggregation/test_prefill_abort_result_cleanup.py` _+2 more__
- **2026-12-11** [`6dd46bfcd7`](https://github.com/sgl-project/sglang/commit/6dd46bfcd7) [#56706](https://github.com/sgl-project/sglang/pull/56706)
  [Fix] disagg: Pair each PP prefill stage of an SWA hybrid with its own layers on decode (#56706)
  _Files: `python/sglang/srt/disaggregation/base/conn.py`, `python/sglang/srt/disaggregation/common/conn.py`, `python/sglang/srt/disaggregation/mooncake/conn.py`, `python/sglang/srt/disaggregation/prefill.py` _+2 more__
- **2026-12-11** [`15896eae76`](https://github.com/sgl-project/sglang/commit/15896eae76) [#55139](https://github.com/sgl-project/sglang/pull/55139)
  [Refactor] scheduler: Hold the overlap loops' launched steps in InflightSteps (#55139)
  _Files: `python/sglang/srt/disaggregation/decode.py`, `python/sglang/srt/disaggregation/prefill.py`, `python/sglang/srt/hardware_backend/mlx/scheduler_mixin.py`, `python/sglang/srt/managers/scheduler.py` _+15 more__
- **2026-12-10** [`285fab5a1c`](https://github.com/sgl-project/sglang/commit/285fab5a1c) [#56757](https://github.com/sgl-project/sglang/pull/56757)
  [Feat] diffusion/model: support ideogram 4.6 (#56757)
  _Files: `docs/cookbook/diffusion/Ideogram/Ideogram4.mdx`, `docs/scripts/tests/diffusion-builders.test.mjs`, `docs/src/snippets/configs/Ideogram/ideogram4.jsx`, `python/sglang/multimodal_gen/README.md` _+42 more__
- **2026-12-10** [`3092157af1`](https://github.com/sgl-project/sglang/commit/3092157af1) [#56979](https://github.com/sgl-project/sglang/pull/56979)
  [Refactor] scheduler: One admission path for ignore_eos requests, with a decode projection in place of the total check (#56979)
  _Files: `docs/docs/advanced_features/hyperparameter_tuning.mdx`, `docs/docs/references/environment_variables.mdx`, `python/sglang/srt/disaggregation/prefill.py`, `python/sglang/srt/environ.py` _+8 more__
- **2026-12-10** [`ab7b96e111`](https://github.com/sgl-project/sglang/commit/ab7b96e111) [#55730](https://github.com/sgl-project/sglang/pull/55730)
  [Feat] pd: Speak a versioned control-plane wire format on NIXL (#55730)
  _Files: `python/sglang/srt/disaggregation/common/conn.py`, `python/sglang/srt/disaggregation/common/v1.py`, `python/sglang/srt/disaggregation/mooncake/conn.py`, `python/sglang/srt/disaggregation/mooncake/wire/v1.py` _+3 more__
- **2026-12-10** [`897c8d054c`](https://github.com/sgl-project/sglang/commit/897c8d054c) [#56332](https://github.com/sgl-project/sglang/pull/56332)
  [Fix] checkpoint: Hold requests in the scheduler while the KV cache is released (#56332)
  _Files: `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/managers/scheduler_components/kv_release_gate.py`, `test/registered/unit/disaggregation/test_prefill_result_polling.py`, `test/registered/unit/managers/test_disagg_idle_step_counters.py` _+4 more__
- **2026-12-10** [`f06f2e1cc8`](https://github.com/sgl-project/sglang/commit/f06f2e1cc8) [#55733](https://github.com/sgl-project/sglang/pull/55733)
  [Refactor] pd: Parse NIXL legacy control messages into typed structs (#55733)
  _Files: `python/sglang/srt/disaggregation/common/conn.py`, `python/sglang/srt/disaggregation/mooncake/conn.py`, `python/sglang/srt/disaggregation/nixl/conn.py`, `python/sglang/srt/disaggregation/nixl/peer_info.py` _+4 more__
- **2026-12-10** [`14ed067386`](https://github.com/sgl-project/sglang/commit/14ed067386) [#56929](https://github.com/sgl-project/sglang/pull/56929)
  [Test] [NPU] glm5.3: add HiCache L3 Mooncake storage to DCP and PCP accuracy cases (#56929)
  _Files: `test/registered/npu/accuracy/glm5_3/test_npu_glm_5_3_w8a8_1p1d_32p_dcp_gpqa.py`, `test/registered/npu/accuracy/glm5_3/test_npu_glm_5_3_w8a8_1p1d_32p_pcp_gpqa.py`_
- **2026-12-10** [`5c0343a2ce`](https://github.com/sgl-project/sglang/commit/5c0343a2ce) [#56848](https://github.com/sgl-project/sglang/pull/56848)
  [Fix] spec/dflash: Serve the MHA draft KV ring on a CP-TP group-sharing PD prefill and turn it on by default (#56848)
  _Files: `docs/cookbook/autoregressive/Moonshotai/Kimi-K3.1-Pro.mdx`, `docs/docs/advanced_features/speculative_decoding.mdx`, `docs/src/snippets/_kimi_k31_mamba_ratio_calculator.jsx`, `docs/src/snippets/configs/moonshotai/kimi-k3.1-pro.jsx` _+10 more__
- **2026-12-10** [`d62a6359ca`](https://github.com/sgl-project/sglang/commit/d62a6359ca) [#56581](https://github.com/sgl-project/sglang/pull/56581)
  [Feat] simulator: Support DP in blocking mode (#56581)
  _Files: `benchmark/simulator/bench_runner.py`, `docs/docs/advanced_features/sglang_simulator.mdx`, `tools/sglang-simulator/README.md`, `tools/sglang-simulator/src/sglang_simulator/compat.py` _+23 more__
- **2026-12-10** [`6e79c062ef`](https://github.com/sgl-project/sglang/commit/6e79c062ef) [#54661](https://github.com/sgl-project/sglang/pull/54661)
  [Doc] [Ascend] DeepSeek-V4.1: Update Mooncake PD tutorial and add HiCache setup (#54661)
  _Files: `docs/docs/hardware-platforms/ascend-npus/model-deployment/tutorials/deepseek_v4.1_flash.mdx`_
- **2026-12-10** [`6be859d32c`](https://github.com/sgl-project/sglang/commit/6be859d32c) [#51667](https://github.com/sgl-project/sglang/pull/51667)
  [Refactor] scheduler: Split SchedulePolicy into per-policy rankers and SchedulePlanner (#51667)
  _Files: `docs/docs/advanced_features/unified_memory_design.mdx`, `python/sglang/multimodal_gen/runtime/pipelines_core/stages/model_specific_stages/llada_image/conditioning.py`, `python/sglang/srt/disaggregation/decode.py`, `python/sglang/srt/dllm/mixin/scheduler.py` _+43 more__
- **2026-12-10** [`c869218db4`](https://github.com/sgl-project/sglang/commit/c869218db4) [#56590](https://github.com/sgl-project/sglang/pull/56590)
  [Fix] disaggregation: Keep MHA KV on its layers when prefill PP stages are uneven (#56590)
  _Files: `python/sglang/srt/disaggregation/base/conn.py`, `python/sglang/srt/disaggregation/common/conn.py`, `python/sglang/srt/disaggregation/mori/conn.py`, `python/sglang/srt/disaggregation/utils.py` _+3 more__
- **2026-12-10** [`fc493fa195`](https://github.com/sgl-project/sglang/commit/fc493fa195) [#54413](https://github.com/sgl-project/sglang/pull/54413)
  [Fix] [AMD] disaggregation: Reject mismatched QSA pending-ring layouts in MORI (#54413)
  _Files: `python/sglang/srt/disaggregation/mori/conn.py`, `test/registered/unit/disaggregation/test_disaggregation_wire.py`_
- **2026-12-10** [`39c6a47dc0`](https://github.com/sgl-project/sglang/commit/39c6a47dc0) [#49855](https://github.com/sgl-project/sglang/pull/49855)
  [Refactor] scheduler: Retract through RequestRetirer.retract (#49855)
  _Files: `python/sglang/srt/disaggregation/utils.py`, `python/sglang/srt/managers/schedule_batch.py`, `python/sglang/srt/managers/schedule_policy.py`, `python/sglang/srt/managers/scheduler.py` _+6 more__
- **2026-12-09** [`10aa308dfa`](https://github.com/sgl-project/sglang/commit/10aa308dfa) [#56594](https://github.com/sgl-project/sglang/pull/56594)
  [Fix] disagg: Make PP prefill result and parked sends wait for earlier launched forwards (#56594)
  _Files: `python/sglang/srt/disaggregation/prefill.py`, `python/sglang/srt/managers/scheduler_pp_mixin.py`, `test/registered/unit/disaggregation/test_prefill_complete_integration.py`, `test/registered/unit/disaggregation/test_prefill_result_polling.py` _+1 more__
- **2026-12-09** [`358f668d29`](https://github.com/sgl-project/sglang/commit/358f668d29) [#56101](https://github.com/sgl-project/sglang/pull/56101)
  [Fix] ci: Pin the unified-memory SWA PD parity test to the FlashInfer MXFP4 MoE runner (#56101)
  _Files: `test/registered/e2e/disaggregation/test_disaggregation_unified_memory_swa.py`_
- **2026-12-09** [`e50029f317`](https://github.com/sgl-project/sglang/commit/e50029f317) [#55239](https://github.com/sgl-project/sglang/pull/55239)
  [Fix] disaggregation: Raise the Python bootstrap listener backlog (#55239)
  _Files: `docs/docs/references/environment_variables.mdx`, `python/sglang/srt/disaggregation/common/conn.py`, `python/sglang/srt/environ.py`_
- **2026-12-09** [`9ff53d6429`](https://github.com/sgl-project/sglang/commit/9ff53d6429) [#55678](https://github.com/sgl-project/sglang/pull/55678)
  [Feat] qsa: Size the pending index-key ring for multi-row speculative steps (#55678)
  _Files: `python/sglang/srt/layers/attention/qsa/graph_metadata.py`, `python/sglang/srt/layers/attention/qsa/metadata.py`, `python/sglang/srt/layers/attention/qsa/qsa_indexer.py`, `python/sglang/srt/layers/attention/qwen_sparse_attn_backend.py` _+7 more__
- **2026-12-09** [`35aa932fb9`](https://github.com/sgl-project/sglang/commit/35aa932fb9) [#56487](https://github.com/sgl-project/sglang/pull/56487)
  [Test] [Ascend] unit/npu: Add Ascend NPU unit tests (#56487)
  _Files: `.github/workflows/pr-test-npu.yml`, `test/registered/unit/npu/attention/test_npu_ascend_backend_unit.py`, `test/registered/unit/npu/attention/test_npu_ascend_dsa_backend.py`, `test/registered/unit/npu/attention/test_npu_ascend_dsv4_backend_unit.py` _+58 more__
- **2026-12-09** [`f8e8eb8e20`](https://github.com/sgl-project/sglang/commit/f8e8eb8e20) [#51952](https://github.com/sgl-project/sglang/pull/51952)
  [Perf] scheduler: Send a finished request's final output before its KV release (#51952)
  _Files: `python/sglang/srt/disaggregation/prefill.py`, `python/sglang/srt/dllm/mixin/scheduler.py`, `python/sglang/srt/managers/scheduler_components/batch_result_processor.py`, `python/sglang/srt/managers/scheduler_components/request_retirer.py` _+6 more__
- **2026-12-09** [`503e9d07c8`](https://github.com/sgl-project/sglang/commit/503e9d07c8) [#52660](https://github.com/sgl-project/sglang/pull/52660)
  [Fix] hicache: Extend a refused Mamba host load-back from the device anchor's state, not a cleared slot (#52660)
  _Files: `python/sglang/srt/disaggregation/decode_hicache_mixin.py`, `python/sglang/srt/managers/req.py`, `python/sglang/srt/mem_cache/unified_cache/components/mamba.py`, `python/sglang/srt/mem_cache/unified_radix_cache.py` _+2 more__
- **2026-12-09** [`b5478c0807`](https://github.com/sgl-project/sglang/commit/b5478c0807) [#53084](https://github.com/sgl-project/sglang/pull/53084)
  [Fix] [Ascend] hicache: Prewarm DeepSeek-V4 AiCPU kernels before Mooncake L3 setup (#53084)
  _Files: `python/sglang/srt/hardware_backend/npu/attention/ascend_dsv4_backend.py`, `python/sglang/srt/hardware_backend/npu/dsv4/c128_sidecar_component.py`, `python/sglang/srt/managers/scheduler.py`, `test/registered/unit/mem_cache/test_dsv4_hicache_l3.py` _+1 more__
- **2026-12-09** [`8c191bdd1b`](https://github.com/sgl-project/sglang/commit/8c191bdd1b) [#50111](https://github.com/sgl-project/sglang/pull/50111)
  [Feat] HiCache: Support page_unified for DeepSeek V4/V4.1 and DSA pools (#50111)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `python/sglang/srt/arg_groups/fields/memory.py`, `python/sglang/srt/managers/cache_controller.py`, `python/sglang/srt/mem_cache/hicache_key_scheme.py` _+10 more__
- **2026-12-09** [`6fec9b1713`](https://github.com/sgl-project/sglang/commit/6fec9b1713) [#56125](https://github.com/sgl-project/sglang/pull/56125)
  [Fix] disaggregation: Reclaim evictable radix pages before decode preallocation (#56125)
  _Files: `python/sglang/srt/disaggregation/decode.py`, `python/sglang/srt/mem_cache/allocator/base.py`, `python/sglang/srt/mem_cache/allocator/hisparse.py`, `python/sglang/srt/mem_cache/allocator/swa.py` _+1 more__
- **2026-12-09** [`3b88d7afae`](https://github.com/sgl-project/sglang/commit/3b88d7afae) [#50742](https://github.com/sgl-project/sglang/pull/50742)
  [Feat] [NVIDIA] disaggregation: Unified-memory PD with a DFLASH draft in the target's window sub-pools (#50742)
  _Files: `docs/docs/advanced_features/unified_memory.mdx`, `python/sglang/srt/arg_groups/kv_cache_hook.py`, `python/sglang/srt/mem_cache/kv_cache_configurator.py`, `python/sglang/srt/mem_cache/layout/fused_draft.py` _+3 more__
- **2026-12-08** [`c817c9937e`](https://github.com/sgl-project/sglang/commit/c817c9937e) [#55237](https://github.com/sgl-project/sglang/pull/55237)
  [Fix] disaggregation: Use the dispatch DP rank for prefill bootstrap routing (#55237)
  _Files: `python/sglang/srt/disaggregation/common/conn.py`, `test/registered/unit/disaggregation/test_prefill_dp_rank.py`_
- **2026-12-08** [`38209afc39`](https://github.com/sgl-project/sglang/commit/38209afc39) [#56248](https://github.com/sgl-project/sglang/pull/56248)
  [Feat] router: add KV indexer placement extensions and Global KVCM backend (4/N) (#56248)
  _Files: `sgl-router/sgl-kv-indexer/build.rs`, `sgl-router/sgl-kv-indexer/proto/kv_indexer.proto`, `sgl-router/sgl-kv-indexer/proto/kvcm_meta_service.proto`, `sgl-router/sgl-kv-indexer/src/bin/kv-indexer-server.rs` _+9 more__
- **2026-12-08** [`994642fbc8`](https://github.com/sgl-project/sglang/commit/994642fbc8) [#55195](https://github.com/sgl-project/sglang/pull/55195)
  [Doc] [NPU] hicache: Document HiCache and Mooncake configuration (#55195)
  _Files: `docs/docs/advanced_features/hicache_best_practices.mdx`, `docs/docs/advanced_features/pd_disaggregation.mdx`, `docs/docs/hardware-platforms/ascend-npus/reference/environment_variables.mdx`, `docs/docs/hardware-platforms/ascend-npus/reference/support_features.mdx`_
- **2026-12-08** [`d0b2c3b22b`](https://github.com/sgl-project/sglang/commit/d0b2c3b22b) [#55384](https://github.com/sgl-project/sglang/pull/55384)
  [Perf] kv-shard: Pass the row's rotation base when a request releases (#55384)
  _Files: `python/sglang/srt/mem_cache/allocator/page_interleave.py`, `python/sglang/srt/mem_cache/base_prefix_cache.py`, `python/sglang/srt/mem_cache/common.py`, `python/sglang/srt/mem_cache/hybrid_cache/hybrid_cache_controller.py` _+5 more__
- **2026-12-08** [`da2ffad944`](https://github.com/sgl-project/sglang/commit/da2ffad944) [#56102](https://github.com/sgl-project/sglang/pull/56102)
  [Chore] srt: Remove unread module variables and fix test patches that reach nothing (#56102)
  _Files: `python/sglang/kernels/ops/attention/dsv4/candidate_table.py`, `python/sglang/srt/distributed/device_communicators/mooncake_transfer_engine.py`, `python/sglang/srt/distributed/device_communicators/torch_symm_mem.py`, `python/sglang/srt/hardware_backend/npu/attention/ascend_kda_backend.py` _+31 more__

## KV Cache / Memory  (45 commits)

- **2026-12-14** [`bbeaf48112`](https://github.com/sgl-project/sglang/commit/bbeaf48112) [#58084](https://github.com/sgl-project/sglang/pull/58084)
  [Test] hicache: Give the PP sync batching test's fake cache a backup queue after #40363 (#58084)
  _Files: `test/registered/unit/mem_cache/test_hicache_pp_sync_drain.py`_
- **2026-12-14** [`c160755a3c`](https://github.com/sgl-project/sglang/commit/c160755a3c) [#40363](https://github.com/sgl-project/sglang/pull/40363)
  [Perf] hicache: Queue and batch write-through backups off the request-finish path (#40363)
  _Files: `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/mem_cache/hybrid_cache/hybrid_cache_controller.py`, `python/sglang/srt/mem_cache/pool_host/page_interleave.py`, `python/sglang/srt/mem_cache/rust_tree_core/adapter.py` _+20 more__
- **2026-12-14** [`22cc4c02cb`](https://github.com/sgl-project/sglang/commit/22cc4c02cb) [#56626](https://github.com/sgl-project/sglang/pull/56626)
  [Fix] hicache: Guard stale superseded prefetch operations in hit-alloc drain (#56626)
  _Files: `python/sglang/srt/mem_cache/unified_radix_cache.py`, `test/registered/unit/mem_cache/test_hicache_stale_prefetch_hit_alloc.py`_
- **2026-12-14** [`d63f94d40f`](https://github.com/sgl-project/sglang/commit/d63f94d40f) [#56252](https://github.com/sgl-project/sglang/pull/56252)
  [Feat] hicache: Add GPU page staging for page-unified direct-linker (#56252)
  _Files: `python/sglang/kernels/jit/csrc/kvcacheio/staged_write_back.cuh`, `python/sglang/kernels/ops/kvcache/hicache.py`, `python/sglang/srt/mem_cache/hybrid_cache/linker_staging.py`, `test/registered/kernels/ops/kvcache/test_linker_page_staging.py`_
- **2026-12-14** [`86c273e292`](https://github.com/sgl-project/sglang/commit/86c273e292) [#57967](https://github.com/sgl-project/sglang/pull/57967)
  [Perf] simulator: Vectorize CPU paged alloc_extend at page level (#57967)
  _Files: `.github/workflows/_pr-test-simulator-cpu.yml`, `tools/sglang-simulator/src/sglang_simulator/simulation/sglang/mem_cache_allocator.py`, `tools/sglang-simulator/test/test_mem_cache_allocator_cpu.py`_
- **2026-12-14** [`68aa558e6e`](https://github.com/sgl-project/sglang/commit/68aa558e6e) [#57692](https://github.com/sgl-project/sglang/pull/57692)
  [Fix] mem_cache: Price the prefill window lag only where retirement applies it (#57692)
  _Files: `python/sglang/srt/managers/schedule_batch.py`, `python/sglang/srt/mem_cache/kv/alloc/demand.py`, `test/registered/unit/mem_cache/kv/test_request_demand.py`, `test/registered/unit/mem_cache/test_swa_eviction_interval.py`_
- **2026-12-14** [`7130e121bb`](https://github.com/sgl-project/sglang/commit/7130e121bb) [#57655](https://github.com/sgl-project/sglang/pull/57655)
  [Refactor] mem_cache: Give window retirement and its price one owner (#57655)
  _Files: `python/sglang/srt/managers/schedule_batch.py`, `python/sglang/srt/mem_cache/kv/advance.py`, `python/sglang/srt/mem_cache/kv/alloc/demand.py`, `python/sglang/srt/model_executor/pool_configurator.py` _+1 more__
- **2026-12-14** [`3a51898018`](https://github.com/sgl-project/sglang/commit/3a51898018) [#57687](https://github.com/sgl-project/sglang/pull/57687)
  [Fix] mem_cache: Credit a streaming turn only with its record's window rows (#57687)
  _Files: `python/sglang/srt/managers/scheduler_components/prefill_admission.py`, `python/sglang/srt/mem_cache/kv/alloc/demand.py`, `python/sglang/srt/mem_cache/prefill_budget.py`, `test/registered/unit/mem_cache/kv/test_request_demand.py` _+1 more__
- **2026-12-14** [`e7a6c7ff81`](https://github.com/sgl-project/sglang/commit/e7a6c7ff81) [#57686](https://github.com/sgl-project/sglang/pull/57686)
  [Fix] mem_cache: Count a running request's held window rows in its decode cap (#57686)
  _Files: `python/sglang/srt/mem_cache/kv/alloc/demand.py`, `test/registered/unit/mem_cache/kv/test_request_demand.py`_
- **2026-12-14** [`2313152b74`](https://github.com/sgl-project/sglang/commit/2313152b74) [#57654](https://github.com/sgl-project/sglang/pull/57654)
  [Refactor] mem_cache: Size unified concurrency as for a plan without state (#57654)
  _Files: `python/sglang/srt/mem_cache/kv/sizing.py`, `python/sglang/srt/mem_cache/kv_cache_configurator.py`, `test/registered/unit/mem_cache/kv/test_declared_parts.py`, `test/registered/unit/mem_cache/kv/test_uncached_state_share.py` _+1 more__
- **2026-12-13** [`06a69dbac1`](https://github.com/sgl-project/sglang/commit/06a69dbac1) [#51058](https://github.com/sgl-project/sglang/pull/51058)
  [Perf] hicache: fetch a host-only Mamba state beside its anchor's in-flight load (#51058)
  _Files: `python/sglang/srt/mem_cache/unified_radix_cache.py`, `test/registered/unit/mem_cache/unified_radix_cache/test_unified_radix_cache_load_back.py`_
- **2026-12-13** [`c6bc55aca9`](https://github.com/sgl-project/sglang/commit/c6bc55aca9) [#51059](https://github.com/sgl-project/sglang/pull/51059)
  [Perf] hicache: back Mamba side-state rows up with a stream-ordered copy (#51059)
  _Files: `python/sglang/srt/mem_cache/pool_host/mamba.py`, `test/registered/kernels/ops/mamba/test_transfer_mamba.py`, `test/registered/unit/mem_cache/test_hicache_mamba_slot_side_states.py`_
- **2026-12-13** [`5e96e20bba`](https://github.com/sgl-project/sglang/commit/5e96e20bba) [#52890](https://github.com/sgl-project/sglang/pull/52890)
  [Fix] hicache: Drain cache-mode PP storage queues only up to what every stage has received (#52890)
  _Files: `python/sglang/srt/mem_cache/unified_radix_cache.py`, `test/registered/unit/mem_cache/test_hicache_pp_sync_drain.py`_
- **2026-12-13** [`d306bf356f`](https://github.com/sgl-project/sglang/commit/d306bf356f) [#52197](https://github.com/sgl-project/sglang/pull/52197)
  [Fix] pp: Send async host messages with RecordFunctions off so a profiler stop has nothing to wait (AsyncPP 2/9) (#52197)
  _Files: `python/sglang/srt/distributed/parallel_state.py`, `python/sglang/srt/mem_cache/storage/flexkv/flexkv_comm.py`, `python/sglang/srt/mem_cache/unified_radix_cache.py`, `python/sglang/srt/utils/process_group.py` _+1 more__
- **2026-12-13** [`c6f81ca05f`](https://github.com/sgl-project/sglang/commit/c6f81ca05f) [#54989](https://github.com/sgl-project/sglang/pull/54989)
  [Fix] mamba: Preserve prompt-tail checkpoints after prefix forks (#54989)
  _Files: `python/sglang/srt/managers/schedule_batch.py`, `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/managers/scheduler_components/prefill_admission.py`, `test/registered/radix_cache/test_mamba_cache_kl.py` _+3 more__
- **2026-12-13** [`62220e5d28`](https://github.com/sgl-project/sglang/commit/62220e5d28) [#57490](https://github.com/sgl-project/sglang/pull/57490)
  [Feat] radix-tree: Build an rlib so other crates can link the tree core (#57490)
  _Files: `.pre-commit-config.yaml`, `rust/sglang-radix-tree/Cargo.toml`, `rust/sglang-radix-tree/src/cache_action.rs`, `rust/sglang-radix-tree/tests/linkable.rs`_
- **2026-12-12** [`9a309d1e4d`](https://github.com/sgl-project/sglang/commit/9a309d1e4d) [#57180](https://github.com/sgl-project/sglang/pull/57180)
  [Fix] kvcache: Keep page copy and zero launches under the grid-Y limit (#57180)
  _Files: `python/sglang/kernels/ops/kvcache/copy_pages.py`, `python/sglang/kernels/ops/kvcache/zero_pages.py`, `test/registered/kernels/ops/kvcache/test_large_page_kernels.py`_
- **2026-12-12** [`9e264018c5`](https://github.com/sgl-project/sglang/commit/9e264018c5) [#57245](https://github.com/sgl-project/sglang/pull/57245)
  [Feat] multimodal: copy embeddings the device LRU evicts to a pinned host ring (SGLANG_VLM_HOST_CACHE_SIZE_MB, default off) (#57245)
  _Files: `python/sglang/srt/environ.py`, `python/sglang/srt/managers/mm_schedule.py`, `python/sglang/srt/mem_cache/kv_cache_builder.py`, `python/sglang/srt/mem_cache/multimodal_cache.py` _+1 more__
- **2026-12-12** [`c06d9077de`](https://github.com/sgl-project/sglang/commit/c06d9077de) [#56851](https://github.com/sgl-project/sglang/pull/56851)
  [Perf] mm: Tokenize the Qwen-VL image prompt while the images are prepared (#56851)
  _Files: `python/sglang/srt/multimodal/processors/qwen_vl.py`, `test/registered/unit/multimodal/test_qwen_tokenized_media.py`, `test/registered/unit/multimodal/test_qwen_vl_preprocess_chunking.py`_
- **2026-12-11** [`01efe0f4da`](https://github.com/sgl-project/sglang/commit/01efe0f4da) [#57368](https://github.com/sgl-project/sglang/pull/57368)
  [Feat] load-report: Report the GPU KV eviction age in /v1/loads (#57368)
  _Files: `python/sglang/srt/managers/load_snapshot.py`, `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/managers/scheduler_components/load_inquirer.py`, `python/sglang/srt/mem_cache/base_prefix_cache.py` _+4 more__
- **2026-12-11** [`0fe350a191`](https://github.com/sgl-project/sglang/commit/0fe350a191) [#56128](https://github.com/sgl-project/sglang/pull/56128)
  [Perf] mm: Keep Qwen-VL image features on GPU for requests with many images (#56128)
  _Files: `python/sglang/srt/multimodal/processors/qwen_vl.py`, `python/sglang/srt/multimodal/transport/feature_transport.py`, `test/registered/unit/managers/test_mm_process_config.py`, `test/registered/unit/multimodal/test_qwen_vl_preprocess_chunking.py`_
- **2026-12-11** [`24615f48f2`](https://github.com/sgl-project/sglang/commit/24615f48f2) [#56079](https://github.com/sgl-project/sglang/pull/56079)
  [Fix] mm: Stop reserving the CUDA IPC feature pool twice when sizing the KV cache (#56079)
  _Files: `python/sglang/srt/managers/positional_embeds_transport.py`, `python/sglang/srt/multimodal/processors/base_processor.py`, `python/sglang/srt/multimodal/token_space_mm_process/serving_processor.py`, `python/sglang/srt/multimodal/transport/feature_transport.py` _+1 more__
- **2026-12-11** [`e6193c4076`](https://github.com/sgl-project/sglang/commit/e6193c4076) [#56046](https://github.com/sgl-project/sglang/pull/56046)
  [Fix] nemotron-decision: Allow the full 128K input budget (#56046)
  _Files: `python/sglang/srt/managers/tp_worker.py`, `python/sglang/srt/managers/utils.py`, `test/registered/unit/hardware_backend/mlx/test_mlx_runner_pool_contract.py`, `test/registered/unit/managers/test_dcp_logical_capacity.py` _+1 more__
- **2026-12-11** [`f0a5e10965`](https://github.com/sgl-project/sglang/commit/f0a5e10965) [#56194](https://github.com/sgl-project/sglang/pull/56194)
  [Refactor] mem_cache: remove defensive getattr on state-slot admission paths (#56194)
  _Files: `python/sglang/srt/mem_cache/unified_radix_cache.py`_
- **2026-12-10** [`7b45c74430`](https://github.com/sgl-project/sglang/commit/7b45c74430) [#56835](https://github.com/sgl-project/sglang/pull/56835)
  [Feat] hicache: KVCR fetch hinted SWA/Mamba state from KVCR peers (#56835)
  _Files: `python/sglang/srt/mem_cache/storage/kvcr/README.md`, `python/sglang/srt/mem_cache/storage/kvcr/kvcr_store.py`, `test/registered/unit/mem_cache/test_kvcr_storage.py`_
- **2026-12-10** [`507aad966b`](https://github.com/sgl-project/sglang/commit/507aad966b) [#54622](https://github.com/sgl-project/sglang/pull/54622)
  [Feat] super_node_sharing: add UnifiedCacheLinker peer-sharing hooks, prefetch dedup fix, and supernode metadata plumbing (2/N) (#54622)
  _Files: `python/sglang/srt/entrypoints/openai/serving_chat.py`, `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/mem_cache/unified_cache/unified_cache_linker.py`, `python/sglang/srt/mem_cache/unified_radix_cache.py` _+1 more__
- **2026-12-10** [`85044f39ab`](https://github.com/sgl-project/sglang/commit/85044f39ab) [#56937](https://github.com/sgl-project/sglang/pull/56937)
  [Fix] scheduler: Refuse a second chunked request on the `ignore_eos` admission path (#56937)
  _Files: `python/sglang/srt/managers/scheduler_components/prefill_admission.py`, `test/registered/unit/managers/test_prefill_adder.py`, `test/registered/unit/parser/test_muse_structured_output.py`_
- **2026-12-10** [`f6ee7541a6`](https://github.com/sgl-project/sglang/commit/f6ee7541a6) [#56915](https://github.com/sgl-project/sglang/pull/56915)
  [Test] scheduler: Make prefill admission contract tests fail when their rule breaks (#56915)
  _Files: `test/registered/unit/managers/test_prefill_adder.py`, `test/registered/unit/managers/test_prefill_demand_agreement.py`, `test/registered/unit/mem_cache/test_prefill_memory_budget.py`_
- **2026-12-10** [`132f604e25`](https://github.com/sgl-project/sglang/commit/132f604e25) [#56849](https://github.com/sgl-project/sglang/pull/56849)
  [Chore] scheduler: Drop dead and defensive code in prefill admission and the prefill delayer (#56849)
  _Files: `python/sglang/srt/managers/prefill_delayer.py`, `python/sglang/srt/managers/schedule_policy.py`, `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/mem_cache/prefill_budget.py` _+10 more__
- **2026-12-09** [`141f199732`](https://github.com/sgl-project/sglang/commit/141f199732) [#52940](https://github.com/sgl-project/sglang/pull/52940)
  [Fix] mem-cache: Retain SWA behind the replay-trimmed prefix frontier (#52940)
  _Files: `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/mem_cache/allocation.py`, `python/sglang/srt/mem_cache/allocator/base.py`, `python/sglang/srt/mem_cache/kv/advance.py` _+20 more__
- **2026-12-09** [`a1fa4f141b`](https://github.com/sgl-project/sglang/commit/a1fa4f141b) [#56593](https://github.com/sgl-project/sglang/pull/56593)
  [Perf] logprob: Build flat prompt top logprobs from the forward's spans without a list per row (#56593)
  _Files: `python/sglang/srt/layers/logits_processor.py`, `python/sglang/srt/layers/logprob_processor.py`, `python/sglang/srt/managers/scheduler_components/batch_result_processor.py`, `python/sglang/srt/managers/scheduler_components/logprob_result_processor.py` _+5 more__
- **2026-12-09** [`0262a7b30a`](https://github.com/sgl-project/sglang/commit/0262a7b30a) [#56466](https://github.com/sgl-project/sglang/pull/56466)
  [Feat] kv-shard: Let a storage backend set a new chain's page owners; move non-interleaved pools whole in sharded transfers (#56466)
  _Files: `python/sglang/srt/mem_cache/allocator/page_interleave.py`, `python/sglang/srt/mem_cache/buffer_mode/pipeline.py`, `python/sglang/srt/mem_cache/hybrid_cache/hybrid_cache_controller.py`, `python/sglang/srt/mem_cache/pool_host/page_interleave.py` _+1 more__
- **2026-12-09** [`88e826ec0f`](https://github.com/sgl-project/sglang/commit/88e826ec0f) [#56459](https://github.com/sgl-project/sglang/pull/56459)
  [Feat] mem_cache: Let a KVCacheConfigurator subclass supply the hybrid SWA pool class (#56459)
  _Files: `python/sglang/srt/mem_cache/kv_cache_configurator.py`, `test/registered/rl/test_fp32_lm_head.py`_
- **2026-12-09** [`b74e92a7bd`](https://github.com/sgl-project/sglang/commit/b74e92a7bd) [#55135](https://github.com/sgl-project/sglang/pull/55135)
  [Feat] session: Fork a streaming session by reference (#55135)
  _Files: `python/sglang/srt/managers/io_struct.py`, `python/sglang/srt/managers/req.py`, `python/sglang/srt/managers/req_types.py`, `python/sglang/srt/session/session_controller.py` _+4 more__
- **2026-12-09** [`dd1eb5fc92`](https://github.com/sgl-project/sglang/commit/dd1eb5fc92) [#51061](https://github.com/sgl-project/sglang/pull/51061)
  [Perf] hicache: read a running request's empty tracking slot from its host flag (#51061)
  _Files: `python/sglang/srt/mem_cache/unified_cache/components/mamba.py`, `test/registered/unit/mem_cache/test_mamba_donated_alloc_ratio.py`_
- **2026-12-09** [`789c37027b`](https://github.com/sgl-project/sglang/commit/789c37027b) [#56344](https://github.com/sgl-project/sglang/pull/56344)
  [Fix] multimodal: Derive per-token modalities from item offsets instead of storing them (#56344)
  _Files: `python/sglang/srt/managers/req_types.py`, `python/sglang/srt/model_executor/forward_batch_info.py`, `test/registered/unit/mem_cache/test_session_token_share_unit.py`_
- **2026-12-09** [`1063682d7e`](https://github.com/sgl-project/sglang/commit/1063682d7e) [#56002](https://github.com/sgl-project/sglang/pull/56002)
  [Fix] simulator: Align KV cache layout and forward timing with native serving (#56002)
  _Files: `.github/workflows/_pr-test-simulator-cpu.yml`, `benchmark/simulator/bench_runner.py`, `tools/sglang-simulator/README.md`, `tools/sglang-simulator/examples/sim_configs/aisimulate_silicon.json` _+28 more__
- **2026-12-09** [`1abdd9ddc4`](https://github.com/sgl-project/sglang/commit/1abdd9ddc4) [#55525](https://github.com/sgl-project/sglang/pull/55525)
  [Fix] multimodal: Keep saved session media intact across appends and branches (#55525)
  _Files: `python/sglang/srt/managers/mm_utils.py`, `python/sglang/srt/managers/req_types.py`, `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/session/session_controller.py` _+3 more__
- **2026-12-09** [`9eeaa9f7b7`](https://github.com/sgl-project/sglang/commit/9eeaa9f7b7) [#53350](https://github.com/sgl-project/sglang/pull/53350)
  [Fix] mamba: Size the unified state pool from lazy initial slots (#53350)
  _Files: `python/sglang/srt/mem_cache/kv/state_policy.py`, `test/registered/unit/mem_cache/kv/test_declared_parts.py`_
- **2026-12-08** [`0bb3a9f423`](https://github.com/sgl-project/sglang/commit/0bb3a9f423) [#56368](https://github.com/sgl-project/sglang/pull/56368)
  [Fix] mem_cache: Price the window bound on the raw prompt length at reservation (#56368)
  _Files: `python/sglang/srt/managers/schedule_policy.py`, `python/sglang/srt/mem_cache/prefill_budget.py`, `test/registered/unit/managers/test_prefill_adder.py`_
- **2026-12-08** [`d78464bf61`](https://github.com/sgl-project/sglang/commit/d78464bf61) [#55538](https://github.com/sgl-project/sglang/pull/55538)
  [Perf] multimodal: Cast pixel values to the model dtype before transport (#55538)
  _Files: `python/sglang/srt/managers/multimodal_processor.py`, `python/sglang/srt/multimodal/multimodal_processor_mixin.py`, `python/sglang/srt/multimodal/processors/base_processor.py`, `python/sglang/srt/multimodal/processors/glm4v.py` _+6 more__
- **2026-12-08** [`8f0bb4daee`](https://github.com/sgl-project/sglang/commit/8f0bb4daee) [#56009](https://github.com/sgl-project/sglang/pull/56009)
  [Fix] mem_cache: Bound a decode's window rows by what retirement keeps (#56009)
  _Files: `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/mem_cache/allocator/base.py`, `python/sglang/srt/mem_cache/kv/alloc/chain.py`, `python/sglang/srt/mem_cache/kv/alloc/demand.py` _+5 more__
- **2026-12-08** [`f3f8147658`](https://github.com/sgl-project/sglang/commit/f3f8147658) [#56245](https://github.com/sgl-project/sglang/pull/56245)
  [Fix] session: Resume a streaming turn from a tracked state under spec decoding (#56245)
  _Files: `python/sglang/srt/mem_cache/kv/advance.py`, `python/sglang/srt/session/streaming_session.py`, `test/registered/radix_cache/unified_radix_tree/test_unified_radix_cache_kl_hybrid_bitexact.py`, `test/registered/unit/mem_cache/test_tracking_up_to_unit.py`_
- **2026-12-08** [`1e14b05c17`](https://github.com/sgl-project/sglang/commit/1e14b05c17) [#54621](https://github.com/sgl-project/sglang/pull/54621)
  [Feat] mem_cache: support MTP draft pools in hybrid linker assembler and state-slot admission budget (#54621)
  _Files: `python/sglang/srt/managers/schedule_policy.py`, `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/mem_cache/hybrid_cache/linker_pool_assembler.py`, `python/sglang/srt/mem_cache/prefill_budget.py` _+5 more__
- **2026-12-08** [`1796c3afcc`](https://github.com/sgl-project/sglang/commit/1796c3afcc) [#45488](https://github.com/sgl-project/sglang/pull/45488)
  [Fix] [NVIDIA] kvcache: Gate fused FP8 prefix-valid commit kernel on SM89+ (#45488)
  _Files: `python/sglang/srt/mem_cache/memory_pool.py`, `test/registered/unit/mem_cache/test_fp8_prefix_valid_gate.py`_

## Other  (43 commits)

- **2026-12-15** [`b5f5672260`](https://github.com/sgl-project/sglang/commit/b5f5672260) [#57352](https://github.com/sgl-project/sglang/pull/57352)
  [Fix] model-loader: Exclude SID trie metadata from model weights (#57352)
  _Files: `python/sglang/srt/model_loader/loader.py`, `python/sglang/srt/model_loader/weight_utils.py`, `test/registered/unit/model_loader/test_default_model_loader.py`_
- **2026-12-15** [`ec002fe8ef`](https://github.com/sgl-project/sglang/commit/ec002fe8ef) [#58228](https://github.com/sgl-project/sglang/pull/58228)
  [Test] server_args: Match the per-dtype FP4 prefill-only rejection after #55684 (#58228)
  _Files: `test/registered/unit/server_args/test_server_args.py`_
- **2026-12-15** [`654c320071`](https://github.com/sgl-project/sglang/commit/654c320071) [#57849](https://github.com/sgl-project/sglang/pull/57849)
  [Fix] debug_utils: Keep the grafter group from splitting off the default group under Torch 2.15 (#57849)
  _Files: `python/sglang/srt/debug_utils/dumper.py`_
- **2026-12-14** [`b7f7e98cfd`](https://github.com/sgl-project/sglang/commit/b7f7e98cfd) [#54805](https://github.com/sgl-project/sglang/pull/54805)
  [Fix] weight_checker: Skip MRotaryEmbedding's axis_map buffer (#54805)
  _Files: `python/sglang/srt/model_executor/weight_checker.py`, `test/registered/unit/model_executor/test_weight_checker.py`_
- **2026-12-14** [`bd72dcf7ea`](https://github.com/sgl-project/sglang/commit/bd72dcf7ea) [#56540](https://github.com/sgl-project/sglang/pull/56540)
  [Fix] weight_cache: Keep IPC mappings once imported and check the served spec (#56540)
  _Files: `python/sglang/srt/weight_cache/ipc_loader.py`, `python/sglang/srt/weight_cache/transport.py`, `test/registered/unit/model_loader/test_weight_cache_protocol.py`, `test/registered/unit/model_loader/test_weight_cache_vmm_fd.py`_
- **2026-12-14** [`3babbdb3af`](https://github.com/sgl-project/sglang/commit/3babbdb3af) [#57938](https://github.com/sgl-project/sglang/pull/57938)
  [Doc] cookbook: Link recipe and directory tags to matching models (#57938)
- **2026-12-14** [`935e115ea1`](https://github.com/sgl-project/sglang/commit/935e115ea1) [#56910](https://github.com/sgl-project/sglang/pull/56910)
  [Fix] [Intel] deps: Pin compressed-tensors to 0.18.0 for XPU (#56910)
  _Files: `python/pyproject_xpu.toml`_
- **2026-12-14** [`f268bb8803`](https://github.com/sgl-project/sglang/commit/f268bb8803) [#57907](https://github.com/sgl-project/sglang/pull/57907)
  [Test] [NPU] kimi_k3: remove deprecated SGLANG_DSPARK_FOLDED_SAMPLING env from decode prefix case (#57907)
  _Files: `test/registered/npu/performance/kimi_k3/test_npu_kimi_k3_w4a8_32p_mix_in128k_out1k_decode_prefix.py`_
- **2026-12-14** [`00233218d0`](https://github.com/sgl-project/sglang/commit/00233218d0) [#57701](https://github.com/sgl-project/sglang/pull/57701)
  [Perf] [Ascend] dsv4: Reduce memory use when building RoPE tables (#57701)
  _Files: `python/sglang/srt/hardware_backend/npu/dsv4/dsv4_rope.py`, `test/registered/unit/npu/dsv4/test_npu_dsv4_rope.py`_
- **2026-12-14** [`366a593e08`](https://github.com/sgl-project/sglang/commit/366a593e08) [#51486](https://github.com/sgl-project/sglang/pull/51486)
  [Feat] WeightCache: snapshot/loader interface (#51486)
  _Files: `python/sglang/srt/arg_groups/model_path_hook.py`, `python/sglang/srt/model_loader/loader.py`, `python/sglang/srt/weight_cache/config.py`, `python/sglang/srt/weight_cache/coordinator.py` _+11 more__
- **2026-12-14** [`59fb092ce8`](https://github.com/sgl-project/sglang/commit/59fb092ce8) [#57925](https://github.com/sgl-project/sglang/pull/57925)
  [Fix] [Intel] xeon: Run PR CI containers with HF_HUB_OFFLINE=1 (#57925)
  _Files: `scripts/ci/xeon/test_xeon_ci_container_scripts.py`, `scripts/ci/xeon/xeon_ci_start_container.sh`_
- **2026-12-14** [`fa915bb12a`](https://github.com/sgl-project/sglang/commit/fa915bb12a) [#43794](https://github.com/sgl-project/sglang/pull/43794)
  [Test] [NPU] dsv4.1: Cover SWA prefix tails (#43794)
  _Files: `test/registered/npu/basic_function/memory_and_scheduling/test_npu_swa_prefix_tails.py`_
- **2026-12-13** [`9c3ce47fae`](https://github.com/sgl-project/sglang/commit/9c3ce47fae) [#51056](https://github.com/sgl-project/sglang/pull/51056)
  [Perf] forward: build a text-only extend batch's mrope rows on the device (#51056)
  _Files: `python/sglang/srt/model_executor/forward_batch_info.py`, `test/registered/unit/model_executor/test_mrope_extend_positions.py`_
- **2026-12-13** [`4629df2992`](https://github.com/sgl-project/sglang/commit/4629df2992) [#54831](https://github.com/sgl-project/sglang/pull/54831)
  [Doc] cookbook: Reorganize sidebar and add interactive model directory (#54831)
- **2026-12-13** [`5fea9905da`](https://github.com/sgl-project/sglang/commit/5fea9905da) [#57685](https://github.com/sgl-project/sglang/pull/57685)
  [Chore] codeowners: Add Jiminator for parsing, function calls, and the Anthropic API (#57685)
  _Files: `.github/CODEOWNERS`_
- **2026-12-13** [`5f3577bc47`](https://github.com/sgl-project/sglang/commit/5f3577bc47) [#57600](https://github.com/sgl-project/sglang/pull/57600)
  [Fix] profiler: Update the ROCTx test to the `latency_test_run_once` options API (#57600)
  _Files: `test/registered/unit/observability/test_roctx_profiler.py`_
- **2026-12-12** [`346966c4b4`](https://github.com/sgl-project/sglang/commit/346966c4b4) [#51572](https://github.com/sgl-project/sglang/pull/51572)
  [Fix] playground: Honor request count and index zero during dump replay (#51572)
  _Files: `scripts/playground/replay_request_dump.py`, `test/registered/unit/observability/test_replay_request_dump.py`_
- **2026-12-12** [`a5bff8c203`](https://github.com/sgl-project/sglang/commit/a5bff8c203) [#51561](https://github.com/sgl-project/sglang/pull/51561)
  [Fix] debug_utils: Parse decode logs that end with the queue count (#51561)
  _Files: `python/sglang/srt/debug_utils/log_parser.py`, `test/registered/unit/debug_utils/test_decode_log_parser.py`_
- **2026-12-12** [`4472e27a4b`](https://github.com/sgl-project/sglang/commit/4472e27a4b) [#57234](https://github.com/sgl-project/sglang/pull/57234)
  [Test] [NPU] kimi_k3: retune 128k decode prefix case to C4 (#57234)
  _Files: `test/registered/npu/performance/kimi_k3/test_npu_kimi_k3_w4a8_32p_mix_in128k_out1k_decode_prefix.py`_
- **2026-12-12** [`ef615896cb`](https://github.com/sgl-project/sglang/commit/ef615896cb) [#51906](https://github.com/sgl-project/sglang/pull/51906)
  [Fix] sgl-router: Learn the KV block-hash mode from published events (#51906)
  _Files: `sgl-router/src/state/kv_events/block_size_oracle.rs`, `sgl-router/src/state/kv_events/discovery.rs`, `sgl-router/src/state/kv_events/index.rs`, `sgl-router/src/state/kv_events/index/test_support.rs` _+2 more__
- **2026-12-12** [`c1e8dcc57a`](https://github.com/sgl-project/sglang/commit/c1e8dcc57a) [#57391](https://github.com/sgl-project/sglang/pull/57391)
  [Refactor] benchmark: Rename the three entries and remove `offline_throughput` (#57391)
- **2026-12-11** [`9198834eed`](https://github.com/sgl-project/sglang/commit/9198834eed) [#57403](https://github.com/sgl-project/sglang/pull/57403)
  [Perf] environ: Disable THP at import so every process inherits SGLANG_DISABLE_THP (#57403)
  _Files: `python/sglang/srt/environ.py`_
- **2026-12-11** [`f8cc23f2a6`](https://github.com/sgl-project/sglang/commit/f8cc23f2a6) [#57172](https://github.com/sgl-project/sglang/pull/57172)
  [Fix] one_batch_server: Serialize the /generate payload before the timer starts (#57172)
  _Files: `python/sglang/benchmark/one_batch_server.py`_
- **2026-12-11** [`fa54dfbb66`](https://github.com/sgl-project/sglang/commit/fa54dfbb66) [#57191](https://github.com/sgl-project/sglang/pull/57191)
  [Feat] rust-server: Let a package read the listener's intake counters and its accepted-but-unpushed request count (#57191)
  _Files: `rust/sglang-server/src/lib.rs`, `rust/sglang-server/src/tokenizer_manager/channel.rs`, `rust/sglang-server/src/utils/runtime.rs`_
- **2026-12-11** [`877d06316e`](https://github.com/sgl-project/sglang/commit/877d06316e) [#56041](https://github.com/sgl-project/sglang/pull/56041)
  [Fix] model-loader: Load inline-only ModelOpt mixed-precision configs (#56041)
  _Files: `python/sglang/srt/model_loader/weight_utils.py`, `test/registered/unit/model_loader/test_modelopt_loader.py`_
- **2026-12-11** [`bb4fa76426`](https://github.com/sgl-project/sglang/commit/bb4fa76426) [#56190](https://github.com/sgl-project/sglang/pull/56190)
  [Fix] bench: Sample setwise score inputs from the tokenizer vocabulary (#56190)
  _Files: `benchmark/prefill_only/bench_setwise_score.py`, `test/registered/unit/bench/test_setwise_score_inputs.py`_
- **2026-12-11** [`0eb2d0ec79`](https://github.com/sgl-project/sglang/commit/0eb2d0ec79) [#57188](https://github.com/sgl-project/sglang/pull/57188)
  [Fix] simulator: Sync policy binding lockfile with router dependencies (#57188)
  _Files: `tools/sglang-simulator/bindings/python/Cargo.lock`_
- **2026-12-11** [`1b7f2e250e`](https://github.com/sgl-project/sglang/commit/1b7f2e250e) [#55534](https://github.com/sgl-project/sglang/pull/55534)
  [Perf] kimi-k3: Enable fused all-reduce by default on SM107 (#55534)
  _Files: `python/sglang/srt/environ.py`, `python/sglang/srt/layers/communication/k3_ar_fusion.py`_
- **2026-12-11** [`9fa8c2b64d`](https://github.com/sgl-project/sglang/commit/9fa8c2b64d) [#57151](https://github.com/sgl-project/sglang/pull/57151)
  [Fix] test: import SimpleNamespace in test_embed_overrides.py (#57151)
  _Files: `test/registered/unit/managers/test_embed_overrides.py`_
- **2026-12-10** [`a708d23964`](https://github.com/sgl-project/sglang/commit/a708d23964) [#55616](https://github.com/sgl-project/sglang/pull/55616)
  [Fix] sampling: Import Self from typing_extensions for Python 3.10 (#55616)
  _Files: `python/sglang/srt/sampling/verify_accept.py`_
- **2026-12-10** [`eea6bea826`](https://github.com/sgl-project/sglang/commit/eea6bea826) [#57069](https://github.com/sgl-project/sglang/pull/57069)
  [Fix] test: Set layer_group_size for BailingHybridConfig in KDA admission test (#57069)
  _Files: `test/registered/unit/server_args/test_linear_attn_state_dtype_admission.py`_
- **2026-12-10** [`3afacedfd3`](https://github.com/sgl-project/sglang/commit/3afacedfd3) [#56918](https://github.com/sgl-project/sglang/pull/56918)
  [Chore] codeowners: Update CODEOWNERS (#56918)
  _Files: `.github/CODEOWNERS`, `.github/MAINTAINER.md`_
- **2026-12-10** [`7124aecc88`](https://github.com/sgl-project/sglang/commit/7124aecc88) [#56853](https://github.com/sgl-project/sglang/pull/56853)
  [Fix] weight_cache: Match loads that read the same files whatever their format (#56853)
  _Files: `python/sglang/srt/weight_cache/config.py`, `test/registered/unit/model_loader/test_weight_cache_protocol.py`_
- **2026-12-09** [`8a8163001b`](https://github.com/sgl-project/sglang/commit/8a8163001b) [#56465](https://github.com/sgl-project/sglang/pull/56465)
  [Fix] logprob: Reserve the LM-head weight copy when logits borrow graph-pool memory (#56465)
  _Files: `python/sglang/srt/layers/logits_processor.py`, `python/sglang/srt/layers/logprob_processor.py`, `test/registered/unit/layers/test_input_candidate_selector.py`, `test/registered/unit/model_executor/runner_utils/test_graph_pool_borrow.py`_
- **2026-12-09** [`8d654739c3`](https://github.com/sgl-project/sglang/commit/8d654739c3) [#56824](https://github.com/sgl-project/sglang/pull/56824)
  [Fix] lint: Apply ruff format to `sampler.py` (#56824)
  _Files: `python/sglang/srt/layers/sampler.py`_
- **2026-12-09** [`aa2e08fa87`](https://github.com/sgl-project/sglang/commit/aa2e08fa87) [#55990](https://github.com/sgl-project/sglang/pull/55990)
  [Perf] sampling: skip identity top_p/top_k renorm in min_p and filter sorted probs in-place (#55990)
  _Files: `python/sglang/srt/layers/sampler.py`, `test/registered/unit/sampling/test_torch_sampling_top_k_bound.py`_
- **2026-12-09** [`aed0ccfdd4`](https://github.com/sgl-project/sglang/commit/aed0ccfdd4) [#50295](https://github.com/sgl-project/sglang/pull/50295)
  [Test] [NPU] rl: Add phase 2 routed expert and deterministic inference coverage (#50295)
  _Files: `test/manual/ascend/test_npu_deterministic_inference.py`, `test/registered/npu/rl/routing/test_npu_return_routed_experts.py`_
- **2026-12-09** [`03f956eadd`](https://github.com/sgl-project/sglang/commit/03f956eadd) [#56276](https://github.com/sgl-project/sglang/pull/56276)
  [Feat] cli: Launch the Cookbook default mode without asking (#56276)
  _Files: `python/sglang/cli/interactive.py`, `test/registered/unit/cli/test_serve_backends.py`_
- **2026-12-09** [`d1d867169c`](https://github.com/sgl-project/sglang/commit/d1d867169c) [#56434](https://github.com/sgl-project/sglang/pull/56434)
  [Fix] sgl-router: Do not resend a PD leg as is on a closed connection (#56434)
  _Files: `sgl-router/REFERENCE.md`, `sgl-router/src/proxy/mod.rs`, `sgl-router/src/server/app_context.rs`, `sgl-router/src/server/error.rs` _+5 more__
- **2026-12-09** [`d3cb6269fe`](https://github.com/sgl-project/sglang/commit/d3cb6269fe) [#53041](https://github.com/sgl-project/sglang/pull/53041)
  [Fix] connector: Validate KV download paths (#53041)
  _Files: `python/sglang/srt/connector/utils.py`, `test/registered/unit/connector/test_connector_utils.py`_
- **2026-12-08** [`ced8def028`](https://github.com/sgl-project/sglang/commit/ced8def028) [#51065](https://github.com/sgl-project/sglang/pull/51065)
  [Perf] ple: back the pinned PLE host table with transparent huge pages (#51065)
  _Files: `python/sglang/srt/layers/ple_host_table.py`_
- **2026-12-08** [`5b62916d07`](https://github.com/sgl-project/sglang/commit/5b62916d07) [#56221](https://github.com/sgl-project/sglang/pull/56221)
  [Chore] sgl-router: Bump serde_json to 1.0.157 for RUSTSEC-2026-0649/0650 (#56221)
  _Files: `sgl-router/Cargo.lock`_
- **2026-12-08** [`1f02e92a47`](https://github.com/sgl-project/sglang/commit/1f02e92a47) [#56036](https://github.com/sgl-project/sglang/pull/56036)
  [Fix] simulator: Repair simulator-test-cpu on main (bindings lock, PD e2e host memory) (#56036)
  _Files: `tools/sglang-simulator/bindings/python/Cargo.lock`, `tools/sglang-simulator/test/test_simulation_pd_e2e.py`_

## Scheduler / Batching  (22 commits)

- **2026-12-14** [`cc20197854`](https://github.com/sgl-project/sglang/commit/cc20197854) [#57867](https://github.com/sgl-project/sglang/pull/57867)
  [Fix] simulator: Fix HiCache L2 load-back overhead, layer-wise pipelining, and physical hooks (#57867)
  _Files: `.github/workflows/_pr-test-simulator-cpu.yml`, `tools/sglang-simulator/src/sglang_simulator/simulation/manager/state.py`, `tools/sglang-simulator/src/sglang_simulator/simulation/sglang/cache_controller.py`, `tools/sglang-simulator/src/sglang_simulator/simulation/sglang/forward_timing.py` _+6 more__
- **2026-12-14** [`9d4fa7f06c`](https://github.com/sgl-project/sglang/commit/9d4fa7f06c) [#57920](https://github.com/sgl-project/sglang/pull/57920)
  [Fix] sampling: Reject bad top_k / reserved custom_params per request instead of crashing the scheduler (#57920)
  _Files: `python/sglang/srt/sampling/custom_logit_processor.py`, `python/sglang/srt/sampling/sampling_params.py`, `python/sglang/srt/sampling/sampling_params_pool.py`, `test/registered/unit/sampling/test_custom_logit_processor.py` _+2 more__
- **2026-12-14** [`25753c48f4`](https://github.com/sgl-project/sglang/commit/25753c48f4) [#54313](https://github.com/sgl-project/sglang/pull/54313)
  [Feat] scheduler: Support priority scheduling with the shortest-prefill-first policy (#54313)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `python/sglang/srt/arg_groups/fields/schedule.py`, `python/sglang/srt/arg_groups/validation_hook.py`, `python/sglang/srt/managers/schedule_policies/planner.py` _+3 more__
- **2026-12-13** [`91375a40ba`](https://github.com/sgl-project/sglang/commit/91375a40ba) [#57549](https://github.com/sgl-project/sglang/pull/57549)
  [Fix] simulator: Install transport hooks before init-pipe schedulers import Scheduler (#57549)
  _Files: `tools/sglang-simulator/src/sglang_simulator/simulation/sglang/hook_bootstrap.py`_
- **2026-12-13** [`87d1dfe052`](https://github.com/sgl-project/sglang/commit/87d1dfe052) [#57502](https://github.com/sgl-project/sglang/pull/57502)
  [Fix] tokenizer: Ensure handle loop starts before routed pause/continue control requests (#57502)
  _Files: `python/sglang/srt/managers/io_struct.py`, `python/sglang/srt/managers/multi_tokenizer_mixin.py`, `python/sglang/srt/managers/tokenizer_manager.py`, `test/registered/unit/managers/test_tokenizer_pause_generation.py`_
- **2026-12-13** [`937059aa24`](https://github.com/sgl-project/sglang/commit/937059aa24) [#57451](https://github.com/sgl-project/sglang/pull/57451)
  [Feat] [AMD] profiler: Support rocprofv3 --selected-regions via roctxProfilerResume/Pause (#57451)
  _Files: `docs/docs/developer_guide/benchmark_and_profiling.mdx`, `python/sglang/benchmark/model_batch.py`, `python/sglang/benchmark/options.py`, `python/sglang/profiler.py` _+6 more__
- **2026-12-12** [`f39b322928`](https://github.com/sgl-project/sglang/commit/f39b322928) [#55472](https://github.com/sgl-project/sglang/pull/55472)
  [Perf] engine: Start scheduler processes in parallel (#55472)
  _Files: `python/sglang/srt/entrypoints/engine.py`_
- **2026-12-11** [`2903e3a1f9`](https://github.com/sgl-project/sglang/commit/2903e3a1f9) [#56608](https://github.com/sgl-project/sglang/pull/56608)
  [Fix] pd: Count a decode server's time to first token from the prefill's receipt (#56608)
  _Files: `docs/docs/references/production_metrics.mdx`, `python/sglang/srt/entrypoints/request_headers.py`, `python/sglang/srt/managers/tokenizer_manager.py`, `python/sglang/srt/observability/req_time_stats.py` _+6 more__
- **2026-12-11** [`bac0acfceb`](https://github.com/sgl-project/sglang/commit/bac0acfceb) [#56461](https://github.com/sgl-project/sglang/pull/56461)
  [Fix] observability: Time a PD decode server's non-streaming requests from the first prebuilt stamp (#56461)
  _Files: `python/sglang/srt/managers/scheduler_components/output_streamer.py`, `python/sglang/srt/managers/tokenizer_manager.py`, `python/sglang/srt/observability/req_time_stats.py`, `test/registered/unit/managers/test_output_streamer_customized_info.py` _+3 more__
- **2026-12-11** [`cc2d8559db`](https://github.com/sgl-project/sglang/commit/cc2d8559db) [#56740](https://github.com/sgl-project/sglang/pull/56740)
  [Feat] simulator: Support pipeline parallelism (#56740)
  _Files: `tools/sglang-simulator/README.md`, `tools/sglang-simulator/src/sglang_simulator/simulation/manager/config.py`, `tools/sglang-simulator/src/sglang_simulator/simulation/sglang/forward_timing.py`, `tools/sglang-simulator/src/sglang_simulator/simulation/sglang/hook_bootstrap.py` _+15 more__
- **2026-12-11** [`5248fedea1`](https://github.com/sgl-project/sglang/commit/5248fedea1) [#54026](https://github.com/sgl-project/sglang/pull/54026)
  [Fix] tokenizer: Truncate token_type_ids with input_ids on auto-truncation (#54026)
  _Files: `python/sglang/srt/managers/tokenizer_manager.py`, `test/registered/unit/managers/test_tokenizer_manager_rid_cleanup.py`_
- **2026-12-11** [`d4fd86de41`](https://github.com/sgl-project/sglang/commit/d4fd86de41) [#53118](https://github.com/sgl-project/sglang/pull/53118)
  [Fix] score: Validate label_token_ids against model token_id_vocab_size (#53118)
  _Files: `python/sglang/srt/managers/tokenizer_manager_score_mixin.py`, `test/registered/unit/entrypoints/openai/test_serving_decisions.py`, `test/registered/unit/managers/test_embed_overrides.py`, `test/registered/unit/test_token_scoring.py`_
- **2026-12-10** [`249df173ea`](https://github.com/sgl-project/sglang/commit/249df173ea) [#44123](https://github.com/sgl-project/sglang/pull/44123)
  [Fix] api.v1: Add option to use remaining context (#44123)
  _Files: `proto/sglang/api/v1/sampling.proto`, `python/sglang/api/v1/api_types.py`, `python/sglang/srt/managers/tokenizer_manager.py`, `rust/sglang-api-types/src/generated/sglang.api.v1.rs` _+5 more__
- **2026-12-10** [`25576bea98`](https://github.com/sgl-project/sglang/commit/25576bea98) [#56901](https://github.com/sgl-project/sglang/pull/56901)
  [Feat] load-report: Count a request as unreceived in /v1/loads from its /generate acceptance (#56901)
  _Files: `python/sglang/srt/managers/load_snapshot.py`, `python/sglang/srt/managers/multi_tokenizer_mixin.py`, `python/sglang/srt/managers/tokenizer_control_mixin.py`, `python/sglang/srt/managers/tokenizer_manager.py` _+11 more__
- **2026-12-10** [`b0ae620624`](https://github.com/sgl-project/sglang/commit/b0ae620624) [#56603](https://github.com/sgl-project/sglang/pull/56603)
  [Fix] distributed: Preserve the type of an empty object in the pyobj transports (#56603)
  _Files: `python/sglang/srt/distributed/communication_op.py`, `python/sglang/srt/managers/scheduler_components/request_receiver.py`, `python/sglang/srt/utils/process_group.py`, `test/registered/unit/managers/test_pp_decode_transfer_outcome.py` _+1 more__
- **2026-12-09** [`23ba53c0ed`](https://github.com/sgl-project/sglang/commit/23ba53c0ed) [#56460](https://github.com/sgl-project/sglang/pull/56460)
  [Feat] scheduler: Add a hook for when a prefill step ends in the busy counter (#56460)
  _Files: `python/sglang/srt/managers/scheduler.py`_
- **2026-12-09** [`1b038d9e62`](https://github.com/sgl-project/sglang/commit/1b038d9e62) [#56826](https://github.com/sgl-project/sglang/pull/56826)
  [Fix] prefill_delayer: Stop the coalesce mode raising TypeError once a request waits (#56826)
  _Files: `python/sglang/srt/managers/scheduler.py`, `test/registered/unit/managers/test_prefill_delayer_coalesce.py`_
- **2026-12-09** [`8ee29d201c`](https://github.com/sgl-project/sglang/commit/8ee29d201c) [#54327](https://github.com/sgl-project/sglang/pull/54327)
  [Fix] tokenizer_manager: Skip CUDA coredumps on non-CUDA platforms (#54327)
  _Files: `python/sglang/srt/managers/tokenizer_manager.py`, `test/registered/unit/observability/test_crash_dump.py`_
- **2026-12-09** [`0e06efd6fb`](https://github.com/sgl-project/sglang/commit/0e06efd6fb) [#50758](https://github.com/sgl-project/sglang/pull/50758)
  [Fix] rust-server: Port #44047's bounds on n, output limits, logit_bias and top_logprobs (#50758)
  _Files: `rust/sglang-processor/src/openai/chat.rs`, `rust/sglang-processor/src/openai/completions.rs`, `rust/sglang-processor/src/openai/mod.rs`, `rust/sglang-server/Cargo.toml` _+11 more__
- **2026-12-08** [`97bd78a77e`](https://github.com/sgl-project/sglang/commit/97bd78a77e) [#53218](https://github.com/sgl-project/sglang/pull/53218)
  [Fix] scheduler: Size the min-free-slots threshold to the admission cap (#53218)
  _Files: `python/sglang/srt/managers/min_free_slots_delayer.py`, `python/sglang/srt/managers/scheduler.py`, `python/sglang/srt/managers/scheduler_components/internal_state.py`, `test/registered/unit/managers/test_min_free_slots_delayer.py`_
- **2026-12-08** [`17cd3ac37d`](https://github.com/sgl-project/sglang/commit/17cd3ac37d) [#52770](https://github.com/sgl-project/sglang/pull/52770)
  [Perf] [AMD] dsv41: Scheduler-side engram row staging on HIP (#52770)
  _Files: `python/sglang/srt/environ.py`, `python/sglang/srt/layers/engram.py`, `python/sglang/srt/layers/engram_staging.py`_
- **2026-12-08** [`9f00f13718`](https://github.com/sgl-project/sglang/commit/9f00f13718) [#51644](https://github.com/sgl-project/sglang/pull/51644)
  [Perf] scheduler: Vectorize the bounded-LPM gate prefix comparison (#51644)
  _Files: `python/sglang/srt/managers/lpm_opportunity.py`, `test/registered/unit/managers/test_lpm_opportunity_equivalence.py`_

## Tensor / Data Parallel  (21 commits)

- **2026-12-13** [`8c1079ddd3`](https://github.com/sgl-project/sglang/commit/8c1079ddd3) [#56148](https://github.com/sgl-project/sglang/pull/56148)
  [Perf] torch_symm_mem: Per-device all-reduce cutoff and size-based kernel choice (#56148)
  _Files: `python/sglang/kernels/ops/communication/inkling2_comm.py`, `python/sglang/srt/distributed/device_communicators/all_reduce_utils.py`, `python/sglang/srt/distributed/device_communicators/torch_symm_mem.py`, `python/sglang/srt/models/inkling_common/kernels/comm.py` _+1 more__
- **2026-12-13** [`42735b8442`](https://github.com/sgl-project/sglang/commit/42735b8442) [#57598](https://github.com/sgl-project/sglang/pull/57598)
  [Refactor] benchmark: Print results from row tables, read /server_info through one helper, and share the stream parsing (#57598)
  _Files: `python/sglang/benchmark/cache_report.py`, `python/sglang/benchmark/dspark_sps_profiler.py`, `python/sglang/benchmark/goodput.py`, `python/sglang/benchmark/result_table.py` _+5 more__
- **2026-12-13** [`3b2d8574ec`](https://github.com/sgl-project/sglang/commit/3b2d8574ec) [#57408](https://github.com/sgl-project/sglang/pull/57408)
  [Fix] cuda_graph: Keep each breakable-graph output leaf on its own rows (#57408)
  _Files: `python/sglang/srt/model_executor/runner_backend/breakable_cuda_graph_backend.py`, `test/registered/unit/model_executor/runner_backend/test_breakable_output_rows.py`_
- **2026-12-12** [`d1598dfe24`](https://github.com/sgl-project/sglang/commit/d1598dfe24) [#56973](https://github.com/sgl-project/sglang/pull/56973)
  [Fix] sgl-router: honor Mistral thinking on /v1/messages (#56973)
  _Files: `python/sglang/srt/entrypoints/http_server.py`, `python/sglang/srt/entrypoints/openai/serving_chat.py`, `python/sglang/srt/hf_transformers/mistral_utils.py`, `rust/sglang-processor/src/openai/mod.rs` _+12 more__
- **2026-12-12** [`b9736a9efc`](https://github.com/sgl-project/sglang/commit/b9736a9efc) [#48691](https://github.com/sgl-project/sglang/pull/48691)
  [Fix] routed-experts: Read DP-local rows for every A2A backend (#48691)
  _Files: `python/sglang/srt/state_capturer/routed_experts.py`, `test/registered/ep/test_routed_experts_dp_readback.py`_
- **2026-12-12** [`948588f773`](https://github.com/sgl-project/sglang/commit/948588f773) [#57461](https://github.com/sgl-project/sglang/pull/57461)
  [Doc] [TPU] cookbook: Match the Inkling-2-Small TPU7x recipe to sglang-torchtpu main (#57461)
  _Files: `docs/cookbook/autoregressive/ThinkingMachines/Inkling-2-Small.mdx`, `docs/src/snippets/configs/thinkingmachines/inkling-2-small.jsx`_
- **2026-12-11** [`d8fff3be2b`](https://github.com/sgl-project/sglang/commit/d8fff3be2b) [#49506](https://github.com/sgl-project/sglang/pull/49506)
  [Perf] [AMD] carv2: Fused all-reduce + add + RMSNorm for custom all-reduce v2 (#49506)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `docs/docs/references/environment_variables.mdx`, `python/sglang/kernels/jit/csrc/distributed/custom_all_reduce_rmsnorm.cuh`, `python/sglang/kernels/jit/include/sgl_kernel/distributed/communicator.cuh` _+8 more__
- **2026-12-11** [`f707b83d49`](https://github.com/sgl-project/sglang/commit/f707b83d49) [#56203](https://github.com/sgl-project/sglang/pull/56203)
  [Test] deepseek-v4.1: Cover per-request SWA replay in the DP graph vote (#56203)
  _Files: `test/registered/unit/layers/test_dsv41_late_layer_tail_readers.py`_
- **2026-12-11** [`30296ac308`](https://github.com/sgl-project/sglang/commit/30296ac308) [#56844](https://github.com/sgl-project/sglang/pull/56844)
  [Feat] rust-server: Let an embedding package declare a route's auth level (#56844)
  _Files: `rust/sglang-server/src/api_server/http/auth.rs`, `rust/sglang-server/src/api_server/http/info.rs`, `rust/sglang-server/src/lib.rs`, `rust/sglang-server/src/message/config.rs` _+1 more__
- **2026-12-11** [`c671b87e82`](https://github.com/sgl-project/sglang/commit/c671b87e82) [#56493](https://github.com/sgl-project/sglang/pull/56493)
  [Feat] rust-server: Refuse or classify every /generate request field outside the schema (#56493)
  _Files: `python/sglang/srt/arg_groups/validation_hook.py`, `python/sglang/srt/rust_server/parity.py`, `rust/sglang-server/src/api_server/http/native_api.rs`, `rust/sglang-server/src/message/request.rs` _+2 more__
- **2026-12-11** [`bb91c852ca`](https://github.com/sgl-project/sglang/commit/bb91c852ca) [#56463](https://github.com/sgl-project/sglang/pull/56463)
  [Perf] entrypoints: Serve /metrics from a helper process so scrapes do not stall token streams (#56463)
  _Files: `python/sglang/srt/entrypoints/http_server.py`, `python/sglang/srt/entrypoints/server_utils.py`, `python/sglang/srt/observability/prometheus_exposition.py`, `test/registered/unit/observability/test_prometheus_exposition.py`_
- **2026-12-11** [`250bdd0fd1`](https://github.com/sgl-project/sglang/commit/250bdd0fd1) [#54981](https://github.com/sgl-project/sglang/pull/54981)
  [Fix] parser: Keep DeepSeek output when a length finish splits UTF-8 (#54981)
  _Files: `python/sglang/srt/parser/deepseek_recipe_output.py`, `rust/sglang-processor/src/deepseek_output.rs`, `test/registered/unit/parser/test_deepseek_recipe_renderer.py`_
- **2026-12-11** [`cf9ca4a8ac`](https://github.com/sgl-project/sglang/commit/cf9ca4a8ac) [#57134](https://github.com/sgl-project/sglang/pull/57134)
  [Refactor] DWDP: Rename KDA DWDP to dense DWDP (rename only, no behavior change) (#57134)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `docs/docs/advanced_features/server_arguments_undocumented.txt`, `python/sglang/srt/arg_groups/field_order.py`, `python/sglang/srt/arg_groups/fields/parallel.py` _+13 more__
- **2026-12-10** [`6d64b2ca25`](https://github.com/sgl-project/sglang/commit/6d64b2ca25) [#54222](https://github.com/sgl-project/sglang/pull/54222)
  [Feat] layers: training-free looped transformer (#54222)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `python/sglang/srt/arg_groups/field_order.py`, `python/sglang/srt/arg_groups/fields/model.py`, `python/sglang/srt/arg_groups/pipeline.py` _+6 more__
- **2026-12-10** [`5bdeb3e512`](https://github.com/sgl-project/sglang/commit/5bdeb3e512) [#55931](https://github.com/sgl-project/sglang/pull/55931)
  [Fix] sgl-router: Map render fingerprint mismatches to HTTP 409 (#55931)
  _Files: `sgl-router/Cargo.lock`, `sgl-router/Cargo.toml`, `sgl-router/src/server/error.rs`, `sgl-router/tests/proxy/grpc_routing.rs`_
- **2026-12-10** [`7a7c0c7140`](https://github.com/sgl-project/sglang/commit/7a7c0c7140) [#56964](https://github.com/sgl-project/sglang/pull/56964)
  [Fix] [MLX] tests: Set vocab size in runner fixtures (#56964)
  _Files: `test/registered/unit/hardware_backend/mlx/test_attn_dp_request_capacity.py`, `test/registered/unit/hardware_backend/mlx/test_max_running_requests.py`_
- **2026-12-09** [`ac18712fde`](https://github.com/sgl-project/sglang/commit/ac18712fde) [#56694](https://github.com/sgl-project/sglang/pull/56694)
  [Test] [NPU] dsv4: Align c128 sidecar unit tests with block-endpoint publishing (#56694)
  _Files: `test/registered/unit/npu/dsv4/test_npu_c128_sidecar_component.py`_
- **2026-12-09** [`aa754655a9`](https://github.com/sgl-project/sglang/commit/aa754655a9) [#55774](https://github.com/sgl-project/sglang/pull/55774)
  [Perf] http_server: Cap torch intra-op threads in the tokenizer process (#55774)
  _Files: `python/sglang/srt/entrypoints/http_server.py`, `python/sglang/srt/ray/http_server.py`, `python/sglang/srt/utils/process.py`, `test/registered/unit/entrypoints/test_tokenizer_intra_op_threads.py` _+1 more__
- **2026-12-09** [`dd59f14684`](https://github.com/sgl-project/sglang/commit/dd59f14684) [#52198](https://github.com/sgl-project/sglang/pull/52198)
  [Feat] pp: Receive PP host messages ahead on a thread; split recv_tensor_dict's host half (AsyncPP 3/9) (#52198)
  _Files: `python/sglang/srt/distributed/parallel_state.py`, `python/sglang/srt/distributed/pp_sync_window.py`, `test/registered/unit/distributed/test_pp_comm_overlap.py`, `test/registered/unit/distributed/test_pp_sync_send_window.py`_
- **2026-12-09** [`d510a7f9ac`](https://github.com/sgl-project/sglang/commit/d510a7f9ac) [#56456](https://github.com/sgl-project/sglang/pull/56456)
  [Fix] test: Deflake the one-batch DP listener split test (#56456)
  _Files: `test/registered/unit/bench/test_one_batch_dp_listeners.py`_
- **2026-12-08** [`5a7d4df6fc`](https://github.com/sgl-project/sglang/commit/5a7d4df6fc) [#55669](https://github.com/sgl-project/sglang/pull/55669)
  [Perf] custom-all-reduce: Retune the SM90 (H200) CARv2 table and enable 2shot_push (#55669)
  _Files: `python/sglang/srt/distributed/device_communicators/configs/custom_all_reduce_v2.py`_

## ROCm / AMD  (20 commits)

- **2026-12-14** [`8858d86a86`](https://github.com/sgl-project/sglang/commit/8858d86a86) [#55486](https://github.com/sgl-project/sglang/pull/55486)
  [CI] pr-test: Skip remaining hardware CI workflows for Cookbook command JSON changes (#55486)
  _Files: `.github/workflows/pr-test-amd.yml`, `.github/workflows/pr-test-arm64.yml`, `.github/workflows/pr-test-mlx.yml`, `.github/workflows/pr-test-musa.yml` _+2 more__
- **2026-12-14** [`ec787dfbcc`](https://github.com/sgl-project/sglang/commit/ec787dfbcc) [#57054](https://github.com/sgl-project/sglang/pull/57054)
  [Fix] [AMD] deterministic: Keep the causal conv1d prefill on Triton in batch-invariant mode (#57054)
  _Files: `python/sglang/kernels/ops/mamba/causal_conv1d_triton.py`, `test/registered/layers/mamba/test_causal_conv1d.py`_
- **2026-12-13** [`a8b7e35016`](https://github.com/sgl-project/sglang/commit/a8b7e35016) [#49283](https://github.com/sgl-project/sglang/pull/49283)
  [Perf] [AMD] deepseek-v4.1: Run the closed mHC seams through Mega-mHC in prefill (#49283)
  _Files: `python/sglang/srt/models/deepseek_v4_mhc.py`, `python/sglang/srt/models/deepseek_v4_platform_stage.py`, `test/registered/kernels/ops/layernorm/test_mega_mhc_seams_hip.py`_
- **2026-12-12** [`1338c00c09`](https://github.com/sgl-project/sglang/commit/1338c00c09) [#57374](https://github.com/sgl-project/sglang/pull/57374)
  [Fix] ci: Install NIXL 1.5.2, which ships a Torch 2.15 NixlEP build (#57374)
  _Files: `scripts/ci/cuda/ci_install_dependency.sh`_
- **2026-12-11** [`07404dbaa1`](https://github.com/sgl-project/sglang/commit/07404dbaa1) [#56812](https://github.com/sgl-project/sglang/pull/56812)
  [CI] [AMD] agentx: Translate options removed in SGLang 1.0 from InferenceX recipes (#56812)
  _Files: `python/sglang/test/agentx_common.py`_
- **2026-12-11** [`9f2ac72f7e`](https://github.com/sgl-project/sglang/commit/9f2ac72f7e) [#56813](https://github.com/sgl-project/sglang/pull/56813)
  [CI] [AMD] qwen3.5: Expect BF16 GDN in_proj packing for qwen4_exp on ROCm (#56813)
  _Files: `test/registered/amd/test_qwen35_gdn_packed_in_proj.py`_
- **2026-12-11** [`1d29967a41`](https://github.com/sgl-project/sglang/commit/1d29967a41) [#55634](https://github.com/sgl-project/sglang/pull/55634)
  [CI] [AMD] nightly-benchmark: Add DeepSeek-V4-Pro to the fixed-length bench on MI35x (#55634)
  _Files: `.github/workflows/nightly-benchmark-amd.yml`, `test/registered/amd/perf/mi35x/test_dsv4_pro_fixed_length_bench_mi35x.py`_
- **2026-12-10** [`616596fc52`](https://github.com/sgl-project/sglang/commit/616596fc52) [#55894](https://github.com/sgl-project/sglang/pull/55894)
  [CI] [AMD] nightly-benchmark: Run AgentX on even days and the fixed-length bench on odd days (#55894)
  _Files: `.github/workflows/nightly-benchmark-amd.yml`_
- **2026-12-10** [`a9dfc0254f`](https://github.com/sgl-project/sglang/commit/a9dfc0254f) [#55629](https://github.com/sgl-project/sglang/pull/55629)
  [CI] [AMD] amd-ci: Print pip freeze in every job log (#55629)
  _Files: `scripts/ci/amd/amd_ci_install_dependency.sh`_
- **2026-12-09** [`ed0996eca6`](https://github.com/sgl-project/sglang/commit/ed0996eca6) [#55475](https://github.com/sgl-project/sglang/pull/55475)
  [Fix] [AMD] jit: Fall back to rocminfo for compile targets (#55475)
  _Files: `python/sglang/kernels/jit/utils/arch.py`, `python/sglang/kernels/jit/utils/common.py`, `python/sglang/kernels/jit/utils/compile/cache.py`, `python/sglang/kernels/jit/utils/compile/loader.py` _+5 more__
- **2026-12-09** [`a7771e894d`](https://github.com/sgl-project/sglang/commit/a7771e894d) [#55088](https://github.com/sgl-project/sglang/pull/55088)
  [Perf] [AMD] deepseek-v4.1: Default decoder SWA bounded replay on for PD prefill on ROCm (#55088)
  _Files: `docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4_1.mdx`, `python/sglang/srt/arg_groups/deepseek_v4_hook.py`_
- **2026-12-09** [`eb0cca77ce`](https://github.com/sgl-project/sglang/commit/eb0cca77ce) [#56770](https://github.com/sgl-project/sglang/pull/56770)
  [Doc] [AMD] cookbook: Move the GLM-5.2 MI355X AgentX recipe to the rocm724-mi35x-20261202 and put DCP4 on HiCache (#56770)
  _Files: `docs/cookbook/autoregressive/GLM/GLM-5.2.mdx`_
- **2026-12-09** [`2814608a6c`](https://github.com/sgl-project/sglang/commit/2814608a6c) [#56689](https://github.com/sgl-project/sglang/pull/56689)
  [Fix] qwen4_exp: Read the AITER switch through use_aiter() (#56689)
  _Files: `python/sglang/srt/models/qwen4_exp.py`_
- **2026-12-09** [`e2eceb4f8c`](https://github.com/sgl-project/sglang/commit/e2eceb4f8c) [#56638](https://github.com/sgl-project/sglang/pull/56638)
  [Fix] hyperconnection: Import is_hip (#56638)
  _Files: `python/sglang/srt/layers/hyperconnection.py`_
- **2026-12-09** [`8e172904b7`](https://github.com/sgl-project/sglang/commit/8e172904b7) [#55193](https://github.com/sgl-project/sglang/pull/55193)
  [Perf] [AMD] qwen4-exp: Qwen4 Day0-4 Pack the BF16 GDN input projections and take tuned row-major small-M GEMMs on gfx950 (#55193)
  _Files: `python/sglang/kernels/ops/gemm/bf16_tiled_small_m_gemm.py`, `python/sglang/srt/models/qwen3_5.py`, `python/sglang/srt/models/qwen4_exp.py`, `test/registered/unit/models/test_qwen4_exp_packed_in_proj_gfx950.py`_
- **2026-12-09** [`1ad788da80`](https://github.com/sgl-project/sglang/commit/1ad788da80) [#55192](https://github.com/sgl-project/sglang/pull/55192)
  [Perf] [AMD] mrope: Qwen4 Day0-3 Rotate 1-D text positions with the fused M-RoPE kernel on HIP (#55192)
  _Files: `python/sglang/srt/layers/rotary_embedding/mrope.py`, `test/registered/rotary/test_mrope_1d_text_hip.py`_
- **2026-12-09** [`6dbf1218c6`](https://github.com/sgl-project/sglang/commit/6dbf1218c6) [#55191](https://github.com/sgl-project/sglang/pull/55191)
  [Perf] [AMD] hyperconnection: Qwen4 Day0-2 Fuse the HC combine with the next per-branch norm, and a BLAS prefill mix, on HIP (#55191)
  _Files: `python/sglang/kernels/ops/elementwise/hc_triton.py`, `python/sglang/srt/layers/hyperconnection.py`, `test/registered/kernels/ops/elementwise/test_hc_combine_norm_hip.py`_
- **2026-12-09** [`170a88755a`](https://github.com/sgl-project/sglang/commit/170a88755a) [#55412](https://github.com/sgl-project/sglang/pull/55412)
  [Fix] [AMD] docker: Bump TileLang to v0.1.14 for its HIP stub device-properties fix (#55412)
  _Files: `docker/rocm.Dockerfile`_
- **2026-12-08** [`09cd93015a`](https://github.com/sgl-project/sglang/commit/09cd93015a) [#56287](https://github.com/sgl-project/sglang/pull/56287)
  [Chore] [AMD] monokernels: Pin sgl-amd-mono at db7d6606 (#56287)
  _Files: `python/pyproject_other.toml`_
- **2026-12-08** [`220ab4cbb3`](https://github.com/sgl-project/sglang/commit/220ab4cbb3) [#51267](https://github.com/sgl-project/sglang/pull/51267)
  [Perf] [AMD] dsv41: Run the gfx950 mHC boundary as one aiter FlyDSL mega-mHC launch (3/5) (#51267)
  _Files: `python/sglang/srt/environ.py`, `python/sglang/srt/models/deepseek_common/amd/deepseek_v4_fused_mhc.py`, `python/sglang/srt/models/deepseek_v4_platform_stage.py`_

## Quantization  (18 commits)

- **2026-12-14** [`f78939950d`](https://github.com/sgl-project/sglang/commit/f78939950d) [#54128](https://github.com/sgl-project/sglang/pull/54128)
  [Perf] [AMD] MiniMax-M3: Run the vision tower's unquantized linear with F.linear (#54128)
  _Files: `python/sglang/srt/layers/linear.py`, `python/sglang/srt/layers/quantization/unquant.py`, `python/sglang/srt/models/minimax_vl_common.py`_
- **2026-12-14** [`37b34bee50`](https://github.com/sgl-project/sglang/commit/37b34bee50) [#57971](https://github.com/sgl-project/sglang/pull/57971)
  [Perf] [NVIDIA] gemm: Reuse small-M W8A16 for Qwen3.6 block-FP8 projections on SM103 (#57971)
  _Files: `python/sglang/kernels/ops/gemm/fused_a_gemm.py`, `test/registered/kernels/ops/gemm/test_dsv3_fused_a_gemm.py`_
- **2026-12-13** [`e01f043a54`](https://github.com/sgl-project/sglang/commit/e01f043a54) [#54703](https://github.com/sgl-project/sglang/pull/54703)
  [Fix] quantization: Skip FP8 requantization for identical scales (#54703)
  _Files: `python/sglang/srt/layers/quantization/utils.py`, `test/registered/unit/layers/quantization/test_requantize_with_max_scale.py`_
- **2026-12-13** [`a01b39a433`](https://github.com/sgl-project/sglang/commit/a01b39a433) [#57640](https://github.com/sgl-project/sglang/pull/57640)
  [Refactor] server-args: Deprecate --enable-shared-experts-attn-tp in favor of --shared-experts-tp-size (#57640)
  _Files: `docs/cookbook/autoregressive/Amazon/Ergo.mdx`, `docs/docs/advanced_features/server_arguments.mdx`, `docs/docs/advanced_features/server_arguments_undocumented.txt`, `docs/docs/hardware-platforms/ascend-npus/model-deployment/best-practices/kimi_k3.mdx` _+16 more__
- **2026-12-12** [`66b3253748`](https://github.com/sgl-project/sglang/commit/66b3253748) [#55859](https://github.com/sgl-project/sglang/pull/55859)
  [Fix] gemm/marlin: Fix race on the shared group scale slot (#55859)
  _Files: `python/sglang/kernels/jit/csrc/gemm/marlin/marlin_template.h`, `test/registered/kernels/ops/gemm/test_gptq_marlin.py`_
- **2026-12-12** [`7718a89888`](https://github.com/sgl-project/sglang/commit/7718a89888) [#54773](https://github.com/sgl-project/sglang/pull/54773)
  [Fix] quantization: Reshape NVFP4 block scales in the SM90 dequantize fallback (#54773)
  _Files: `python/sglang/srt/layers/quantization/kvfp4_tensor.py`, `test/registered/unit/layers/quantization/test_fp4_kv_cache_quant_method.py`_
- **2026-12-12** [`6c6657e685`](https://github.com/sgl-project/sglang/commit/6c6657e685) [#55888](https://github.com/sgl-project/sglang/pull/55888)
  [Perf] startup: Read the checkpoint into the page cache during startup and slim the Qwen4 weight load (#55888)
  _Files: `python/sglang/launch_server.py`, `python/sglang/srt/environ.py`, `python/sglang/srt/layers/quantization/marlin_utils_fp4.py`, `python/sglang/srt/models/qwen4_exp.py` _+2 more__
- **2026-12-11** [`4308390ea0`](https://github.com/sgl-project/sglang/commit/4308390ea0) [#57205](https://github.com/sgl-project/sglang/pull/57205)
  [Fix] quantization: Skip a fused layer when the ignore list names it directly (#57205)
  _Files: `python/sglang/srt/layers/quantization/utils.py`, `test/registered/unit/layers/quantization/test_is_layer_skipped.py`_
- **2026-12-11** [`24102da579`](https://github.com/sgl-project/sglang/commit/24102da579) [#56208](https://github.com/sgl-project/sglang/pull/56208)
  [Feat] ernie55: Add NVIDIA megakernel low-latency decode binding (#56208)
  _Files: `python/sglang/kernels/ops/activation/multimax.py`, `python/sglang/srt/kernel_plugins/nvidia/ernie55_low_latency_binding.py`, `python/sglang/srt/layers/quantization/halops_mxfp8.py`, `python/sglang/srt/models/ernie55.py` _+3 more__
- **2026-12-11** [`23288252ab`](https://github.com/sgl-project/sglang/commit/23288252ab) [#57025](https://github.com/sgl-project/sglang/pull/57025)
  [CI] [AMD] agentx: Sync nightly recipes with InferenceX main (#57025)
  _Files: `.github/workflows/nightly-benchmark-amd.yml`, `python/sglang/test/agentx_common.py`, `test/registered/amd/perf/mi35x/test_kimi_k31_pro_agentx_mi35x.py`, `test/registered/amd/perf/mi35x/test_muse_spark_agentx_mi35x.py` _+1 more__
- **2026-12-11** [`a9e7316701`](https://github.com/sgl-project/sglang/commit/a9e7316701) [#55963](https://github.com/sgl-project/sglang/pull/55963)
  [CI] [Intel] xeon: Add quantized serving benchmark, per-machine trend and host telemetry to nightly (#55963)
  _Files: `.github/workflows/nightly-test-xeon.yml`, `python/sglang/test/xeon_nightly_serving.py`, `scripts/ci/xeon/host_monitor.sh`, `scripts/ci/xeon/nightly_insights.py` _+1 more__
- **2026-12-10** [`25f59b577c`](https://github.com/sgl-project/sglang/commit/25f59b577c) [#53822](https://github.com/sgl-project/sglang/pull/53822)
  [Fix] mxfp4: Honor gate/up layout and SwiGLU config in SM120 CUTLASS preprocessing (#53822)
  _Files: `python/sglang/srt/layers/quantization/mxfp4.py`, `test/registered/unit/layers/quantization/test_mxfp4_cutlass_tp_shard.py`, `test/registered/unit/layers/quantization/test_mxfp4_sm120_cutlass.py`_
- **2026-12-10** [`4014bb8b69`](https://github.com/sgl-project/sglang/commit/4014bb8b69) [#48173](https://github.com/sgl-project/sglang/pull/48173)
  [Feat] [AMD] diffusion: Add MXFP6 and A6W4 online GEMM quantization (#48173)
  _Files: `python/sglang/multimodal_gen/runtime/layers/quantization/__init__.py`, `python/sglang/multimodal_gen/runtime/layers/quantization/a6w4.py`, `python/sglang/multimodal_gen/runtime/layers/quantization/aiter_packed_mx.py`, `python/sglang/multimodal_gen/runtime/layers/quantization/mxfp6.py` _+5 more__
- **2026-12-10** [`b3975ef8a9`](https://github.com/sgl-project/sglang/commit/b3975ef8a9) [#55257](https://github.com/sgl-project/sglang/pull/55257)
  [Feat] [NPU] engram: Support host offload for DeepSeek-V4.1 INT8 tables (#55257)
  _Files: `docs/docs/advanced_features/engram.mdx`, `python/sglang/kernels/ops/embeddings/__init__.py`, `python/sglang/kernels/ops/embeddings/engram_gather_host_int8.py`, `python/sglang/srt/arg_groups/deepseek_v4_hook.py` _+11 more__
- **2026-12-09** [`651bd87ceb`](https://github.com/sgl-project/sglang/commit/651bd87ceb) [#44563](https://github.com/sgl-project/sglang/pull/44563)
  [Feat] modelopt: Support packed GGML mixed-precision weights (#44563)
  _Files: `python/sglang/srt/layers/linear.py`, `python/sglang/srt/layers/quantization/gguf.py`, `python/sglang/srt/layers/quantization/modelopt_ggml.py`, `python/sglang/srt/layers/quantization/modelopt_quant.py` _+2 more__
- **2026-12-09** [`9936ae103f`](https://github.com/sgl-project/sglang/commit/9936ae103f) [#55848](https://github.com/sgl-project/sglang/pull/55848)
  [CI] [AMD] nightly: Drop the MI35x Qwen3.5 FP8 perf step covered by the fixed-length bench (#55848)
  _Files: `.github/workflows/nightly-test-amd.yml`, `test/registered/amd/perf/mi35x/test_qwen35_fp8_perf_mi35x.py`_
- **2026-12-08** [`e35602d734`](https://github.com/sgl-project/sglang/commit/e35602d734) [#55649](https://github.com/sgl-project/sglang/pull/55649)
  [Fix] gpt-oss: Fix expert weight loading with pipeline parallelism (#55649)
  _Files: `python/sglang/srt/layers/quantization/quark/weights.py`, `python/sglang/srt/models/gpt_oss.py`, `test/registered/unit/models/test_gpt_oss_pp_loader.py`_
- **2026-12-08** [`9241f85d05`](https://github.com/sgl-project/sglang/commit/9241f85d05) [#55633](https://github.com/sgl-project/sglang/pull/55633)
  [CI] [AMD] nightly-benchmark: Add MiniMax-M3 to the fixed-length bench on MI35x (#55633)
  _Files: `.github/workflows/nightly-benchmark-amd.yml`, `test/registered/amd/perf/mi35x/test_minimax_m3_mxfp4_fixed_length_bench_mi35x.py`, `test/registered/amd/perf/mi35x/test_minimax_m3_mxfp8_fixed_length_bench_mi35x.py`_

## Models  (17 commits)

- **2026-12-15** [`f5c9a3ed52`](https://github.com/sgl-project/sglang/commit/f5c9a3ed52) [#58250](https://github.com/sgl-project/sglang/pull/58250)
  [Doc] cookbook: Clean up Nemotron 3.5 Decision cookbook (#58250)
  _Files: `docs/cookbook/autoregressive/NVIDIA/Nemotron3.5-Decision.mdx`, `docs/scripts/tests/deepseek-v4_1-playground.test.mjs`, `docs/src/snippets/_playground.jsx`, `docs/src/snippets/configs/nvidia/nemotron-3.5-decision.jsx`_
- **2026-12-15** [`da593fd70a`](https://github.com/sgl-project/sglang/commit/da593fd70a) [#53273](https://github.com/sgl-project/sglang/pull/53273)
  [Perf] [NPU] deepseek-v4.1: Use CANN MhcPost on non-arch35 NPUs (#53273)
  _Files: `python/sglang/srt/hardware_backend/npu/dsv4/dsv4_mhc.py`, `python/sglang/srt/models/deepseek_v4_mhc.py`, `test/registered/unit/models/test_deepseek_v4_platform_dispatch.py`_
- **2026-12-15** [`ef958e8576`](https://github.com/sgl-project/sglang/commit/ef958e8576) [#56412](https://github.com/sgl-project/sglang/pull/56412)
  [Test] gemma4: Cover V head dimensions in text-only configs (#56412)
  _Files: `test/registered/unit/utils/test_hf_transformers.py`_
- **2026-12-14** [`a08d82ba76`](https://github.com/sgl-project/sglang/commit/a08d82ba76) [#56186](https://github.com/sgl-project/sglang/pull/56186)
  [Fix] cookbook: Omit HiCache from DeepSeek V4.1 PD decode commands (#56186)
  _Files: `docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4.mdx`, `docs/cookbook/autoregressive/DeepSeek/DeepSeek-V4_1.mdx`, `docs/scripts/tests/deepseek-v4_1-playground.test.mjs`, `docs/src/snippets/_playground.jsx` _+2 more__
- **2026-12-12** [`c39a3efb67`](https://github.com/sgl-project/sglang/commit/c39a3efb67) [#56422](https://github.com/sgl-project/sglang/pull/56422)
  [Fix] deepseek_vl2: Initialize self.layers for identity projector (#56422)
  _Files: `python/sglang/srt/models/deepseek_vl2.py`, `test/registered/unit/models/test_deepseek_vl2.py`_
- **2026-12-11** [`ed5df8d80c`](https://github.com/sgl-project/sglang/commit/ed5df8d80c) [#55930](https://github.com/sgl-project/sglang/pull/55930)
  [Fix] deepseek-v4.1: Preserve parameter names after linking mHC layers (#55930)
  _Files: `python/sglang/srt/models/deepseek_v4_platform_stage.py`, `test/registered/unit/models/test_deepseek_v4_platform_dispatch.py`_
- **2026-12-10** [`00c7f4363f`](https://github.com/sgl-project/sglang/commit/00c7f4363f) [#56377](https://github.com/sgl-project/sglang/pull/56377)
  [Doc] [CPU] cookbook: add Intel Xeon CPU recipes for Llama-3.1, Gemma-4, EmbeddingGemma2, and Ornith-1.0 (#56377)
  _Files: `docs/cookbook/autoregressive/Google/EmbeddingGemma2.mdx`, `docs/src/snippets/autoregressive/gemma4-deployment.jsx`, `docs/src/snippets/autoregressive/llama31-deployment.jsx`, `docs/src/snippets/configs/deepreinforce-ai/ornith-1.0.jsx`_
- **2026-12-09** [`f0707d2d2e`](https://github.com/sgl-project/sglang/commit/f0707d2d2e) [#56640](https://github.com/sgl-project/sglang/pull/56640)
  [Doc] [NPU] docs: add cookbook for qwen3-vl (#56640)
  _Files: `docs/cookbook/autoregressive/Qwen/Qwen3-VL.mdx`, `docs/docs/hardware-platforms/ascend-npus/reference/support_features.mdx`, `docs/src/snippets/autoregressive/qwen3-vl-deployment.jsx`, `docs/src/snippets/configs/deepseek-ai/deepseek-v4.jsx`_
- **2026-12-09** [`19de9bdd39`](https://github.com/sgl-project/sglang/commit/19de9bdd39) [#46874](https://github.com/sgl-project/sglang/pull/46874)
  [Feat] gguf: Support Bolt E4B Q4_K_M checkpoints (#46874)
  _Files: `python/sglang/srt/entrypoints/openai/serving_chat.py`, `python/sglang/srt/hf_transformers/config.py`, `python/sglang/srt/model_loader/loader.py`, `python/sglang/srt/model_loader/weight_utils.py` _+5 more__
- **2026-12-09** [`9cf3bf5923`](https://github.com/sgl-project/sglang/commit/9cf3bf5923) [#56497](https://github.com/sgl-project/sglang/pull/56497)
  [Doc] [NPU] cookbook: add qwen4 cookbook for npu (#56497)
  _Files: `docs/cookbook/autoregressive/Qwen/Qwen4-35B-A3B.mdx`, `docs/src/snippets/configs/Qwen/qwen4.jsx`_
- **2026-12-09** [`28b19e6e9c`](https://github.com/sgl-project/sglang/commit/28b19e6e9c) [#56350](https://github.com/sgl-project/sglang/pull/56350)
  [Doc] [NPU] Cookbook: Add Ascend recipes for Hy3 Preview and Qwen3 BF16 (#56350)
  _Files: `docs/cookbook/autoregressive/Qwen/Qwen3.mdx`, `docs/cookbook/autoregressive/Tencent/Hunyuan3-Preview.mdx`, `docs/scripts/tests/qwen3-ascend.test.mjs`, `docs/src/snippets/autoregressive/hunyuan3-preview-deployment.jsx` _+2 more__
- **2026-12-09** [`b9903537f8`](https://github.com/sgl-project/sglang/commit/b9903537f8) [#54948](https://github.com/sgl-project/sglang/pull/54948)
  [Fix] qwen4_exp: Drop pending PLE prefetches when a forward aborts (#54948)
  _Files: `python/sglang/srt/models/qwen4_exp.py`, `test/registered/unit/models/test_qwen4_ple_verify.py`_
- **2026-12-09** [`e6c0ebdd6e`](https://github.com/sgl-project/sglang/commit/e6c0ebdd6e) [#56457](https://github.com/sgl-project/sglang/pull/56457)
  [Fix] parser: Keep special tokens for the Qwen4 reasoning parser so </think> is seen (#56457)
  _Files: `python/sglang/srt/entrypoints/openai/serving_chat.py`, `test/registered/unit/entrypoints/openai/test_serving_chat.py`_
- **2026-12-08** [`12bf3ae425`](https://github.com/sgl-project/sglang/commit/12bf3ae425) [#55386](https://github.com/sgl-project/sglang/pull/55386)
  [Feat] processor: Lower forced tool calls without a tool parser to a JSON-schema constraint (#55386)
  _Files: `rust/sglang-processor/README.md`, `rust/sglang-processor/src/openai/chat.rs`, `rust/sglang-processor/src/openai/chat/tools.rs`, `rust/sglang-processor/tests/fixtures/openai_parity/qwen3.8-27b-json-tool-calls.json`_
- **2026-12-08** [`8485722417`](https://github.com/sgl-project/sglang/commit/8485722417) [#56123](https://github.com/sgl-project/sglang/pull/56123)
  [Test] [MLU] model: Document Qwen3-8B serving and add single-device nightly coverage (#56123)
  _Files: `.github/workflows/nightly-test-mlu.yml`, `docs/docs/hardware-platforms/cambricon_mlu.mdx`, `docs/docs/hardware-platforms/overview.mdx`, `python/sglang/test/mlu/__init__.py` _+3 more__
- **2026-12-08** [`ad6b27cbf7`](https://github.com/sgl-project/sglang/commit/ad6b27cbf7) [#53336](https://github.com/sgl-project/sglang/pull/53336)
  [Feat] minimax_m3_vl: Support `--language-model-only` (#53336)
  _Files: `docs/cookbook/autoregressive/MiniMax/MiniMax-M3.mdx`, `python/sglang/srt/model_loader/loader.py`, `python/sglang/srt/models/minimax_m3_vl.py`, `python/sglang/srt/server_args.py` _+3 more__
- **2026-12-08** [`214cdae839`](https://github.com/sgl-project/sglang/commit/214cdae839) [#56161](https://github.com/sgl-project/sglang/pull/56161)
  [Doc] [NPU] cookbook: add Qwen3.5 dense Atlas A3 recipes (#56161)
  _Files: `docs/cookbook/autoregressive/Qwen/Qwen3.5.mdx`, `docs/src/snippets/autoregressive/qwen35-deployment.jsx`_

## Triton / Kernels  (17 commits)

- **2026-12-15** [`e5f5cda9da`](https://github.com/sgl-project/sglang/commit/e5f5cda9da) [#57121](https://github.com/sgl-project/sglang/pull/57121)
  [Doc] install: Warn, in the install docs and at startup, when torch is not the CUDA 13.4 build (#57121)
  _Files: `README.md`, `docs/docs/get-started/install.mdx`, `docs/docs/get-started/quickstart.mdx`, `python/sglang/srt/entrypoints/engine.py` _+1 more__
- **2026-12-14** [`d70667680c`](https://github.com/sgl-project/sglang/commit/d70667680c) [#57970](https://github.com/sgl-project/sglang/pull/57970)
  [Feat] [Intel] xpu_kernel: update sglang-kernel-xpu to 0.8.0 (#57970)
  _Files: `docker/xpu.Dockerfile`, `python/pyproject_xpu.toml`_
- **2026-12-13** [`19d076e8fc`](https://github.com/sgl-project/sglang/commit/19d076e8fc) [#51055](https://github.com/sgl-project/sglang/pull/51055)
  [Perf] graph: stage graph inputs through a copy plan cached per destination (#51055)
  _Files: `python/sglang/kernels/ops/memory/small_field_copy.py`, `python/sglang/srt/model_executor/cuda_graph_buffer_registry.py`, `python/sglang/srt/model_executor/runner_utils/buffers.py`, `test/registered/kernels/ops/memory/test_small_copy.py` _+1 more__
- **2026-12-13** [`64c4399b1b`](https://github.com/sgl-project/sglang/commit/64c4399b1b) [#56413](https://github.com/sgl-project/sglang/pull/56413)
  [Fix] deepseek-v4.1: Bind the mHC Sinkhorn residual for torch.compile (#56413)
  _Files: `python/sglang/kernels/ops/layernorm/mhc.py`_
- **2026-12-13** [`23e9a9b865`](https://github.com/sgl-project/sglang/commit/23e9a9b865) [#57501](https://github.com/sgl-project/sglang/pull/57501)
  [Fix] cuda-graph: Initialize full-backend forward metadata inside prefill CUDA graph capture (#57501)
  _Files: `python/sglang/srt/model_executor/runner/prefill_cuda_graph_runner.py`, `test/registered/unit/model_executor/test_cp_model_interfaces.py`, `test/registered/unit/model_executor/test_prefill_cuda_graph_runner_helpers.py`_
- **2026-12-12** [`035809006d`](https://github.com/sgl-project/sglang/commit/035809006d) [#52675](https://github.com/sgl-project/sglang/pull/52675)
  [Perf] [NVIDIA] cuda-graph: Capture CUDA graphs at SGLANG_PLB_STREAM_PRIORITY (#52675)
  _Files: `python/sglang/srt/environ.py`, `python/sglang/srt/model_executor/runner/early_verify_metadata.py`, `python/sglang/srt/model_executor/runner/metadata_glue_graph.py`, `python/sglang/srt/runtime_context.py` _+2 more__
- **2026-12-11** [`45853785fe`](https://github.com/sgl-project/sglang/commit/45853785fe) [#57329](https://github.com/sgl-project/sglang/pull/57329)
  [Fix] fused-all-reduce: Match the unfused mHC post rounding order in the push epilogue (#57329)
  _Files: `python/sglang/kernels/jit/include/sgl_kernel/distributed/push/epilogue/mhc_post.cuh`, `test/registered/kernels/ops/communication/test_fused_all_reduce_push.py`_
- **2026-12-11** [`35e59ce34f`](https://github.com/sgl-project/sglang/commit/35e59ce34f) [#57087](https://github.com/sgl-project/sglang/pull/57087)
  [Perf] prefill-cuda-graph: skip the self-copy when input_embeds already fills the static slot (#57087)
  _Files: `python/sglang/srt/model_executor/runner/prefill_cuda_graph_runner.py`_
- **2026-12-11** [`ad02f072bf`](https://github.com/sgl-project/sglang/commit/ad02f072bf) [#56316](https://github.com/sgl-project/sglang/pull/56316)
  [Perf] cuda_graph: Pre-capture MetadataGlueGraph and pre-upload full CUDA graphs at init (#56316)
  _Files: `python/sglang/srt/model_executor/runner/decode_cuda_graph_runner.py`, `python/sglang/srt/model_executor/runner_backend/full_cuda_graph_backend.py`_
- **2026-12-10** [`4190bed2f4`](https://github.com/sgl-project/sglang/commit/4190bed2f4) [#57116](https://github.com/sgl-project/sglang/pull/57116)
  [Fix] ci: Pin cu134 for the nightly kernel bench and drop the Torch 2.15 PR shims (#57116)
  _Files: `.github/workflows/kernel-bench-nightly.yml`, `scripts/ci/cuda/ci_install_dependency.sh`_
- **2026-12-10** [`2128395fc9`](https://github.com/sgl-project/sglang/commit/2128395fc9) [#53817](https://github.com/sgl-project/sglang/pull/53817)
  [Feat] plugins: [RSI] Add opt-in forward hot reload for kernel-agent evaluation (#53817)
  _Files: `examples/plugins/forward_hot_reload/README.md`, `examples/plugins/forward_hot_reload/pyproject.toml`, `examples/plugins/forward_hot_reload/sglang_forward_hot_reload/__init__.py`, `examples/plugins/forward_hot_reload/sglang_forward_hot_reload/custom_allreduce.py` _+9 more__
- **2026-12-09** [`adf6ab68c0`](https://github.com/sgl-project/sglang/commit/adf6ab68c0) [#56240](https://github.com/sgl-project/sglang/pull/56240)
  [Doc] cookbook: Use 32 resident experts and the decode CUDA graph in the Qwen4-35B-A3B 16 GB recipe (#56240)
  _Files: `docs/cookbook/autoregressive/Qwen/Qwen4-35B-A3B.mdx`, `docs/src/snippets/configs/Qwen/qwen4.jsx`_
- **2026-12-09** [`700e3eeca3`](https://github.com/sgl-project/sglang/commit/700e3eeca3) [#56311](https://github.com/sgl-project/sglang/pull/56311)
  [CI] [NPU] docker: Bump sgl-kernel NPU tag to 2026.12.0.post3 (#56311)
  _Files: `.github/workflows/release-docker-npu-nightly.yml`, `.github/workflows/release-docker-npu.yml`, `docker/npu.Dockerfile`, `scripts/ci/npu/npu_ci_install_dependency.sh`_
- **2026-12-08** [`d59c1fdf27`](https://github.com/sgl-project/sglang/commit/d59c1fdf27) [#54346](https://github.com/sgl-project/sglang/pull/54346)
  [Perf] beam-search: Faster beam search without a trie (#54346)
  _Files: `docs/docs/references/environment_variables.mdx`, `python/sglang/srt/beam_search/beam_decode_cuda_graph_runner.py`, `python/sglang/srt/beam_search/coordinator.py`, `python/sglang/srt/beam_search/forward_inputs.py` _+6 more__
- **2026-12-08** [`fbb386415a`](https://github.com/sgl-project/sglang/commit/fbb386415a) [#55260](https://github.com/sgl-project/sglang/pull/55260)
  [Perf] model_executor: Skip aliasing copies in CudaGraphBufferRegistry.fill_from (#55260)
  _Files: `python/sglang/srt/model_executor/cuda_graph_buffer_registry.py`_
- **2026-12-08** [`3961c742ba`](https://github.com/sgl-project/sglang/commit/3961c742ba) [#54279](https://github.com/sgl-project/sglang/pull/54279)
  [Perf] [SM80] deepseek_v4: Run the fused decode mHC post + combine + norm on SM80 (#54279)
  _Files: `python/sglang/kernels/jit/csrc/deepseek_v4/mhc_post_combine_norm_decode.cuh`, `python/sglang/kernels/ops/layernorm/mhc_post_combine_norm_decode.py`, `python/sglang/srt/models/deepseek_v4_mhc.py`, `test/registered/kernels/ops/layernorm/test_mhc_post_combine_norm_decode.py`_
- **2026-12-08** [`a30ceda526`](https://github.com/sgl-project/sglang/commit/a30ceda526) [#54375](https://github.com/sgl-project/sglang/pull/54375)
  [Test] elastic-ep: Register NIXL-based EP coverage in extra CI (#54375)
  _Files: `scripts/ci/cuda/ci_install_dependency.sh`, `test/registered/ep/test_elastic_recover.py`, `test/registered/ep/test_elastic_scale.py`, `test/registered/ep/test_nixl_ep.py`_

## CI / Build  (16 commits)

- **2026-12-15** [`5e2e1d2317`](https://github.com/sgl-project/sglang/commit/5e2e1d2317) [#58205](https://github.com/sgl-project/sglang/pull/58205)
  [CI] lint: Stop tests from adding constructor bypasses through `__new__` (#58205)
  _Files: `.pre-commit-config.yaml`, `scripts/lint/check_test_constructor_bypass.py`_
- **2026-12-14** [`c7d7af6295`](https://github.com/sgl-project/sglang/commit/c7d7af6295) [#57974](https://github.com/sgl-project/sglang/pull/57974)
  [CI] simulator: Auto-discover simulator tests by pytest marker (#57974)
  _Files: `.github/workflows/_pr-test-simulator-cpu.yml`, `.github/workflows/_pr-test-simulator-gpu.yml`, `tools/sglang-simulator/pyproject.toml`, `tools/sglang-simulator/test/run_tests.py` _+5 more__
- **2026-12-11** [`cced570269`](https://github.com/sgl-project/sglang/commit/cced570269) [#57377](https://github.com/sgl-project/sglang/pull/57377)
  [CI] pr-test-extra: Re-enable the 8-gpu-h20 job now that H20 runners are back (#57377)
  _Files: `.github/workflows/pr-test-extra.yml`_
- **2026-12-11** [`a96652ab64`](https://github.com/sgl-project/sglang/commit/a96652ab64) [#55870](https://github.com/sgl-project/sglang/pull/55870)
  [CI] permissions: grant ci access for team-ai (#55870)
  _Files: `.github/CI_PERMISSIONS.json`_
- **2026-12-11** [`2cf20737ab`](https://github.com/sgl-project/sglang/commit/2cf20737ab) [#57178](https://github.com/sgl-project/sglang/pull/57178)
  [Fix] ci: Set is_single_token_read=False in test_truncated_cross_encoder_pair_keeps_one_type_id_per_token (#57178)
  _Files: `test/registered/unit/managers/test_tokenizer_manager_rid_cleanup.py`_
- **2026-12-11** [`11e9806000`](https://github.com/sgl-project/sglang/commit/11e9806000) [#57198](https://github.com/sgl-project/sglang/pull/57198)
  [Refactor] simulator: Replace Rust router bindings with Python placement policies (#57198)
  _Files: `.github/workflows/_pr-test-simulator-cpu.yml`, `benchmark/simulator/pd_bench_runner.py`, `tools/sglang-simulator/README.md`, `tools/sglang-simulator/src/sglang_simulator/simulation/benchmark/routing_policy.py` _+2 more__
- **2026-12-11** [`4b2732d02e`](https://github.com/sgl-project/sglang/commit/4b2732d02e) [#55923](https://github.com/sgl-project/sglang/pull/55923)
  [CI] [Intel] xeon: Run PR Test (Xeon) on pull_request_target with the commit-bound gate and isolate PR jobs from host credentials and caches (#55923)
  _Files: `.github/FOLDER_README.md`, `.github/workflows/bot-bump-sglang-version.yml`, `.github/workflows/nightly-test-xeon.yml`, `.github/workflows/pr-test-xeon.yml` _+6 more__
- **2026-12-10** [`12798451da`](https://github.com/sgl-project/sglang/commit/12798451da) [#57115](https://github.com/sgl-project/sglang/pull/57115)
  [Fix] ci: Restore fail-fast in the PR test workflows (#57115)
  _Files: `.github/workflows/pr-test-extra.yml`, `.github/workflows/pr-test.yml`_
- **2026-12-10** [`244d4de92c`](https://github.com/sgl-project/sglang/commit/244d4de92c) [#56419](https://github.com/sgl-project/sglang/pull/56419)
  [Fix] docker: Set SGLANG_RUST_BUILD_MODE=never in the cu134 runtime stage (#56419)
  _Files: `docker/Dockerfile.cu134`_
- **2026-12-10** [`e125a71a72`](https://github.com/sgl-project/sglang/commit/e125a71a72) [#56893](https://github.com/sgl-project/sglang/pull/56893)
  [Fix] cli: Call the Guide's renamed default-mode helper in the nightly launch test (#56893)
  _Files: `test/registered/e2e/cli/test_cli_guide_launch.py`_
- **2026-12-10** [`b56ba7511a`](https://github.com/sgl-project/sglang/commit/b56ba7511a) [#56880](https://github.com/sgl-project/sglang/pull/56880)
  [CI] NPU: Publish covstub+coverage package to coverage/openlibing for the dashboard (#56880)
  _Files: `.github/workflows/pr-test-npu.yml`_
- **2026-12-10** [`3301c96ed0`](https://github.com/sgl-project/sglang/commit/3301c96ed0) [#56574](https://github.com/sgl-project/sglang/pull/56574)
  [CI] permissions: Grant db-ol CI permissions (#56574)
  _Files: `.github/CI_PERMISSIONS.json`_
- **2026-12-09** [`8151f2be2c`](https://github.com/sgl-project/sglang/commit/8151f2be2c) [#56720](https://github.com/sgl-project/sglang/pull/56720)
  [CI] NPU: Raise extra-a coverage collection timeouts (#56720)
  _Files: `.github/workflows/pr-test-npu.yml`_
- **2026-12-09** [`1f1056cd08`](https://github.com/sgl-project/sglang/commit/1f1056cd08) [#56085](https://github.com/sgl-project/sglang/pull/56085)
  [CI] wait-for-jobs: Give GitHub server errors a longer run of failed polls (#56085)
  _Files: `.github/actions/wait-for-jobs/action.yml`_
- **2026-12-09** [`c3d234801b`](https://github.com/sgl-project/sglang/commit/c3d234801b) [#56523](https://github.com/sgl-project/sglang/pull/56523)
  [CI] [NPU] test: Include the partition id in single-node test job names (#56523)
  _Files: `.github/workflows/_npu-single-node-test-stage.yml`, `.github/workflows/nightly-pr-test-npu.yml`_
- **2026-12-09** [`6d5b2d3d60`](https://github.com/sgl-project/sglang/commit/6d5b2d3d60) [#49181](https://github.com/sgl-project/sglang/pull/49181)
  [Fix] docker: Exclude nested Python bytecode from Docker contexts (#49181)
  _Files: `.gitignore`_

## Speculative Decoding  (9 commits)

- **2026-12-15** [`8e9a3b5a0b`](https://github.com/sgl-project/sglang/commit/8e9a3b5a0b) [#56517](https://github.com/sgl-project/sglang/pull/56517)
  [Perf] dspark: Resolve draft sampling parameters by slot in one Triton launch (#56517)
  _Files: `python/sglang/kernels/ops/speculative/__init__.py`, `python/sglang/kernels/ops/speculative/dspark/draft_params.py`, `python/sglang/srt/speculative/dspark_components/dspark_draft.py`, `test/registered/kernels/ops/speculative/test_dspark_markov_sample.py` _+1 more__
- **2026-12-14** [`e0464a3eac`](https://github.com/sgl-project/sglang/commit/e0464a3eac) [#57921](https://github.com/sgl-project/sglang/pull/57921)
  [Test] spec: Give the post-verify commit test's fakes a request table after #57830 (#57921)
  _Files: `test/registered/unit/spec/test_eagle_post_verify_graphs.py`_
- **2026-12-13** [`ff653c03d7`](https://github.com/sgl-project/sglang/commit/ff653c03d7) [#51054](https://github.com/sgl-project/sglang/pull/51054)
  [Perf] spec: compute the compact verify support's top-p bound in two split-row launches (#51054)
  _Files: `python/sglang/kernels/ops/speculative/__init__.py`, `python/sglang/kernels/ops/speculative/top_p_mass.py`, `python/sglang/srt/environ.py`, `python/sglang/srt/speculative/uno_utils.py` _+1 more__
- **2026-12-13** [`571bb5b132`](https://github.com/sgl-project/sglang/commit/571bb5b132) [#51051](https://github.com/sgl-project/sglang/pull/51051)
  [Perf] spec: sample the EAGLE verify tree over multiple CTAs (#51051)
  _Files: `python/sglang/kernels/jit/csrc/speculative/multi_cta_verify_sampling.cuh`, `python/sglang/kernels/ops/speculative/__init__.py`, `python/sglang/kernels/ops/speculative/multi_cta_verify_sampling.py`, `python/sglang/srt/speculative/eagle_utils.py` _+3 more__
- **2026-12-12** [`8d95ec78e1`](https://github.com/sgl-project/sglang/commit/8d95ec78e1) [#56657](https://github.com/sgl-project/sglang/pull/56657)
  [Feat] megakernel: Expose KV write slots and the DSA KV row layout, and let a build relayout weights (#56657)
  _Files: `python/sglang/kernels/plugin_kernels/nvidia/spec.py`, `python/sglang/srt/kernel_plugins/nvidia/binding.py`, `python/sglang/srt/kernel_plugins/nvidia/eagle_binding.py`, `test/registered/unit/kernel_plugins/nvidia/test_megakernel_binding.py` _+1 more__
- **2026-12-11** [`1b5c6ad032`](https://github.com/sgl-project/sglang/commit/1b5c6ad032) [#56953](https://github.com/sgl-project/sglang/pull/56953)
  [Feat] simulator: Model output lengths and speculative decoding (#56953)
  _Files: `benchmark/simulator/pd_bench_runner.py`, `tools/sglang-simulator/README.md`, `tools/sglang-simulator/src/sglang_simulator/simulation/draft.py`, `tools/sglang-simulator/src/sglang_simulator/simulation/manager/config.py` _+22 more__
- **2026-12-11** [`4f9c541de5`](https://github.com/sgl-project/sglang/commit/4f9c541de5) [#55482](https://github.com/sgl-project/sglang/pull/55482)
  [Feat] observability: Count realtime speculative verify calls (#55482)
  _Files: `python/sglang/srt/managers/scheduler_components/metrics_reporter.py`, `python/sglang/srt/observability/metrics_collector.py`, `test/registered/unit/observability/test_forward_pass_metrics.py`, `test/registered/unit/observability/test_stat_loggers_di.py`_
- **2026-12-09** [`16f7f87814`](https://github.com/sgl-project/sglang/commit/16f7f87814) [#51052](https://github.com/sgl-project/sglang/pull/51052)
  [Perf] spec: take the EAGLE draft top-1 with the sampler's argmax (#51052)
  _Files: `python/sglang/srt/speculative/eagle_worker_v2.py`_
- **2026-12-09** [`908daa1f92`](https://github.com/sgl-project/sglang/commit/908daa1f92) [#54361](https://github.com/sgl-project/sglang/pull/54361)
  [Feat] speculative: Bind the DSpark round to a plugin runtime (#54361)
  _Files: `python/sglang/kernels/plugin_kernels/nvidia/spec.py`, `python/sglang/srt/kernel_plugins/nvidia/dspark_runtime_binding.py`, `python/sglang/srt/model_executor/model_runner.py`, `python/sglang/srt/model_executor/runner/decode_cuda_graph_runner.py` _+5 more__

## Docs / Examples  (8 commits)

- **2026-12-14** [`fee3b42f55`](https://github.com/sgl-project/sglang/commit/fee3b42f55) [#49530](https://github.com/sgl-project/sglang/pull/49530)
  [Fix] rust-server: Restore add_bos_token as the Python tokenizer does (#49530)
  _Files: `rust/sglang-processor/README.md`, `rust/sglang-processor/src/tokenizer/mod.rs`_
- **2026-12-14** [`cae31f16a1`](https://github.com/sgl-project/sglang/commit/cae31f16a1) [#57837](https://github.com/sgl-project/sglang/pull/57837)
  [Doc] [NPU] docs: torch.compile not supported on npu at all (#57837)
  _Files: `docs/docs/hardware-platforms/ascend-npus/reference/support_features.mdx`_
- **2026-12-11** [`f96227d358`](https://github.com/sgl-project/sglang/commit/f96227d358) [#55940](https://github.com/sgl-project/sglang/pull/55940)
  [Doc] cli: Add a CLI Guide page (#55940)
  _Files: `docs/docs.json`, `docs/docs/basic_usage/cli_guide.mdx`, `docs/docs/basic_usage/overview.mdx`_
- **2026-12-11** [`35c9c1902b`](https://github.com/sgl-project/sglang/commit/35c9c1902b) [#53158](https://github.com/sgl-project/sglang/pull/53158)
  [Feat] observability: Set one request's trace level from its tracestate (#53158)
  _Files: `docs/docs/references/environment_variables.mdx`, `docs/docs/references/production_request_trace.mdx`, `python/sglang/srt/environ.py`, `python/sglang/srt/observability/trace.py` _+2 more__
- **2026-12-10** [`3cb2ac5a0e`](https://github.com/sgl-project/sglang/commit/3cb2ac5a0e) [#56374](https://github.com/sgl-project/sglang/pull/56374)
  [Doc] [CPU] cookbook: add Intel Xeon CPU recipes for LLaDA-2.1, Intern-S2-Mobius, MiniCPM5-2B, and LFM3 (#56374)
  _Files: `docs/cookbook/autoregressive/InclusionAI/LLaDA-2.1.mdx`, `docs/src/snippets/autoregressive/llada-21-deployment.jsx`, `docs/src/snippets/configs/LiquidAI/lfm3.jsx`, `docs/src/snippets/configs/internlm/intern-s2-mobius.jsx` _+1 more__
- **2026-12-10** [`dbbf7dfa43`](https://github.com/sgl-project/sglang/commit/dbbf7dfa43) [#56498](https://github.com/sgl-project/sglang/pull/56498)
  [Doc] cookbook: Guard AgentX snippet exports against file-level helpers (#56498)
  _Files: `docs/scripts/tests/agentx-snippets-selfcontained.test.mjs`_
- **2026-12-09** [`ad199ceaa5`](https://github.com/sgl-project/sglang/commit/ad199ceaa5) [#56827](https://github.com/sgl-project/sglang/pull/56827)
  [Fix] server_args: Drop the unimplemented `priority` choice of --schedule-policy (#56827)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `python/sglang/srt/arg_groups/fields/schedule.py`_
- **2026-12-09** [`7c7718f1de`](https://github.com/sgl-project/sglang/commit/7c7718f1de) [#56718](https://github.com/sgl-project/sglang/pull/56718)
  [Doc] [NPU] cookbook: add cookbook for MiniMax-M3 (#56718)
  _Files: `docs/cookbook/autoregressive/MiniMax/MiniMax-M3.mdx`, `docs/docs/hardware-platforms/ascend-npus/faq.mdx`, `docs/src/snippets/configs/MiniMaxAI/minimax-m3.jsx`_

## LoRA  (7 commits)

- **2026-12-14** [`a9e0d98acd`](https://github.com/sgl-project/sglang/commit/a9e0d98acd) [#58155](https://github.com/sgl-project/sglang/pull/58155)
  [Fix] lora: Spell out `--max-running-requests` in the LoRA update test (#58155)
  _Files: `test/registered/lora/test_lora_update.py`_
- **2026-12-14** [`e62d50aa80`](https://github.com/sgl-project/sglang/commit/e62d50aa80) [#57918](https://github.com/sgl-project/sglang/pull/57918)
  [Fix] lora: Fail runtime adapter loads and unloads cleanly instead of crashing the scheduler (#57918)
  _Files: `python/sglang/srt/entrypoints/engine.py`, `python/sglang/srt/entrypoints/http_server.py`, `python/sglang/srt/lora/lora_manager.py`, `python/sglang/srt/managers/io_struct.py` _+5 more__
- **2026-12-12** [`efa49638ca`](https://github.com/sgl-project/sglang/commit/efa49638ca) [#57229](https://github.com/sgl-project/sglang/pull/57229)
  [Fix] test: Pin Rust-server mode off in the expert-LoRA launch-defaults test (#57229)
  _Files: `test/registered/unit/server_args/test_server_args.py`_
- **2026-12-11** [`5892a3c24a`](https://github.com/sgl-project/sglang/commit/5892a3c24a) [#51365](https://github.com/sgl-project/sglang/pull/51365)
  [Feat] nemotron-decision: Support LoRA adapters (#51365)
  _Files: `docs/cookbook/autoregressive/NVIDIA/Nemotron3.5-Decision.mdx`, `docs/docs/basic_usage/native_api.mdx`, `docs/docs/supported-models/decision_models.mdx`, `python/sglang/srt/entrypoints/openai/serving_decisions.py` _+12 more__
- **2026-12-09** [`3794666d3c`](https://github.com/sgl-project/sglang/commit/3794666d3c) [#52537](https://github.com/sgl-project/sglang/pull/52537)
  [Test] [NPU] rl: Phase 3 coverage for LoRA tensor loading and weight-version spans (#52537)
  _Files: `python/sglang/test/ascend/test_npu_rl_utils.py`, `test/registered/npu/rl/state_transitions/test_npu_weight_version_spans.py`, `test/registered/npu/rl/weight_transfer/test_npu_lora_load_from_tensor.py`, `test/registered/npu/rl/weight_transfer/test_npu_lora_load_from_tensor_tp2.py`_
- **2026-12-09** [`594ec7a90a`](https://github.com/sgl-project/sglang/commit/594ec7a90a) [#53170](https://github.com/sgl-project/sglang/pull/53170)
  [Refactor] scheduler: Remove load-scaled shortest-prefill-first (#53170)
  _Files: `docs/docs/advanced_features/server_arguments.mdx`, `docs/docs/supported-models/decision_models.mdx`, `python/sglang/srt/arg_groups/field_order.py`, `python/sglang/srt/arg_groups/fields/schedule.py` _+13 more__
- **2026-12-08** [`6486898fe9`](https://github.com/sgl-project/sglang/commit/6486898fe9) [#48765](https://github.com/sgl-project/sglang/pull/48765)
  [Fix] anthropic: Preserve Kimi Messages stream usage (#48765)
  _Files: `python/sglang/srt/entrypoints/anthropic/serving.py`, `python/sglang/srt/entrypoints/openai/chat_encoding_adapters.py`, `python/sglang/srt/entrypoints/openai/kimi_k3_wire.py`, `python/sglang/srt/entrypoints/openai/protocol.py` _+6 more__

## Serving / API  (7 commits)

- **2026-12-13** [`91d36adc14`](https://github.com/sgl-project/sglang/commit/91d36adc14) [#49824](https://github.com/sgl-project/sglang/pull/49824)
  [Fix] realtime: Preserve omitted transcription settings in partial updates (#49824)
  _Files: `python/sglang/srt/entrypoints/openai/realtime/session.py`, `test/registered/unit/entrypoints/openai/test_serving_transcription.py`_
- **2026-12-11** [`b8e5f29066`](https://github.com/sgl-project/sglang/commit/b8e5f29066) [#55763](https://github.com/sgl-project/sglang/pull/55763)
  [Feat] rust: Add Beam chat template renderer and reasoning parser (#55763)
  _Files: `rust/sglang-processor/README.md`, `rust/sglang-processor/src/beam_format.rs`, `rust/sglang-processor/src/lib.rs`, `rust/sglang-processor/src/openai/chat.rs` _+8 more__
- **2026-12-10** [`01d6e8e065`](https://github.com/sgl-project/sglang/commit/01d6e8e065) [#55410](https://github.com/sgl-project/sglang/pull/55410)
  [Fix] responses: Reject malformed tool arguments in caller-supplied input (#55410)
  _Files: `python/sglang/srt/entrypoints/openai/serving_responses.py`, `test/registered/unit/entrypoints/openai/test_serving_responses.py`_
- **2026-12-09** [`a1e1b3c821`](https://github.com/sgl-project/sglang/commit/a1e1b3c821) [#55910](https://github.com/sgl-project/sglang/pull/55910)
  [Fix] parser: Detect guarded thinking defaults in chat templates (#55910)
  _Files: `python/sglang/srt/parser/template_detection.py`, `test/registered/unit/entrypoints/openai/test_serving_chat.py`, `test/registered/unit/parser/test_template_manager.py`_
- **2026-12-08** [`21c8ebd146`](https://github.com/sgl-project/sglang/commit/21c8ebd146) [#56227](https://github.com/sgl-project/sglang/pull/56227)
  [Fix] test: Handle reasoning-effort alias during malformed-request collection (#56227)
  _Files: `test/registered/openai_server/validation/test_malformed_requests.py`_
- **2026-12-08** [`5bc5d37130`](https://github.com/sgl-project/sglang/commit/5bc5d37130) [#50661](https://github.com/sgl-project/sglang/pull/50661)
  [Fix] parallel_prompt_encode: fall back when post-processor lacks num_special_tokens_to_add (#50661)
  _Files: `python/sglang/srt/entrypoints/openai/parallel_prompt_encode.py`, `test/registered/unit/entrypoints/openai/test_parallel_prompt_encode.py`_
- **2026-12-08** [`c53251712e`](https://github.com/sgl-project/sglang/commit/c53251712e) [#47138](https://github.com/sgl-project/sglang/pull/47138)
  [Fix] anthropic: attach inline system messages in place to preserve prefix cache (#47138)
  _Files: `python/sglang/srt/entrypoints/anthropic/serving.py`, `sgl-router/REFERENCE.md`, `sgl-router/src/protocol/anthropic/request.rs`, `sgl-router/tests/proxy/messages_api.rs` _+1 more__

## Structured Output  (5 commits)

- **2026-12-14** [`d5e3232126`](https://github.com/sgl-project/sglang/commit/d5e3232126) [#53065](https://github.com/sgl-project/sglang/pull/53065)
  [Fix] function_call: Keep whitespace in DeepSeek DSML string arguments (#53065)
  _Files: `python/sglang/srt/function_call/deepseekv32_detector.py`, `test/registered/unit/function_call/test_deepseekv32_detector.py`, `test/registered/unit/function_call/test_deepseekv41_detector.py`_
- **2026-12-11** [`e30a82e1b3`](https://github.com/sgl-project/sglang/commit/e30a82e1b3) [#52648](https://github.com/sgl-project/sglang/pull/52648)
  [Fix] function_call: Drop Gemma 4 tool calls cut off by max_tokens (#52648)
  _Files: `python/sglang/srt/function_call/gemma4_detector.py`, `test/registered/unit/function_call/test_function_call_parser.py`_
- **2026-12-11** [`aaeeb3bf65`](https://github.com/sgl-project/sglang/commit/aaeeb3bf65) [#55284](https://github.com/sgl-project/sglang/pull/55284)
  [Fix] function_call: Flush Gemma 4 text held for a partial tool marker (#55284)
  _Files: `python/sglang/srt/function_call/gemma4_detector.py`, `test/registered/unit/function_call/test_function_call_parser.py`_
- **2026-12-10** [`cec3a490e1`](https://github.com/sgl-project/sglang/commit/cec3a490e1) [#51173](https://github.com/sgl-project/sglang/pull/51173)
  [Fix] parser: Muse structured output frames the constrained answer (Muse Glimmer, Muse Spark Open) (#51173)
  _Files: `python/sglang/srt/constrained/base_grammar_backend.py`, `python/sglang/srt/constrained/grammar_manager.py`, `python/sglang/srt/constrained/reasoner_grammar_backend.py`, `python/sglang/srt/entrypoints/openai/protocol.py` _+11 more__
- **2026-12-08** [`d89ff3ccd0`](https://github.com/sgl-project/sglang/commit/d89ff3ccd0) [#56021](https://github.com/sgl-project/sglang/pull/56021)
  [Fix] function_call: Preserve text around streamed Ling3 tool calls (#56021)
  _Files: `python/sglang/srt/function_call/ling3_detector.py`, `test/registered/unit/entrypoints/openai/test_serving_chat.py`, `test/registered/unit/function_call/test_function_call_parser.py`_

---
_Generated 2026-12-15 04:54 UTC_