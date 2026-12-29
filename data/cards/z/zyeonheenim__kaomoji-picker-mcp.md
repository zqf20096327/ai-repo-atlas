# zyeonheenim/kaomoji-picker-mcp

⭐ 14 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/zyeonheenim/kaomoji-picker-mcp) · [官网](https://github.com/zyeonheenim/kaomoji-picker-mcp) · 个人维护 · 中文 README

**给 MCP 客户端按情绪挑颜文字的服务器**

一个零依赖的 MCP 服务器，内置 22,364 条颜文字、38 个中文情绪分类，提供 pick_kaomoji、decorate、search_kaomoji、list_categories 四个工具；每条数据带 clean/fancy/heavy 质量分档，默认只返回不依赖特殊字体的 clean 档。桌面端经 npx 以 stdio 运行，手机端可一键部署到 Vercel/Render 拿远程地址，也支持 Docker 与源码运行，可设 MCP_TOKEN 做访问控制。附带写给 AI 的 SKILL.md 使用手册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22,364 条颜文字 / 38 个情绪分类，零依赖
- 四个 MCP 工具：按心情取候选、整句判情绪加料、关键词搜索、列分类
- clean/fancy/heavy 质量分档，默认仅返回不糊的 clean 档
- 支持 stdio、Streamable HTTP、SSE 三种传输，多平台部署路径

## 适用场景

- 让 Claude Desktop / Cursor 等客户端在回复里贴上贴合情绪的颜文字
- 手机客户端连自部署的远程 MCP 实例使用
- 把颜文字库 fork 后改分类、塞私有数据自用

## 场景标签

 · 领域:AI 工具/趣味实用

## 证据(README 行号)

> L7: **给 AI 一个「按心情挑颜文字」的能力。22,364 条颜文字，38 个情绪分类，零依赖。**
> L41: 把整个库塞进上下文是不现实的。所以这里的做法反过来：**AI 说心情，服务端秒回 3-5 条候选**，AI 挑一条贴到句尾。

## 星数曲线

```mermaid
xychart-beta
    title "zyeonheenim/kaomoji-picker-mcp 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 15
    line [4, 5, 9, 10, 11, 12, 13, 14, 14]
```

2026-12-03 4 → 2026-12-29 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e675530d39f0` · [字段定义](../../DATASET.md)*
