# KV Cache 与缓存命中率 (Cache Hit Rate) 学习笔记

> 本笔记用于记录 LLM 推理中 KV Cache 复用与缓存命中率相关的核心概念、架构设计与实验结论。

## 1. 为什么缓存命中率在 AI-Infra 中如此重要？

- **Prefill 阶段是 Compute-bound**：长上下文（System Prompt、多轮对话历史、RAG 文档、Agent 轨迹）如果每次重复计算 Prefill，会严重拉高 **TTFT (Time To First Token)** 并浪费大量 GPU 算力。
- **核心收益**：通过复用相同前缀的 KV Cache（Prefix Caching），可将重复前缀的计算转化为显存读取/指针复用，显著降低 TTFT 并提升系统吞吐量。

## 2. 待深入拆解的核心主题

1. **缓存粒度与索引结构**
   - Block-based Hashing（如 vLLM APC：固定 block size，按 token block 链式哈希）
   - Radix Tree（如 SGLang RadixAttention：前缀树动态匹配与复用）
   - Block Size 大小对**命中率 vs 内存碎片**的权衡
2. **命中率指标定义**
   - Token-level Cache Hit Rate：`cached_tokens / total_prompt_tokens`
   - Request-level Hit Rate 与有效 TTFT 节省比例
3. **淘汰策略与多级存储**
   - LRU 在多轮 Agent / 高并发场景下的局限性
   - GPU → CPU RAM → SSD / 分布式 KV Store（如 LMCache、Mooncake）的带宽与延迟权衡
4. **集群级缓存命中率：Cache-Aware Routing**
   - 为什么普通 Round-Robin 负载均衡会毁掉 Prefix Cache 命中率？
   - Prefix-Aware / KV-Cache-Aware Router 的设计与负载不均衡（Hotspot）问题

## 3. 实验计划

- [ ] 用 Python 实现一个简化的 Prefix Cache 模拟器（对比不同 Block Size、Cache 容量、LRU/LFU 策略下的命中率）
- [ ] 模拟多节点集群下 Round-Robin vs Consistent Hashing / Prefix-Aware Routing 的命中率差异
