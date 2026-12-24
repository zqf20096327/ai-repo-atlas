# axisvela/praxo-core-octave

⭐ 3 · MATLAB · MIT · 推送 2026-12-24 · [GitHub](https://github.com/axisvela/praxo-core-octave) · [官网](https://axisvela.github.io/praxo-core/languages/octave/) · 组织维护

**GNU Octave 的可嵌入 AI agent 框架：策略、工具、事件与检查点**

PRAXO-CORE 的 GNU Octave 实现版本（源码版本 0.17.0），以 MIT 许可提供可嵌入的 agent 框架，包含原生 agent 循环、内存存储、检查点允许清单、词法路径策略、上下文压缩、事件汇聚点、中间件助手、工具选择、检索接缝与同步 subagent 委派。通过 Octave Packages 注册表安装（pkg install -forge praxo-core），在 GNU Octave 11.3.0 下通过十一组共享一致性向量测试；README 注明注册表发布可能滞后源码，参考应用不构成端到端验收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 agent 循环、内存存储与检查点允许清单
- OpenAI 兼容、Anthropic、Gemini 模型接口与 MCP 客户端为原生实现
- 词法路径策略与上下文压缩等治理机制
- 示例与场景教程（信号、振动、水质分析）随源码提供

## 适用场景

- 在既有 Octave 应用中嵌入受治理的 agent 循环
- 为 Octave 编写带工具选择与检查点的 agent 程序
- 运行信号趋势或振动审查等场景教程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed agent framework. Native Octave Core for the PRAXO
> L11: |Install|`pkg install -forge praxo-core`|
> L89: |application|PRAXO-CORE (praxo-core, praxocore) can embed a governed agent loop in an existing Octave application w

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-octave 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1f195fa0c673` · [字段定义](../../DATASET.md)*
