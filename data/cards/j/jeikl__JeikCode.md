# jeikl/JeikCode

⭐ 89 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/jeikl/JeikCode) · [官网](https://jeikcode.top) · 个人维护 · 中文 README

**面向开发者的跨平台 Rust 编码 Agent（TUI/WebUI/桌面/OpenWRT）**

以 Rust 实现的自主编码 Agent，面向真实代码仓库的复杂工程任务。核心机制包括：自然语言的代码图谱检索（CodeExplore，查找符号、调用链与依赖）、通过保持 prompt 前缀稳定实现 KV-cache 命中以降低延迟与 token 成本、精简工具集以减少重复调用与工具错误。同一 Agent 可在 TUI、WebUI、桌面端与 headless 服务器使用，prompt、工具、MCP 与 Skills 均可自定义。提供一键安装脚本与各平台安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CodeExplore：自然语言查询符号、调用链与依赖的代码图谱
- prompt 前缀稳定化缓存，README 标注 98–99% KV-cache 命中
- TUI / WebUI / 桌面 / OpenWRT 跨平台同一 Agent
- prompt、工具、MCP、Skills 全部可自定义，支持 Self-Healing

## 适用场景

- 在终端或桌面中用自然语言检索和修改大型代码库
- 远程服务器/OpenWRT 设备上以 headless 方式运行编码 Agent
- 通过缓存统计界面核查每次请求的 token 与缓存开销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Next-generation autonomous AI coding agent purpose-built for complex production engineering — eliminating context b
> L23: JeikCode is a Rust-powered AI coding agent for real repositories. It combines natural-language code graph retrieval
> L28: - **Cross-platform control** — use the same agent in TUI, WebUI, desktop, and headless servers, with prompts, tools

## 星数曲线

```mermaid
xychart-beta
    title "jeikl/JeikCode 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 68 --> 92
    line [70, 73, 74, 75, 77, 78, 80, 81, 84, 85, 86, 87, 86, 87, 89, 90, 90]
```

2026-11-18 70 → 2026-12-17 90（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b817ad15df36` · [字段定义](../../DATASET.md)*
