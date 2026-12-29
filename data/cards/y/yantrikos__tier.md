# yantrikos/tier

⭐ 14 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yantrikos/tier) · [官网](https://zenodo.org/records/19228710) · 个人维护

**按模型规模自适应呈现工具列表的 agent 工具路由 SDK**

Tier 是一个 Python SDK，用于按模型参数规模（S/M/L/XL 四档）调整向模型呈现工具的方式：小模型看到少量详细描述加名称列表（Hybrid），中等模型按语义相关性重排并加类别提示（Reorder），超大模型获得完整描述（Full）。工具通过 @register 装饰器注册并按档位声明描述与参数，可导出为 OpenAI/Ollama 原生工具格式。基准基于 1,000+ 次 Ollama /api/chat 原生工具调用推理。另有 ClawHub 上的 OpenClaw 插件集成其网关。提供白皮书与基准复现脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按模型档位（<4B 到 35B+）自适应工具呈现策略（Hybrid/Reorder/Full）
- 基于模型名称自动检测档位（detect_tier/TierRouter）
- 工具按档位声明描述与参数，注册时校验合法性
- 导出 OpenAI/Ollama 原生工具格式，并提供 OpenClaw 网关插件

## 适用场景

- 在小参数模型上运行多工具 agent 时降低工具 token 消耗
- 为不同规模模型维护同一套工具定义的差异化呈现
- 复现工具路由基准以评估不同呈现策略

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L2:  Adaptive tool routing for AI agents of any size.
> L68: |**Strategy**|Hybrid|Reorder + hint|Full|
> L157: Tools export as OpenAI/Ollama native format — ready for `/api/chat`:

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/tier 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4f7ea9aa0951` · [字段定义](../../DATASET.md)*
