# Shelpuk-AI-Technology-Consulting/kitty-bridge

⭐ 17 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Shelpuk-AI-Technology-Consulting/kitty-bridge) · [官网](https://www.shelpuk.com) · 组织维护

**本地协议桥：让编码代理接任意 LLM 提供商**

安装在编码代理与上游 LLM 提供商之间的本地桥接工具，实时翻译各代理的原生协议，使 Claude Code、Codex CLI、Gemini CLI、Kilo Code 可接任意提供商（API key 或订阅）。提供交互式 setup 向导、均衡配置随机分发请求、无头机器设备码登录、kitty doctor 自检。声明自身不含 AI、不获取文件系统或 shell 权限，仅代理与翻译流量。MIT 许可，经 PyPI 分发，支持 Linux/Windows/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令将 Claude Code/Codex/Gemini CLI/Kilo 切换到所选提供商
- 支持 API key 与 ChatGPT Plus/Pro、Claude.ai 订阅两种接入方式
- 均衡配置在多个模型间随机分发请求以摊薄成本
- 无头/SSH 环境支持 OpenAI 设备码登录

## 适用场景

- 用已有的 ChatGPT 订阅驱动 Claude Code 而不另购 API 额度
- 把编码代理切到成本更低的其他提供商
- 在无显示器的远程服务器上完成订阅登录并启动代理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L44: Kitty sits between your coding agent and the upstream provider, translating each agent's native protocol in real ti
> L55: ✅ **No AI inside Kitty** — Kitty does not use an LLM, embeddings, or any other AI system internally. It is a
> L105: kitty claude      # Claude Code → your provider

## 星数曲线

```mermaid
xychart-beta
    title "Shelpuk-AI-Technology-Consulting/kitty-bridge 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-23", "2026-12-27"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-28 16 → 2026-12-27 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `90502bc0dd8d` · [字段定义](../../DATASET.md)*
