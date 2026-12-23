# dondai44423/bladebro

⭐ 578 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/dondai44423/bladebro) · 个人维护

**供 AI Agent 与终端驱动真实浏览器的 Rust MCP 工具集**

Bladebro 是一个 Rust 单二进制浏览器驱动，通过 CDP 控制本地 Chromium 系浏览器，向 AI Agent（经 MCP）与终端提供 5 个工具：act、see、state、run、vision，覆盖导航、点击、填表、页面读取、标签与 Cookie 管理、计划执行与截图。保持跨调用的浏览器会话，动作只返回判词与增量以节省 token，并支持反检测的真实浏览器模式。需先安装 Chrome/Chromium；跨域 iframe、扩展与视频录制不在支持范围。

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

- 单个 Rust 二进制提供 5 个 MCP 工具（act/see/state/run/vision）
- 从活动 DOM 构建结构化页面模型，引用可跨重渲染存活
- 支持自有浏览器模式：接入已安装的 Chromium 系浏览器与登录配置
- 动作返回判词与增量，大结果落盘并分页，降低 token 消耗

## 适用场景

- 让 AI Agent 通过 MCP 操控浏览器完成点击、填表与信息提取
- 在终端用 CLI 命令读取页面内容、大纲或结构化记录
- 依赖本机浏览器登录态执行自动化任务
- 对页面布局敏感的场景用截图工具辅助判断

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Drive a real browser from your agent or terminal.
> L89: **Agent or CLI → Bladebro → Chromium DevTools Protocol → live browser.**
> L94: - **One local driver.** MCP and CLI share the same handlers. Chromium supplies the live browser, and the Rust binar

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `332c2a0b32a7` · [字段定义](../../DATASET.md)*
