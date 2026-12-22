# icelab-research/icelab

⭐ 25 · JavaScript · 推送 2026-12-21 · [GitHub](https://github.com/icelab-research/icelab) · [官网](https://icelab.sh) · 组织维护

**通过统一 API 让视频可搜索的服务配套 SDK 与文档库**

该仓库本身不包含模型或搜索实现，而是 Ice Lab 视频搜索 API 的配套资料库：提供多语言 SDK（TypeScript/Python/Go/Rust/Java/Kotlin/Elixir，C++ 为源码形式）、`icelab` CLI 与 MCP server、示例应用与托管文档。用户通过 ingest 命令上传视频、用自然语言搜索并导出片段，API 密钥经 `.env` 配置。面向需要接入该服务的开发者与编码 agent 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 7 种语言的官方 SDK 及 C++ 源码辅助库
- CLI 支持 ingest、自然语言搜索并导出视频片段
- `icelab mcp` 一条命令注册到多个编码 agent
- 提供 `llms.txt` 与 SKILL.md 等 agent 可读文档

## 适用场景

- 在自己的应用中集成视频内容搜索能力
- 让编码 agent 通过 MCP 直接调用视频搜索 API
- 参考示例应用学习 SDK 的同步/异步用法

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: This repository holds the SDKs, documentation, and example apps for ingesting
> L9: `icelab` CLI & MCP server.
> L30: Run `icelab mcp` to sign in via your browser and register `icelab` in Claude Code, Codex, Gemini CLI, Cursor, Kimi 

## 星数曲线

```mermaid
xychart-beta
    title "icelab-research/icelab 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-22"]
    y-axis "stars" 18 --> 26
    line [19, 21, 22, 23, 24, 25, 25]
```

2026-11-23 19 → 2026-12-22 25（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `beeb85e083c1` · [字段定义](../../DATASET.md)*
