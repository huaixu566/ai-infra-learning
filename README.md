# AI-Infra Learning

系统学习 **AI Infrastructure（大模型推理与训练基础设施）** 的个人知识库与实验仓库，重点关注 **KV Cache 管理、缓存命中率优化、推理引擎调度与性能分析**。

## 学习路线图 (Roadmap)

- [ ] **KV Cache 与缓存命中率 (Cache Hit Rate)** ← *当前重点*
  - KV Cache 显存占用计算与 Bottleneck 分析
  - Prefix Caching（前缀缓存）：vLLM Automatic Prefix Caching (APC) vs SGLang RadixAttention
  - 缓存淘汰策略（LRU / LFU / Priority-aware）与命中率建模
  - 多级缓存卸载（GPU HBM ↔ CPU DRAM ↔ NVMe / 分布式 KV Cache Pool，如 LMCache / Mooncake）
  - 路由层缓存亲和性（Cache-Aware Routing / Prefix-Aware Load Balancing）
- [ ] **显存管理与注意力优化**
  - PagedAttention 与 Block Table 管理
  - FlashAttention / FlashDecoding / MLA (Multi-Head Latent Attention)
  - KV Cache 量化（FP8 / INT8 / INT4）与压缩
- [ ] **调度与批处理 (Scheduling & Batching)**
  - Continuous Batching（Iteration-level Scheduling）
  - Chunked Prefill 与 Prefill-Decode 分离（PD Disaggregation）
  - TTFT / TPOT / ITL / Goodput 指标与 SLO 权衡
- [ ] **分布式推理与通信**
  - TP / PP / EP (Expert Parallelism for MoE)
  - AllReduce / All2All 通信开销与 Overlap
- [ ] **性能剖析与压测 (Profiling & Benchmarking)**
  - Nsight Systems / PyTorch Profiler 实战
  - 真实 Workload 构造与缓存命中率压测

## 目录结构

```text
ai-infra-learning/
├── README.md           # 仓库说明与学习路线
├── notes/              # 专题学习笔记与原理拆解
│   └── kv-cache-and-hit-rate.md
├── experiments/        # 实验代码与模拟器（Python/CUDA 等）
├── benchmarks/         # 压测脚本、配置与实验结果记录
└── papers/             # 经典论文精读笔记（vLLM, SGLang, Mooncake, DistServe 等）
```

## 快速开始

```bash
# 查看当前学习进度与笔记
ls notes/

# 推送到 GitHub（首次需先在 GitHub 创建同名仓库 ai-infra-learning）
git push -u origin main
```
