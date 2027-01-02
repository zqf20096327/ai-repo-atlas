# 3aKHP/prts-mcp

⭐ 20 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/3aKHP/prts-mcp) · 个人维护 · 中文 README

**面向明日方舟同人创作 AI agent 的 PRTS Wiki 数据 MCP 服务器**

以 MCP 协议向 Claude Desktop、Claude Code、Chatbox 等兼容客户端提供明日方舟世界观资料与游戏数据的查询服务。数据源为 PRTS Wiki MediaWiki API 与自动同步的本地游戏数据，暴露 26 个工具，覆盖干员档案、语音线、剧情对话全文正则检索、敌人/关卡/道具查询与立绘获取。核心实现为原生 Rust，通过 npm、PyPI、crates.io、预编译二进制与 Docker 五种途径分发，支持 stdio 与 Streamable HTTP 两种传输模式，开箱无需配置。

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

- 26 个 MCP 工具：干员档案/技能/数值、剧情对话、敌人、关卡、道具、立绘
- 剧情与语音全文正则检索，支持角色与台词类型过滤
- Rust 原生实现，npm/PyPI/crates.io/预编译二进制/Docker 多渠道分发
- stdio 与 Streamable HTTP 双传输模式，零配置启动

## 适用场景

- 让 MCP 客户端查询明日方舟干员档案、剧情与语音线辅助同人写作
- 用正则在剧情对话全文中检索角色台词与出场章节
- 在本地或服务器上以 Docker 部署长期运行的数据服务

## 场景标签

 · 领域:游戏/数据服务

## 证据(README 行号)

> L12: An MCP Server for Arknights fan creation (同人创作) AI agents. Powered by the PRTS Wiki MediaWiki API and auto-synced o
> L100: The server exposes 26 MCP tools (`IMAGES_ENABLED=false` disables `operator_artwork`, leaving 25 tools):

## 星数曲线

```mermaid
xychart-beta
    title "3aKHP/prts-mcp 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-22", "2027-01-02"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 19, 20, 20]
```

2026-12-03 16 → 2027-01-02 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `27d85e24cb37` · [字段定义](../../DATASET.md)*
