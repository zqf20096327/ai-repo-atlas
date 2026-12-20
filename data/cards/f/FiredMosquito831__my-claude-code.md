# FiredMosquito831/my-claude-code

⭐ 20 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/FiredMosquito831/my-claude-code) · [官网](https://myclaudecode.danubelabs.net/) · 个人维护

**为 AI 编码代理提供本地多提供商 LLM 代理、路由与控制台**

本地运行的 LLM 网关与模型路由器：Claude Code、Codex、OpenCode、Gemini CLI 等多个编码代理指向同一本机地址，共享一套路由层级与 fallback 链、凭证轮换与健康检查、成本溯源、请求日志与网页搜索工具代理。完全本地运行，无遥测，密钥集中在一个自有 .env 中。通过安装脚本、npm、PyPI 或各平台桌面应用安装，安装 `mcc-server` 与 18 个 `mcc-*` 代理启动器，附带 Web 管理面板。要求 Python 3.14（脚本路线自动经 uv 配置）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多代理共享一个本地地址与控制面板，含 fallback 路由链
- 凭证轮换与健康检查、成本溯源、完整请求日志
- 安装脚本自动经 uv 配置 Python 3.14 并校验 SHA-256
- 无遥测，密钥集中在用户自有的单个 .env 文件

## 适用场景

- 多个编码代理共用一套模型配置与 API 密钥
- 为 Claude Code 等工具配置模型 fallback 路由
- 追踪各代理调用的模型成本与来源

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A local multi-provider LLM proxy, model router and control plane for AI coding agents.** Claude Code, Codex, OpenC
> L92: **MCC is a local LLM gateway, proxy and model router for AI coding agents.** Instead of configuring providers, API 

## 星数曲线

```mermaid
xychart-beta
    title "FiredMosquito831/my-claude-code 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-10", "2026-12-20"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 19, 20, 20]
```

2026-11-21 16 → 2026-12-20 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c5a8ada5ed23` · [字段定义](../../DATASET.md)*
