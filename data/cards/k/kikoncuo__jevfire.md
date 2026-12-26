# kikoncuo/jevfire

⭐ 78 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kikoncuo/jevfire) · [官网](https://kikoncuo.github.io/jevfire/learn.html) · 个人维护

**给游戏等应用提供 vLLM 并行有限选项决策的库**

JEVfire 是一个轻量 HTTP sidecar，基于 vLLM 运行时：将多个独立字段映射为已验证的单 token 标签，由预训练模型的 LM head 打分，用代码组装 JSON，无需再训练或第二个模型。输出结构有保证（模型不能发明字段或越界取值），但不保证事实正确性。当前 API 仅支持扁平有限字段（1–64 字段、每字段至多 255 选项）。附带三个浏览器游戏 demo 与可复现基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 字段映射为单 token 标签，vLLM 并行打分，代码组装 JSON
- 无再训练、无第二模型，MIT 许可
- 结构保证：模型不能发明字段或越界取值
- 三个本地 WebLLM/WebGPU 浏览器游戏 demo

## 适用场景

- 给游戏 agent 提供高频动作决策层
- 共享上下文下批量布尔/枚举字段判定
- 对多字段 JSON 生成做并行加速的基准对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: JEVfire assigns typed variables from finite choices, batching independent fields
> L122: vLLM owns CUDA execution and KV state. JEVfire is a lightweight HTTP sidecar;
> L131: |Arbitrary prose, nested schemas, dynamic arrays|Supported when model/backend permit|Current API accepts flat fini

## 星数曲线

```mermaid
xychart-beta
    title "kikoncuo/jevfire 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 75 --> 79
    line [77, 76, 77, 78, 78]
```

2026-11-27 77 → 2026-12-26 78（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b4358be2d4ac` · [字段定义](../../DATASET.md)*
