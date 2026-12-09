# bhupalamjathin-svg/DIGM

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/bhupalamjathin-svg/DIGM) · 个人维护

**vLLM 内的 KV 缓存驱逐层：在内存紧张时保留 25% 缓存提升吞吐**

以 vLLM 扩展形式实现的免训练 KV 缓存驱逐层（Apache-2.0，研究原型状态）：GPU 内存不足时按注意力头打分丢弃最不重要的缓存 token，保留量不低于上下文的 25%，释放的块归还 vLLM 块池，并通过位置偏移保持 RoPE 正确。提供 static 与 elastic 两种模式及内存 governor。仅测试过 vLLM 0.30.0/0.33.0、单卡 8/16 GB GPU、7-8B AWQ 量化模型；端到端时延会增加，Triton attention 后端暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 免训练，在原生 vLLM 引擎内运行且不改动 kernel
- 每注意力头免 query 打分 + token 前移打包归还内存块
- 内存不足才触发驱逐的 governor，按 12.5% 步长收缩
- 提供 demo、CPU 自检、LongBench/RULER 与吞吐基准脚本

## 适用场景

- 单卡 GPU 上以少量精度损失换取更高并发吞吐
- 运行超出 KV 池容量的超长 prompt（--long 模式）
- 复现论文中的服务指标与精度基准实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: KV-cache eviction for LLM serving, built on vLLM
> L34: DIGM is an eviction layer for vLLM. It drops the least important cached tokens of a request, only when memory runs 
> L40: DIGM runs inside a stock vLLM engine, with no kernel changes.

## 星数曲线

```mermaid
xychart-beta
    title "bhupalamjathin-svg/DIGM 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-11-30 4 → 2026-12-09 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7187050cf1a5` · [字段定义](../../DATASET.md)*
