# fancyboi999/goofish-cli

⭐ 604 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/fancyboi999/goofish-cli) · 个人维护 · 中文 README

**为 AI Agent 提供闲鱼自动化操作的 CLI 与 MCP 工具集**

将闲鱼的核心运营流程封装为 17 个结构化命令，覆盖商品发布/下架/查询、图片上传、AI 类目识别、默认地址、IM 收发与会话列表。同一命令注册表同时提供 CLI、MCP server（uvx 启动，接入 Claude Code/Cursor/Codex 等 Agent 客户端）、5 个 Claude Skill 与 OpenClaw bundle 四种入口。内置限流护栏（经营 1 次/分、媒体 9 次/分）与 RGV587 风控自动熔断，输出支持 json/yaml/table/md/csv 多格式；可选 Docker 沙箱模式在容器虚拟桌面中隔离运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 registry 输出 CLI / MCP / Skill / OpenClaw 四种入口
- 17 个命令覆盖发布、下架、查询、图片上传、IM 收发链路
- WebSocket 长连 IM，message/read/new_msg 三类事件 JSONL 输出
- 账号业务桶限流 + RGV587 风控自动熔断

## 适用场景

- 在 Claude Code 里对话式查询和发布闲鱼商品
- 用 WebSocket 长连实时接收买家消息与已读回执
- 发布前用 risk-guard skill 做违禁词与风控扫描
- 通过 Docker 沙箱隔离运行闲鱼自动化操作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: `goofish-cli` 把闲鱼（Xianyu/Goofish）的核心运营能力抽成一套结构化命令，
> L22: - 🤖 **AI Agent（Claude Code / Cursor / Codex）**：`uvx goofish-cli` → 自动注册成 MCP tool
> L42: - 🔐 **17 个命令覆盖核心链路**：发布、下架、查询、图片上传、AI 类目识别、默认地址、IM 收发 + 会话列表、skills 安装
> L47: - ⚡ **一次定义，三种入口**：CLI / MCP / Skill 共享同一 registry

## 星数曲线

```mermaid
xychart-beta
    title "fancyboi999/goofish-cli 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 492 --> 614
    line [502, 504, 512, 514, 520, 522, 524, 525, 527, 529, 535, 540, 544, 549, 553, 555, 556, 563, 572, 579, 587, 594, 598, 601, 604]
```

2026-11-24 502 → 2026-12-23 604（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `85707070328e` · [字段定义](../../DATASET.md)*
