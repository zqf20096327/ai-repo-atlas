# littlejoely/omeety-terminal

⭐ 21 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/littlejoely/omeety-terminal) · 个人维护 · 中文 README

**把真实本地终端放进浏览器侧栏，为 CLI Agent 提供 41 个浏览器 MCP 工具**

Chrome/Edge 扩展加本地 Host：在浏览器侧栏运行真实 PTY 终端，可执行 git、npm、codex、claude、kimi 等本地命令；同时通过 MCP 向 CLI Agent 提供 41 个浏览器工具，读取标签页、截图、Console，执行点击、输入、上传并验证动作。安装器配置 Native Messaging Host 并写入 Codex/Claude Code/Kimi Code 的 MCP 配置。高风险操作保留页面内确认，权限分 read/act/submit，MCP 仅监听 127.0.0.1。支持 Windows 11 + Edge 与 macOS + Chrome，Safari 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 侧栏真实 PTY 终端，可运行任意本地 CLI 命令与 Agent
- 41 个 MCP 浏览器工具：读取、操作、验证当前标签页
- 复用浏览器已有登录态，支持已有登录状态的页面操作
- 权限分级（read/act/submit）与高风险动作页面内确认、脱敏审计

## 适用场景

- 让 CLI Agent 代为填表、审批、后台配置等网页操作
- 跨系统流程：从一个网站导出数据再上传到另一系统
- 翻页读取列表并提取结构化数据生成本地结果
- 在侧栏终端里同时与 Agent 和网页交互观察执行过程

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Omeety Terminal 把真实本地终端放进 Chrome / Edge 侧栏，让你已经在用的
> L37: - **不绑定模型**：浏览器能力通过 MCP 提供，支持 MCP 的 CLI Agent 可以复用同一套工具。
> L158: Browser Core 提供 7 个高层工具以及兼容的底层浏览器工具；另有 3 个持久化下载工具，

## 星数曲线

```mermaid
xychart-beta
    title "littlejoely/omeety-terminal 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-01 21 → 2026-12-31 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5e49ccedff3e` · [字段定义](../../DATASET.md)*
