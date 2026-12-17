# FonaTech/Project_Chronos

⭐ 208 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/FonaTech/Project_Chronos) · 个人维护 · 中文 README

**SSD+DRAM 混合推理的 MoE 训练与运行栈**

面向 SSD+DRAM 混合环境的 MoE 模型栈，提供六阶段训练管线与原生推理运行时：跨深度复用 transformer 权重、按需加载路由专家、前瞻路由预测配合 LRU 驻留策略隐藏 I/O 延迟。v3 内核包含 MLA+滑动窗口混合注意力、top-2 路由加共享专家、自推测解码与 int8 KV 缓存等可配置选项。提供 Torch 与 MLX 双后端、`chronos serve`（Ollama/OpenAI 协议）、tokenizer 训练工具、长时训练监控与 Web UI；附带 en↔zh 翻译扩展示例。0.3.2 起移除 minimind 依赖，改用原生内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按需专家加载与前瞻路由预测、RAM/驻留预算上限配置
- Torch 与 MLX 双后端共享自推测解码算法，含逐位一致 bf16 桥接
- chronos serve 提供 Ollama/OpenAI 协议服务器与 Web UI
- chronos tokenizer 生成 HF 兼容 tokenizer.json

## 适用场景

- 在 SSD 搭配有限内存的机器上训练与运行 MoE 模型
- 通过 Ollama/OpenAI 兼容接口对外提供推理服务
- 复现论文式实验：带控制组的测量报告与训练配方
- 训练中英翻译模型（demos/translation 扩展）

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A storage-aware MoE stack built for SSD+DRAM hybrid inference, with a full six-stage training pipeline.**
> L92: |`chronos serve`|Ollama/OpenAI protocol server on the native runtime (see below)|

## 星数曲线

```mermaid
xychart-beta
    title "FonaTech/Project_Chronos 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-28", "2026-12-13", "2026-12-17"]
    y-axis "stars" 206 --> 210
    line [207, 208, 209, 208, 208]
```

2026-11-18 207 → 2026-12-17 208（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ff340800d8e1` · [字段定义](../../DATASET.md)*
