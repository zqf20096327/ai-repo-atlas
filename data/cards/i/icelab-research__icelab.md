# icelab-research/icelab

⭐ 25 · JavaScript · 推送 2026-12-20 · [GitHub](https://github.com/icelab-research/icelab) · [官网](https://icelab.sh) · 组织维护

**通过 API 与 CLI/SDK 让视频可自然语言搜索的服务文档与 SDK 仓库**

该仓库承载 Ice Lab——一个视频媒体检索服务——的 SDK、文档与示例应用：用户摄取视频后可用自然语言查询（如检索机械臂抓取失误片段）并导出命中剪辑。接入方式包括 icelab CLI（Homebrew 安装）、七种语言的 SDK（npm/PyPI/crates.io/Maven 等）、MCP server 及编码 agent 注册流程，使用需配置 ICELAB_API_KEY。C++ 侧仅提供源码形式辅助库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七种语言 SDK：TypeScript/Python/Go/Rust/Java/Kotlin/Elixir，另含源码形式 C++ 辅助库
- icelab CLI 支持 ingest、search、config 命令并可通过 --export 导出剪辑
- icelab mcp 一条命令完成浏览器登录并向多个编码 agent 注册 MCP
- 提供 agent 可读文档 llms.txt 与 SKILL.md 技能文件

## 适用场景

- 把视频库接入自建应用并做自然语言检索
- 用 CLI 命令行摄取视频并导出命中片段
- 在编码 agent 中通过 MCP 直接调用视频搜索能力

## 场景标签

`语义搜索` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L5: Ice Lab makes your videos searchable through one API.
> L7: This repository holds the SDKs, documentation, and example apps for ingesting
> L30: Run `icelab mcp` to sign in via your browser and register `icelab` in Claude Code, Codex, Gemini CLI, Cursor, Kimi 

## 星数曲线

```mermaid
xychart-beta
    title "icelab-research/icelab 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-21"]
    y-axis "stars" 18 --> 26
    line [19, 21, 22, 23, 24, 25, 25]
```

2026-11-22 19 → 2026-12-21 25（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d1aa7c3752ec` · [字段定义](../../DATASET.md)*
