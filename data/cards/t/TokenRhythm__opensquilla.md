# TokenRhythm/opensquilla

⭐ 7,108 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/TokenRhythm/opensquilla) · [官网](https://opensquilla.ai) · 组织维护 · 中文 README

**面向 CLI/Web/聊天渠道的微内核 AI agent，带本地模型路由**

OpenSquilla 是一个微内核架构的 AI agent，本地模型路由器（SquillaRouter）将每轮对话发送给能处理该任务的低成本模型；提供持久记忆、分层沙箱、内置网络搜索与端到端嵌入，所有入口（Web UI、CLI、聊天渠道）共用同一轮次循环。可插拔 provider 层对接 20+ LLM 供应商。安装方式包括 macOS/Windows 桌面安装包、uv 终端安装与源码构建（需 Git LFS、Node.js）；Windows 需 VC++ 运行库、macOS 终端安装可能需 libomp，缺失时以单模型直连路由降级运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型路由器 SquillaRouter，按轮次选择可处理任务的模型
- Web UI、CLI 与聊天渠道共用同一轮次循环，工具分发与日志行为一致
- 可插拔 provider 层，无需改动代码或配置即可切换 20+ 供应商
- 支持 Feishu/Telegram/DingTalk/QQ/WeCom/Slack/Discord 等聊天渠道

## 适用场景

- 在 CLI 或聊天软件中运行个人 AI agent
- 用本地路由降低多模型使用的 token 消耗
- 通过 Feishu/QQ/Slack 等渠道接入 agent

## 场景标签

`AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L24: OpenSquilla is a token-efficient, microkernel AI agent. A local model
> L32: TokenRhythm, OpenRouter, OpenAI, Anthropic, Ollama, DeepSeek, Gemini,
> L79: The default `recommended` profile installs **SquillaRouter** —

## 星数曲线

```mermaid
xychart-beta
    title "TokenRhythm/opensquilla 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 7095 --> 7193
    line [7176, 7175, 7176, 7177, 7183, 7185, 7182, 7183, 7109, 7110, 7109, 7110, 7103, 7104, 7106, 7109, 7108, 7108]
```

2026-12-03 7,176 → 2027-01-01 7,108（-68）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `976afe52034b` · [字段定义](../../DATASET.md)*
