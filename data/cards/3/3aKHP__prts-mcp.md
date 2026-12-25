# 3aKHP/prts-mcp

⭐ 20 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/3aKHP/prts-mcp) · 个人维护 · 中文 README

**面向明日方舟同人创作的 MCP 服务器，接入 PRTS Wiki 与本地游戏数据**

为 MCP 兼容客户端（Claude Desktop、Claude Code、Chatbox 等）提供明日方舟设定资料访问的 MCP 服务器：数据来自 PRTS Wiki MediaWiki API 与自动同步的干员游戏数据，暴露 26 个工具，覆盖 Wiki 检索、干员档案/语音线、剧情文本全文正则检索、敌人/关卡/物品查询、干员立绘获取等。3.x 起为统一的原生 Rust 实现，支持 npm、PyPI、crates.io、Docker 与预编译二进制多种分发方式；1.7/2.8 为 Python/TypeScript 长期维护线，EOL 2027-07-02。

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

- 26 个 MCP 工具，覆盖 Wiki、干员档案、剧情、敌人、关卡、物品与立绘
- 剧情对话全文正则检索，支持角色与台词类型过滤
- 3.x 统一原生 Rust 实现，支持 HTTP 与 stdio 两种传输
- 预编译五平台二进制与 Docker 镜像，无需语言运行时

## 适用场景

- 在 MCP 客户端中查询干员档案、语音线与剧情原文辅助同人创作
- 按角色或台词类型全文检索游戏剧情对话
- 搭建本地 MCP 服务器供多个 AI 客户端访问游戏数据

## 场景标签

 · 领域:游戏/内容创作工具

## 证据(README 行号)

> L12: An MCP Server for Arknights fan creation (同人创作) AI agents. Powered by the PRTS Wiki MediaWiki API and auto-synced o
> L16: Starting with 3.x, PRTS-MCP is unified into a single native Rust implementation at the repository root, with its C 
> L100: The server exposes 26 MCP tools (`IMAGES_ENABLED=false` disables `operator_artwork`, leaving 25 tools):

## 星数曲线

```mermaid
xychart-beta
    title "3aKHP/prts-mcp 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 19, 20, 20]
```

2026-11-26 16 → 2026-12-25 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `76c71d4d5f36` · [字段定义](../../DATASET.md)*
