# dondai44423/bladebro

⭐ 578 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/dondai44423/bladebro) · 个人维护

**供 AI agent 与终端驱动真实浏览器的 Rust MCP 驱动器**

Bladebro 是一个以单个 Rust 二进制发布的浏览器驱动，通过 MCP（stdio server）或 CLI 控制 Chromium 系浏览器，提供 act/see/state/run/vision 五个工具完成导航、点击、填表、读取页面、截图与多标签会话管理。机制上从实时 DOM 构建结构化视图，动作只返回判定与增量以降低 token 消耗；支持独立 agent 浏览器与接管用户已装浏览器两种模式。需本机安装 Chrome/Chromium；跨域 iframe、扩展与会话录屏不在支持范围。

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

- 五个 MCP 工具（act/see/state/run/vision）封装在一个 Rust 二进制中
- 从实时 DOM 构建结构化页面模型，元素引用可在重渲染后存续
- 动作返回判定与增量、大读取转文件分页，降低 token 消耗
- 独立 agent 浏览器与接管本机浏览器两种模式，CLI 与 MCP 共享同一处理器

## 适用场景

- 让 MCP 客户端中的 agent 操作真实浏览器完成表单与页面读取
- 在终端直接用 CLI 命令导航和检查网页
- 复用本机已登录浏览器配置执行依赖认证状态的任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Drive a real browser from your agent or terminal.
> L6: Click, fill forms, read pages, and keep a browser session across calls. Five MCP tools in one Rust binary.
> L34: Add this stdio server to your MCP client. Restart the client or start a new session after saving.

## 星数曲线

```mermaid
xychart-beta
    title "dondai44423/bladebro 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 467 --> 588
    line [477, 499, 518, 531, 544, 548, 550, 552, 553, 554, 553, 554, 555, 557, 559, 563, 566, 568, 567, 569, 570, 572, 574, 577, 578]
```

2026-11-24 477 → 2026-12-23 578（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b692c1c5417d` · [字段定义](../../DATASET.md)*
