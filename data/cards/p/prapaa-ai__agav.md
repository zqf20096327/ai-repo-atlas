# prapaa-ai/agav

⭐ 210 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/prapaa-ai/agav) · [官网](https://agav.dev) · 组织维护

**终端原生 AI 编码助手：一套 CLI 接入多家模型并控制 token 开销**

以单二进制形式发布的终端编码 agent，支持在会话内切换模型（/model、/fast、/deep），在真实仓库中检查代码、编辑文件、运行测试并验证改动。机制上提供按工具的 OS 级沙箱（macOS Seatbelt/Linux Bubblewrap/Windows Restricted Token）、子 agent 隔离上下文、重试上限与 /compact 压缩，可无头运行用于 CI。README 附 Terminal-Bench 2.1 与 SWE-bench-Live Lite 的公开提交结果，以及同模型成本对比研究。面向需要在多供应商间控制 token 支出的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话内切换模型，/fast 用本地/低价模型、/deep 用前沿模型，保留上下文
- 本地与离线运行：原生 Ollama 及 OpenAI 兼容服务（llama.cpp、LM Studio、MLX）
- 按工具粒度的 OS 级沙箱与权限模式（ask/auto-accept/deny-writes）
- 自包含单二进制，无需 Node.js，可脚本化用于 CI

## 适用场景

- 在终端中让 AI 检查、修改代码并运行测试验证改动
- 把探索性任务路由到本地或低价模型以控制 API 开销
- 在 CI 流水线中无头运行带权限控制的编码 agent
- 完全离线的本地模型编码场景

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: An open-source, single-binary terminal coding agent that runs across Anthropic, OpenAI, Gemini, Vertex AI, OpenRoute
> L20: Agav separates **your coding harness** from **your model vendor**—so you keep one workflow, one permission model, a

## 星数曲线

```mermaid
xychart-beta
    title "prapaa-ai/agav 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-20"]
    y-axis "stars" 197 --> 211
    line [198, 201, 203, 204, 205, 207, 208, 210, 210]
```

2026-11-21 198 → 2026-12-20 210（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6af51dc91273` · [字段定义](../../DATASET.md)*
