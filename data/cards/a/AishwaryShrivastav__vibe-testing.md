# AishwaryShrivastav/vibe-testing

⭐ 19 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AishwaryShrivastav/vibe-testing) · [官网](https://testing.tfgstudio.com/) · 个人维护

**给 AI 编码 agent 提供 Playwright 浏览器测试的 MCP 服务器/CLI**

读取代码库以生成基于真实路由与字段名的测试，在 Playwright 浏览器中运行，通过 run 快照与路由清单的 diff 输出修复/回归对比。以 MCP 服务器形式为编辑器（Claude Code、Cursor 等）注册 15 个测试工具，也可作为独立 CLI 运行；支持 Agent Plugin 形式提供 release-qa 技能。工具内部零 LLM 调用，判定为启发式（URL 变化、toast 检测、API 错误），无需 API key。首次运行需下载约 150 MB Chromium。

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

- 15 个 MCP 测试工具，从 scan_codebase 到 run_test_cases
- 跨运行的快照与路由 diff，报告修复与回归
- 工具内零 LLM 调用，无需 API key
- 探索式检查：服务器崩溃、console 错误、NaN/Invalid Date、越权访问页面

## 适用场景

- 让编辑器里的 agent 对本地项目自动做端到端测试
- 改动后对比上次运行，查看哪些路由回归
- 无源码时对 staging URL 做黑盒探索测试
- 用 Markdown 编写可重复的跨视口测试用例

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: vibe-testing reads your codebase so tests use your real routes and field names, runs them in a real Playwright brow
> L81: **2. Zero LLM calls inside the tool.** Pass/fail verification is heuristic: URL changes, toast detection, API error
> L90: Registers 15 MCP tools in your editor

## 星数曲线

```mermaid
xychart-beta
    title "AishwaryShrivastav/vibe-testing 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-07", "2026-12-23"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-24 18 → 2026-12-23 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e78b1490d03f` · [字段定义](../../DATASET.md)*
