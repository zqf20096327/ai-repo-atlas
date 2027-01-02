# Jacksunwei/agy-companion

⭐ 110 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Jacksunwei/agy-companion) · [官网](https://jacksunwei.github.io/agy-companion/) · 个人维护 · 中文 README

**为 Google Antigravity 接入多家模型的本地 BYOM 插件**

本地 Rust 侧边插件，把用户已有的 ChatGPT (Codex)、OpenRouter、Ollama Cloud/Local、OpenCode Go、Gemini API 及自定义 OpenAI 兼容端点接入 Antigravity 原生模型选择器；提供 /lead-worker 与 provider_status MCP 做配额检查与并行 Worker 分派，Usage 面板跟踪 token、prompt-cache 命中与名义成本。仅绑定 127.0.0.1，凭据存本地 0600 文件；不支持反向外暴露 Antigravity 模型。预编译二进制经 npm/PyPI/GitHub Releases 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将多服务商账号接入 Antigravity 原生模型选择器
- 实时配额、prompt-cache 命中率与 7d/30d 名义成本跟踪
- 本地 Ollama 守护进程自动发现模型，无需 API key
- 提供 agyc 终端包装器与 agy --hub Web UI

## 适用场景

- 在 Antigravity 中同时使用已有订阅的多个模型
- 派发并行编码任务前检查各服务商实时配额
- 本地推理模型接入 Antigravity 并统计 token 用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Use your existing ChatGPT (OpenAI Codex) plan, Ollama Cloud , Local Ollama , OpenRouter , OpenCode Go , Gemini API 
> L105: - **Brings subscriptions *in*, never extracts Antigravity *out*** — Routes your own accounts (ChatGPT, Ollama, Ope
> L117: > **Release channels:** Prebuilt binaries for macOS (`arm64`/`x64`), Linux (`x64`/`arm64`), and Windows (`x64`) ar

## 星数曲线

```mermaid
xychart-beta
    title "Jacksunwei/agy-companion 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 120
    line [6, 10, 11, 15, 17, 22, 30, 31, 33, 34, 35, 40, 44, 47, 62, 66, 71, 77, 100, 106, 110, 110]
```

2026-12-04 6 → 2027-01-02 110（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f7e1021c5ebb` · [字段定义](../../DATASET.md)*
