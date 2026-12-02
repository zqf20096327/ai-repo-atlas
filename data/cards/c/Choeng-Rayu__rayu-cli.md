# Choeng-Rayu/rayu-cli

⭐ 47 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Choeng-Rayu/rayu-cli) · [官网](https://rayucode.com) · 个人维护

**面向开发者的终端 AI 编码 Agent CLI，多 Provider 与本地模型**

Rayu CLI 是一个以 TypeScript + Bun + Ink 构建的终端 AI 编码 Agent，由 CLI、账号后端、Go 网关与 Web 面板四个服务组成，支持 Docker Compose 部署。接入方式为 BYOK（自带 API key）或托管网关，可切换 Anthropic、OpenAI、DeepSeek、Gemini、Kimi 及经 Ollama/LM Studio 的本地模型，支持会话内 /model 切换、并行诊断与 P2P 协作。安装提供 curl 脚本、PowerShell 脚本、npm 全局安装与 npx 直跑，需 Node ≥ 18（npm 途径）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Provider BYOK 接入，支持本地模型（Ollama/LM Studio）
- 会话内 /model 即时切换模型，跨多 Provider 并行诊断
- 原生 P2P 协作，面向企业与隔离网络场景
- Monorepo 四服务：CLI、账号 API、Go AI 网关、Web 面板

## 适用场景

- 在终端用自带 API key 接入多家模型进行代码生成与诊断
- 在隔离/内网环境下通过本地模型使用 AI 编码助手
- 团队通过 P2P 实时协作的终端会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34: |**Multi-Provider BYOK**|✅ **Anthropic, OpenAI, DeepSeek, etc.**|❌ Limited|❌ Single|❌ Anthropic only|❌ OpenAI only|
> L54: Rayu works perfectly right out of the box. Switch models instantly mid-session with `/model` or run parallel diagno
> L96: |`rayu/`|TypeScript + Bun + Ink|**The CLI** — AI coding agent itself|

## 星数曲线

```mermaid
xychart-beta
    title "Choeng-Rayu/rayu-cli 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-27", "2026-12-02"]
    y-axis "stars" 41 --> 48
    line [42, 44, 42, 45, 46, 47, 47]
```

2026-10-30 42 → 2026-12-02 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `1b84b1aa03ff` · [字段定义](../../DATASET.md)*
