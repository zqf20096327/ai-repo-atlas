# icelab-research/icelab

⭐ 25 · JavaScript · 推送 2027-01-01 · [GitHub](https://github.com/icelab-research/icelab) · [官网](https://icelab.sh) · 组织维护

**视频内容搜索 API：接入后即可用文本检索视频片段**

Ice Lab 提供视频媒体摄入与检索的托管 API，本仓库承载其多语言 SDK、文档与示例应用。提供 CLI 工具与 MCP server，可通过一条命令在 Claude Code、Cursor 等编码代理中注册；支持 brew/npm 安装 CLI，TypeScript、Python、Go、Rust、Java、Kotlin、Elixir 七种语言的 SDK 包以及仅源码分发的 C++ helper。使用需配置 API key，检索结果可导出时间戳镜头列表与片段。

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

- CLI 支持摄入视频、按文本搜索并导出片段（ingest/search 命令）
- 一条命令向多个编码代理注册 MCP server
- 七种语言的官方 SDK 包，C++ 提供源码 helper
- 提供 llms.txt 与 SKILL.md 等 agent 可读文档

## 适用场景

- 用自然语言在视频库中检索特定事件并导出对应片段
- 为自己的应用集成视频搜索能力（各语言 SDK）
- 让编码代理通过 MCP 直接调用视频搜索

## 场景标签

 · 领域:视频检索/多媒体 API

## 证据(README 行号)

> L5: Ice Lab makes your videos searchable through one API.
> L30: Run `icelab mcp` to sign in via your browser and register `icelab` in Claude Code, Codex, Gemini CLI, Cursor, Kimi 
> L58: Use the Ice Lab SDK for your language to ingest media and search it. Follow

## 星数曲线

```mermaid
xychart-beta
    title "icelab-research/icelab 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2027-01-02"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 25]
```

2026-12-04 22 → 2027-01-02 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4ef83f5a9608` · [字段定义](../../DATASET.md)*
