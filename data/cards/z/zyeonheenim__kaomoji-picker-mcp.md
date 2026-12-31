# zyeonheenim/kaomoji-picker-mcp

⭐ 16 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zyeonheenim/kaomoji-picker-mcp) · [官网](https://github.com/zyeonheenim/kaomoji-picker-mcp) · 个人维护 · 中文 README

**给 MCP 客户端按情绪挑颜文字的服务器（23,670 条/44 类）**

一个 MCP 服务器，向 Claude Desktop、Cursor 等支持 MCP 的客户端提供四个工具：pick_kaomoji 按心情描述返回 3-5 条候选、decorate 判断整句情绪并配好成品、search_kaomoji 按关键词或符号搜索、list_categories 列出分类。数据为 23,670 条颜文字、44 个情绪分类（含猫/狗/熊等动物独立分类），支持中英日韩情绪词路由，每条按 clean/fancy/heavy 打质量分，默认只返回不依赖特殊字体的 clean 档。零运行时依赖，支持 npx 本机 stdio、Vercel/Render 一键远程部署、Docker、Cloudflare Workers 四种跑法，可设 MCP_TOKEN 令牌做访问控制。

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

- 四个 MCP 工具：按心情挑选/整句 decorate/关键词搜索/列分类
- 23,670 条颜文字、44 个分类，动物各有独立分类（猫 661 条、狗 509 条等）
- 中英日韩情绪词手写映射路由到同一分类
- 质量分三档（clean 14,185 条），默认只返回不糊的 clean 档

## 适用场景

- 让聊天 AI 在回复句尾贴一条贴合情绪的颜文字
- 给支持 MCP 的桌面或手机客户端添加颜文字能力
- Fork 后自定义分类或增删颜文字数据

## 场景标签

 · 领域:AI 工具/MCP 生态

## 证据(README 行号)

> L11: **给 AI 一个「按心情挑颜文字」的能力。23,670 条颜文字，44 个情绪分类，零依赖。**
> L225: ## Tools（四个工具）

## 星数曲线

```mermaid
xychart-beta
    title "zyeonheenim/kaomoji-picker-mcp 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 17
    line [4, 5, 9, 10, 11, 12, 13, 14, 16, 16]
```

2026-12-03 4 → 2026-12-31 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `de17121f57a2` · [字段定义](../../DATASET.md)*
