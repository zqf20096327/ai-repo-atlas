# kenimo49/opencut-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-07-13 · [GitHub](https://github.com/kenimo49/opencut-mcp) · 个人维护

**让 LLM agent 通过 MCP 操控 OpenCut 视频编辑器时间线的服务器**

面向 OpenCut classic 编辑器的 MCP server：通过 Playwright 控制浏览器，并经由 fork 补丁暴露的 window.__editor 单例调用编辑器内部 API，向 Claude Code、Cline 等 LLM agent 提供 11 个工具，覆盖时间线状态读取、轨道/素材/片段操作、撤销重做、导出与截图。运行前需启动特定的 kenimo49/opencut-classic fork（docker 或 bun），兼容性按仓库 commit 固定而非 semver。定位为文章系列的 PoC，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 11 个 MCP 工具：状态读取、插入/分割/移动/裁剪/删除片段、撤销重做、导出、截图
- 经 Playwright + window.__editor 驱动编辑器，需配合带补丁的 fork 使用
- 兼容性固定在仓库 commit 级别（validated against a7443ec8）
- scripts/demo.ts 提供端到端演示脚本（建项目、上传音视频、自动摆放、5s 分割）

## 适用场景

- 在 Claude Code / Cline 中用自然语言指令操作视频时间线
- 通过 MCP 自动化执行剪辑、分割、导出等编辑流程
- 调试编辑器自动化集成（截图与 webm 录屏）

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: MCP (Model Context Protocol) server for the OpenCut classic video editor.
> L4: Lets an LLM agent (Claude Code, Cline, etc.) drive the timeline via `window.__editor`

## 星数曲线

```mermaid
xychart-beta
    title "kenimo49/opencut-mcp 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `753543b8604c` · [字段定义](../../DATASET.md)*
