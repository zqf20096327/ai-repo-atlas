# tbosancheros39/opencode-thinking-fix

⭐ 15 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/tbosancheros39/opencode-thinking-fix) · [官网](https://www.npmjs.com/package/opencode-thinking-fix) · 个人维护

**恢复 OpenCode 多轮对话中被丢弃的 reasoning_content 的插件与代理**

面向 OpenCode 用户的修复工具：客户端与 SDK 会在多轮序列化时丢弃 DeepSeek、Kimi、GLM、MiMo、MiniMax 等厂商要求回传的 reasoning_content 字段，导致后续轮次丢失推理上下文。项目提供三层方案：OpenCode 插件（零配置补空字段）、本地代理（捕获并按轮次回填真实推理内容，按厂商区分字段名 reasoning_content/reasoning_details/reasoning）、watchdog 进程守护。附 proof/ 目录的一周生产流量实测数据集（1,968 次丢弃记录）与复现步骤。通过 npm 安装，需 Node.js 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层修复：零配置插件、回填推理内容的代理、崩溃自动重启的 watchdog
- v3.1 按厂商声明 reasoningKey，只回传上游期望的字段，避免跨厂商污染
- Anthropic 线路上逐字回放带签名的 thinking 块，无签名则跳过（fail-closed）
- proof/ 目录含 1,968 次丢弃的原始数据与 A/B 对照，数字可复算

## 适用场景

- OpenCode 长会话中模型在第二轮后遗忘推理过程时修复上下文
- 使用 DeepSeek/Kimi/GLM 等要求回传 reasoning_content 的模型时避免报错
- 通过代理让模型记住每轮自己的思考内容

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: > Restores reasoning content that clients and SDKs drop from multi-turn conversations — DeepSeek, Kimi, GLM, MiMo, 
> L44: systemic, not a single tool's bug. This repo fixes it. Three layers, pick what you need.
> L103: 1. **The sticky notes are non-standard.** Normal chat apps don't have a "thinking note" field. So the tool that ca

## 星数曲线

```mermaid
xychart-beta
    title "tbosancheros39/opencode-thinking-fix 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `56650c4f8e5d` · [字段定义](../../DATASET.md)*
