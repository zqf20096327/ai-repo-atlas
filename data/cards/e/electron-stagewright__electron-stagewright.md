# electron-stagewright/electron-stagewright

⭐ 13 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/electron-stagewright/electron-stagewright) · [官网](https://electron-stagewright.github.io/electron-stagewright/) · 组织维护

**给 AI agent 提供 MCP 服务器以驱动真实 Electron 应用做测试**

Electron Stagewright 是一个 Model Context Protocol (MCP) 服务器，让 Claude Code、Codex、Cursor、Cline、Aider 等 MCP 兼容 agent 操作真实 Electron 应用：启动或附加到应用、读取 accessibility 树、通过稳定 ref 交互、用带重试的 expect 断言行为、捕获诊断信息。工具返回带恢复提示的错误、单次调用返回完整状态、支持快照差量与紧凑文本编码以降低 token 消耗，并提供带确定性回放的 session trace。需 Node.js 26.15.0+，Linux 下需显示服务器或 xvfb。通过 pnpm/npx 安装，支持配置写入多种 MCP 宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 服务器形式让 agent 启动、附加、注入到真实 Electron 应用
- accessibility 树语义查询与稳定 ref 交互，支持快照差量与紧凑文本编码
- expect_* 系列断言替代读取-比较-重试链，响应报告 token 成本
- session trace 支持确定性回放与 per-tool token 预算

## 适用场景

- 对 Electron 桌面应用做 agent 驱动的 E2E 测试
- 验证签名打包后的 .app 产物（codesign、autoUpdater 等）
- 附加到运行中的 dev server 而不重启应用
- 从 CLI 以 shell 方式驱动 Electron 应用并导出 Playwright 测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Electron Stagewright is a Model Context Protocol (MCP) server that lets Claude Code, Codex, Cursor,
> L11: Cline, Aider, and any MCP-compatible agent operate real Electron applications. Launch or attach,
> L47: Requires **Node.js 26.15.0 or newer** (`node -v`); on Linux the server also needs a display (`DISPLAY`,

## 星数曲线

```mermaid
xychart-beta
    title "electron-stagewright/electron-stagewright 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2206d8944f2b` · [字段定义](../../DATASET.md)*
