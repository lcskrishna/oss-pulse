# NVIDIA/TensorRT-LLM — Weekly Change Report
**Period:** 2026-12-08 → 2026-12-15  |  **Total commits:** 306

## ✨ New Features This Week

- **2026-12-15** [#23701](https://github.com/NVIDIA/TensorRT-LLM/pull/23701) — [None][feat] Attribute reusable GPU buffers and attention workspaces in memory monitor (#23701)
- **2026-12-15** [#22450](https://github.com/NVIDIA/TensorRT-LLM/pull/22450) — [TRTLLM-17780][feat] Add MultimodalModelForCausalLM for Modeling V2 vision-language models (#22450)
- **2026-12-15** [#23768](https://github.com/NVIDIA/TensorRT-LLM/pull/23768) — [None][doc] Add ASD-STE100 writing rule to AGENTS.md (#23768)
- **2026-12-14** [#23508](https://github.com/NVIDIA/TensorRT-LLM/pull/23508) — [None][perf] CSA2 SM103: add TP8 8-head H8-MLA decode kernel and fused invRoPE+MXFP8 (#23508)
- **2026-12-14** [#23499](https://github.com/NVIDIA/TensorRT-LLM/pull/23499) — [None][perf] Speculative: add opt-in C++20 nanobind native host loops for spec sampler and PyExecutor (#23499)
- **2026-12-14** [#23730](https://github.com/NVIDIA/TensorRT-LLM/pull/23730) — [None][feat] Add online EPLB for Nemotron Shortcut (#23730)
- **2026-12-14** [#23630](https://github.com/NVIDIA/TensorRT-LLM/pull/23630) — [None][test] Enable Pyrefly missing-attribute checks in tests (#23630)
- **2026-12-14** [#22659](https://github.com/NVIDIA/TensorRT-LLM/pull/22659) — [None][feat] DeepSeek-V4.1: CSA2 PrimTS sparse MLA provider, default on SM100/SM103/SM107 (#22659)
- **2026-12-14** [#20859](https://github.com/NVIDIA/TensorRT-LLM/pull/20859) — [#20407][perf] Add optional nanobind profiler scopes (#20859)
- **2026-12-14** [#23305](https://github.com/NVIDIA/TensorRT-LLM/pull/23305) — [None][feat] Add TRTLLM_MLA_ROPE_HADAMARD to mix the MLA RoPE part of Q and K before quantization (#23305)
- _…and 76 more_

## 🔴 ROCm / AMD Spotlight

### Commits touching ROCm

- **2026-12-15** [`3248b98708`](https://github.com/NVIDIA/TensorRT-LLM/commit/3248b98708) [#23701](https://github.com/NVIDIA/TensorRT-LLM/pull/23701) — [None][feat] Attribute reusable GPU buffers and attention workspaces in memory monitor (#23701)
- **2026-12-13** [`8bc5cea524`](https://github.com/NVIDIA/TensorRT-LLM/commit/8bc5cea524) [#23657](https://github.com/NVIDIA/TensorRT-LLM/pull/23657) — [TRTLLM-18455][feat] Support prompt_embeds with generation_first disaggregated serving (#23657)
- **2026-12-11** [`586034bace`](https://github.com/NVIDIA/TensorRT-LLM/commit/586034bace) [#23120](https://github.com/NVIDIA/TensorRT-LLM/pull/23120) — [TRTLLM-18374][refactor] Complete declarative recurrent-state metadata for disaggregated serving (#23120)
- **2026-12-10** [`cc08ff285f`](https://github.com/NVIDIA/TensorRT-LLM/commit/cc08ff285f) [#23589](https://github.com/NVIDIA/TensorRT-LLM/pull/23589) — [https://nvbugs/7213447][fix] Fix NVSHMEM IBGDA device enumeration overflow in deep_ep (#23589)
- **2026-12-08** [`a4e26818cd`](https://github.com/NVIDIA/TensorRT-LLM/commit/a4e26818cd) [#23165](https://github.com/NVIDIA/TensorRT-LLM/pull/23165) — [TRTLLM-17645][feat] Guard DSpark block reuse under aggregated Helix (#23165)

### Open Issues mentioning ROCm / AMD

| # | Title | Labels | Updated |
|---|-------|--------|---------|
| [#18085](https://github.com/NVIDIA/TensorRT-LLM/issues/18085) | [RFC] DFlash2 for Qwen3.8 on consumer Blackwell: integration boundary  | Speculative Decoding | 2026-12-11 |
| [#23810](https://github.com/NVIDIA/TensorRT-LLM/issues/23810) | [Feature]: Publish Qwen4-35B-A3B as a NIM microservice and hosted API  | feature request | 2026-12-11 |
| [#23684](https://github.com/NVIDIA/TensorRT-LLM/issues/23684) | [RFC]: Plain decode step for KVCacheManagerV2 generation bookkeeping | Speculative Decoding | 2026-12-09 |
| [#23486](https://github.com/NVIDIA/TensorRT-LLM/issues/23486) | [Performance]: Skip the response wake-up when an executor delivers no  | Pytorch, General perf | 2026-12-08 |
| [#21361](https://github.com/NVIDIA/TensorRT-LLM/issues/21361) | [Performance]: Park idle MPI followers until request arrival | General perf | 2026-12-07 |
| [#17437](https://github.com/NVIDIA/TensorRT-LLM/issues/17437) | [Bug]: Interior control-token rejection can split a tool-call prelude  | Speculative Decoding | 2026-12-07 |
| [#21800](https://github.com/NVIDIA/TensorRT-LLM/issues/21800) | [Bug]: Eagle3 loads a d2t that does not match t2d without any error | Speculative Decoding | 2026-12-05 |
| [#23366](https://github.com/NVIDIA/TensorRT-LLM/issues/23366) | [Bug]: SM100 weight-only GEMM: no proxy fence between the transform wa | Customized kernels | 2026-12-04 |
| [#17665](https://github.com/NVIDIA/TensorRT-LLM/issues/17665) | [Bug]: NIXL cache-transceiver hangs forever if a single completion not | Disaggregated serving | 2026-12-02 |
| [#23161](https://github.com/NVIDIA/TensorRT-LLM/issues/23161) | Reduce per-step TorchSampler RNG staging work | Pytorch | 2026-12-01 |
| [#23075](https://github.com/NVIDIA/TensorRT-LLM/issues/23075) | [Performance] NGram drafting copies the full token history on each gen | triaged, Performance, Investigating, Speculative Decoding | 2026-11-30 |
| [#23029](https://github.com/NVIDIA/TensorRT-LLM/issues/23029) | [Bug] TorchDist subgroup broadcast/gather passes group-local root=0/ds | Scale-out, Pytorch | 2026-11-29 |
| [#22799](https://github.com/NVIDIA/TensorRT-LLM/issues/22799) | [Bug]: trtllm-gen persistent context FMHA hangs on SM103 (B300/GB300): | bug, Customized kernels | 2026-11-23 |
| [#21809](https://github.com/NVIDIA/TensorRT-LLM/issues/21809) | [Bug]: Ray orchestrator: the DeepEP buffers bootstrap from an MPI_COMM | Disaggregated serving | 2026-11-18 |
| [#22348](https://github.com/NVIDIA/TensorRT-LLM/issues/22348) | [Bug]: Pooled generation deadline heap retains granted and cancelled w | Inference runtime | 2026-11-16 |
| [#22161](https://github.com/NVIDIA/TensorRT-LLM/issues/22161) | [Bug]: Unary remote_async calls access the RPC ZeroMQ socket from the  | Inference runtime | 2026-11-12 |
| [#22112](https://github.com/NVIDIA/TensorRT-LLM/issues/22112) | [Bug]: Streamed Responses requests on gpt-oss never release their Harm | — | 2026-11-11 |
| [#22109](https://github.com/NVIDIA/TensorRT-LLM/issues/22109) | [Bug]: Responses API streaming for gpt-oss drops text and item events  | — | 2026-11-11 |
| [#21980](https://github.com/NVIDIA/TensorRT-LLM/issues/21980) | [Performance]: Avoid dense Python conversion for sparse TorchSampler l | General perf | 2026-11-10 |
| [#21903](https://github.com/NVIDIA/TensorRT-LLM/issues/21903) | [Bug]: qwen3 tool parser: strict tool calls pick the wrong function be | bug, Customized kernels | 2026-11-09 |

## Summary by Component

| Component | Commits |
|-----------|:-------:|
| CI / Infra | 55 |
| Attention | 54 |
| Executor / Runtime | 52 |
| MoE | 47 |
| Quantization | 21 |
| Other | 18 |
| Torch Path (_torch) | 16 |
| Disaggregation / KV | 14 |
| Speculative Decoding | 10 |
| Models | 7 |
| Docs / Examples | 5 |
| ROCm / AMD | 4 |
| LoRA | 2 |
| Perf | 1 |

## CI / Infra  (55 commits)

- **2026-12-15** [`e9ecd5733d`](https://github.com/NVIDIA/TensorRT-LLM/commit/e9ecd5733d) [#23999](https://github.com/NVIDIA/TensorRT-LLM/pull/23999)
  [None][test] Waive 4 failed cases for main in QA CI (#23999)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-15** [`2862311209`](https://github.com/NVIDIA/TensorRT-LLM/commit/2862311209) [#23993](https://github.com/NVIDIA/TensorRT-LLM/pull/23993)
  [None][test] Waive 1 failed cases for main in QA CI (#23993)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-15** [`28861d62bf`](https://github.com/NVIDIA/TensorRT-LLM/commit/28861d62bf)
  [None][infra] Auto-update test durations from OpenSearch (last 7 days)
  _Files: `tests/integration/defs/.test_durations`, `tests/integration/defs/.test_durations_by_stage`_
- **2026-12-15** [`7105d95d39`](https://github.com/NVIDIA/TensorRT-LLM/commit/7105d95d39) [#23990](https://github.com/NVIDIA/TensorRT-LLM/pull/23990)
  [None][test] Waive 20 failed cases for main in QA CI (#23990)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-15** [`ec338a9314`](https://github.com/NVIDIA/TensorRT-LLM/commit/ec338a9314) [#23906](https://github.com/NVIDIA/TensorRT-LLM/pull/23906)
  [None][infra] Waive 1 failed cases for main in post-merge 3126 (#23906)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-14** [`726d4ab9da`](https://github.com/NVIDIA/TensorRT-LLM/commit/726d4ab9da) [#23974](https://github.com/NVIDIA/TensorRT-LLM/pull/23974)
  [None][infra] Waive 5 failed cases for main in post-merge 3127 (#23974)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-14** [`7d05029b35`](https://github.com/NVIDIA/TensorRT-LLM/commit/7d05029b35) [#23625](https://github.com/NVIDIA/TensorRT-LLM/pull/23625)
  [None][fix] Run explicit extra stages with the source test list (#23625)
  _Files: `docs/source/developer-guide/ci-overview.md`, `jenkins/L0_Test.groovy`, `jenkins/scripts/cbts/README.md`_
- **2026-12-14** [`b54b991920`](https://github.com/NVIDIA/TensorRT-LLM/commit/b54b991920) [#23876](https://github.com/NVIDIA/TensorRT-LLM/pull/23876)
  [None][test] Remove 13 closed-bug waive entries for main (#23876)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-14** [`4dd4c676d5`](https://github.com/NVIDIA/TensorRT-LLM/commit/4dd4c676d5) [#23871](https://github.com/NVIDIA/TensorRT-LLM/pull/23871)
  [None][infra] Waive 1 failed cases for main in pre-merge 75848 (#23871)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-13** [`efb8b65206`](https://github.com/NVIDIA/TensorRT-LLM/commit/efb8b65206) [#23883](https://github.com/NVIDIA/TensorRT-LLM/pull/23883)
  [None][infra] Waive 1 failed cases for main in post-merge 3125 (#23883)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-13** [`64836d7994`](https://github.com/NVIDIA/TensorRT-LLM/commit/64836d7994)
  [None][infra] Auto-update test durations from OpenSearch (last 7 days)
  _Files: `tests/integration/defs/.test_durations`_
- **2026-12-12** [`055b0a2abe`](https://github.com/NVIDIA/TensorRT-LLM/commit/055b0a2abe) [#23844](https://github.com/NVIDIA/TensorRT-LLM/pull/23844)
  [None][infra] Waive 1 failed cases for main in post-merge 3121 (#23844)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-11** [`a09c03e270`](https://github.com/NVIDIA/TensorRT-LLM/commit/a09c03e270) [#23827](https://github.com/NVIDIA/TensorRT-LLM/pull/23827)
  [None][infra] Re-enable A100X-PackageSanityCheck-PY312-UB2404 (#23827)
  _Files: `jenkins/config/maintenance_stages.txt`_
- **2026-12-11** [`d0f3ddebd8`](https://github.com/NVIDIA/TensorRT-LLM/commit/d0f3ddebd8) [#23397](https://github.com/NVIDIA/TensorRT-LLM/pull/23397)
  [https://nvbugs/6929768][fix] unwaive A10/unittest/scripts (#23397)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-11** [`65c427b7af`](https://github.com/NVIDIA/TensorRT-LLM/commit/65c427b7af) [#23826](https://github.com/NVIDIA/TensorRT-LLM/pull/23826)
  [None][infra] Waive 2 failed cases for main in post-merge 3120 (#23826)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-11** [`5d2c44a1e8`](https://github.com/NVIDIA/TensorRT-LLM/commit/5d2c44a1e8) [#23495](https://github.com/NVIDIA/TensorRT-LLM/pull/23495)
  [None][test] Reduce VisualGen pre-merge CI GPU hours via multi-GPU right-sizing and post-merge moves (#23495)
  _Files: `jenkins/L0_Test.groovy`, `tests/integration/test_lists/test-db/l0_a100.yml`, `tests/integration/test_lists/test-db/l0_b200.yml`, `tests/integration/test_lists/test-db/l0_b300.yml` _+5 more__
- **2026-12-11** [`49a531dd92`](https://github.com/NVIDIA/TensorRT-LLM/commit/49a531dd92) [#23802](https://github.com/NVIDIA/TensorRT-LLM/pull/23802)
  [https://nvbugs/7235315][infra] Temporarily waive the VisualGen CBTS selection regression (#23802)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-11** [`b2366cf988`](https://github.com/NVIDIA/TensorRT-LLM/commit/b2366cf988) [#23569](https://github.com/NVIDIA/TensorRT-LLM/pull/23569)
  [None][infra] Move test_watermark_spec from B200 to L40S pre-merge (#23569)
  _Files: `tests/integration/test_lists/test-db/l0_b200.yml`, `tests/integration/test_lists/test-db/l0_l40s.yml`_
- **2026-12-11** [`f15d516ed6`](https://github.com/NVIDIA/TensorRT-LLM/commit/f15d516ed6) [#22945](https://github.com/NVIDIA/TensorRT-LLM/pull/22945)
  [TRTLLMINF-620][fix] Preserve CI execution failures and final Slurm results (#22945)
  _Files: `jenkins/L0_Test.groovy`, `jenkins/scripts/ci_test_runner/execution.py`, `tests/unittest/scripts/test_slurm_install.py`_
- **2026-12-11** [`90794f90e2`](https://github.com/NVIDIA/TensorRT-LLM/commit/90794f90e2) [#23770](https://github.com/NVIDIA/TensorRT-LLM/pull/23770)
  [https://nvbugs/7201727][fix] Unwaive A100 test_minimal_instances[etcd-round_robin] (#23770)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-11** [`40cb27d7d4`](https://github.com/NVIDIA/TensorRT-LLM/commit/40cb27d7d4) [#23624](https://github.com/NVIDIA/TensorRT-LLM/pull/23624)
  [None][fix] Select CBTS tests importing changed test modules (#23624)
  _Files: `jenkins/scripts/cbts/cbts/repository_reference.py`, `jenkins/scripts/cbts/cbts/rules/README.md`, `jenkins/scripts/cbts/cbts/rules/tests_def.py`, `tests/unittest/scripts/cbts/test_tests_def.py`_
- **2026-12-11** [`3775786b91`](https://github.com/NVIDIA/TensorRT-LLM/commit/3775786b91) [#23763](https://github.com/NVIDIA/TensorRT-LLM/pull/23763)
  [https://nvbugs/7201731][fix] Unwaive A100 test_service_discovery[etcd-round_robin] (#23763)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-11** [`8260efb8ad`](https://github.com/NVIDIA/TensorRT-LLM/commit/8260efb8ad)
  [None][infra] Auto-update test durations from OpenSearch (last 7 days)
  _Files: `tests/integration/defs/.test_durations`_
- **2026-12-11** [`7d8a361237`](https://github.com/NVIDIA/TensorRT-LLM/commit/7d8a361237) [#22239](https://github.com/NVIDIA/TensorRT-LLM/pull/22239)
  [TRTLLMINF-631][fix] Keep Jenkins helper state in its intended scope (#22239)
  _Files: `jenkins/L0_MergeRequest.groovy`, `jenkins/L0_Test.groovy`_
- **2026-12-10** [`0fba1db7c4`](https://github.com/NVIDIA/TensorRT-LLM/commit/0fba1db7c4) [#23607](https://github.com/NVIDIA/TensorRT-LLM/pull/23607)
  [TRTLLMINF-691][fix] Backport UCX netlink dump-end fix for Linux 5.15.212+ (#23607)
  _Files: `.gitignore`, `docker/common/install_ucx.sh`, `docker/common/ucx-netlink-dump-end.patch`, `jenkins/current_image_tags.properties`_
- **2026-12-10** [`8a132ba8e3`](https://github.com/NVIDIA/TensorRT-LLM/commit/8a132ba8e3) [#23704](https://github.com/NVIDIA/TensorRT-LLM/pull/23704)
  [https://nvbugs/7146260][fix] Export PIP_INDEX_URL in Slurm sbatch and fat-container builds (#23704)
  _Files: `.github/workflows/precommit-check.yml`, `jenkins/L0_Test.groovy`, `jenkins/scripts/fat_build_inline.sh`, `tests/unittest/scripts/test_l0_fat_build_pip_index.groovy` _+1 more__
- **2026-12-10** [`b6aeaad856`](https://github.com/NVIDIA/TensorRT-LLM/commit/b6aeaad856) [#23725](https://github.com/NVIDIA/TensorRT-LLM/pull/23725)
  [None][infra] Temporarily skip A100X-PackageSanityCheck-PY312-UB2404 (#23725)
  _Files: `jenkins/config/maintenance_stages.txt`_
- **2026-12-10** [`6f69153888`](https://github.com/NVIDIA/TensorRT-LLM/commit/6f69153888) [#23542](https://github.com/NVIDIA/TensorRT-LLM/pull/23542)
  [None][test] Waive 4 failed cases for main in QA CI (#23542)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-10** [`32e286bdc8`](https://github.com/NVIDIA/TensorRT-LLM/commit/32e286bdc8) [#23697](https://github.com/NVIDIA/TensorRT-LLM/pull/23697)
  [None][infra] Waive 10 failed cases for main in post-merge 3117 (#23697)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-10** [`7555a4412a`](https://github.com/NVIDIA/TensorRT-LLM/commit/7555a4412a) [#23696](https://github.com/NVIDIA/TensorRT-LLM/pull/23696)
  [None][infra] Add blossom-ci authorized users (#23696)
  _Files: `.github/workflows/blossom-ci.yml`_
- **2026-12-09** [`58f7b35634`](https://github.com/NVIDIA/TensorRT-LLM/commit/58f7b35634) [#23672](https://github.com/NVIDIA/TensorRT-LLM/pull/23672)
  [TRTLLM-18627][fix] Explicitly install python3-dev for package sanity checks (#23672)
  _Files: `docs/source/installation/installation-guide.md`, `jenkins/L0_Test.groovy`, `jenkins/config/maintenance_stages.txt`, `tests/unittest/check_pip_install.py` _+1 more__
- **2026-12-09** [`10f0bcb8d3`](https://github.com/NVIDIA/TensorRT-LLM/commit/10f0bcb8d3) [#23674](https://github.com/NVIDIA/TensorRT-LLM/pull/23674)
  [None][infra] Temporarily add A10-PackageSanityCheck-PY314-UB2604 to maintenance list (#23674)
  _Files: `jenkins/config/maintenance_stages.txt`_
- **2026-12-09** [`b12f0a1e95`](https://github.com/NVIDIA/TensorRT-LLM/commit/b12f0a1e95) [#23588](https://github.com/NVIDIA/TensorRT-LLM/pull/23588)
  [None][test] Cut Modeling V2 pre-merge time: B300 workers and x86_64-only CPU tests (#23588)
  _Files: `jenkins/scripts/cbts/cbts/blocks.py`, `tests/integration/defs/agg_unit_mem_df.csv`, `tests/integration/test_lists/test-db/l0_cpu.yml`, `tests/unittest/scripts/cbts/test_blocks.py` _+2 more__
- **2026-12-09** [`c43c18a356`](https://github.com/NVIDIA/TensorRT-LLM/commit/c43c18a356) [#23651](https://github.com/NVIDIA/TensorRT-LLM/pull/23651)
  [None][infra] Restore DGX B200 CI stages after maintenance (#23651)
  _Files: `jenkins/config/maintenance_stages.txt`_
- **2026-12-09** [`9a00517621`](https://github.com/NVIDIA/TensorRT-LLM/commit/9a00517621) [#23648](https://github.com/NVIDIA/TensorRT-LLM/pull/23648)
  [None][test] Waive 2 failed cases for main in QA CI (#23648)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-09** [`859d27edc7`](https://github.com/NVIDIA/TensorRT-LLM/commit/859d27edc7) [#23618](https://github.com/NVIDIA/TensorRT-LLM/pull/23618)
  [None][test] Move three multimodal accuracy tests to post-merge CI (#23618)
  _Files: `tests/integration/test_lists/test-db/l0_b200.yml`, `tests/integration/test_lists/test-db/l0_h100.yml`_
- **2026-12-09** [`b9e5f50490`](https://github.com/NVIDIA/TensorRT-LLM/commit/b9e5f50490) [#23641](https://github.com/NVIDIA/TensorRT-LLM/pull/23641)
  [None][test] Waive 5 failed cases for main in QA CI (#23641)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-09** [`c0395fd0de`](https://github.com/NVIDIA/TensorRT-LLM/commit/c0395fd0de) [#21009](https://github.com/NVIDIA/TensorRT-LLM/pull/21009)
  [TRTLLMINF-400][infra] Refresh TOT waives from OpenDB before final test failure (#21009)
  _Files: `jenkins/L0_MergeRequest.groovy`, `jenkins/L0_Test.groovy`, `jenkins/scripts/open_search_db.py`, `jenkins/scripts/refresh_test_waives.py` _+7 more__
- **2026-12-09** [`233444b1d3`](https://github.com/NVIDIA/TensorRT-LLM/commit/233444b1d3) [#23617](https://github.com/NVIDIA/TensorRT-LLM/pull/23617)
  [https://nvbugs/7163050][fix] Unwaive MiniMax-H3 sleep test on B200 (#23617)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-09** [`6286ddd8a9`](https://github.com/NVIDIA/TensorRT-LLM/commit/6286ddd8a9)
  [None][infra] Auto-update test durations from OpenSearch (last 7 days)
  _Files: `tests/integration/defs/.test_durations`_
- **2026-12-09** [`3306f067e9`](https://github.com/NVIDIA/TensorRT-LLM/commit/3306f067e9) [#23545](https://github.com/NVIDIA/TensorRT-LLM/pull/23545)
  [None][infra] Start the fat sqsh builder early and batch Slurm shard uploads (#23545)
  _Files: `jenkins/L0_Test.groovy`, `jenkins/scripts/prepare_container.sh`, `tests/unittest/scripts/test_prepare_container.py`, `tests/unittest/scripts/test_slurm_install.py`_
- **2026-12-08** [`60c9578a8a`](https://github.com/NVIDIA/TensorRT-LLM/commit/60c9578a8a) [#22861](https://github.com/NVIDIA/TensorRT-LLM/pull/22861)
  [None][infra] Mark reported vulnerability when running nightly PLC pipeline (#22861)
  _Files: `jenkins/scripts/pulse_in_pipeline_scanning/main.py`, `jenkins/scripts/pulse_in_pipeline_scanning/submit_report.py`, `jenkins/scripts/pulse_in_pipeline_scanning/utils/es.py`_
- **2026-12-08** [`ab756087a0`](https://github.com/NVIDIA/TensorRT-LLM/commit/ab756087a0) [#23603](https://github.com/NVIDIA/TensorRT-LLM/pull/23603)
  [None][infra] Restore UB2404 PackageSanityCheck stages on A100X and GH200 (#23603)
  _Files: `jenkins/config/maintenance_stages.txt`_
- **2026-12-08** [`9958f41c11`](https://github.com/NVIDIA/TensorRT-LLM/commit/9958f41c11) [#23281](https://github.com/NVIDIA/TensorRT-LLM/pull/23281)
  [None][infra] make full CBTS HTML reports opt-in (#23281)
  _Files: `jenkins/AGENTS.md`, `jenkins/L0_MergeRequest.groovy`, `jenkins/scripts/cbts/cbts/command/coverage/collection/pystart_report.py`, `jenkins/scripts/cbts/cbts/coverage/collection/COLLECTION.md` _+2 more__
- **2026-12-08** [`5798fcddae`](https://github.com/NVIDIA/TensorRT-LLM/commit/5798fcddae) [#23601](https://github.com/NVIDIA/TensorRT-LLM/pull/23601)
  [None][infra] Waive 4 failed cases for main in post-merge 3114 (#23601)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-08** [`11a24fdfce`](https://github.com/NVIDIA/TensorRT-LLM/commit/11a24fdfce) [#23382](https://github.com/NVIDIA/TensorRT-LLM/pull/23382)
  [None][infra] Cut pre-merge setup and build time; drop unused requirements (#23382)
  _Files: `cpp/cmake/modules/tllm_cubin_archive.cmake`, `cpp/cmake/modules/tllm_extract_cubins.cmake`, `jenkins/Build.groovy`, `jenkins/L0_MergeRequest.groovy` _+12 more__
- **2026-12-08** [`e71a7a5448`](https://github.com/NVIDIA/TensorRT-LLM/commit/e71a7a5448) [#22964](https://github.com/NVIDIA/TensorRT-LLM/pull/22964)
  [None][doc] Add KVCacheManagerV2 tech blog (#22964)
  _Files: `README.md`, `docs/source/blogs/media/tech_blog35_elastic_pools_vmm.png`, `docs/source/blogs/media/tech_blog35_lifecycle_coalescing.png`, `docs/source/blogs/media/tech_blog35_one_tree_many_lifecycles.png` _+3 more__
- **2026-12-08** [`78f423775b`](https://github.com/NVIDIA/TensorRT-LLM/commit/78f423775b) [#23551](https://github.com/NVIDIA/TensorRT-LLM/pull/23551)
  [None][infra] Skip DGX B200 stages for NSC-SVG maintenance and UB2404 PackageSanityCheck on A100X/GH200 (#23551)
  _Files: `jenkins/config/maintenance_stages.txt`_
- **2026-12-08** [`aa035edd45`](https://github.com/NVIDIA/TensorRT-LLM/commit/aa035edd45) [#23554](https://github.com/NVIDIA/TensorRT-LLM/pull/23554)
  [None][fix] Match CBTS waives per test list (#23554)
  _Files: `jenkins/scripts/cbts/README.md`, `jenkins/scripts/cbts/cbts/blocks.py`, `jenkins/scripts/cbts/cbts/rules/README.md`, `jenkins/scripts/cbts/cbts/rules/_helpers.py` _+2 more__
- **2026-12-08** [`b9bb71fe10`](https://github.com/NVIDIA/TensorRT-LLM/commit/b9bb71fe10) [#23358](https://github.com/NVIDIA/TensorRT-LLM/pull/23358)
  [TRTLLMINF-682][infra] Emit and upload structured CI phase timelines (#23358)
  _Files: `jenkins/L0_Test.groovy`, `jenkins/scripts/open_search_db.py`, `jenkins/scripts/phase_timeline.py`, `jenkins/scripts/slurm_install.sh` _+3 more__
- **2026-12-08** [`7eb8d7caff`](https://github.com/NVIDIA/TensorRT-LLM/commit/7eb8d7caff) [#23334](https://github.com/NVIDIA/TensorRT-LLM/pull/23334)
  [TRTLLMINF-573][infra] Add the Python 3.14 wheel build and its Ubuntu 26.04 check (#23334)
  _Files: `README.md`, `docker/Makefile`, `docker/README.md`, `docker/common/install_mpi4py.sh` _+10 more__
- **2026-12-08** [`04ada4d5de`](https://github.com/NVIDIA/TensorRT-LLM/commit/04ada4d5de) [#23548](https://github.com/NVIDIA/TensorRT-LLM/pull/23548)
  [None][test] Waive 4 failed cases for main in QA CI (#23548)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-08** [`7f72ec24b1`](https://github.com/NVIDIA/TensorRT-LLM/commit/7f72ec24b1) [#23541](https://github.com/NVIDIA/TensorRT-LLM/pull/23541)
  [None][test] Waive 13 failed cases for main in QA CI (#23541)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-08** [`0a3978b749`](https://github.com/NVIDIA/TensorRT-LLM/commit/0a3978b749) [#23436](https://github.com/NVIDIA/TensorRT-LLM/pull/23436)
  [https://nvbugs/7039506][fix] Restore CSA2 fused index-Q graph coverage (#23436)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-08** [`982052a5f5`](https://github.com/NVIDIA/TensorRT-LLM/commit/982052a5f5) [#23526](https://github.com/NVIDIA/TensorRT-LLM/pull/23526)
  [None][infra] Switch trt-test-db PyPI index to artifactory.nvidia.com (#23526)
  _Files: `jenkins/L0_Test.groovy`, `tests/integration/test_lists/test-db/README.md`_

## Attention  (54 commits)

- **2026-12-15** [`9167941e03`](https://github.com/NVIDIA/TensorRT-LLM/commit/9167941e03) [#23848](https://github.com/NVIDIA/TensorRT-LLM/pull/23848)
  [None][perf] MiniMax-H3: peer-write Ulysses exchange and rank-local projections (#23848)
  _Files: `tensorrt_llm/_torch/visual_gen/modeling_v2/catalog/attention/flash_attention_4.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/catalog/comm/__init__.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/catalog/comm/ulysses_peer_write.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/README.md` _+29 more__
- **2026-12-14** [`5c3a6db54e`](https://github.com/NVIDIA/TensorRT-LLM/commit/5c3a6db54e) [#23509](https://github.com/NVIDIA/TensorRT-LLM/pull/23509)
  [None][perf] CSA2 SM103: add prefix gather, worklist shared staging and gather-RMSNorm kernels (#23509)
  _Files: `.github/CODEOWNERS`, `cpp/tensorrt_llm/kernels/csa2Sm103Kernels/CMakeLists.txt`, `cpp/tensorrt_llm/kernels/csa2Sm103Kernels/csa2AuxSm103.cu`, `cpp/tensorrt_llm/kernels/csa2Sm103Kernels/csa2Sm103Kernels.h` _+10 more__
- **2026-12-14** [`743362fa30`](https://github.com/NVIDIA/TensorRT-LLM/commit/743362fa30) [#23536](https://github.com/NVIDIA/TensorRT-LLM/pull/23536)
  [None][perf] Group FP8 Qwen3.8 verify rows in mixed prefill and verify steps (#23536)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/qwen3_8_flash_next_fp8__sm_10x__default/modeling.py`, `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/qwen3_8_flash_next_fp8__sm_10x__default/ops/attention/qsa_sparse_gqa_grouped_cute__decode.py`, `tests/unittest/_torch/modeling_v2/models/qwen4_exp/qwen3_8_flash_next_fp8__sm_10x__default/test_attention_ops.py`_
- **2026-12-14** [`0b9a019d49`](https://github.com/NVIDIA/TensorRT-LLM/commit/0b9a019d49) [#23532](https://github.com/NVIDIA/TensorRT-LLM/pull/23532)
  [None][perf] Cache Qwen3.8 vision rotary tables per image grid (#23532)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/qwen3_8_flash_next_fp8__sm_10x__default/ops/attention/vision_rope_2d_packed_qk.py`, `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/qwen3_8_flash_next_fp8__sm_10x__default/vision.py`, `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/qwen3_8_flash_next_nvfp4__sm_10x__default/ops/attention/vision_rope_2d_packed_qk.py`, `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/qwen3_8_flash_next_nvfp4__sm_10x__default/vision.py` _+3 more__
- **2026-12-14** [`1c5aa37d45`](https://github.com/NVIDIA/TensorRT-LLM/commit/1c5aa37d45) [#23508](https://github.com/NVIDIA/TensorRT-LLM/pull/23508)
  [None][perf] CSA2 SM103: add TP8 8-head H8-MLA decode kernel and fused invRoPE+MXFP8 (#23508)
  _Files: `cpp/tensorrt_llm/CMakeLists.txt`, `cpp/tensorrt_llm/kernels/CMakeLists.txt`, `cpp/tensorrt_llm/kernels/csa2Sm103Kernels/CMakeLists.txt`, `cpp/tensorrt_llm/kernels/csa2Sm103Kernels/csa2H8MlaSm103.cu` _+11 more__
- **2026-12-14** [`174c559f3c`](https://github.com/NVIDIA/TensorRT-LLM/commit/174c559f3c) [#23202](https://github.com/NVIDIA/TensorRT-LLM/pull/23202)
  [TRTLLM-18101][perf] PrimTS: faster SM107 FP8 MLA context and LSE merge (#23202)
  _Files: `cpp/tensorrt_llm/kernels/mlaChunkedPrefill.cu`, `tensorrt_llm/_torch/attention/backends/fmha/prims_ts.py`, `tensorrt_llm/_torch/attention/backends/fmha/prims_ts_mla_warmup.py`, `tests/integration/test_lists/test-db/l0_gr100.yml` _+5 more__
- **2026-12-14** [`37895f04cc`](https://github.com/NVIDIA/TensorRT-LLM/commit/37895f04cc) [#23288](https://github.com/NVIDIA/TensorRT-LLM/pull/23288)
  [TRTLLM-18373][refactor] Accept resolved MambaStateLayout in V2 recurrent cache manager and cache RecurrentStateSpec on ModelConfig (#23288)
  _Files: `docs/source/deployment-guide/deployment-guide-for-glm-5.3-flash-on-trtllm.md`, `tensorrt_llm/_torch/attention/backends/sparse/glm_kpool/cache_manager.py`, `tensorrt_llm/_torch/model_config.py`, `tensorrt_llm/_torch/modeling_v2/_router_index.py` _+31 more__
- **2026-12-14** [`ea9898d8ef`](https://github.com/NVIDIA/TensorRT-LLM/commit/ea9898d8ef) [#23779](https://github.com/NVIDIA/TensorRT-LLM/pull/23779)
  [None][perf] DeepSeek-V4.1: use denser window-parameterized DecoderPassGraph buckets to reduce padding waste (#23779)
  _Files: `docs/source/features/torch_compile_and_piecewise_cuda_graph.md`, `tensorrt_llm/_torch/configs/deepseek_v41.py`, `tensorrt_llm/_torch/modeling_v2/models/deepseek_v41/flash_nvfp4__sm_103__dep2/prefill_graphs.py`, `tensorrt_llm/_torch/models/deepseekv41_decoder_graph.py` _+1 more__
- **2026-12-14** [`d026f8a9de`](https://github.com/NVIDIA/TensorRT-LLM/commit/d026f8a9de) [#23778](https://github.com/NVIDIA/TensorRT-LLM/pull/23778)
  [None][chore] Compile DSv4 dynamic sparse MLA SwapsMmaAb FMHA kernels with NVRTC instead of cubins (#23778)
- **2026-12-13** [`f6fe7abaca`](https://github.com/NVIDIA/TensorRT-LLM/commit/f6fe7abaca) [#23850](https://github.com/NVIDIA/TensorRT-LLM/pull/23850)
  [https://nvbugs/7216063][fix] Suppress trtllm-gen FMHA GenLog info stdout on precompiled cubin paths (#23850)
  _Files: `cpp/tensorrt_llm/kernels/trtllmGenKernels/fmha/fmhaKernels.h`, `tests/unittest/_torch/attention/test_fmha_paged_context_fp8.py`_
- **2026-12-13** [`81433059e1`](https://github.com/NVIDIA/TensorRT-LLM/commit/81433059e1) [#23750](https://github.com/NVIDIA/TensorRT-LLM/pull/23750)
  [None][feat] separate K/V length, grouped K/V heads, and cross-attention routing for DeCo-Attention (#23750)
  _Files: `docs/source/features/visualgen-quantized-attention.md`, `tensorrt_llm/_torch/visual_gen/attention/attention.py`, `tensorrt_llm/_torch/visual_gen/attention/backends/cute_dsl/deco.py`, `tensorrt_llm/_torch/visual_gen/cute_dsl_kernels/blackwell/deco_attention/README.md` _+33 more__
- **2026-12-13** [`94bb5e0b16`](https://github.com/NVIDIA/TensorRT-LLM/commit/94bb5e0b16) [#22907](https://github.com/NVIDIA/TensorRT-LLM/pull/22907)
  [None][feat] Add Cosmos3 Nano Sim Bimanual: chunked causal video generation driven by an action trajectory (#22907)
  _Files: `docs/source/models/supported-models.md`, `docs/source/models/visual-generation.md`, `examples/visual_gen/configs/cosmos3-nano-sim-1gpu.yaml`, `examples/visual_gen/models/cosmos3/README.md` _+39 more__
- **2026-12-12** [`d420e3d964`](https://github.com/NVIDIA/TensorRT-LLM/commit/d420e3d964) [#23845](https://github.com/NVIDIA/TensorRT-LLM/pull/23845)
  [None][perf] MiniMax-H3: FA4 tail split, gate_up work slots, per-request row-timestep plan (#23845)
  _Files: `tensorrt_llm/_torch/visual_gen/modeling_v2/catalog/attention/flash_attention_4.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/README.md`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/transformer.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/kernels/ffn_swiglu_cute.py` _+7 more__
- **2026-12-12** [`63b4f8a794`](https://github.com/NVIDIA/TensorRT-LLM/commit/63b4f8a794) [#23578](https://github.com/NVIDIA/TensorRT-LLM/pull/23578)
  [None][chore] Refresh PrimTS source onto FlashInfer main (2026-12-08) (#23578)
- **2026-12-12** [`81da1522e9`](https://github.com/NVIDIA/TensorRT-LLM/commit/81da1522e9) [#23274](https://github.com/NVIDIA/TensorRT-LLM/pull/23274)
  [https://nvbugs/7135737][fix] Select the MiniMax-M3.1 fc-shard cuBLASLt config per device (#23274)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/minimax_m3/csrc/m31/fcShardGemmOp.cpp`, `tensorrt_llm/_torch/modeling_v2/models/minimax_m3/fake_ops.py`, `tensorrt_llm/_torch/modeling_v2/models/minimax_m3/minimax_m3_1_flash_nvfp4__sm_107__tp2/dspark.py`, `tensorrt_llm/_torch/modeling_v2/models/minimax_m3/minimax_m3_1_flash_nvfp4__sm_107__tp2/ops/gemm/m31_fc_shard.py` _+5 more__
- **2026-12-12** [`b6565969e2`](https://github.com/NVIDIA/TensorRT-LLM/commit/b6565969e2) [#23662](https://github.com/NVIDIA/TensorRT-LLM/pull/23662)
  [None][feat] Support MXFP8 QK and 256-channel NVFP4 compensation on Blackwell for DeCo-Attention (#23662)
  _Files: `docs/source/features/visualgen-quantized-attention.md`, `tensorrt_llm/_torch/visual_gen/attention/backends/cute_dsl/deco.py`, `tensorrt_llm/_torch/visual_gen/cute_dsl_kernels/blackwell/deco_attention/README.md`, `tensorrt_llm/_torch/visual_gen/cute_dsl_kernels/blackwell/deco_attention/__init__.py` _+38 more__
- **2026-12-11** [`4b604a2ad7`](https://github.com/NVIDIA/TensorRT-LLM/commit/4b604a2ad7) [#23751](https://github.com/NVIDIA/TensorRT-LLM/pull/23751)
  [None][feat] Support new TP layouts for K3.1 (#23751)
  _Files: `docs/source/deployment-guide/deployment-guide-for-kimi-k3.1-pro-on-trtllm.md`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kimi_k31_pro_mxfp4__sm_10x__default/modeling.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/ops/attention/dspark_window.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/ops/spec/dspark_drafter.py` _+4 more__
- **2026-12-11** [`4e0acbd8ba`](https://github.com/NVIDIA/TensorRT-LLM/commit/4e0acbd8ba) [#23801](https://github.com/NVIDIA/TensorRT-LLM/pull/23801)
  [https://nvbugs/6858490][fix] Reject unsupported LoRA configurations at model load time (#23801)
  _Files: `tensorrt_llm/_torch/attention/attention.py`, `tensorrt_llm/_torch/attention/backends/sparse/qsa/module.py`, `tensorrt_llm/_torch/models/modeling_exaone4.py`, `tensorrt_llm/_torch/models/modeling_nemotron_nas.py` _+1 more__
- **2026-12-11** [`6ff49592bb`](https://github.com/NVIDIA/TensorRT-LLM/commit/6ff49592bb) [#23544](https://github.com/NVIDIA/TensorRT-LLM/pull/23544)
  [TRTLLM-17994][fix] Muse Spark Open: pass the drafter's inputs through the multimodal wrapper and opt into breakable prefill graphs (#23544)
  _Files: `docs/source/deployment-guide/deployment-guide-for-musespark-open-on-trtllm.md`, `examples/musespark_open/spec_dflash.yaml`, `tensorrt_llm/_torch/models/modeling_musespark_open_omni.py`, `tensorrt_llm/_torch/models/musespark_open_vision.py` _+3 more__
- **2026-12-11** [`093d544f0b`](https://github.com/NVIDIA/TensorRT-LLM/commit/093d544f0b) [#23732](https://github.com/NVIDIA/TensorRT-LLM/pull/23732)
  [None][test] Add DeepSeek-V4.1-Flash NVFP4 AgentX Pareto perf-sanity cases (#23732)
  _Files: `jenkins/L0_Test.groovy`, `tests/integration/defs/perf/test_perf_sanity.py`, `tests/integration/test_lists/test-db/l0_gb300_multi_nodes_perf_sanity.yml`, `tests/scripts/perf-sanity/disaggregated/gb300_deepseek-v41-flash-fp4-dspark_agentx_con7000_ctx5_dep2_gen1_dep8_eplb384_dspark3_ccb-NIXL.yaml` _+2 more__
- **2026-12-11** [`395d29c789`](https://github.com/NVIDIA/TensorRT-LLM/commit/395d29c789) [#23028](https://github.com/NVIDIA/TensorRT-LLM/pull/23028)
  [https://nvbugs/7126655][fix] Use requested attention-DP mode for DSpark broadcasts (#23028)
  _Files: `tensorrt_llm/_torch/distributed/communicator.py`, `tensorrt_llm/_torch/pyexecutor/py_executor.py`, `tensorrt_llm/_torch/pyexecutor/scheduler/adp_router.py`, `tests/unittest/_torch/pyexecutor/test_kvcache_aware_router.py` _+2 more__
- **2026-12-11** [`5c51d1e405`](https://github.com/NVIDIA/TensorRT-LLM/commit/5c51d1e405) [#23372](https://github.com/NVIDIA/TensorRT-LLM/pull/23372)
  [None][perf] Expand KVCacheManagerV2 in place after warmup estimation (#23372)
  _Files: `tensorrt_llm/_torch/attention/backends/fmha/beam_shared_prefix.py`, `tensorrt_llm/_torch/attention/backends/fmha/flash_attn4_generation.py`, `tensorrt_llm/_torch/attention/backends/fmha/sampling_shared_prefix.py`, `tensorrt_llm/_torch/pyexecutor/_util.py` _+6 more__
- **2026-12-11** [`b0c01c9fa2`](https://github.com/NVIDIA/TensorRT-LLM/commit/b0c01c9fa2) [#23713](https://github.com/NVIDIA/TensorRT-LLM/pull/23713)
  [None][refactor] Introduce typed H3AttentionRuntime with cleanup and bounded workspace LRU (#23713)
  _Files: `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/attention.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/attention_adapters/__init__.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/attention_adapters/base.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/attention_adapters/block_sparse.py` _+28 more__
- **2026-12-11** [`c0eebde25e`](https://github.com/NVIDIA/TensorRT-LLM/commit/c0eebde25e) [#23605](https://github.com/NVIDIA/TensorRT-LLM/pull/23605)
  [TRTLLMINF-122][infra] Migrate Ampere L0 test stages to AIHub A100 SLURM sbatch (#23605)
  _Files: `cpp/tests/unit_tests/executor/transferAgentTest.cpp`, `docs/source/developer-guide/ci-overview.md`, `jenkins/L0_Test.groovy`, `jenkins/scripts/fat_build_inline.sh` _+17 more__
- **2026-12-11** [`24bc9de946`](https://github.com/NVIDIA/TensorRT-LLM/commit/24bc9de946) [#23635](https://github.com/NVIDIA/TensorRT-LLM/pull/23635)
  [TRTLLM-18344][test] Add Muse Spark Open two-node stress coverage (#23635)
  _Files: `tests/integration/defs/stress_test/disaggregated/configs/deepseek_v41_flash_1p1d_dep4.yaml`, `tests/integration/defs/stress_test/disaggregated/configs/glm_53_flash_1p1d_dep4.yaml`, `tests/integration/defs/stress_test/disaggregated/configs/muse_spark_open_1p1d_tp4_ep4.yaml`, `tests/integration/defs/stress_test/disaggregated/test_multinode.py` _+1 more__
- **2026-12-11** [`cd49dcbf44`](https://github.com/NVIDIA/TensorRT-LLM/commit/cd49dcbf44) [#22263](https://github.com/NVIDIA/TensorRT-LLM/pull/22263)
  [None][feat] Mass merge back MiniMax-M3.1-Flash runtime optimizations for Rubin (SM107) (#22263)
- **2026-12-10** [`55d6e25e3c`](https://github.com/NVIDIA/TensorRT-LLM/commit/55d6e25e3c) [#23237](https://github.com/NVIDIA/TensorRT-LLM/pull/23237)
  [TRTLLM-18406][feat] Support dspark for Kimi K3.1 Pro (#23237)
  _Files: `docs/source/deployment-guide/deployment-guide-for-kimi-k3.1-pro-on-trtllm.md`, `docs/source/models/supported-models.md`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kimi_k31_pro_mxfp4__sm_10x__default/modeling.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/ops/attention/dspark_window.py` _+12 more__
- **2026-12-10** [`ecf07365d1`](https://github.com/NVIDIA/TensorRT-LLM/commit/ecf07365d1) [#22722](https://github.com/NVIDIA/TensorRT-LLM/pull/22722)
  [TRTLLM-18133][feat] Chunk contexts at the snapshot points of any recurrent-state KV cache manager (#22722)
  _Files: `tensorrt_llm/_torch/pyexecutor/kv_cache/kv_cache_manager_v2.py`, `tensorrt_llm/_torch/pyexecutor/kv_cache/mamba_cache_manager/RECURRENT_STATE_DEVELOPER_GUIDE.md`, `tensorrt_llm/_torch/pyexecutor/kv_cache/mamba_cache_manager/mamba_cache_manager_v2.py`, `tensorrt_llm/_torch/pyexecutor/py_executor_creator.py` _+3 more__
- **2026-12-10** [`016715b075`](https://github.com/NVIDIA/TensorRT-LLM/commit/016715b075) [#23710](https://github.com/NVIDIA/TensorRT-LLM/pull/23710)
  [None][refactor] Clean up MiniMax-H3 V2 fusion boundaries, global failure latches, and hot-path SM checks (#23710)
  _Files: `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/attention_adapters/prims_routed.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/attention_adapters/trtllm_common.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/mlp.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/transformer.py` _+16 more__
- **2026-12-10** [`eb97a62e3a`](https://github.com/NVIDIA/TensorRT-LLM/commit/eb97a62e3a) [#23543](https://github.com/NVIDIA/TensorRT-LLM/pull/23543)
  [None][test] Trim duplicated and dead pre-merge test entries (#23543)
  _Files: `tests/integration/defs/agg_unit_mem_df.csv`, `tests/integration/defs/test_e2e.py`, `tests/integration/test_lists/test-db/l0_a10.yml`, `tests/integration/test_lists/test-db/l0_a30.yml` _+10 more__
- **2026-12-10** [`e3efcc30c3`](https://github.com/NVIDIA/TensorRT-LLM/commit/e3efcc30c3) [#23303](https://github.com/NVIDIA/TensorRT-LLM/pull/23303)
  [None][perf] Blackwell CuTe-DSL: AutoTuner-driven MXFP8 dense projection tactics, wide FP8 epilogue, in-kernel scale padding and TMA row padding (#23303)
  _Files: `tensorrt_llm/_torch/attention/backends/sparse/csa2/module.py`, `tensorrt_llm/_torch/attention/backends/sparse/csa2/params.py`, `tensorrt_llm/_torch/attention/backends/sparse/csa2/projection.py`, `tensorrt_llm/_torch/attention/backends/sparse/csa2/query_projection.py` _+15 more__
- **2026-12-10** [`e87348cc6a`](https://github.com/NVIDIA/TensorRT-LLM/commit/e87348cc6a) [#23384](https://github.com/NVIDIA/TensorRT-LLM/pull/23384)
  [https://nvbugs/6917002][fix] Locate NVRTC JIT headers from loaded library without relying on pip (#23384)
  _Files: `cpp/include/tensorrt_llm/common/packageLocation.h`, `cpp/include/tensorrt_llm/deep_gemm/compiler.cuh`, `cpp/include/tensorrt_llm/deep_gemm/runtime.cuh`, `cpp/tensorrt_llm/common/CMakeLists.txt` _+12 more__
- **2026-12-10** [`1471346351`](https://github.com/NVIDIA/TensorRT-LLM/commit/1471346351) [#23355](https://github.com/NVIDIA/TensorRT-LLM/pull/23355)
  [None][test] Add Kimi K3.1 Pro MXFP4 GB300 post-merge perf-sanity cases (#23355)
  _Files: `jenkins/L0_Test.groovy`, `tests/integration/defs/perf/_model_paths.py`, `tests/integration/test_lists/test-db/l0_gb300_multi_nodes_perf_sanity.yml`, `tests/scripts/perf-sanity/aggregated/gb300_kimi_k31_pro_grace_blackwell.yaml` _+6 more__
- **2026-12-10** [`fd0b410c7a`](https://github.com/NVIDIA/TensorRT-LLM/commit/fd0b410c7a) [#23481](https://github.com/NVIDIA/TensorRT-LLM/pull/23481)
  [TRTLLM-18336][test] Add GLM-5.3-Flash multinode stress coverage (#23481)
  _Files: `tests/integration/defs/disaggregated/test_configs/disagg_config_ctxtp4_gentp4_deepseek_r1_v2_fp4_tllm.yaml`, `tests/integration/defs/disaggregated/test_configs/disagg_config_ctxtp4_gentp4_deepseek_r1_v2_fp4_tllm_mtp.yaml`, `tests/integration/defs/disaggregated/test_configs/disagg_config_ctxtp4ep4_gentp4ep4_glm5_nvfp4_dp_tllm.yaml`, `tests/integration/defs/disaggregated/test_disaggregated.py` _+6 more__
- **2026-12-10** [`64391feeed`](https://github.com/NVIDIA/TensorRT-LLM/commit/64391feeed) [#23567](https://github.com/NVIDIA/TensorRT-LLM/pull/23567)
  [None][refactor] Mirror catalog/attention with per-backend H3 attention adapters (#23567)
  _Files: `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/README.md`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/attention.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/attention_adapters/__init__.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/attention_adapters/base.py` _+33 more__
- **2026-12-09** [`5acdf9cc72`](https://github.com/NVIDIA/TensorRT-LLM/commit/5acdf9cc72) [#23654](https://github.com/NVIDIA/TensorRT-LLM/pull/23654)
  [TRTLLM-18620][fix] Omit no-effect attention DP targeting for engines without attention DP (#23654)
  _Files: `tensorrt_llm/llmapi/engine_client/grpc/request_mapper.py`, `tests/unittest/serve/grpc_frontend/test_engine_grpc_client.py`_
- **2026-12-09** [`a23a08f5d2`](https://github.com/NVIDIA/TensorRT-LLM/commit/a23a08f5d2) [#22969](https://github.com/NVIDIA/TensorRT-LLM/pull/22969)
  [None][test] Cut cold-JIT time in the PrimTS attention unit tests (#22969)
  _Files: `tensorrt_llm/_torch/attention/ATTENTION_DEVELOPER_GUIDE.md`, `tests/integration/defs/agg_unit_mem_df.csv`, `tests/unittest/_torch/attention/sparse/deepseek_v4/test_prims_ts_sparse_mla_fmha.py`, `tests/unittest/_torch/attention/test_prims_ts_attention_backend.py`_
- **2026-12-09** [`0c19672a3e`](https://github.com/NVIDIA/TensorRT-LLM/commit/0c19672a3e) [#23195](https://github.com/NVIDIA/TensorRT-LLM/pull/23195)
  [None][fix] Keep GLM-5.3-Flash sparse attention slot tables current on the decode fast path (#23195)
  _Files: `tensorrt_llm/_torch/attention/backends/sparse/glm_kpool/metadata.py`, `tests/unittest/_torch/attention/sparse/glm_kpool/test_glm_kpool.py`_
- **2026-12-09** [`d4160b9f0b`](https://github.com/NVIDIA/TensorRT-LLM/commit/d4160b9f0b) [#22939](https://github.com/NVIDIA/TensorRT-LLM/pull/22939)
  [TRTLLM-18234][refactor] Replace recurrent cache-manager class checks in metadata attachment, warmup and the creator (#22939)
  _Files: `tensorrt_llm/_torch/attention/backends/interface.py`, `tensorrt_llm/_torch/attention/backends/sparse/csa2/cache_manager.py`, `tensorrt_llm/_torch/attention/backends/trtllm.py`, `tensorrt_llm/_torch/pyexecutor/_util.py` _+19 more__
- **2026-12-09** [`68f6a074d3`](https://github.com/NVIDIA/TensorRT-LLM/commit/68f6a074d3) [#22994](https://github.com/NVIDIA/TensorRT-LLM/pull/22994)
  [None][fix] Qwen3.8-Flash-Next NVFP4 hc first decode kernel: no peer shared-memory load in flight at the cluster exit (#22994)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/qwen3_8_flash_next_nvfp4__sm_10x__default/ops/hc/qwen4_exp_hc_decode_tc_first__decode.py`, `tests/unittest/_torch/modeling_v2/models/qwen4_exp/qwen3_8_flash_next_nvfp4__sm_10x__default/hc/test_modeling_v2_qwen4_exp_hc_decode_tc_first__decode.py`_
- **2026-12-09** [`3ed35a4449`](https://github.com/NVIDIA/TensorRT-LLM/commit/3ed35a4449) [#23592](https://github.com/NVIDIA/TensorRT-LLM/pull/23592)
  [https://nvbugs/7125228][fix] Prewarm CSA2 query_gemm_rope and FP8 fixup kernels during decoder warmup (#23592)
  _Files: `tensorrt_llm/_torch/attention/backends/sparse/csa2/module.py`, `tensorrt_llm/_torch/attention/backends/sparse/csa2/query_projection.py`, `tensorrt_llm/_torch/modeling_v2/models/deepseek_v41/flash_nvfp4__sm_103__dep/attention.py`, `tensorrt_llm/_torch/modeling_v2/models/deepseek_v41/flash_nvfp4__sm_103__dep2/attention.py` _+4 more__
- **2026-12-09** [`eb73644802`](https://github.com/NVIDIA/TensorRT-LLM/commit/eb73644802) [#23284](https://github.com/NVIDIA/TensorRT-LLM/pull/23284)
  [None][perf] MiniMax-H3 Modeling V2: fused SM100 kernels, cross-block/cross-step AdaLN, VAE overlap, and 50L text encoder (#23284)
  _Files: `tensorrt_llm/_torch/visual_gen/modeling_v2/catalog/gemm/bf16_gemm_quack.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/catalog/gemm/gate_up_swiglu_quack.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/attention.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/linear.py` _+29 more__
- **2026-12-09** [`61cb6e146f`](https://github.com/NVIDIA/TensorRT-LLM/commit/61cb6e146f)
  [None][infra] Check in most recent lock file from nightly pipeline
  _Files: `security_scanning/cpp/kernels/fmha_v2/poetry.lock`, `security_scanning/docs/poetry.lock`, `security_scanning/examples/apps/poetry.lock`, `security_scanning/examples/longbench/poetry.lock` _+14 more__
- **2026-12-08** [`17f74356dd`](https://github.com/NVIDIA/TensorRT-LLM/commit/17f74356dd) [#22879](https://github.com/NVIDIA/TensorRT-LLM/pull/22879)
  [None][feat] Enable cuDNN FP8 attention on SM120 (#22879)
  _Files: `docs/source/features/visualgen-quantized-attention.md`, `tensorrt_llm/_torch/visual_gen/attention/backends/cudnn.py`, `tests/integration/test_lists/test-db/l0_rtx_pro_6000.yml`, `tests/unittest/_torch/visual_gen/test_attention_cudnn.py`_
- **2026-12-08** [`b7ae8561af`](https://github.com/NVIDIA/TensorRT-LLM/commit/b7ae8561af) [#23359](https://github.com/NVIDIA/TensorRT-LLM/pull/23359)
  [None][fix] Preserve compute-dtype QKV for FlashInfer Triton custom-mask prefill with FP8 KV cache (#23359)
  _Files: `tensorrt_llm/_torch/attention/backends/flashinfer.py`, `tests/unittest/_torch/attention/test_flashinfer_attention.py`_
- **2026-12-08** [`18fbaa2069`](https://github.com/NVIDIA/TensorRT-LLM/commit/18fbaa2069) [#23474](https://github.com/NVIDIA/TensorRT-LLM/pull/23474)
  [https://nvbugs/7208253][fix] Drop eager workspace references from CUDA graph attention metadata (#23474)
  _Files: `tensorrt_llm/_torch/attention/ATTENTION_DEVELOPER_GUIDE.md`, `tensorrt_llm/_torch/attention/backends/trtllm.py`, `tensorrt_llm/_torch/attention/backends/utils.py`, `tests/unittest/_torch/attention/test_attention_failure_logging.py` _+1 more__
- **2026-12-08** [`367f591e73`](https://github.com/NVIDIA/TensorRT-LLM/commit/367f591e73) [#23487](https://github.com/NVIDIA/TensorRT-LLM/pull/23487)
  [None][fix] Clear metadata.context_plan before reclaiming eager attention workspace (#23487)
  _Files: `tensorrt_llm/_torch/pyexecutor/workspace.py`, `tests/unittest/_torch/pyexecutor/test_eager_workspace_engine.py`_
- **2026-12-08** [`46d9401d9d`](https://github.com/NVIDIA/TensorRT-LLM/commit/46d9401d9d) [#22970](https://github.com/NVIDIA/TensorRT-LLM/pull/22970)
  [None][feat] BREAKING: Configure DeCo-Attention compensation channels and sampling in VisualGen (#22970)
  _Files: `docs/source/blogs/tech_blog/blog37_DeCo_Attention_Accurate_and_Fast_4bit_Attention_for_Video_Generation_in_TensorRT-LLM.md`, `docs/source/features/visualgen-quantized-attention.md`, `docs/source/release-notes.md`, `tensorrt_llm/_torch/visual_gen/attention/backends/cute_dsl/deco.py` _+52 more__
- **2026-12-08** [`6e305103b2`](https://github.com/NVIDIA/TensorRT-LLM/commit/6e305103b2) [#23194](https://github.com/NVIDIA/TensorRT-LLM/pull/23194)
  [None][perf] CSA2: integrate C++17 nanobind host_prep helpers into main bindings (#23194)
  _Files: `cpp/tensorrt_llm/nanobind/CMakeLists.txt`, `cpp/tensorrt_llm/nanobind/bindings.cpp`, `cpp/tensorrt_llm/nanobind/csa2HostPrep/csa2HostPrep.cpp`, `cpp/tensorrt_llm/nanobind/csa2HostPrep/csa2HostPrep.h` _+5 more__
- **2026-12-08** [`fd25b744e3`](https://github.com/NVIDIA/TensorRT-LLM/commit/fd25b744e3) [#23021](https://github.com/NVIDIA/TensorRT-LLM/pull/23021)
  [#22996][fix] Sync a token's lanes before the in-place MLA merge overwrites the softmax stats (#23021)
  _Files: `cpp/tensorrt_llm/kernels/mlaChunkedPrefill.cu`_
- **2026-12-08** [`cc0cc1a7d3`](https://github.com/NVIDIA/TensorRT-LLM/commit/cc0cc1a7d3) [#23547](https://github.com/NVIDIA/TensorRT-LLM/pull/23547)
  [None][chore] promote flashinfer-prims-ts source from #21852 (#23547)
  _Files: `3rdparty/vendor_sources.lock.yaml`_
- **2026-12-08** [`50b8ea2a53`](https://github.com/NVIDIA/TensorRT-LLM/commit/50b8ea2a53) [#23341](https://github.com/NVIDIA/TensorRT-LLM/pull/23341)
  [#23340][fix] Keep full-attention RoPE scaling for per-layer-type rope_parameters (Gemma 3) (#23341)
  _Files: `tensorrt_llm/_torch/attention/backends/interface.py`, `tests/unittest/_torch/attention/test_rotary_embedding.py`_
- **2026-12-08** [`01299798c2`](https://github.com/NVIDIA/TensorRT-LLM/commit/01299798c2) [#23393](https://github.com/NVIDIA/TensorRT-LLM/pull/23393)
  [https://nvbugs/7199136][fix] Isolate optional attention prewarm failures (#23393)
  _Files: `tests/unittest/_torch/attention/test_attention_backends.py`_
- **2026-12-08** [`c21c7e5a11`](https://github.com/NVIDIA/TensorRT-LLM/commit/c21c7e5a11) [#23152](https://github.com/NVIDIA/TensorRT-LLM/pull/23152)
  [None][feat] Layer-wise benchmark engine backend for modeling_v2 targets (#23152)
  _Files: `.github/CODEOWNERS`, `examples/layer_wise_benchmarks/README.md`, `examples/layer_wise_benchmarks/config_gen_k31_engine.yaml`, `examples/layer_wise_benchmarks/config_gen_k31_mxfp4_engine.yaml` _+26 more__

## Executor / Runtime  (52 commits)

- **2026-12-15** [`8410b9eae8`](https://github.com/NVIDIA/TensorRT-LLM/commit/8410b9eae8) [#22828](https://github.com/NVIDIA/TensorRT-LLM/pull/22828)
  [https://nvbugs/7126655][fix] Stop leaking proxy_dispatch_result_thread on executor shutdown (#22828)
  _Files: `tensorrt_llm/executor/ipc.py`, `tensorrt_llm/llmapi/engine_client/proxy.py`, `tests/integration/test_lists/test-db/l0_a100.yml`, `tests/integration/test_lists/test-db/l0_cpu.yml` _+5 more__
- **2026-12-15** [`55258d33a8`](https://github.com/NVIDIA/TensorRT-LLM/commit/55258d33a8) [#23921](https://github.com/NVIDIA/TensorRT-LLM/pull/23921)
  [TRTLLM-18744][fix] Align remote OpenEngine media, guided decoding, and KV pool handling (#23921)
  _Files: `tensorrt_llm/commands/serve.py`, `tensorrt_llm/grpc/openengine/README.md`, `tensorrt_llm/grpc/openengine/capabilities.py`, `tensorrt_llm/grpc/openengine/control.py` _+9 more__
- **2026-12-14** [`99a4f4f912`](https://github.com/NVIDIA/TensorRT-LLM/commit/99a4f4f912) [#23944](https://github.com/NVIDIA/TensorRT-LLM/pull/23944)
  [https://nvbugs/7241671][fix] Handle RemoteWorkerDeath in RemoteMpiCommSessionClient (#23944)
  _Files: `tensorrt_llm/executor/mpi_session.py`, `tests/unittest/executor/test_proxy_fast_death.py`, `tests/unittest/llmapi/test_mpi_session.py`_
- **2026-12-14** [`cae2a0e5f8`](https://github.com/NVIDIA/TensorRT-LLM/commit/cae2a0e5f8) [#23919](https://github.com/NVIDIA/TensorRT-LLM/pull/23919)
  [TRTLLM-18743][fix] Fix external gRPC engine client and OpenAIServer validation/stats edge cases (#23919)
  _Files: `tensorrt_llm/commands/serve.py`, `tensorrt_llm/llmapi/engine_client/_error_policy.py`, `tensorrt_llm/llmapi/engine_client/executor.py`, `tensorrt_llm/llmapi/engine_client/grpc/capabilities.py` _+14 more__
- **2026-12-14** [`e3f4be72ef`](https://github.com/NVIDIA/TensorRT-LLM/commit/e3f4be72ef) [#22728](https://github.com/NVIDIA/TensorRT-LLM/pull/22728)
  [https://nvbugs/7126024][fix] Release checkpoint cache before post-load transforms (#22728)
  _Files: `tensorrt_llm/_torch/pyexecutor/model_loader.py`, `tests/unittest/_torch/pyexecutor/test_model_loader_gms.py`_
- **2026-12-14** [`8650a75e11`](https://github.com/NVIDIA/TensorRT-LLM/commit/8650a75e11) [#23699](https://github.com/NVIDIA/TensorRT-LLM/pull/23699)
  [None][fix] Harden Buffers.get_buffer pool handling, device matching, and OOM eviction (#23699)
  _Files: `tensorrt_llm/_torch/custom_ops/cute_dsl_custom_ops.py`, `tensorrt_llm/_torch/memory_buffer_utils.py`, `tests/unittest/_torch/pyexecutor/test_cuda_graph_runner.py`_
- **2026-12-14** [`7271bc7120`](https://github.com/NVIDIA/TensorRT-LLM/commit/7271bc7120) [#23156](https://github.com/NVIDIA/TensorRT-LLM/pull/23156)
  [None][infra] Keep a model's tests in one CI shard and balance shards by each stage family's recent durations (#23156)
  _Files: `jenkins/UpdateTestDurations.groovy`, `jenkins/scripts/ci_test_runner/durations.py`, `jenkins/scripts/ci_test_runner/render.py`, `jenkins/scripts/generate_duration.py` _+8 more__
- **2026-12-14** [`18da7d7b63`](https://github.com/NVIDIA/TensorRT-LLM/commit/18da7d7b63) [#23787](https://github.com/NVIDIA/TensorRT-LLM/pull/23787)
  [TRTLLM-18586][fix] Account for beam_width_array when detecting cumulative beam outputs (#23787)
  _Files: `tensorrt_llm/llmapi/engine_client/result.py`, `tests/unittest/executor/test_cancelled_decoder_prefix.py`_
- **2026-12-14** [`14da4a887e`](https://github.com/NVIDIA/TensorRT-LLM/commit/14da4a887e) [#22901](https://github.com/NVIDIA/TensorRT-LLM/pull/22901)
  [None][test] Share LLM instances across the LLM API PyTorch tests (#22901)
  _Files: `tests/unittest/llmapi/test_llm_pytorch.py`_
- **2026-12-14** [`a2368481e3`](https://github.com/NVIDIA/TensorRT-LLM/commit/a2368481e3) [#23889](https://github.com/NVIDIA/TensorRT-LLM/pull/23889)
  [https://nvbugs/7240588][fix] Close NIXL admission before draining shutdown (#23889)
  _Files: `cpp/tensorrt_llm/executor/cache_transmission/nixl_utils/transferAgent.cpp`, `cpp/tensorrt_llm/executor/cache_transmission/nixl_utils/transferAgent.h`, `cpp/tests/unit_tests/executor/bounce/bounceAgentE2ETest.cpp`, `cpp/tests/unit_tests/executor/bounce/bounceTransportFailureTest.cpp` _+1 more__
- **2026-12-13** [`d7c46aee05`](https://github.com/NVIDIA/TensorRT-LLM/commit/d7c46aee05) [#23846](https://github.com/NVIDIA/TensorRT-LLM/pull/23846)
  [None][perf] VisualGen: start ffmpeg first and feed it frames group by group (#23846)
  _Files: `tensorrt_llm/_torch/visual_gen/executor.py`, `tensorrt_llm/media/encoding.py`, `tests/unittest/_torch/visual_gen/multi_gpu/test_visual_gen_multinode.py`, `tests/unittest/visual_gen/conftest.py` _+2 more__
- **2026-12-12** [`5ca4b6f857`](https://github.com/NVIDIA/TensorRT-LLM/commit/5ca4b6f857) [#21803](https://github.com/NVIDIA/TensorRT-LLM/pull/21803)
  [None][feat] serve: shared and durable sharded JSONL record writers (#21803)
  _Files: `tensorrt_llm/serve/_base/jsonl_writer.py`, `tensorrt_llm/serve/_base/sharded_jsonl_writer.py`, `tensorrt_llm/serve/perf_metrics.py`, `tests/integration/test_lists/test-db/l0_cpu.yml` _+5 more__
- **2026-12-12** [`e2c7b508e8`](https://github.com/NVIDIA/TensorRT-LLM/commit/e2c7b508e8) [#23772](https://github.com/NVIDIA/TensorRT-LLM/pull/23772)
  [TRTLLM-18621][refactor] Route TLLM_ENGINE_ENDPOINT through LLM/OpenAIServer and remove serve/grpc_frontend (#23772)
  _Files: `tensorrt_llm/commands/serve.py`, `tensorrt_llm/executor/utils.py`, `tensorrt_llm/llmapi/engine_client/executor.py`, `tensorrt_llm/llmapi/engine_client/grpc/errors.py` _+14 more__
- **2026-12-12** [`c83c353837`](https://github.com/NVIDIA/TensorRT-LLM/commit/c83c353837) [#23572](https://github.com/NVIDIA/TensorRT-LLM/pull/23572)
  [None][feat] Add context_chunk_cap and unrouted context demotion probe to KVCacheV2Scheduler (#23572)
  _Files: `tensorrt_llm/_torch/pyexecutor/_util.py`, `tensorrt_llm/_torch/pyexecutor/scheduler/scheduler_v2.py`, `tensorrt_llm/llmapi/llm_args.py`, `tensorrt_llm/schemas/trtllm-serve-config.schema.json` _+5 more__
- **2026-12-11** [`c7e08787af`](https://github.com/NVIDIA/TensorRT-LLM/commit/c7e08787af) [#23777](https://github.com/NVIDIA/TensorRT-LLM/pull/23777)
  [TRTLLM-18623][feat] Replace regex address redaction with structured public-error policy (#23777)
  _Files: `tensorrt_llm/llmapi/engine_client/_error_policy.py`, `tensorrt_llm/llmapi/engine_client/grpc/__init__.py`, `tensorrt_llm/llmapi/engine_client/grpc/capabilities.py`, `tensorrt_llm/llmapi/engine_client/grpc/errors.py` _+6 more__
- **2026-12-11** [`abee23bf46`](https://github.com/NVIDIA/TensorRT-LLM/commit/abee23bf46) [#23245](https://github.com/NVIDIA/TensorRT-LLM/pull/23245)
  [#23244][fix] Stop reading benchmark datasets at the request limit (#23245)
  _Files: `tensorrt_llm/bench/utils/data.py`, `tests/integration/test_lists/test-db/l0_cpu.yml`, `tests/unittest/llmapi/test_bench_dataset.py`_
- **2026-12-11** [`f0f79dcd9b`](https://github.com/NVIDIA/TensorRT-LLM/commit/f0f79dcd9b) [#23133](https://github.com/NVIDIA/TensorRT-LLM/pull/23133)
  [None][refactor] Share per-step GPU memory samples between startup diagnostics and memory monitor (#23133)
  _Files: `docs/source/features/memory-monitor.md`, `tensorrt_llm/_torch/memory/monitor/startup.py`, `tensorrt_llm/_torch/pyexecutor/py_executor_creator.py`, `tests/unittest/_torch/memory/test_memory_monitor_startup.py` _+2 more__
- **2026-12-11** [`b4030109e4`](https://github.com/NVIDIA/TensorRT-LLM/commit/b4030109e4) [#23620](https://github.com/NVIDIA/TensorRT-LLM/pull/23620)
  [None][fix] Preserve Qwen4 structured content parts and native token-ID multimodal expansion (#23620)
  _Files: `tensorrt_llm/_torch/models/modeling_qwen2vl.py`, `tensorrt_llm/_torch/models/modeling_qwen3vl.py`, `tensorrt_llm/_torch/models/modeling_qwen4_exp.py`, `tensorrt_llm/inputs/registry.py` _+8 more__
- **2026-12-11** [`8485a169de`](https://github.com/NVIDIA/TensorRT-LLM/commit/8485a169de) [#23563](https://github.com/NVIDIA/TensorRT-LLM/pull/23563)
  [None][test] Trim test_torch_sampler runtime and offload cpu_only tests (#23563)
  _Files: `tests/unittest/_torch/sampler/test_torch_sampler.py`_
- **2026-12-11** [`49a1349d79`](https://github.com/NVIDIA/TensorRT-LLM/commit/49a1349d79) [#23764](https://github.com/NVIDIA/TensorRT-LLM/pull/23764)
  [TRTLLM-18669][feat] Enable OpenEngine gRPC server with remote trtllm.engine.v1 engines (#23764)
  _Files: `tensorrt_llm/commands/serve.py`, `tensorrt_llm/grpc/openengine/README.md`, `tensorrt_llm/grpc/openengine/capabilities.py`, `tensorrt_llm/grpc/openengine/control.py` _+9 more__
- **2026-12-11** [`ddad327cb0`](https://github.com/NVIDIA/TensorRT-LLM/commit/ddad327cb0) [#23353](https://github.com/NVIDIA/TensorRT-LLM/pull/23353)
  [TRTLLM-18586][feat] Close trtllm.engine.v1 strict ZeroMQ wire gaps (frontend postproc, ControlService RPCs, thinking budget, prompt echo, dense bias, v1.2) (#23353)
  _Files: `contracts/engine/v1/common.proto`, `contracts/engine/v1/control.proto`, `contracts/engine/v1/request.proto`, `contracts/engine/v1/stats.proto` _+33 more__
- **2026-12-11** [`7e412ffb63`](https://github.com/NVIDIA/TensorRT-LLM/commit/7e412ffb63) [#23573](https://github.com/NVIDIA/TensorRT-LLM/pull/23573)
  [None][feat] Track per-request batch_wait hold iterations and stats (#23573)
  _Files: `tensorrt_llm/_torch/pyexecutor/llm_request.py`, `tensorrt_llm/_torch/pyexecutor/profiling.py`, `tensorrt_llm/_torch/pyexecutor/py_executor.py`, `tensorrt_llm/llmapi/llm_args.py` _+5 more__
- **2026-12-11** [`c5cb2c5b2e`](https://github.com/NVIDIA/TensorRT-LLM/commit/c5cb2c5b2e) [#22954](https://github.com/NVIDIA/TensorRT-LLM/pull/22954)
  [TRTLLM-18260][feat] Serve the System One and OpenAI Decisions text APIs (#22954)
  _Files: `ATTRIBUTIONS-Python.md`, `docs/source/features/decisions.md`, `docs/source/index.rst`, `docs/source/models/supported-models.md` _+26 more__
- **2026-12-11** [`cf0c16ceb8`](https://github.com/NVIDIA/TensorRT-LLM/commit/cf0c16ceb8) [#23179](https://github.com/NVIDIA/TensorRT-LLM/pull/23179)
  [https://nvbugs/7179526][fix] Defer cyclic GC during breakable CUDA graph capture (#23179)
  _Files: `tensorrt_llm/_torch/nccl_window_graph.py`, `tensorrt_llm/_torch/pyexecutor/breakable_cuda_graph/breakable_cuda_graph.py`, `tests/unittest/_torch/pyexecutor/test_breakable_cuda_graph.py`, `tests/unittest/_torch/test_nccl_window_graph.py`_
- **2026-12-11** [`1e5af18e88`](https://github.com/NVIDIA/TensorRT-LLM/commit/1e5af18e88) [#23462](https://github.com/NVIDIA/TensorRT-LLM/pull/23462)
  [https://nvbugs/7116575][fix] Sanitize uploaded media decoder errors (#23462)
  _Files: `requirements.txt`, `tensorrt_llm/inputs/media_io.py`, `tests/unittest/llmapi/apps/test_media_io.py`_
- **2026-12-11** [`466c3434bb`](https://github.com/NVIDIA/TensorRT-LLM/commit/466c3434bb) [#23456](https://github.com/NVIDIA/TensorRT-LLM/pull/23456)
  [https://nvbugs/7129139][fix] Reject empty embedding items (#23456)
  _Files: `docs/source/features/embeddings.md`, `tensorrt_llm/serve/openai_server.py`, `tests/unittest/llmapi/apps/_test_openai_embeddings.py`_
- **2026-12-11** [`a471842ab8`](https://github.com/NVIDIA/TensorRT-LLM/commit/a471842ab8) [#23691](https://github.com/NVIDIA/TensorRT-LLM/pull/23691)
  [https://nvbugs/7172805][fix] Skip the forced decoder prefix on a zero-token cancel (#23691)
  _Files: `tensorrt_llm/llmapi/engine_client/result.py`, `tests/integration/test_lists/test-db/l0_cpu.yml`, `tests/unittest/executor/test_cancelled_decoder_prefix.py`_
- **2026-12-11** [`1fdfd0b158`](https://github.com/NVIDIA/TensorRT-LLM/commit/1fdfd0b158) [#23410](https://github.com/NVIDIA/TensorRT-LLM/pull/23410)
  [None][fix] Reuse the last measured gpuMemUsage for zero-duration iteration stats (#23410)
  _Files: `docs/source/commands/trtllm-serve/trtllm-serve.rst`, `tensorrt_llm/_torch/pyexecutor/py_executor.py`, `tests/unittest/_torch/pyexecutor/test_iter_stats_populate.py`_
- **2026-12-11** [`200bac7852`](https://github.com/NVIDIA/TensorRT-LLM/commit/200bac7852) [#23650](https://github.com/NVIDIA/TensorRT-LLM/pull/23650)
  [TRTLLM-18623][fix] Harden trtllm.engine.v1 gRPC client frame decoding, address redaction, and session state handling (#23650)
  _Files: `tensorrt_llm/llmapi/engine_client/grpc/errors.py`, `tensorrt_llm/llmapi/engine_client/grpc/frame_decoder.py`, `tensorrt_llm/llmapi/engine_client/grpc/session.py`, `tests/unittest/serve/grpc_frontend/test_engine_grpc_client.py`_
- **2026-12-10** [`c3c5504f76`](https://github.com/NVIDIA/TensorRT-LLM/commit/c3c5504f76) [#23460](https://github.com/NVIDIA/TensorRT-LLM/pull/23460)
  [https://nvbugs/6630632][fix] Bound NumPy tensor rank before copying dimensions (#23460)
  _Files: `cpp/tensorrt_llm/runtime/utils/numpyUtils.cpp`, `cpp/tests/unit_tests/runtime/utilsTest.cpp`_
- **2026-12-10** [`55af285ec8`](https://github.com/NVIDIA/TensorRT-LLM/commit/55af285ec8) [#22529](https://github.com/NVIDIA/TensorRT-LLM/pull/22529)
  [None][feat] trtllm_modeling_v2: one list of tests by feature; the target's e2e test is generated and is its CI test (#22529)
  _Files: `agent-flow/agent_flow/workflows/trtllm_modeling_v2/README.md`, `agent-flow/agent_flow/workflows/trtllm_modeling_v2/agents/prompts/templates/planner.md.j2`, `agent-flow/agent_flow/workflows/trtllm_modeling_v2/agents/prompts/templates/survey.md.j2`, `agent-flow/agent_flow/workflows/trtllm_modeling_v2/agents/prompts/templates/tags/assemble.md.j2` _+71 more__
- **2026-12-10** [`2e692d98ef`](https://github.com/NVIDIA/TensorRT-LLM/commit/2e692d98ef) [#22407](https://github.com/NVIDIA/TensorRT-LLM/pull/22407)
  [#22402][fix] Report prompt logprobs on /v1/completions with echo (#22407)
  _Files: `tensorrt_llm/_torch/pyexecutor/kv_cache/kv_cache_manager_v2.py`, `tensorrt_llm/_torch/pyexecutor/scheduler/scheduler_v2.py`, `tensorrt_llm/executor/base_worker.py`, `tensorrt_llm/sampling_params.py` _+8 more__
- **2026-12-10** [`8295cd5002`](https://github.com/NVIDIA/TensorRT-LLM/commit/8295cd5002) [#21112](https://github.com/NVIDIA/TensorRT-LLM/pull/21112)
  [None][fix] Kimi-K3 tool parser: read calls whose close tags are missing (#21112)
  _Files: `tensorrt_llm/serve/tool_parser/kimi_k3_tool_parser.py`, `tests/unittest/llmapi/apps/test_tool_parsers.py`_
- **2026-12-10** [`272a4e1963`](https://github.com/NVIDIA/TensorRT-LLM/commit/272a4e1963) [#23290](https://github.com/NVIDIA/TensorRT-LLM/pull/23290)
  [None][perf] Throttle torch.cuda.mem_get_info in PyExecutor (#23290)
  _Files: `docs/source/commands/trtllm-serve/trtllm-serve.rst`, `tensorrt_llm/_torch/pyexecutor/py_executor.py`, `tensorrt_llm/llmapi/llm_args.py`, `tensorrt_llm/schemas/trtllm-serve-config.schema.json` _+4 more__
- **2026-12-10** [`18b591f17b`](https://github.com/NVIDIA/TensorRT-LLM/commit/18b591f17b) [#21831](https://github.com/NVIDIA/TensorRT-LLM/pull/21831)
  [None][feat] VisualGen streaming sessions (#21831)
  _Files: `tensorrt_llm/_torch/visual_gen/executor.py`, `tensorrt_llm/_torch/visual_gen/pipeline.py`, `tensorrt_llm/_torch/visual_gen/session_channel.py`, `tensorrt_llm/_torch/visual_gen/session_protocol.py` _+18 more__
- **2026-12-10** [`266802d449`](https://github.com/NVIDIA/TensorRT-LLM/commit/266802d449) [#23564](https://github.com/NVIDIA/TensorRT-LLM/pull/23564)
  [None][test] Reduce test_logits_logprobs runtime with representative matrices (#23564)
  _Files: `tests/integration/test_lists/test-db/l0_cpu.yml`, `tests/unittest/_torch/sampler/test_logits_logprobs.py`_
- **2026-12-10** [`ad40581f3f`](https://github.com/NVIDIA/TensorRT-LLM/commit/ad40581f3f) [#23556](https://github.com/NVIDIA/TensorRT-LLM/pull/23556)
  [None][feat] Improve Qwen3.8 reasoning/tool parsers, auto-detection, and effort forwarding (#23556)
  _Files: `tensorrt_llm/llmapi/reasoning_parser.py`, `tensorrt_llm/serve/extensions/__init__.py`, `tensorrt_llm/serve/extensions/qwen3_8.py`, `tensorrt_llm/serve/extensions/qwen4.py` _+6 more__
- **2026-12-10** [`99f1a0ef5d`](https://github.com/NVIDIA/TensorRT-LLM/commit/99f1a0ef5d) [#23174](https://github.com/NVIDIA/TensorRT-LLM/pull/23174)
  [None][feat] Add on-demand GPU memory reports for VisualGen (#23174)
  _Files: `docs/source/features/memory-monitor.md`, `tensorrt_llm/_torch/visual_gen/executor.py`, `tensorrt_llm/_torch/visual_gen/memory_monitor.py`, `tensorrt_llm/executor/ipc.py` _+6 more__
- **2026-12-10** [`63f3ff4ca7`](https://github.com/NVIDIA/TensorRT-LLM/commit/63f3ff4ca7) [#23593](https://github.com/NVIDIA/TensorRT-LLM/pull/23593)
  [https://nvbugs/7003000][fix] Decode update_weights serialized CUDA IPC handles as inert data (#23593)
  _Files: `tensorrt_llm/llmapi/rlhf_utils.py`, `tests/unittest/llmapi/test_rlhf_utils.py`_
- **2026-12-09** [`22270e66c6`](https://github.com/NVIDIA/TensorRT-LLM/commit/22270e66c6) [#23619](https://github.com/NVIDIA/TensorRT-LLM/pull/23619)
  [None][fix] Align structured-output guided decoding with effective thinking mode (#23619)
  _Files: `tensorrt_llm/serve/openai_protocol.py`, `tensorrt_llm/serve/openai_server.py`, `tensorrt_llm/serve/responses_utils.py`, `tests/unittest/llmapi/apps/test_serving_extensions.py`_
- **2026-12-09** [`0c31d37bd7`](https://github.com/NVIDIA/TensorRT-LLM/commit/0c31d37bd7) [#23529](https://github.com/NVIDIA/TensorRT-LLM/pull/23529)
  [None][fix] Seed M-RoPE CUDA-graph eligibility for models without a delta cache (#23529)
  _Files: `tensorrt_llm/_torch/pyexecutor/engine/runners/decoder/inputs.py`, `tests/unittest/_torch/pyexecutor/test_model_engine.py`, `tests/unittest/_torch/pyexecutor/test_mrope_graph_eligibility.py`_
- **2026-12-09** [`e9624fb3c3`](https://github.com/NVIDIA/TensorRT-LLM/commit/e9624fb3c3) [#22948](https://github.com/NVIDIA/TensorRT-LLM/pull/22948)
  [https://nvbugs/7148120][fix] allow missing optional Mooncake C API runtime (#22948)
  _Files: `tests/integration/test_lists/waives.txt`, `tests/unittest/others/test_kv_cache_transceiver.py`_
- **2026-12-09** [`d66b1033b3`](https://github.com/NVIDIA/TensorRT-LLM/commit/d66b1033b3) [#22790](https://github.com/NVIDIA/TensorRT-LLM/pull/22790)
  [TRTLLM-17999][feat] Serve precomputed Qwen-VL video embeddings and image grids (#22790)
  _Files: `docs/source/commands/trtllm-serve/trtllm-serve.rst`, `tensorrt_llm/inputs/__init__.py`, `tensorrt_llm/inputs/utils.py`, `tensorrt_llm/serve/chat_utils.py` _+5 more__
- **2026-12-09** [`b2ae439b0d`](https://github.com/NVIDIA/TensorRT-LLM/commit/b2ae439b0d) [#23379](https://github.com/NVIDIA/TensorRT-LLM/pull/23379)
  [None][refactor] Complete llmapi/engine_client and executor layering file moves (#23379)
- **2026-12-09** [`d33ea2ec1c`](https://github.com/NVIDIA/TensorRT-LLM/commit/d33ea2ec1c) [#18345](https://github.com/NVIDIA/TensorRT-LLM/pull/18345)
  [None][fix] two silent DeepSeek-V4 defects: prompt handoff and withheld stream text (#18345)
  _Files: `tensorrt_llm/tokenizer/deepseek_v4/tokenizer.py`, `tests/unittest/llmapi/apps/test_tool_parsers.py`, `tests/unittest/llmapi/test_deepseek_v4_tokenizer.py`_
- **2026-12-09** [`34b6599b6b`](https://github.com/NVIDIA/TensorRT-LLM/commit/34b6599b6b) [#23477](https://github.com/NVIDIA/TensorRT-LLM/pull/23477)
  [None][feat] Serve Qwen4 reasoning controls and automatically select its parsers (#23477)
  _Files: `tensorrt_llm/inputs/qwen4_thinking.py`, `tensorrt_llm/inputs/utils.py`, `tensorrt_llm/llmapi/reasoning_parser.py`, `tensorrt_llm/serve/extensions/__init__.py` _+9 more__
- **2026-12-09** [`e6abe470ac`](https://github.com/NVIDIA/TensorRT-LLM/commit/e6abe470ac) [#22481](https://github.com/NVIDIA/TensorRT-LLM/pull/22481)
  [None][feat] KVCacheManagerV2: host-tier drop hook and lossless pinned ring (1/2) (#22481)
  _Files: `cpp/tensorrt_llm/batch_manager/kv_cache_manager_v2/AGENTS.md`, `cpp/tensorrt_llm/batch_manager/kv_cache_manager_v2/blockRadixTree.cpp`, `cpp/tensorrt_llm/batch_manager/kv_cache_manager_v2/blockRadixTree.h`, `cpp/tensorrt_llm/batch_manager/kv_cache_manager_v2/kvCache.cpp` _+10 more__
- **2026-12-09** [`f3b0b5f6c9`](https://github.com/NVIDIA/TensorRT-LLM/commit/f3b0b5f6c9) [#22900](https://github.com/NVIDIA/TensorRT-LLM/pull/22900)
  [None][test] Share LLM instances across the multi-GPU LLM API tests (#22900)
  _Files: `tests/integration/test_lists/test-db/l0_dgx_b200.yml`, `tests/test_common/session_reuse.py`, `tests/test_common/session_reuse_hooks.py`, `tests/unittest/llmapi/llm_logprobs_test_utils.py` _+4 more__
- **2026-12-08** [`a94bb70b03`](https://github.com/NVIDIA/TensorRT-LLM/commit/a94bb70b03) [#23555](https://github.com/NVIDIA/TensorRT-LLM/pull/23555)
  [TRTLLM-18580][feat] Add standalone trtllm.engine.v1 external custom-engine client and serve frontend MVP (PR-2a) (#23555)
  _Files: `tensorrt_llm/commands/serve.py`, `tensorrt_llm/contracts/engine/v1/grpc_stubs.py`, `tensorrt_llm/contracts/engine/v1/wire_codec.py`, `tensorrt_llm/llmapi/engine_client/grpc/__init__.py` _+20 more__
- **2026-12-08** [`26b7d722a0`](https://github.com/NVIDIA/TensorRT-LLM/commit/26b7d722a0) [#23143](https://github.com/NVIDIA/TensorRT-LLM/pull/23143)
  [None][perf] RemoteMemDonor: auto-bind GPU-local NUMA node and support sibling NIC rail placeholder (#23143)
  _Files: `tensorrt_llm/_torch/pyexecutor/_util.py`, `tensorrt_llm/_torch/pyexecutor/kv_cache/kv_cache_manager_v2.py`, `tensorrt_llm/_torch/pyexecutor/kv_cache/remote_donor.py`, `tests/unittest/_torch/pyexecutor/kv_cache/test_kv_cache_budget_split.py` _+2 more__
- **2026-12-08** [`24b4db481e`](https://github.com/NVIDIA/TensorRT-LLM/commit/24b4db481e) [#23549](https://github.com/NVIDIA/TensorRT-LLM/pull/23549)
  [None][doc] Emphasize minimizing runtime and hardware use for new tests (#23549)
  _Files: `AGENTS.md`, `tests/AGENTS.md`_
- **2026-12-08** [`2d6caee5a6`](https://github.com/NVIDIA/TensorRT-LLM/commit/2d6caee5a6) [#23191](https://github.com/NVIDIA/TensorRT-LLM/pull/23191)
  [#23190][fix] Start a seeded request's Philox offset at its sequence position (#23191)
  _Files: `docs/source/features/sampling.md`, `tensorrt_llm/_torch/pyexecutor/request_utils.py`, `tensorrt_llm/_torch/pyexecutor/sampler/ops/custom.py`, `tensorrt_llm/_torch/pyexecutor/sampler/sampler.py` _+4 more__

## MoE  (47 commits)

- **2026-12-15** [`c3f8a87813`](https://github.com/NVIDIA/TensorRT-LLM/commit/c3f8a87813) [#23854](https://github.com/NVIDIA/TensorRT-LLM/pull/23854)
  [#23712][fix] Adaptive EPLB: unify decode calibration, cancelable stats rendezvous, and per-forward window pricing (#23854)
  _Files: `examples/wide_ep/ep_load_balancer/README.md`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kimi_k31_pro_nvfp4__sm_107__dep16/adaptive_eplb.py`, `tensorrt_llm/_torch/moe/fused_moe/adaptive_eplb/balancer.py`, `tensorrt_llm/_torch/moe/fused_moe/adaptive_eplb/calibrate.py` _+16 more__
- **2026-12-14** [`7cb3b9291a`](https://github.com/NVIDIA/TensorRT-LLM/commit/7cb3b9291a) [#23688](https://github.com/NVIDIA/TensorRT-LLM/pull/23688)
  [None][perf] Use taller prefill tiles for the Qwen3.8 gated RMSNorm and shared-expert SiLU on SM10x (#23688)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/archs.py`, `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/ops/activation/silu_and_mul_rows.py`, `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/ops/norm/rms_norm_gated_token_major.py`, `tests/unittest/_torch/modeling_v2/models/qwen4_exp/ops/activation/test_modeling_v2_silu_and_mul_rows.py` _+1 more__
- **2026-12-14** [`630d88d254`](https://github.com/NVIDIA/TensorRT-LLM/commit/630d88d254) [#23855](https://github.com/NVIDIA/TensorRT-LLM/pull/23855)
  [#23712][perf] Kimi K3.1: map adaptive slots across 1..2048 rows in Rubin routing and prime adaptive variants (#23855)
  _Files: `examples/wide_ep/ep_load_balancer/README.md`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kernels/moe/rubin_route_tail.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kimi_k31_pro_nvfp4__sm_107__dep16/adaptive_eplb.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kimi_k31_pro_nvfp4__sm_107__dep16/kernels/moe/rubin_megamoe.py` _+11 more__
- **2026-12-14** [`c194b27fee`](https://github.com/NVIDIA/TensorRT-LLM/commit/c194b27fee) [#23730](https://github.com/NVIDIA/TensorRT-LLM/pull/23730)
  [None][feat] Add online EPLB for Nemotron Shortcut (#23730)
  _Files: `docs/source/models/supported-models.md`, `examples/wide_ep/ep_load_balancer/README.md`, `tensorrt_llm/_torch/modeling_v2/FEATURES.md`, `tensorrt_llm/_torch/modeling_v2/models/nemotron_shortcut/decoder.py` _+16 more__
- **2026-12-14** [`b17b8100fd`](https://github.com/NVIDIA/TensorRT-LLM/commit/b17b8100fd) [#23819](https://github.com/NVIDIA/TensorRT-LLM/pull/23819)
  [https://nvbugs/7233094][fix] Remove redundant PDL exit barrier and launch_dependents in DSv4RouteNvfp4QuantKernel (#23819)
  _Files: `tensorrt_llm/_torch/moe/kernels/blackwell/dsv4_route_quant.py`, `tests/unittest/_torch/moe/test_dsv4_route_quant.py`_
- **2026-12-14** [`e0375d72e6`](https://github.com/NVIDIA/TensorRT-LLM/commit/e0375d72e6) [#22659](https://github.com/NVIDIA/TensorRT-LLM/pull/22659)
  [None][feat] DeepSeek-V4.1: CSA2 PrimTS sparse MLA provider, default on SM100/SM103/SM107 (#22659)
  _Files: `3rdparty/vendor_patches/flashinfer-prims-ts.patch`, `3rdparty/vendor_sources.lock.yaml`, `docs/source/features/kvcache.md`, `docs/source/features/sparse-attention.md` _+69 more__
- **2026-12-14** [`5d8e3c9e31`](https://github.com/NVIDIA/TensorRT-LLM/commit/5d8e3c9e31) [#23305](https://github.com/NVIDIA/TensorRT-LLM/pull/23305)
  [None][feat] Add TRTLLM_MLA_ROPE_HADAMARD to mix the MLA RoPE part of Q and K before quantization (#23305)
  _Files: `cpp/tensorrt_llm/kernels/mlaKernels.cu`, `cpp/tensorrt_llm/kernels/mlaKernels.h`, `cpp/tensorrt_llm/thop/mlaRopeInplaceOp.cpp`, `docs/source/features/quantization.md` _+10 more__
- **2026-12-13** [`4d763fe07e`](https://github.com/NVIDIA/TensorRT-LLM/commit/4d763fe07e) [#21265](https://github.com/NVIDIA/TensorRT-LLM/pull/21265)
  [None][perf] Kimi K3: start shared expert at MoE A2A dispatch for small batches (#21265)
  _Files: `tensorrt_llm/_torch/models/modeling_kimi_linear.py`, `tensorrt_llm/_torch/moe/fused_moe/configurable_moe.py`, `tensorrt_llm/_torch/moe/fused_moe/moe_scheduler.py`, `tests/unittest/_torch/moe/test_kimi_k3_mlp.py` _+1 more__
- **2026-12-13** [`f7e9a04802`](https://github.com/NVIDIA/TensorRT-LLM/commit/f7e9a04802) [#23590](https://github.com/NVIDIA/TensorRT-LLM/pull/23590)
  [None][test] Group MoE feature tests under features directory (#23590)
  _Files: `.github/CODEOWNERS`, `.pre-commit-config.yaml`, `jenkins/L0_MergeRequest.groovy`, `legacy-files.txt` _+26 more__
- **2026-12-13** [`e124355293`](https://github.com/NVIDIA/TensorRT-LLM/commit/e124355293) [#23752](https://github.com/NVIDIA/TensorRT-LLM/pull/23752)
  [https://nvbugs/7231770][fix] Ensure active CUDA context before CuTe DSL HardwareInfo occupancy queries (#23752)
  _Files: `3rdparty/vendor_patches/flashinfer-prims-ts.patch`, `3rdparty/vendor_sources.lock.yaml`, `tensorrt_llm/_torch/attention/backends/prims_ts/common/hardware.py`, `tensorrt_llm/_torch/cute_dsl_utils.py` _+4 more__
- **2026-12-12** [`5d0bb30d8d`](https://github.com/NVIDIA/TensorRT-LLM/commit/5d0bb30d8d) [#23629](https://github.com/NVIDIA/TensorRT-LLM/pull/23629)
  [None][feat] add modeling v2 support for dsv4.1 sm120 (#23629)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/deepseek_v41/flash_mxfp4__sm_120__tp4_moe_tp2_ep2/__init__.py`, `tensorrt_llm/_torch/modeling_v2/models/deepseek_v41/flash_mxfp4__sm_120__tp4_moe_tp2_ep2/attention.py`, `tensorrt_llm/_torch/modeling_v2/models/deepseek_v41/flash_mxfp4__sm_120__tp4_moe_tp2_ep2/modeling.py`, `tensorrt_llm/_torch/modeling_v2/models/deepseek_v41/flash_mxfp4__sm_120__tp4_moe_tp2_ep2/moe_weights.py` _+50 more__
- **2026-12-12** [`4377158f74`](https://github.com/NVIDIA/TensorRT-LLM/commit/4377158f74) [#23694](https://github.com/NVIDIA/TensorRT-LLM/pull/23694)
  [None][perf] Enable Rubin CuTe DSL MoE for Qwen3.8 Flash Next (#23694)
  _Files: `tensorrt_llm/_torch/custom_ops/cute_dsl_custom_ops.py`, `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/archs.py`, `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/ops/moe/fp4_moe_renorm_cute_dsl.py`, `tensorrt_llm/_torch/modeling_v2/models/qwen4_exp/qwen3_8_flash_next_nvfp4__sm_10x__default/modeling.py` _+12 more__
- **2026-12-12** [`ef3df25711`](https://github.com/NVIDIA/TensorRT-LLM/commit/ef3df25711) [#23666](https://github.com/NVIDIA/TensorRT-LLM/pull/23666)
  [None][test] Remove outdated and orphaned PyTorch modeling unit tests (#23666)
  _Files: `.claude/skills/perf-regression-cookbook/references/kv-cache-manager/qwen35-ssm-cache-fp32-fallback.md`, `.claude/skills/trtllm-model-onboard-multimodal/SKILL.md`, `.pre-commit-config.yaml`, `legacy-files.txt` _+43 more__
- **2026-12-11** [`ce45a0387f`](https://github.com/NVIDIA/TensorRT-LLM/commit/ce45a0387f) [#22100](https://github.com/NVIDIA/TensorRT-LLM/pull/22100)
  [None][feat] Adaptive EPLB: replicate hot experts and re-route tokens while decoding, with DSv4 + Kimi K3.1 on MegaMoE (#22100)
- **2026-12-11** [`92619c79f1`](https://github.com/NVIDIA/TensorRT-LLM/commit/92619c79f1) [#22982](https://github.com/NVIDIA/TensorRT-LLM/pull/22982)
  [TRTLLM-18391][feat] Support logprobs for spec dec with ADP (#22982)
  _Files: `cpp/tensorrt_llm/kernels/fusedSampling/fusedSamplingKernels.h`, `cpp/tensorrt_llm/kernels/fusedSampling/fusedSamplingKernelsCommon.cuh`, `cpp/tensorrt_llm/kernels/fusedSampling/fusedSamplingMultiCta.cu`, `cpp/tensorrt_llm/thop/fusedSamplingOp.cpp` _+51 more__
- **2026-12-11** [`220e99dd9a`](https://github.com/NVIDIA/TensorRT-LLM/commit/220e99dd9a) [#23608](https://github.com/NVIDIA/TensorRT-LLM/pull/23608)
  [TRTLLM-18573][fix] Restore GLM-5.2 NVFP4 high-throughput warmup (#23608)
  _Files: `tensorrt_llm/_torch/attention/ATTENTION_DEVELOPER_GUIDE.md`, `tensorrt_llm/_torch/attention/backends/fmha/prims_ts_dsa_sparse_mla.py`, `tensorrt_llm/_torch/attention/backends/sparse/dsa/cache_manager.py`, `tensorrt_llm/_torch/modeling_v2/models/glm_moe_dsa/glm_5_2_nvfp4__sm_107__high_throughput/modeling.py` _+6 more__
- **2026-12-11** [`d65f59f02e`](https://github.com/NVIDIA/TensorRT-LLM/commit/d65f59f02e) [#23418](https://github.com/NVIDIA/TensorRT-LLM/pull/23418)
  [TRTLLM-18408][refactor] Pilot a shared TRTLLM-Gen NVFP4 core for V1 and Modeling V2 (#23418)
  _Files: `tensorrt_llm/_torch/modeling_v2/catalog/_op.py`, `tensorrt_llm/_torch/modeling_v2/catalog/moe/fp4_block_scale_moe_runner.py`, `tensorrt_llm/_torch/modeling_v2/catalog/moe/trtllm_gen_nvfp4_moe.py`, `tensorrt_llm/_torch/modeling_v2/models/deepseek_v3/r1_0528_nvfp4__sm_10x__default/modeling.py` _+18 more__
- **2026-12-11** [`9c7afdb5e8`](https://github.com/NVIDIA/TensorRT-LLM/commit/9c7afdb5e8) [#22395](https://github.com/NVIDIA/TensorRT-LLM/pull/22395)
  [None][perf] Register the hot torch.library custom ops with fast_custom_op (#22395)
  _Files: `tensorrt_llm/_torch/attention/backends/sparse/dsa/custom_ops.py`, `tensorrt_llm/_torch/attention/mla.py`, `tensorrt_llm/_torch/compilation/recover_pass.py`, `tensorrt_llm/_torch/compilation/utils.py` _+17 more__
- **2026-12-11** [`70bd6dc891`](https://github.com/NVIDIA/TensorRT-LLM/commit/70bd6dc891) [#23775](https://github.com/NVIDIA/TensorRT-LLM/pull/23775)
  [None][test] Add the Qwen4-35B-A3B routed-expert preset to bench_moe (#23775)
  _Files: `tests/microbenchmarks/bench_moe/BENCH_MOE_USER_GUIDE.md`, `tests/microbenchmarks/bench_moe/specs.py`_
- **2026-12-11** [`e87acdf219`](https://github.com/NVIDIA/TensorRT-LLM/commit/e87acdf219) [#23724](https://github.com/NVIDIA/TensorRT-LLM/pull/23724)
  [None][doc] Streamline MOE_DEVELOPER_GUIDE.md and trtllm-moe-develop skill around design rules (#23724)
  _Files: `.claude/skills/trtllm-moe-develop/SKILL.md`, `tensorrt_llm/_torch/moe/fused_moe/MOE_DEVELOPER_GUIDE.md`_
- **2026-12-11** [`1439b3d27e`](https://github.com/NVIDIA/TensorRT-LLM/commit/1439b3d27e) [#23656](https://github.com/NVIDIA/TensorRT-LLM/pull/23656)
  [TRTLLM-18426][feat] Add reference layouts for MoE weight packing (#23656)
  _Files: `.github/CODEOWNERS`, `jenkins/scripts/cbts/cbts/rules/modeling_v2.py`, `tensorrt_llm/_torch/modeling_v2/weight_layout/__init__.py`, `tensorrt_llm/_torch/modeling_v2/weight_layout/common.py` _+23 more__
- **2026-12-11** [`4eaa97ef15`](https://github.com/NVIDIA/TensorRT-LLM/commit/4eaa97ef15) [#23310](https://github.com/NVIDIA/TensorRT-LLM/pull/23310)
  [None][perf] MegaMoE: port lossless SM103 mainloop/FC2 wait-read, post-drain EPDL and NVLink barrier V5/V6 atop #22663 (#23310)
  _Files: `tensorrt_llm/_torch/moe/custom_ops/cute_dsl_megamoe_custom_op.py`, `tensorrt_llm/_torch/moe/fused_moe/MOE_DEVELOPER_GUIDE.md`, `tensorrt_llm/_torch/moe/fused_moe/mega_moe/mega_moe_cute_dsl.py`, `tensorrt_llm/_torch/moe/kernels/cutedsl_megamoe/communication/internode/node_local_barrier.py` _+18 more__
- **2026-12-11** [`1f71e446d7`](https://github.com/NVIDIA/TensorRT-LLM/commit/1f71e446d7) [#23371](https://github.com/NVIDIA/TensorRT-LLM/pull/23371)
  [None][fix] Speed up tie-heavy GVR top-K decode and fix deterministic tie breaking (#23371)
  _Files: `tensorrt_llm/_torch/kernels/blackwell/top_k/gvr_topk_decode_self_sampling.py`, `tensorrt_llm/_torch/kernels/blackwell/top_k/gvr_topk_decode_self_sampling_host.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kernels/attention/gvr_topk_decode.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kernels/attention/gvr_topk_decode_clus.py` _+7 more__
- **2026-12-10** [`961a07217f`](https://github.com/NVIDIA/TensorRT-LLM/commit/961a07217f) [#22403](https://github.com/NVIDIA/TensorRT-LLM/pull/22403)
  [None][feat] Mooncake store: donate more host memory to the pool after warmup (#22403)
  _Files: `scripts/generate_trtllm_serve_schemas.py`, `tensorrt_llm/_torch/pyexecutor/connectors/mooncake_store/__init__.py`, `tensorrt_llm/_torch/pyexecutor/connectors/mooncake_store/donor.py`, `tensorrt_llm/_torch/pyexecutor/connectors/mooncake_store/ledger.py` _+17 more__
- **2026-12-10** [`dd852f3700`](https://github.com/NVIDIA/TensorRT-LLM/commit/dd852f3700) [#23553](https://github.com/NVIDIA/TensorRT-LLM/pull/23553)
  [https://nvbugs/7191647][fix] Add opt-in plain TMA scale-factor transport for large SM107 MegaMoE generation-phase workloads (#23553)
  _Files: `tensorrt_llm/_torch/moe/custom_ops/cute_dsl_megamoe_custom_op.py`, `tests/unittest/_torch/moe/test_dynamic_eplb_contracts.py`, `tests/unittest/_torch/moe/test_moe_impl.py`_
- **2026-12-10** [`da86c41fbb`](https://github.com/NVIDIA/TensorRT-LLM/commit/da86c41fbb) [#22499](https://github.com/NVIDIA/TensorRT-LLM/pull/22499)
  [TRTLLM-14889][feat] Qualify GLM-5 (DSA + FP8 block-scale MoE) on SM90 for MX (#22499)
  _Files: `docs/source/features/model-express.md`, `tensorrt_llm/_torch/models/checkpoints/mx/model_loading.py`, `tensorrt_llm/_torch/weight_sharing/__init__.py`, `tensorrt_llm/_torch/weight_sharing/post_transform_profiles.py` _+10 more__
- **2026-12-10** [`cc08ff285f`](https://github.com/NVIDIA/TensorRT-LLM/commit/cc08ff285f) [#23589](https://github.com/NVIDIA/TensorRT-LLM/pull/23589)
  [https://nvbugs/7213447][fix] Fix NVSHMEM IBGDA device enumeration overflow in deep_ep (#23589)
  _Files: `cpp/tensorrt_llm/deep_ep/CMakeLists.txt`, `cpp/tensorrt_llm/deep_ep/README.md`, `cpp/tensorrt_llm/deep_ep/nvshmem_ibgda_device_enum.patch`, `tests/integration/test_lists/test-db/l0_gb300.yml` _+1 more__
- **2026-12-10** [`00ab7edde6`](https://github.com/NVIDIA/TensorRT-LLM/commit/00ab7edde6) [#22208](https://github.com/NVIDIA/TensorRT-LLM/pull/22208)
  [https://nvbugs/7011813][fix] Gate NCCL EP on communicator capabilities (#22208)
  _Files: `docs/source/developer-guide/moe-perf-guide.md`, `pyproject.toml`, `tensorrt_llm/_torch/models/checkpoints/memory_init.py`, `tensorrt_llm/_torch/moe/fused_moe/communication/communication_factory.py` _+7 more__
- **2026-12-10** [`9622db89d1`](https://github.com/NVIDIA/TensorRT-LLM/commit/9622db89d1) [#23299](https://github.com/NVIDIA/TensorRT-LLM/pull/23299)
  [None][perf] Blackwell MoE: integrate SM103 Low-M tcgen05 FC1/FC2 kernels and M-way parallel Split-K route-quant (#23299)
  _Files: `cpp/tensorrt_llm/kernels/moe/CMakeLists.txt`, `cpp/tensorrt_llm/kernels/moe/sm103LowM/CMakeLists.txt`, `cpp/tensorrt_llm/kernels/moe/sm103LowM/sm103FastSharedFc1.cu`, `cpp/tensorrt_llm/kernels/moe/sm103LowM/sm103LowMMoe.h` _+24 more__
- **2026-12-10** [`6f690de0e3`](https://github.com/NVIDIA/TensorRT-LLM/commit/6f690de0e3) [#22371](https://github.com/NVIDIA/TensorRT-LLM/pull/22371)
  [TRTLLM-16622][perf] DeepSeek-V4.1: DSpark draft with a vocabulary-split head, stage-0 token table, Markov chain and draft MoE (#22371)
  _Files: `cpp/tensorrt_llm/thop/moe/trtllmGen/mxFp4BlockScaleMoe.cpp`, `docs/source/features/speculative-decoding.md`, `tensorrt_llm/_torch/attention/kernels/blackwell/dspark/attention.py`, `tensorrt_llm/_torch/attention/kernels/blackwell/dspark/attention_kernel.py` _+38 more__
- **2026-12-10** [`84c1da9754`](https://github.com/NVIDIA/TensorRT-LLM/commit/84c1da9754) [#23591](https://github.com/NVIDIA/TensorRT-LLM/pull/23591)
  [TRTLLM-18601][fix] Fix GB300 post-merge MPI root launch and _precision import in DeepSeek-V4.1 tests (#23591)
  _Files: `tests/integration/test_lists/waives.txt`, `tests/unittest/_torch/modeling_v2/models/deepseek_v41/_megamoe_placement_invariance.py`, `tests/unittest/_torch/modeling_v2/models/deepseek_v41/_megamoe_target_layer_matrix.py`, `tests/unittest/_torch/modeling_v2/models/deepseek_v41/flash_nvfp4__sm_103__dep/ops/moe/_cute_dsl_megamoe_nvfp4_op_matrix.py` _+2 more__
- **2026-12-10** [`ef6f0449af`](https://github.com/NVIDIA/TensorRT-LLM/commit/ef6f0449af) [#23124](https://github.com/NVIDIA/TensorRT-LLM/pull/23124)
  [None][perf] Shorten decode CUDA graph capture at startup (#23124)
  _Files: `docs/source/llm-api/index.md`, `tensorrt_llm/_torch/attention/backends/fmha/gqa_decode.py`, `tensorrt_llm/_torch/attention/backends/fmha/prims_ts.py`, `tensorrt_llm/_torch/attention/backends/sparse/qsa/prims_ts_core.py` _+82 more__
- **2026-12-10** [`36c8081347`](https://github.com/NVIDIA/TensorRT-LLM/commit/36c8081347) [#23693](https://github.com/NVIDIA/TensorRT-LLM/pull/23693)
  [None][doc] Update MoE Perf Dashboard data to 1.4.0rc6 (#23693)
  _Files: `docs/source/_static/moe-perf-dashboard/data.js`, `docs/source/developer-guide/moe-perf-guide.md`_
- **2026-12-10** [`fdc96cd4d5`](https://github.com/NVIDIA/TensorRT-LLM/commit/fdc96cd4d5) [#23637](https://github.com/NVIDIA/TensorRT-LLM/pull/23637)
  [None][test] Add VR200 Kimi K3 NVFP4 AgentX Pareto disaggregated perf recipes (#23637)
  _Files: `tests/scripts/perf-sanity/disaggregated/vr200_kimi-k3-nvfp4-dspark_agentx_con102_ctx16_dwdp16_gen6_helix8_moeep8_eplb0_dspark7_ccb-NIXL.yaml`, `tests/scripts/perf-sanity/disaggregated/vr200_kimi-k3-nvfp4-dspark_agentx_con1_ctx12_dwdp12_gen1_helix16_moetp16ep1_eplb0_dspark7_ccb-NIXL.yaml`, `tests/scripts/perf-sanity/disaggregated/vr200_kimi-k3-nvfp4-dspark_agentx_con348_ctx16_dwdp16_gen6_helix8_moeep8_eplb0_dspark7_ccb-NIXL.yaml`, `tests/scripts/perf-sanity/disaggregated/vr200_kimi-k3-nvfp4-dspark_agentx_con448_ctx12_dwdp12_gen4_helix8_moetp2ep4_eplb0_dspark5_ccb-NIXL.yaml` _+2 more__
- **2026-12-10** [`eec7393659`](https://github.com/NVIDIA/TensorRT-LLM/commit/eec7393659) [#23298](https://github.com/NVIDIA/TensorRT-LLM/pull/23298)
  [None][perf] CSA2 SM103: integrate bitwise-exact SparseTopK, MappedRadixTopK, ReindexSelect, Pre-MQA, StageCompactDedup/StageDequant, and FullLogits (#23298)
  _Files: `.github/CODEOWNERS`, `cpp/tensorrt_llm/CMakeLists.txt`, `cpp/tensorrt_llm/kernels/CMakeLists.txt`, `cpp/tensorrt_llm/kernels/csa2Indexer/CMakeLists.txt` _+19 more__
- **2026-12-09** [`192bfdcfc3`](https://github.com/NVIDIA/TensorRT-LLM/commit/192bfdcfc3) [#23296](https://github.com/NVIDIA/TensorRT-LLM/pull/23296)
  [None][perf] SM103 mHC/Norm: integrate deduplicated 256-bit Q-Norm 80T, TopkReduce, mHC Coef and Cluster PostCollapseNorm (#23296)
  _Files: `cpp/tensorrt_llm/CMakeLists.txt`, `cpp/tensorrt_llm/kernels/mhcKernels/CMakeLists.txt`, `cpp/tensorrt_llm/kernels/mhcKernels/sm103Common.cuh`, `cpp/tensorrt_llm/kernels/mhcKernels/sm103MhcKernels.cu` _+15 more__
- **2026-12-09** [`4734fd2e38`](https://github.com/NVIDIA/TensorRT-LLM/commit/4734fd2e38) [#23552](https://github.com/NVIDIA/TensorRT-LLM/pull/23552)
  [None][test] Prune Nemotron CI tests and tier the remaining coverage (#23552)
  _Files: `jenkins/L0_Test.groovy`, `tests/integration/defs/accuracy/references/acceptance_length.yaml`, `tests/integration/defs/accuracy/references/cnn_dailymail.yaml`, `tests/integration/defs/accuracy/references/gsm8k.yaml` _+60 more__
- **2026-12-09** [`8a57235d3f`](https://github.com/NVIDIA/TensorRT-LLM/commit/8a57235d3f) [#23611](https://github.com/NVIDIA/TensorRT-LLM/pull/23611)
  [None][perf] Kimi K3.1: key-sharded decode Top-K on the general Helix path (#23611)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kernels/attention/rubin_dsa_key_shard.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kimi_k31_pro_nvfp4__sm_107__helix8/kernels/attention/__init__.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kimi_k31_pro_nvfp4__sm_107__helix8/modeling.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/ops/attention/cute_dsl_fp8_paged_mqa_logits.py` _+9 more__
- **2026-12-09** [`fa18091352`](https://github.com/NVIDIA/TensorRT-LLM/commit/fa18091352) [#23155](https://github.com/NVIDIA/TensorRT-LLM/pull/23155)
  [None][test] Cut the pre-merge CI time of the indexer Top-K unit tests (#23155)
  _Files: `tests/integration/defs/agg_unit_mem_df.csv`, `tests/integration/defs/test_unittests.py`, `tests/integration/test_lists/test-db/l0_b200.yml`, `tests/integration/test_lists/test-db/l0_gb300.yml` _+7 more__
- **2026-12-09** [`ac5d7cae5a`](https://github.com/NVIDIA/TensorRT-LLM/commit/ac5d7cae5a) [#23381](https://github.com/NVIDIA/TensorRT-LLM/pull/23381)
  [None][test] Sample autotune in single-GPU MoE module tests (#23381)
  _Files: `tests/unittest/_torch/moe/test_moe_module.py`_
- **2026-12-09** [`e64b2cf2ce`](https://github.com/NVIDIA/TensorRT-LLM/commit/e64b2cf2ce) [#22635](https://github.com/NVIDIA/TensorRT-LLM/pull/22635)
  [TRTLLM-18000][feat] Accept precomputed prompt_embeds on the PyTorch backend (#22635)
  _Files: `cpp/tensorrt_llm/batch_manager/kv_cache_manager_v2/blockRadixTree.cpp`, `cpp/tensorrt_llm/batch_manager/kv_cache_manager_v2/eventData.cpp`, `cpp/tensorrt_llm/batch_manager/kv_cache_manager_v2/tokenIdExt.h`, `cpp/tensorrt_llm/nanobind/batch_manager/kvCacheManagerV2.cpp` _+91 more__
- **2026-12-08** [`9af9029969`](https://github.com/NVIDIA/TensorRT-LLM/commit/9af9029969) [#22285](https://github.com/NVIDIA/TensorRT-LLM/pull/22285)
  [TRTLLM-17824][feat] Online EPLB for the DeepSeek-R1 modeling_v2 target (#22285)
  _Files: `agent-flow/agent_flow/workflows/trtllm_modeling_v2/agents/skills/trtllm-modeling-v2-features/SKILL.md`, `agent-flow/agent_flow/workflows/trtllm_modeling_v2/agents/skills/trtllm-modeling-v2-features/references/features.md`, `cpp/tensorrt_llm/kernels/moe/loadBalance/moeLoadBalanceKernels.cu`, `cpp/tests/unit_tests/kernels/moe/moeLoadBalanceKernelTest.cpp` _+19 more__
- **2026-12-08** [`b85fe6dd3b`](https://github.com/NVIDIA/TensorRT-LLM/commit/b85fe6dd3b) [#23187](https://github.com/NVIDIA/TensorRT-LLM/pull/23187)
  [None][perf] mHC: fuse lossless MoeSharedAdd and BF16 MoeCombinePlane into post-collapse norm (#23187)
  _Files: `tensorrt_llm/_torch/kernels/blackwell/mhc/mhc_split_boundary.py`, `tensorrt_llm/_torch/models/modeling_deepseekv4.py`, `tensorrt_llm/_torch/models/modeling_deepseekv41.py`, `tensorrt_llm/_torch/modules/mhc/hyper_connection.py` _+7 more__
- **2026-12-08** [`ec2bca8d52`](https://github.com/NVIDIA/TensorRT-LLM/commit/ec2bca8d52) [#22291](https://github.com/NVIDIA/TensorRT-LLM/pull/22291)
  [None][feat] Refuse modeling_v2 step targets for engine features they do not declare (#22291)
  _Files: `tensorrt_llm/_torch/modeling_v2/FEATURES.md`, `tensorrt_llm/_torch/modeling_v2/README.md`, `tensorrt_llm/_torch/modeling_v2/_features.py`, `tensorrt_llm/_torch/modeling_v2/_router_index.py` _+39 more__
- **2026-12-08** [`4f036f4957`](https://github.com/NVIDIA/TensorRT-LLM/commit/4f036f4957) [#23405](https://github.com/NVIDIA/TensorRT-LLM/pull/23405)
  [None][feat] Kimi K3.1 SM107 DEP16: static expert placement from moe_config.load_balancer (#23405)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kimi_k31_pro_nvfp4__sm_107__dep16/modeling.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kimi_k31_pro_nvfp4__sm_107__dep16/weights.py`, `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/routing.py`, `tests/unittest/_torch/modeling_v2/models/kimi_k31/kimi_k31_pro_nvfp4__sm_107__tep8/test_modeling_v2_weights_modelopt.py` _+1 more__
- **2026-12-08** [`2d3bd6ba72`](https://github.com/NVIDIA/TensorRT-LLM/commit/2d3bd6ba72) [#22770](https://github.com/NVIDIA/TensorRT-LLM/pull/22770)
  [None][test] migrate MoE backend tests to impl IDs (#22770)
  _Files: `.claude/skills/trtllm-moe-develop/SKILL.md`, `tensorrt_llm/_torch/moe/fused_moe/MOE_DEVELOPER_GUIDE.md`, `tests/integration/defs/.test_durations`, `tests/integration/test_lists/test-db/l0_b200.yml` _+34 more__
- **2026-12-08** [`bbea3bcf51`](https://github.com/NVIDIA/TensorRT-LLM/commit/bbea3bcf51) [#23181](https://github.com/NVIDIA/TensorRT-LLM/pull/23181)
  [None][test] Follow up #22747 review items and fix telemetry, PyExecutor, and Phase-2 collection hangs (#23181)
  _Files: `cpp/tensorrt_llm/nanobind/runtime/hostfunc.cpp`, `jenkins/AGENTS.md`, `jenkins/scripts/ci_test_runner/__init__.py`, `jenkins/scripts/ci_test_runner/commands.py` _+16 more__

## Quantization  (21 commits)

- **2026-12-15** [`305076d301`](https://github.com/NVIDIA/TensorRT-LLM/commit/305076d301)
  [None][infra] Check in most recent lock file from nightly pipeline
  _Files: `security_scanning/docs/poetry.lock`, `security_scanning/examples/apps/poetry.lock`, `security_scanning/examples/models/contrib/hyperclovax/poetry.lock`, `security_scanning/examples/ngram/poetry.lock` _+8 more__
- **2026-12-14** [`09c970d1cf`](https://github.com/NVIDIA/TensorRT-LLM/commit/09c970d1cf) [#23901](https://github.com/NVIDIA/TensorRT-LLM/pull/23901)
  [https://nvbugs/7219416][fix] Stream Mistral Large 4 checkpoint shard reads across node-local ranks (#23901)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/mistral_large4/weight_table.py`, `tests/integration/test_lists/waives.txt`, `tests/unittest/_torch/modeling_v2/models/mistral_large4/mistral_large_4_nvfp4__sm_103__tp/test_modeling_v2_weight_manifest.py`_
- **2026-12-14** [`c900a8bcfb`](https://github.com/NVIDIA/TensorRT-LLM/commit/c900a8bcfb)
  [None][infra] Check in most recent lock file from nightly pipeline
  _Files: `security_scanning/examples/models/contrib/hyperclovax/poetry.lock`, `security_scanning/examples/ngram/poetry.lock`, `security_scanning/examples/quantization/poetry.lock`, `security_scanning/examples/ray_orchestrator/poetry.lock` _+5 more__
- **2026-12-13** [`6ec1069aef`](https://github.com/NVIDIA/TensorRT-LLM/commit/6ec1069aef)
  [None][infra] Check in most recent lock file from nightly pipeline
  _Files: `security_scanning/docs/poetry.lock`, `security_scanning/examples/apps/poetry.lock`, `security_scanning/examples/models/contrib/hyperclovax/poetry.lock`, `security_scanning/examples/models/contrib/hyperclovax/pyproject.toml` _+8 more__
- **2026-12-12** [`b97144e610`](https://github.com/NVIDIA/TensorRT-LLM/commit/b97144e610)
  [None][infra] Check in most recent lock file from nightly pipeline
  _Files: `security_scanning/examples/apps/poetry.lock`, `security_scanning/examples/models/contrib/hyperclovax/poetry.lock`, `security_scanning/examples/ngram/poetry.lock`, `security_scanning/examples/quantization/poetry.lock` _+8 more__
- **2026-12-11** [`a986c58bdd`](https://github.com/NVIDIA/TensorRT-LLM/commit/a986c58bdd) [#22628](https://github.com/NVIDIA/TensorRT-LLM/pull/22628)
  [TRTLLM-18080][feat] Serve Inkling-2-Small through the LLM API and trtllm-serve with a GSM8K gate (#22628)
  _Files: `docs/source/deployment-guide/deployment-guide-for-inkling-2-small-on-trtllm.md`, `docs/source/deployment-guide/index.rst`, `docs/source/models/supported-models.md`, `tensorrt_llm/_torch/modeling_v2/models/__init__.py` _+19 more__
- **2026-12-11** [`fb91bcc589`](https://github.com/NVIDIA/TensorRT-LLM/commit/fb91bcc589) [#23716](https://github.com/NVIDIA/TensorRT-LLM/pull/23716)
  [None][refactor] Split MiniMax-H3 Linear quantization GEMM paths into strategies and remove implicit V1 globals (#23716)
  _Files: `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/linear.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/linear_strategies.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/ops/nvfp4_gemm_allreduce.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/ops/quantized_gemm.py` _+6 more__
- **2026-12-11** [`8f26cbbf5c`](https://github.com/NVIDIA/TensorRT-LLM/commit/8f26cbbf5c)
  [None][infra] Check in most recent lock file from nightly pipeline
  _Files: `security_scanning/docs/poetry.lock`, `security_scanning/examples/apps/poetry.lock`, `security_scanning/examples/models/contrib/hyperclovax/poetry.lock`, `security_scanning/examples/ngram/poetry.lock` _+11 more__
- **2026-12-11** [`cca518a4d5`](https://github.com/NVIDIA/TensorRT-LLM/commit/cca518a4d5) [#23523](https://github.com/NVIDIA/TensorRT-LLM/pull/23523)
  [https://nvbugs/7095865][test] Unwaive Cosmos3 Edge FP8 smoke tests (#23523)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-10** [`fd8c69d1c7`](https://github.com/NVIDIA/TensorRT-LLM/commit/fd8c69d1c7) [#23644](https://github.com/NVIDIA/TensorRT-LLM/pull/23644)
  [https://nvbugs/7180233][test] Skip Qwen3.8 FP8 PLE offload test on Rubin drivers older than R620 and unwaive it (#23644)
  _Files: `tests/integration/defs/accuracy/test_llm_api_pytorch.py`, `tests/integration/defs/conftest.py`, `tests/integration/defs/pytest.ini`, `tests/integration/test_lists/waives.txt`_
- **2026-12-10** [`9c68cd191a`](https://github.com/NVIDIA/TensorRT-LLM/commit/9c68cd191a) [#23655](https://github.com/NVIDIA/TensorRT-LLM/pull/23655)
  [https://nvbugs/7201864][fix] Skip the multi-node TEP8 case on x86_64 (#23655)
  _Files: `tests/integration/defs/accuracy/modeling_v2/kimi_k31/kimi_k31_pro_nvfp4__sm_10x__default/test_accuracy.py`, `tests/integration/test_lists/waives.txt`, `tests/unittest/others/test_kimi_k31_accuracy_launch_scope.py`_
- **2026-12-10** [`ee80c4d9e9`](https://github.com/NVIDIA/TensorRT-LLM/commit/ee80c4d9e9) [#22566](https://github.com/NVIDIA/TensorRT-LLM/pull/22566)
  [None][feat] Store Mooncake pool pages through the KV cache's cold-page codec (#22566)
  _Files: `cpp/tensorrt_llm/batch_manager/kv_cache_manager_v2/kvCacheManager.cpp`, `cpp/tensorrt_llm/batch_manager/kv_cache_manager_v2/kvCacheManager.h`, `cpp/tensorrt_llm/nanobind/batch_manager/kvCacheManagerV2.cpp`, `docs/source/developer-guide/kv-cache-compression-development.md` _+25 more__
- **2026-12-10** [`d20b2cd962`](https://github.com/NVIDIA/TensorRT-LLM/commit/d20b2cd962)
  [None][infra] Check in most recent lock file from nightly pipeline
  _Files: `security_scanning/examples/models/contrib/hyperclovax/poetry.lock`, `security_scanning/examples/ngram/poetry.lock`, `security_scanning/examples/quantization/poetry.lock`, `security_scanning/examples/ray_orchestrator/poetry.lock` _+6 more__
- **2026-12-09** [`ec10c0199d`](https://github.com/NVIDIA/TensorRT-LLM/commit/ec10c0199d) [#21089](https://github.com/NVIDIA/TensorRT-LLM/pull/21089)
  [TRTLLM-18512][feat] MiniMax-H3 Modeling V2: load pre-quantized NVFP4 / FP8 checkpoints (#21089)
  _Files: `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/linear.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/projection_weights.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/components/transformer.py`, `tensorrt_llm/_torch/visual_gen/modeling_v2/models/minimax_h3/weights.py` _+1 more__
- **2026-12-09** [`8629ecdf7d`](https://github.com/NVIDIA/TensorRT-LLM/commit/8629ecdf7d) [#23476](https://github.com/NVIDIA/TensorRT-LLM/pull/23476)
  [None][feat] Add Qwen4-35B-A3B model support and RTX PRO 6000 recipes (#23476)
  _Files: `examples/configs/curated/lookup.yaml`, `examples/configs/curated/qwen4-35b-a3b-bf16-rtx-pro-6000.yaml`, `examples/configs/curated/qwen4-35b-a3b-fp8-rtx-pro-6000.yaml`, `tensorrt_llm/_torch/configs/__init__.py` _+13 more__
- **2026-12-09** [`01c608696a`](https://github.com/NVIDIA/TensorRT-LLM/commit/01c608696a) [#22512](https://github.com/NVIDIA/TensorRT-LLM/pull/22512)
  [None][feat] Kimi K3 NVFP4 on Rubin (SM107): ultra-low-latency Helix16 modeling_v2 target (#22512)
- **2026-12-09** [`f9a0895861`](https://github.com/NVIDIA/TensorRT-LLM/commit/f9a0895861) [#22622](https://github.com/NVIDIA/TensorRT-LLM/pull/22622)
  [None][feat] TurboQuant cold pages: fractional bits (2.5 and 3.5) (#22622)
  _Files: `docs/source/developer-guide/kv-cache-compression-development.md`, `docs/source/features/kv-cache-compression.md`, `examples/kv_cache_compression/turboquant_cold_page.md`, `tensorrt_llm/_torch/kv_cache_compression/quantization_for_cold_page/turboquant_kernels.py` _+10 more__
- **2026-12-09** [`93d4451b09`](https://github.com/NVIDIA/TensorRT-LLM/commit/93d4451b09) [#22648](https://github.com/NVIDIA/TensorRT-LLM/pull/22648)
  [None][feat] FLUX 3: fused Prims-TS / SM120 block GEMMs, fused per-token AdaLN (#22648)
  _Files: `docs/source/models/visual-generation.md`, `tensorrt_llm/_torch/visual_gen/cute_dsl_kernels/sm120/__init__.py`, `tensorrt_llm/_torch/visual_gen/cute_dsl_kernels/sm120/flux3_sm120_nvfp4.py`, `tensorrt_llm/_torch/visual_gen/cute_dsl_kernels/sm120/flux3_sm120_nvfp4_kernel.py` _+24 more__
- **2026-12-08** [`2703c431d6`](https://github.com/NVIDIA/TensorRT-LLM/commit/2703c431d6) [#23189](https://github.com/NVIDIA/TensorRT-LLM/pull/23189)
  [None][perf] Blackwell persistent GEMM: add exact Block-32 Gumbel-Max argmax epilogue (#23189)
  _Files: `tensorrt_llm/_torch/kernels/blackwell/argmax_epilogue.py`, `tensorrt_llm/_torch/kernels/blackwell/dense_blockscaled_gemm_persistent.py`, `tensorrt_llm/_torch/kernels/blackwell/dense_gemm_persistent.py`, `tensorrt_llm/_torch/models/modeling_deepseekv4.py` _+16 more__
- **2026-12-08** [`fbf13a49fe`](https://github.com/NVIDIA/TensorRT-LLM/commit/fbf13a49fe) [#23373](https://github.com/NVIDIA/TensorRT-LLM/pull/23373)
  [None][test] Fix Mistral Large 4 GB300 perf-sanity wiring and add AgentX Pareto cases (#23373)
  _Files: `jenkins/L0_Test.groovy`, `tests/integration/test_lists/test-db/l0_gb300_multi_gpus_perf_sanity.yml`, `tests/integration/test_lists/test-db/l0_gb300_multi_nodes_perf_sanity.yml`, `tests/scripts/perf-sanity/aggregated/gb300_mistral_large_4_nvfp4_agentx_grace_blackwell.yaml` _+5 more__
- **2026-12-08** [`05562e6444`](https://github.com/NVIDIA/TensorRT-LLM/commit/05562e6444)
  [None][infra] Check in most recent lock file from nightly pipeline
  _Files: `security_scanning/examples/apps/poetry.lock`, `security_scanning/examples/models/contrib/hyperclovax/poetry.lock`, `security_scanning/examples/ngram/poetry.lock`, `security_scanning/examples/quantization/poetry.lock` _+7 more__

## Other  (18 commits)

- **2026-12-15** [`1638b6015a`](https://github.com/NVIDIA/TensorRT-LLM/commit/1638b6015a) [#22450](https://github.com/NVIDIA/TensorRT-LLM/pull/22450)
  [TRTLLM-17780][feat] Add MultimodalModelForCausalLM for Modeling V2 vision-language models (#22450)
- **2026-12-15** [`46a3d7e13c`](https://github.com/NVIDIA/TensorRT-LLM/commit/46a3d7e13c) [#23768](https://github.com/NVIDIA/TensorRT-LLM/pull/23768)
  [None][doc] Add ASD-STE100 writing rule to AGENTS.md (#23768)
  _Files: `AGENTS.md`_
- **2026-12-14** [`6b16fcf5bd`](https://github.com/NVIDIA/TensorRT-LLM/commit/6b16fcf5bd) [#23458](https://github.com/NVIDIA/TensorRT-LLM/pull/23458)
  [https://nvbugs/7001845][fix] Reject ambiguous media URL backslashes (#23458)
  _Files: `tensorrt_llm/inputs/media_io.py`, `tests/unittest/inputs/test_url_validation.py`_
- **2026-12-14** [`be0ef84367`](https://github.com/NVIDIA/TensorRT-LLM/commit/be0ef84367) [#23630](https://github.com/NVIDIA/TensorRT-LLM/pull/23630)
  [None][test] Enable Pyrefly missing-attribute checks in tests (#23630)
- **2026-12-14** [`11d44213c0`](https://github.com/NVIDIA/TensorRT-LLM/commit/11d44213c0) [#23391](https://github.com/NVIDIA/TensorRT-LLM/pull/23391)
  [None][test] Accelerate KVCacheManagerV2 unit tests and batch FakeEngine kernels (#23391)
  _Files: `tests/unittest/kv_cache_manager_v2_tests/fake_engine.py`, `tests/unittest/kv_cache_manager_v2_tests/kernels.py`, `tests/unittest/kv_cache_manager_v2_tests/test_kv_cache_manager_v2.py`, `tests/unittest/kv_cache_manager_v2_tests/test_remote_level.py`_
- **2026-12-14** [`1ea99baa26`](https://github.com/NVIDIA/TensorRT-LLM/commit/1ea99baa26) [#23677](https://github.com/NVIDIA/TensorRT-LLM/pull/23677)
  [https://nvbugs/7208078][fix] Emit x86_64 .incbin cubin payloads into SHF_X86_64_LARGE .lrodata (#23677)
  _Files: `cpp/cmake/modules/tllm_cubin_archive.cmake`, `cpp/cmake/modules/tllm_link_cubin_lrodata.py`, `cpp/cmake/templates/tllm_incbin_lrodata.lds`, `cpp/include/tensorrt_llm/common/cubinIncbin.h` _+5 more__
- **2026-12-11** [`a80e85054d`](https://github.com/NVIDIA/TensorRT-LLM/commit/a80e85054d) [#23766](https://github.com/NVIDIA/TensorRT-LLM/pull/23766)
  [https://nvbugs/7232907][fix] Use neutral text for generation probes (#23766)
  _Files: `tests/integration/defs/accuracy/modeling_v2/_e2e.py`_
- **2026-12-10** [`ad596141e6`](https://github.com/NVIDIA/TensorRT-LLM/commit/ad596141e6) [#23741](https://github.com/NVIDIA/TensorRT-LLM/pull/23741)
  [https://nvbugs/7230368][fix] Clear BASH_ENV and ENV in PackageLocationTest fixture (#23741)
  _Files: `cpp/tests/unit_tests/common/packageLocationTest.cpp`_
- **2026-12-10** [`39e9d4534b`](https://github.com/NVIDIA/TensorRT-LLM/commit/39e9d4534b) [#22978](https://github.com/NVIDIA/TensorRT-LLM/pull/22978)
  [None][feat] Add Nemotron shortcut model support to Modeling V2 (#22978)
- **2026-12-09** [`d4a3dcbe60`](https://github.com/NVIDIA/TensorRT-LLM/commit/d4a3dcbe60) [#23673](https://github.com/NVIDIA/TensorRT-LLM/pull/23673)
  [https://nvbugs/7224250][fix] Isolate multi-GiB KVCM2 unit tests from xdist workers to prevent A10 OOM (#23673)
  _Files: `tests/unittest/kv_cache_manager_v2_tests/test_kv_cache_manager_v2.py`_
- **2026-12-09** [`5bb87feaed`](https://github.com/NVIDIA/TensorRT-LLM/commit/5bb87feaed) [#23313](https://github.com/NVIDIA/TensorRT-LLM/pull/23313)
  [None][test] Cut pre-merge unit-test GPU time on the B200 and GB300 lists (#23313)
  _Files: `tests/integration/test_lists/test-db/l0_b200.yml`, `tests/integration/test_lists/test-db/l0_gb300.yml`_
- **2026-12-09** [`8679f1ecba`](https://github.com/NVIDIA/TensorRT-LLM/commit/8679f1ecba) [#21146](https://github.com/NVIDIA/TensorRT-LLM/pull/21146)
  [None][fix] Require openai>=1.108.1 for the Responses types trtllm-serve imports (#21146)
  _Files: `requirements.txt`, `tests/unittest/others/test_web_dependency_security.py`_
- **2026-12-09** [`da96bfa16d`](https://github.com/NVIDIA/TensorRT-LLM/commit/da96bfa16d) [#23622](https://github.com/NVIDIA/TensorRT-LLM/pull/23622)
  [https://nvbugs/7220583][fix] Remove review attribution from disagg readiness test docstring (#23622)
  _Files: `tests/unittest/others/test_disagg_readiness_after_startup.py`_
- **2026-12-08** [`9e4745e6ce`](https://github.com/NVIDIA/TensorRT-LLM/commit/9e4745e6ce) [#17206](https://github.com/NVIDIA/TensorRT-LLM/pull/17206)
  [TRTLLM-13409][fix] stop reporting disagg readiness for workers that have died (#17206)
  _Files: `tensorrt_llm/serve/disagg_coordinator.py`, `tensorrt_llm/serve/router.py`, `tests/unittest/others/test_disagg_readiness_after_startup.py`_
- **2026-12-08** [`bcf3fa60f7`](https://github.com/NVIDIA/TensorRT-LLM/commit/bcf3fa60f7) [#22574](https://github.com/NVIDIA/TensorRT-LLM/pull/22574)
  [None][chore] Update NCCL EP to 0.3.1 (#22574)
  _Files: `3rdparty/fetch_content.json`, `3rdparty/patches/nccl_ep_group_timeout.patch`, `cpp/tensorrt_llm/nccl_extensions/CMakeLists.txt`, `setup.py`_
- **2026-12-08** [`5ce8705e4a`](https://github.com/NVIDIA/TensorRT-LLM/commit/5ce8705e4a) [#23560](https://github.com/NVIDIA/TensorRT-LLM/pull/23560)
  [None][test] Invalid L0 and QA test clean up (#23560)
  _Files: `tests/integration/test_lists/test-db/l0_b200.yml`, `tests/integration/test_lists/test-db/l0_cpu.yml`, `tests/integration/test_lists/test-db/l0_dgx_b200.yml`_
- **2026-12-08** [`38dee6205c`](https://github.com/NVIDIA/TensorRT-LLM/commit/38dee6205c) [#23557](https://github.com/NVIDIA/TensorRT-LLM/pull/23557)
  [None][chore] Add CODEOWNERS rules for tests/unittest/serve (#23557)
  _Files: `.github/CODEOWNERS`_
- **2026-12-08** [`bb32855a32`](https://github.com/NVIDIA/TensorRT-LLM/commit/bb32855a32) [#23488](https://github.com/NVIDIA/TensorRT-LLM/pull/23488)
  [None][chore] Add trt-llm-modeling-fallback to Modeling V2 per-model CODEOWNERS (#23488)
  _Files: `.github/CODEOWNERS`_

## Torch Path (_torch)  (16 commits)

- **2026-12-14** [`007b64534b`](https://github.com/NVIDIA/TensorRT-LLM/commit/007b64534b) [#23756](https://github.com/NVIDIA/TensorRT-LLM/pull/23756)
  [None][doc] Document VisualGen pre-merge CI criteria and test-db split guidelines (#23756)
  _Files: `tensorrt_llm/_torch/visual_gen/ENGINEERING_CRITERIA.md`, `tests/integration/test_lists/AGENTS.md`, `tests/unittest/_torch/visual_gen/AGENTS.md`_
- **2026-12-14** [`01d566e5cd`](https://github.com/NVIDIA/TensorRT-LLM/commit/01d566e5cd) [#20859](https://github.com/NVIDIA/TensorRT-LLM/pull/20859)
  [#20407][perf] Add optional nanobind profiler scopes (#20859)
  _Files: `3rdparty/fetch_content.json`, `3rdparty/patches/nanobind_pytorch_profiler.patch`, `cpp/CMakeLists.txt`, `cpp/tensorrt_llm/nanobind/CMakeLists.txt` _+11 more__
- **2026-12-14** [`060f682407`](https://github.com/NVIDIA/TensorRT-LLM/commit/060f682407) [#23799](https://github.com/NVIDIA/TensorRT-LLM/pull/23799)
  [None][doc] Update Modeling V2 support matrix and require check in code rules (#23799)
  _Files: `.agents/skills/modeling-v2-code-rules/SKILL.md`, `AGENTS.md`, `docs/source/models/supported-models.md`, `tensorrt_llm/_torch/modeling_v2/CODE_RULES.md` _+3 more__
- **2026-12-12** [`495d5c508e`](https://github.com/NVIDIA/TensorRT-LLM/commit/495d5c508e) [#23647](https://github.com/NVIDIA/TensorRT-LLM/pull/23647)
  [None][test] Optimize Ray test_ops and test_multi_instance CI time (#23647)
  _Files: `tests/integration/test_lists/test-db/l0_dgx_h100.yml`, `tests/unittest/_torch/ray_orchestrator/conftest.py`, `tests/unittest/_torch/ray_orchestrator/multi_gpu/test_multi_instance.py`, `tests/unittest/_torch/ray_orchestrator/multi_gpu/test_ops.py`_
- **2026-12-11** [`3429d018f7`](https://github.com/NVIDIA/TensorRT-LLM/commit/3429d018f7) [#23457](https://github.com/NVIDIA/TensorRT-LLM/pull/23457)
  [https://nvbugs/7129533][fix] Validate LLaVA feature ranks (#23457)
  _Files: `tensorrt_llm/_torch/models/modeling_llava_next.py`, `tests/unittest/_torch/multimodal/test_external_embedding.py`_
- **2026-12-11** [`8ac78e539b`](https://github.com/NVIDIA/TensorRT-LLM/commit/8ac78e539b) [#23627](https://github.com/NVIDIA/TensorRT-LLM/pull/23627)
  [None][test] Batch VisualGen unittest entries at directory level in l0_cpu and l0_b200 (#23627)
  _Files: `jenkins/scripts/cbts/cbts/blocks.py`, `jenkins/scripts/cbts/cbts/rules/_helpers.py`, `tests/integration/test_lists/test-db/l0_b200.yml`, `tests/integration/test_lists/test-db/l0_cpu.yml` _+4 more__
- **2026-12-11** [`f95d0e6548`](https://github.com/NVIDIA/TensorRT-LLM/commit/f95d0e6548) [#21828](https://github.com/NVIDIA/TensorRT-LLM/pull/21828)
  [https://nvbugs/6999607][fix] Make VisualGen checkpoint prefetch node-local and collective-safe (#21828)
  _Files: `tensorrt_llm/_torch/visual_gen/checkpoints/prefetch.py`, `tests/integration/test_lists/test-db/l0_cpu.yml`, `tests/integration/test_lists/test-db/l0_dgx_b200.yml`, `tests/unittest/_torch/visual_gen/multi_gpu/test_checkpoint_prefetch_distributed.py` _+1 more__
- **2026-12-10** [`80aea18bda`](https://github.com/NVIDIA/TensorRT-LLM/commit/80aea18bda) [#23576](https://github.com/NVIDIA/TensorRT-LLM/pull/23576)
  [None][test] Offload cpu_only sampler tests and fix test_best_of_n (#23576)
  _Files: `tests/integration/test_lists/test-db/l0_cpu.yml`, `tests/unittest/_torch/sampler/test_best_of_n.py`, `tests/unittest/_torch/sampler/test_in_graph_sampling.py`, `tests/unittest/_torch/sampler/test_watermark.py`_
- **2026-12-10** [`4241977e3a`](https://github.com/NVIDIA/TensorRT-LLM/commit/4241977e3a) [#23561](https://github.com/NVIDIA/TensorRT-LLM/pull/23561)
  [None][infra] Consolidate HW-agnostic sampler unit tests onto A10 pre-merge (#23561)
  _Files: `tests/integration/test_lists/test-db/l0_a10.yml`, `tests/integration/test_lists/test-db/l0_a30.yml`, `tests/integration/test_lists/test-db/l0_b200.yml`, `tests/integration/test_lists/test-db/l0_cpu.yml` _+3 more__
- **2026-12-10** [`99a2412da8`](https://github.com/NVIDIA/TensorRT-LLM/commit/99a2412da8) [#20858](https://github.com/NVIDIA/TensorRT-LLM/pull/20858)
  [#20407][perf] Trace native NCCL pipeline send and receive (#20858)
  _Files: `cpp/CMakeLists.txt`, `cpp/tensorrt_llm/nanobind/CMakeLists.txt`, `cpp/tensorrt_llm/nanobind/bindings.cpp`, `cpp/tensorrt_llm/thop/CMakeLists.txt` _+13 more__
- **2026-12-10** [`3f30aa306e`](https://github.com/NVIDIA/TensorRT-LLM/commit/3f30aa306e) [#23297](https://github.com/NVIDIA/TensorRT-LLM/pull/23297)
  [None][doc] Clarify VisualGen Modeling V2 decision, OpWrapper, and fused-kernel boundaries (#23297)
  _Files: `tensorrt_llm/_torch/visual_gen/modeling_v2/README.md`_
- **2026-12-09** [`e3294709a1`](https://github.com/NVIDIA/TensorRT-LLM/commit/e3294709a1) [#20857](https://github.com/NVIDIA/TensorRT-LLM/pull/20857)
  [#20407][perf] Add MPI profiler metadata (#20857)
  _Files: `docs/source/developer-guide/profiler-metadata.md`, `tensorrt_llm/_profiler.py`, `tensorrt_llm/_torch/distributed/communicator.py`, `tests/unittest/_torch/distributed/test_communicator_profiler.py`_
- **2026-12-08** [`6f23fd7759`](https://github.com/NVIDIA/TensorRT-LLM/commit/6f23fd7759) [#21973](https://github.com/NVIDIA/TensorRT-LLM/pull/21973)
  [https://nvbugs/7026168][fix] Skip eager NCCL-window layer scopes until the first window request (#21973)
  _Files: `cpp/tensorrt_llm/common/ncclUtils.cpp`, `cpp/tensorrt_llm/common/ncclUtils.h`, `cpp/tensorrt_llm/thop/allreduceOp.cpp`, `cpp/tests/unit_tests/multi_gpu/ncclUtilsTest.cpp` _+4 more__
- **2026-12-08** [`d85beeb18a`](https://github.com/NVIDIA/TensorRT-LLM/commit/d85beeb18a) [#23380](https://github.com/NVIDIA/TensorRT-LLM/pull/23380)
  [None][test] Trim pre-merge test cases and drop dead accuracy entries (#23380)
  _Files: `tests/integration/defs/accuracy/test_llm_api_pytorch.py`, `tests/integration/test_lists/test-db/l0_b200.yml`, `tests/integration/test_lists/test-db/l0_b300.yml`, `tests/integration/test_lists/test-db/l0_dgx_b200.yml` _+6 more__
- **2026-12-08** [`38bc373c54`](https://github.com/NVIDIA/TensorRT-LLM/commit/38bc373c54) [#23183](https://github.com/NVIDIA/TensorRT-LLM/pull/23183)
  [None][doc] Modeling V2: code rules and a skill that checks a pull request against them (#23183)
  _Files: `.agents/skills/modeling-v2-code-rules/SKILL.md`, `.agents/skills/modeling-v2-code-rules/references/examples.md`, `.claude/skills/modeling-v2-code-rules`, `AGENTS.md` _+2 more__
- **2026-12-08** [`a08399bed3`](https://github.com/NVIDIA/TensorRT-LLM/commit/a08399bed3) [#23361](https://github.com/NVIDIA/TensorRT-LLM/pull/23361)
  [None][perf] Avoid repeated torch.cat in RADIO apply_pos_enc_dynamic (#23361)
  _Files: `tensorrt_llm/_torch/models/modeling_radio.py`, `tests/unittest/_torch/modeling/test_modeling_radio.py`_

## Disaggregation / KV  (14 commits)

- **2026-12-14** [`9a4b804826`](https://github.com/NVIDIA/TensorRT-LLM/commit/9a4b804826) [#23035](https://github.com/NVIDIA/TensorRT-LLM/pull/23035)
  [https://nvbugs/7076975][fix] Keep generation-only multimodal requests from delaying image requests or stopping the executor in disaggregated serving (#23035)
  _Files: `tensorrt_llm/_torch/pyexecutor/llm_request.py`, `tensorrt_llm/_torch/pyexecutor/py_executor.py`, `tensorrt_llm/_torch/pyexecutor/scheduler/scheduler.py`, `tests/unittest/_torch/pyexecutor/test_multimodal_scheduler.py`_
- **2026-12-14** [`a4c06cf5e4`](https://github.com/NVIDIA/TensorRT-LLM/commit/a4c06cf5e4) [#22950](https://github.com/NVIDIA/TensorRT-LLM/pull/22950)
  [None][fix] Release the encoder's exported embedding handles when EPD prefill rejects a request before opening them (#22950)
  _Files: `docs/source/developer-guide/multimodal.md`, `tensorrt_llm/_torch/disaggregation/encoder_nixl.py`, `tensorrt_llm/_torch/disaggregation/encoder_output.py`, `tensorrt_llm/grpc/openengine/servicer.py` _+5 more__
- **2026-12-14** [`33596eafe2`](https://github.com/NVIDIA/TensorRT-LLM/commit/33596eafe2) [#23915](https://github.com/NVIDIA/TensorRT-LLM/pull/23915)
  [https://nvbugs/7241588][fix] Drain private event loop executor before weakref GC check (#23915)
  _Files: `tests/unittest/disaggregated/test_etcd_cluster_storage.py`_
- **2026-12-12** [`d9e28b2953`](https://github.com/NVIDIA/TensorRT-LLM/commit/d9e28b2953) [#23582](https://github.com/NVIDIA/TensorRT-LLM/pull/23582)
  [None][fix] Fail only requests with non-finite logits instead of asserting (#23582)
  _Files: `tensorrt_llm/_torch/pyexecutor/_util.py`, `tensorrt_llm/_torch/pyexecutor/llm_request.py`, `tensorrt_llm/_torch/pyexecutor/py_executor.py`, `tensorrt_llm/_torch/pyexecutor/sampler/sampler.py` _+12 more__
- **2026-12-11** [`a4dc5eb67e`](https://github.com/NVIDIA/TensorRT-LLM/commit/a4dc5eb67e) [#23784](https://github.com/NVIDIA/TensorRT-LLM/pull/23784)
  [https://nvbugs/6858514][fix] Validate disaggregated request types against cache transceiver capability (#23784)
  _Files: `tensorrt_llm/executor/base_worker.py`, `tensorrt_llm/serve/openai_server.py`, `tests/test_common/serve/app_factory.py`, `tests/unittest/disaggregated/test_disagg_internal_auth.py` _+5 more__
- **2026-12-11** [`00cdea53e9`](https://github.com/NVIDIA/TensorRT-LLM/commit/00cdea53e9) [#21448](https://github.com/NVIDIA/TensorRT-LLM/pull/21448)
  [TRTLLM-17261][refactor] Add the trtllm-serve router skeleton and move /health, /version and /v1/models into ops.system (#21448)
  _Files: `.github/CODEOWNERS`, `.pre-commit-config.yaml`, `jenkins/L0_MergeRequest.groovy`, `legacy-files.txt` _+24 more__
- **2026-12-11** [`9c007f8be2`](https://github.com/NVIDIA/TensorRT-LLM/commit/9c007f8be2) [#22687](https://github.com/NVIDIA/TensorRT-LLM/pull/22687)
  [TRTLLM-17529][refactor] separate response completion from resource release (#22687)
  _Files: `tensorrt_llm/_torch/disaggregation/orchestration/coordinator.py`, `tensorrt_llm/_torch/disaggregation/orchestration/interfaces.py`, `tensorrt_llm/_torch/pyexecutor/llm_request.py`, `tensorrt_llm/_torch/pyexecutor/py_executor.py` _+21 more__
- **2026-12-11** [`4a183041fd`](https://github.com/NVIDIA/TensorRT-LLM/commit/4a183041fd) [#23717](https://github.com/NVIDIA/TensorRT-LLM/pull/23717)
  [https://nvbugs/6025177][test] Restrict Kimi KV cache QA to SM100 and SM103 (#23717)
  _Files: `tests/integration/defs/test_e2e.py`_
- **2026-12-10** [`cbbbddac36`](https://github.com/NVIDIA/TensorRT-LLM/commit/cbbbddac36) [#23311](https://github.com/NVIDIA/TensorRT-LLM/pull/23311)
  [None][perf] Disagg NIXL: add progress delay, UCX workers, NUMA affinity, and DRAM coalescing in transferAgent (#23311)
  _Files: `cpp/include/tensorrt_llm/executor/transferAgent.h`, `cpp/tensorrt_llm/executor/cache_transmission/nixl_utils/agentBindings.cpp`, `cpp/tensorrt_llm/executor/cache_transmission/nixl_utils/transferAgent.cpp`, `cpp/tensorrt_llm/executor/cache_transmission/nixl_utils/transferAgent.h` _+21 more__
- **2026-12-10** [`bb3a9496b2`](https://github.com/NVIDIA/TensorRT-LLM/commit/bb3a9496b2) [#22844](https://github.com/NVIDIA/TensorRT-LLM/pull/22844)
  [TRTLLM-18004][feat] Accept prompt_embeds on trtllm-serve completions and chat (#22844)
  _Files: `docs/source/commands/trtllm-serve/trtllm-serve.rst`, `tensorrt_llm/commands/serve.py`, `tensorrt_llm/inputs/prompt_embeds.py`, `tensorrt_llm/inputs/utils.py` _+25 more__
- **2026-12-09** [`10cb3e64a2`](https://github.com/NVIDIA/TensorRT-LLM/commit/10cb3e64a2) [#23597](https://github.com/NVIDIA/TensorRT-LLM/pull/23597)
  [https://nvbugs/7217805][fix] Pin UCX_NET_DEVICES=lo in GPU transfer lifecycle tests (#23597)
  _Files: `tests/unittest/disaggregated/test_transfer_lifecycle_gpu.py`, `tests/unittest/disaggregated/test_transfer_lifecycle_startup.py`_
- **2026-12-08** [`40e99cd14f`](https://github.com/NVIDIA/TensorRT-LLM/commit/40e99cd14f) [#23327](https://github.com/NVIDIA/TensorRT-LLM/pull/23327)
  [https://nvbugs/7162735][fix] Detect expired etcd leases and recover cached leases in Etcd3ClusterStorage (#23327)
  _Files: `tensorrt_llm/serve/cluster_storage.py`, `tests/integration/test_lists/waives.txt`, `tests/unittest/disaggregated/test_cluster_storage.py`, `tests/unittest/disaggregated/test_disagg_cluster_manager_worker.py` _+1 more__
- **2026-12-08** [`634f29f98d`](https://github.com/NVIDIA/TensorRT-LLM/commit/634f29f98d) [#23148](https://github.com/NVIDIA/TensorRT-LLM/pull/23148)
  [None][perf] Runtime host: skip unused V2 unique_tokens tracking and optimize disaggregated coordinator hot paths (#23148)
  _Files: `docs/source/features/disagg-serving.md`, `tensorrt_llm/_torch/pyexecutor/py_executor.py`, `tensorrt_llm/serve/coordinator_server.py`, `tensorrt_llm/serve/disagg_coordinator.py` _+4 more__
- **2026-12-08** [`8683040576`](https://github.com/NVIDIA/TensorRT-LLM/commit/8683040576) [#23085](https://github.com/NVIDIA/TensorRT-LLM/pull/23085)
  [None][fix] Refresh disconnected NIXL peers with single-flight probing and backoff (#23085)
  _Files: `docs/source/features/disagg-serving.md`, `tensorrt_llm/_torch/disaggregation/native/transfer.py`, `tests/unittest/bindings/test_transfer_agent_bindings.py`, `tests/unittest/disaggregated/test_agent_recovery.py`_

## Speculative Decoding  (10 commits)

- **2026-12-15** [`4a9f700b2e`](https://github.com/NVIDIA/TensorRT-LLM/commit/4a9f700b2e) [#23933](https://github.com/NVIDIA/TensorRT-LLM/pull/23933)
  [None][infra] Move HW-agnostic speculative functional tests to cheaper GPUs (#23933)
  _Files: `tests/integration/test_lists/test-db/l0_a100.yml`, `tests/integration/test_lists/test-db/l0_b200.yml`, `tests/integration/test_lists/test-db/l0_h100.yml`_
- **2026-12-14** [`ac54684f9d`](https://github.com/NVIDIA/TensorRT-LLM/commit/ac54684f9d) [#23499](https://github.com/NVIDIA/TensorRT-LLM/pull/23499)
  [None][perf] Speculative: add opt-in C++20 nanobind native host loops for spec sampler and PyExecutor (#23499)
  _Files: `cpp/tensorrt_llm/nanobind/CMakeLists.txt`, `cpp/tensorrt_llm/nanobind/bindings.cpp`, `cpp/tensorrt_llm/nanobind/specHost/specHost.cpp`, `cpp/tensorrt_llm/nanobind/specHost/specHost.h` _+8 more__
- **2026-12-14** [`2524209951`](https://github.com/NVIDIA/TensorRT-LLM/commit/2524209951) [#23937](https://github.com/NVIDIA/TensorRT-LLM/pull/23937)
  [None][test] Mark device-free speculative hw_agnostic tests as cpu_only (#23937)
  _Files: `tests/unittest/_torch/speculative/hw_agnostic/test_advanced_sampling_mode.py`, `tests/unittest/_torch/speculative/hw_agnostic/test_cheap_pad_sampling.py`, `tests/unittest/_torch/speculative/hw_agnostic/test_dspark_cuda_graph.py`, `tests/unittest/_torch/speculative/hw_agnostic/test_dspark_model_engine_runtime.py` _+4 more__
- **2026-12-12** [`754f8bca2e`](https://github.com/NVIDIA/TensorRT-LLM/commit/754f8bca2e) [#22856](https://github.com/NVIDIA/TensorRT-LLM/pull/22856)
  [TRTLLM-17997][feat] Slice attached multimodal embeddings to each forward's rows (#22856)
  _Files: `tensorrt_llm/_torch/models/modeling_multimodal_mixin.py`, `tensorrt_llm/_torch/models/modeling_multimodal_utils.py`, `tensorrt_llm/_torch/models/modeling_nemotron_h_multimodal.py`, `tensorrt_llm/_torch/pyexecutor/engine/multimodal.py` _+18 more__
- **2026-12-10** [`48b814138d`](https://github.com/NVIDIA/TensorRT-LLM/commit/48b814138d) [#23628](https://github.com/NVIDIA/TensorRT-LLM/pull/23628)
  [TRTLLM-18614][feat] Add GenerationExecutorGrpcProxy as a gRPC peer of the ZMQ executor proxy (#23628)
  _Files: `tensorrt_llm/executor/utils.py`, `tensorrt_llm/llmapi/engine_client/executor.py`, `tensorrt_llm/llmapi/engine_client/grpc/errors.py`, `tensorrt_llm/llmapi/engine_client/grpc/request_mapper.py` _+15 more__
- **2026-12-10** [`4d11c9fe77`](https://github.com/NVIDIA/TensorRT-LLM/commit/4d11c9fe77) [#23562](https://github.com/NVIDIA/TensorRT-LLM/pull/23562)
  [None][test] Reuse engines and offload validation in test_beam_search_speculative_d2h (#23562)
  _Files: `tests/integration/test_lists/test-db/l0_cpu.yml`, `tests/unittest/_torch/sampler/test_beam_search_speculative_d2h.py`_
- **2026-12-10** [`8176443b35`](https://github.com/NVIDIA/TensorRT-LLM/commit/8176443b35) [#23201](https://github.com/NVIDIA/TensorRT-LLM/pull/23201)
  [None][infra] Reduce redundant GPU coverage for Eagle3 and beam search (#23201)
  _Files: `docs/source/developer-guide/ci-overview.md`, `tests/integration/defs/agg_unit_mem_df.csv`, `tests/integration/test_lists/test-db/l0_a10.yml`, `tests/integration/test_lists/test-db/l0_a30.yml` _+4 more__
- **2026-12-09** [`c4da8b7131`](https://github.com/NVIDIA/TensorRT-LLM/commit/c4da8b7131) [#23679](https://github.com/NVIDIA/TensorRT-LLM/pull/23679)
  [None][fix] Bound the K3.1 draft page check by the committed window (#23679)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/ops/ssm/unified_draft_cache.py`, `tests/unittest/_torch/modeling_v2/models/kimi_k31/ops/ssm/test_modeling_v2_unified_draft_cache.py`_
- **2026-12-09** [`542612d6c3`](https://github.com/NVIDIA/TensorRT-LLM/commit/542612d6c3) [#22383](https://github.com/NVIDIA/TensorRT-LLM/pull/22383)
  [TRTLLM-17905][feat] Support guided decoding with DSpark (#22383)
  _Files: `docs/source/features/guided-decoding.md`, `tensorrt_llm/_torch/pyexecutor/grammar_matcher.py`, `tensorrt_llm/_torch/pyexecutor/guided_decoder.py`, `tensorrt_llm/_torch/pyexecutor/py_executor.py` _+16 more__
- **2026-12-08** [`1649281eda`](https://github.com/NVIDIA/TensorRT-LLM/commit/1649281eda) [#23577](https://github.com/NVIDIA/TensorRT-LLM/pull/23577)
  [None][test] Reduce test_watermark_spec runtime by reusing engines (#23577)
  _Files: `tests/unittest/_torch/speculative/test_watermark_spec.py`_

## Models  (7 commits)

- **2026-12-14** [`f5da3c7288`](https://github.com/NVIDIA/TensorRT-LLM/commit/f5da3c7288) [#23843](https://github.com/NVIDIA/TensorRT-LLM/pull/23843)
  [https://nvbugs/7169034][fix] Test the Kimi K3.1 KDA metadata against values worked out from the batch (#23843)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/kimi_k31/ops/ssm/kda_metadata.py`, `tests/integration/test_lists/waives.txt`, `tests/unittest/_torch/modeling_v2/models/kimi_k31/ops/ssm/test_modeling_v2_kda_metadata.py`_
- **2026-12-14** [`f5f636e12a`](https://github.com/NVIDIA/TensorRT-LLM/commit/f5f636e12a) [#23711](https://github.com/NVIDIA/TensorRT-LLM/pull/23711)
  [https://nvbugs/7222241][fix] Guard Mistral Large 4 cross-host Lamport communication (#23711)
  _Files: `tensorrt_llm/_torch/modeling_v2/models/mistral_large4/kernels/_lamport.py`, `tensorrt_llm/_torch/modeling_v2/models/mistral_large4/kernels/_lamport_topology.py`, `tests/integration/defs/accuracy/modeling_v2/mistral_large4/_common.py`, `tests/integration/test_lists/waives.txt` _+1 more__
- **2026-12-11** [`ddf97848ee`](https://github.com/NVIDIA/TensorRT-LLM/commit/ddf97848ee) [#23500](https://github.com/NVIDIA/TensorRT-LLM/pull/23500)
  [TRTLLM-18168][feat] DeepSeek-V4.1 modeling_v2: multimodal, bounded replay on generation, and default target (#23500)
- **2026-12-11** [`28680e0b1a`](https://github.com/NVIDIA/TensorRT-LLM/commit/28680e0b1a) [#23703](https://github.com/NVIDIA/TensorRT-LLM/pull/23703)
  [None][fix] Isolate the multinode performance YAML from legacy QA lists (#23703)
  _Files: `.claude/agents/perf-test-sync.md`, `.coderabbit.yaml`, `.github/CODEOWNERS`, `scripts/check_test_list.py` _+4 more__
- **2026-12-10** [`83ef088c27`](https://github.com/NVIDIA/TensorRT-LLM/commit/83ef088c27) [#23634](https://github.com/NVIDIA/TensorRT-LLM/pull/23634)
  [None][chore] Update Kimi K3 and K3.1 Modeling V2 CODEOWNERS (#23634)
  _Files: `.github/CODEOWNERS`_
- **2026-12-08** [`0482ccd7c1`](https://github.com/NVIDIA/TensorRT-LLM/commit/0482ccd7c1) [#23566](https://github.com/NVIDIA/TensorRT-LLM/pull/23566)
  [https://nvbugs/7204242][fix] Unwaive DeepSeekV3Lite EP4 BF16 and CuTe DSL BMM 4-GPU tests on GB300 (#23566)
  _Files: `tests/integration/test_lists/waives.txt`_
- **2026-12-08** [`e2bf5df7a9`](https://github.com/NVIDIA/TensorRT-LLM/commit/e2bf5df7a9) [#23568](https://github.com/NVIDIA/TensorRT-LLM/pull/23568)
  [https://nvbugs/7204243][fix] Unwaive DeepSeek-V3-Lite bf16 TP2PP2 accuracy test on GB300 (#23568)
  _Files: `tests/integration/test_lists/waives.txt`_

## Docs / Examples  (5 commits)

- **2026-12-14** [`282eadba02`](https://github.com/NVIDIA/TensorRT-LLM/commit/282eadba02)
  [None][chore] Bump version to 1.4.0rc8
  _Files: `README.md`, `examples/constraints.txt`, `tensorrt_llm/schemas/trtllm-serve-config.schema.json`, `tensorrt_llm/schemas/trtllm-serve-disagg-config.schema.json` _+2 more__
- **2026-12-10** [`b0657906b6`](https://github.com/NVIDIA/TensorRT-LLM/commit/b0657906b6) [#23678](https://github.com/NVIDIA/TensorRT-LLM/pull/23678)
  [None][feat] Add PSNR and SSIM video evaluation (#23678)
  _Files: `tensorrt_llm/evaluate/visual_gen/README.md`, `tensorrt_llm/evaluate/visual_gen/evaluators.py`, `tensorrt_llm/evaluate/visual_gen/lpips.py`, `tensorrt_llm/evaluate/visual_gen/pixel_metrics.py` _+2 more__
- **2026-12-10** [`3f017570c0`](https://github.com/NVIDIA/TensorRT-LLM/commit/3f017570c0) [#23546](https://github.com/NVIDIA/TensorRT-LLM/pull/23546)
  [None][fix] Support squash merge queues for vendor promotions (#23546)
  _Files: `scripts/vendor/README.md`, `scripts/vendor/bot.py`, `scripts/vendor/promote.py`, `tests/unittest/others/test_maintain_prims_ts.py` _+1 more__
- **2026-12-10** [`a39064b871`](https://github.com/NVIDIA/TensorRT-LLM/commit/a39064b871) [#23671](https://github.com/NVIDIA/TensorRT-LLM/pull/23671)
  [None][docs] List supported Nemotron multimodal and Lightning models (#23671)
  _Files: `docs/source/models/supported-models.md`_
- **2026-12-09** [`62a855d063`](https://github.com/NVIDIA/TensorRT-LLM/commit/62a855d063)
  [None][chore] Bump version to 1.4.0rc7
  _Files: `README.md`, `examples/constraints.txt`, `tensorrt_llm/schemas/trtllm-serve-config.schema.json`, `tensorrt_llm/schemas/trtllm-serve-disagg-config.schema.json` _+2 more__

## ROCm / AMD  (4 commits)

- **2026-12-15** [`3248b98708`](https://github.com/NVIDIA/TensorRT-LLM/commit/3248b98708) [#23701](https://github.com/NVIDIA/TensorRT-LLM/pull/23701)
  [None][feat] Attribute reusable GPU buffers and attention workspaces in memory monitor (#23701)
  _Files: `docs/source/features/memory-monitor.md`, `tensorrt_llm/_torch/attention/backends/flashinfer.py`, `tensorrt_llm/_torch/memory/monitor/capture.py`, `tensorrt_llm/_torch/memory/monitor/claims.py` _+15 more__
- **2026-12-13** [`8bc5cea524`](https://github.com/NVIDIA/TensorRT-LLM/commit/8bc5cea524) [#23657](https://github.com/NVIDIA/TensorRT-LLM/pull/23657)
  [TRTLLM-18455][feat] Support prompt_embeds with generation_first disaggregated serving (#23657)
  _Files: `docs/source/features/prompt-embeds.md`, `docs/source/release-notes.md`, `tensorrt_llm/_torch/disaggregation/native/rank_info.py`, `tensorrt_llm/_torch/disaggregation/native/transfer.py` _+21 more__
- **2026-12-11** [`586034bace`](https://github.com/NVIDIA/TensorRT-LLM/commit/586034bace) [#23120](https://github.com/NVIDIA/TensorRT-LLM/pull/23120)
  [TRTLLM-18374][refactor] Complete declarative recurrent-state metadata for disaggregated serving (#23120)
  _Files: `docs/source/features/disagg-serving.md`, `docs/source/release-notes.md`, `tensorrt_llm/_torch/disaggregation/native/mixers/ssm/peer.py`, `tensorrt_llm/_torch/disaggregation/native/peer.py` _+23 more__
- **2026-12-08** [`a4e26818cd`](https://github.com/NVIDIA/TensorRT-LLM/commit/a4e26818cd) [#23165](https://github.com/NVIDIA/TensorRT-LLM/pull/23165)
  [TRTLLM-17645][feat] Guard DSpark block reuse under aggregated Helix (#23165)
  _Files: `docs/source/features/feature-combination-matrix.md`, `docs/source/features/helix.md`, `docs/source/release-notes.md`, `tensorrt_llm/_torch/pyexecutor/kv_cache/kv_cache_manager_v2.py` _+13 more__

## LoRA  (2 commits)

- **2026-12-11** [`2a2544dfe6`](https://github.com/NVIDIA/TensorRT-LLM/commit/2a2544dfe6) [#23594](https://github.com/NVIDIA/TensorRT-LLM/pull/23594)
  [None][test] Reduce repeated setup and strengthen split LLM API tests (#23594)
  _Files: `.claude/skills/trtllm-model-onboard-multimodal/SKILL.md`, `tensorrt_llm/tools/profiler/host_profile_tools/host_profiler.py`, `tests/integration/test_lists/test-db/l0_a100.yml`, `tests/integration/test_lists/test-db/l0_dgx_h100.yml` _+21 more__
- **2026-12-09** [`6331e893f2`](https://github.com/NVIDIA/TensorRT-LLM/commit/6331e893f2) [#23489](https://github.com/NVIDIA/TensorRT-LLM/pull/23489)
  [#23486][perf] Skip the response wake-up when no response is delivered (#23489)
  _Files: `tensorrt_llm/_torch/pyexecutor/disagg_adapter.py`, `tensorrt_llm/_torch/pyexecutor/py_executor.py`, `tensorrt_llm/_torch/pyexecutor/request_delivery.py`, `tensorrt_llm/_torch/pyexecutor/scheduled_encoder_executor.py` _+3 more__

## Perf  (1 commits)

- **2026-12-12** [`b041e5162e`](https://github.com/NVIDIA/TensorRT-LLM/commit/b041e5162e) [#23757](https://github.com/NVIDIA/TensorRT-LLM/pull/23757)
  [None][perf] VisualGen: hand ffmpeg contiguous frames (#23757)
  _Files: `tensorrt_llm/media/encoding.py`, `tests/unittest/visual_gen/test_output.py`_

---
_Generated 2026-12-15 05:02 UTC_