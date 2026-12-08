# linshenkx/prompt-optimizer

⭐ 43,308 · TypeScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/linshenkx/prompt-optimizer) · [官网](https://prompt.always200.com) · 个人维护 · 中文 README

**面向 AI 使用者的提示词优化、测试与评估工具**

提供提示词的优化、测试、评估与收藏管理，支持四种使用形态：Web 应用、桌面应用、Chrome 扩展和 Docker 部署。核心机制包括一键多轮迭代优化、变量模板复用、同一任务多模型并排对比（Arena）、分析与评估管线驱动的智能改写，并支持文生图与视频提示词工作区。数据默认本地存储，模型请求发往用户自行配置的服务；可通过 MCP 服务器供 Claude Desktop、Codex、Cursor 等客户端复用模型配置与收藏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 5.2 天,年发版 41,31 位贡献者
- 涨星:近 1 天 **+165**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 一键优化与多轮迭代、系统/用户提示词/变量模板/多消息上下文多种优化模式
- Arena 多模型并排对比与评估管线（单结果评估、对比评估、评估驱动改写）
- 四种形态：Web、桌面（Windows/macOS/Linux）、Chrome 扩展、Docker
- MCP 服务器（stdio）供 MCP 客户端复用模型、收藏与历史

## 适用场景

- 把手头提示词优化后直接在常用模型上测试效果
- 同一任务在多个模型间并排对比选择
- 将提示词沉淀为带版本历史的可复用资产
- 让 AI 助手通过 MCP 复用已有模型配置做提示词优化

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L21: Prompt Optimizer is a powerful AI prompt optimization tool that helps you write better AI prompts and improve the q
> L48: - 🎯 **Intelligent Optimization**: One-click prompt optimization with multi-round iterative improvements to enhance 
> L162: With the redesigned `@prompt-optimizer/mcp-server` (requires Node.js 24–26), AI assistants can directly reuse your

## 星数曲线

```mermaid
xychart-beta
    title "linshenkx/prompt-optimizer 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 40684 --> 43472
    line [40916, 41106, 41222, 41343, 41445, 41544, 41636, 41730, 41828, 41907, 41967, 42046, 42133, 42216, 42313, 42496, 42601, 42669, 42738, 42795, 42873, 42982, 43099, 43150, 43195, 43240, 43240]
```

2026-11-08 40,916 → 2026-12-08 43,240（+2,324）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cf01d7406a15` · [字段定义](../../DATASET.md)*
