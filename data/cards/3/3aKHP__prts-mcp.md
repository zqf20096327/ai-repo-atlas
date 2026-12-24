# 3aKHP/prts-mcp

⭐ 20 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/3aKHP/prts-mcp) · 个人维护 · 中文 README

**面向明日方舟同人创作 AI agent 的 PRTS 维基 MCP 服务器**

以 MCP 协议暴露 24 个工具的服务器，数据来源为 PRTS Wiki MediaWiki API 与自动同步的本地游戏数据（干员档案、语音线、剧情、敌人、关卡、物品、立绘）。面向接入 MCP 客户端（Claude Desktop、Claude Code、Chatbox 等）的同人创作场景。3.x 为单一 Rust 原生实现，提供 npm/PyPI/crates.io 启动桥与预编译二进制，支持 stdio 与 Streamable HTTP 两种传输。源码或 crates.io 安装不捆绑回退数据，依赖启动时自动同步或本地数据路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个 MCP 工具覆盖维基检索、干员档案/语音线、剧情全文正则搜索、敌人/关卡/物品查询
- Rust 原生实现，提供 Linux/Windows/macOS 预编译二进制与 Docker 镜像，无需语言运行时
- 支持 stdio 与 Streamable HTTP 传输，输出可选 Markdown content 或 structuredContent
- operator_artwork 工具默认从 MediaWiki 拉取并缓存立绘，可选本地同步 AKDP 图像包

## 适用场景

- 在 Claude Desktop 等客户端中查询明日方舟干员档案与语音线辅助同人写作
- 跨剧情全文正则检索角色台词与出场章节
- 自托管 MCP 服务为创作工具提供游戏数据接口

## 场景标签

 · 领域:游戏/AI 工具链

## 证据(README 行号)

> L12: An MCP Server for Arknights fan creation (同人创作) AI agents. Powered by the PRTS Wiki MediaWiki API and auto-synced o
> L100: The server exposes 24 MCP tools (`IMAGES_ENABLED=false` disables `operator_artwork`, leaving 23 tools):
> L16: Starting with 3.x, PRTS-MCP is unified into a single native Rust implementation at the repository root, with its C 

## 星数曲线

```mermaid
xychart-beta
    title "3aKHP/prts-mcp 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 19, 20, 20]
```

2026-11-25 16 → 2026-12-24 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `550d9e5d83b5` · [字段定义](../../DATASET.md)*
