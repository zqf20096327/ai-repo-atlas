# fancyboi999/goofish-cli

⭐ 524 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/fancyboi999/goofish-cli) · 个人维护 · 中文 README

**闲鱼运营自动化 CLI，以 MCP/技能形式供 AI Agent 调用**

将闲鱼核心运营能力封装为 17 个命令，覆盖商品发布、下架、查询、图片上传、类目识别、默认地址获取与 IM 收发等链路；同一命令注册表同时输出 CLI、MCP server 与 Claude Skills 三种入口。内置限流（发布 1 次/分钟、媒体 9 次/分钟）与 RGV587 风控熔断，支持 --format json/yaml/table/md/csv 输出，并提供基于 Docker 的沙箱模式与 Playwright 浏览器搜索路径。限用户自有账号运营。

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

- 17 个命令覆盖发布、下架、查询、图片上传、IM 收发等链路
- uvx goofish-cli 一行注册为 MCP server，接入 Claude Code/Cursor
- 5 个内置 Claude Skill，skills install 一行安装
- WebSocket 长连 IM：message/read/new_msg 三类事件 JSONL 输出

## 适用场景

- 用 AI Agent 代为发布商品、回复买家消息
- 常驻监听闲鱼会话并结构化导出消息事件
- 发布前用风控护栏扫描违禁词与外联词
- 在沙箱容器中隔离运行闲鱼自动化与登录态

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: `goofish-cli` 把闲鱼（Xianyu/Goofish）的核心运营能力抽成一套结构化命令，
> L22: - 🤖 **AI Agent（Claude Code / Cursor / Codex）**：`uvx goofish-cli` → 自动注册成 MCP tool
> L47: - ⚡ **一次定义，三种入口**：CLI / MCP / Skill 共享同一 registry

## 星数曲线

```mermaid
xychart-beta
    title "fancyboi999/goofish-cli 星数(近 24 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 341 --> 540
    line [382, 385, 387, 390, 357, 440, 463, 467, 473, 476, 479, 483, 491, 493, 496, 499, 501, 502, 504, 512, 514, 520, 522, 524]
```

2026-10-30 382 → 2026-12-02 524（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `901a21a38b32` · [字段定义](../../DATASET.md)*
