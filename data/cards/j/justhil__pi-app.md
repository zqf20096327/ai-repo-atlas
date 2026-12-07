# justhil/pi-app

⭐ 426 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/justhil/pi-app) · 个人维护 · 中文 README

**pi 编程 Agent 的桌面客户端：时间线、Git 审查与会话管理**

运行 pi SDK 的桌面应用，非独立 Agent：复用终端 pi 的 ~/.pi/agent（会话、模型登录、settings.json、扩展），提供流式工具调用时间线、按 hunk 暂存的 Git diff 审查、并行会话（每会话独立 worker）、内置终端、文件浏览与用量统计。Windows 提供 exe 安装包，macOS 提供 dmg，Linux 提供 AppImage/deb，支持从源码构建（Node.js ≥ 22.19）。另有 Android 应用通过端到端加密连接桌面端。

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

- 流式时间线展示 thinking/命令/读取/编辑步骤，支持 rewind 与 fork
- Git 审查面板按 hunk 暂存，行评论回传对话
- 36 个内置声明式适配器将终端 pi 扩展映射为原生 UI
- Android 应用（pi Remote）远程查看会话并审查变更

## 适用场景

- 为终端 pi 的编程会话提供图形界面的时间线与审查
- 并行运行多个编码会话并分别管理 worker
- 在手机上跟进 Agent 的执行并回复提问/发送提示
- 统计各项目按天/模型维度的 token 与成本用量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A desktop app for the pi coding agent.**
> L17: pi Desktop is not another agent. It runs the pi SDK in a background worker and reads the same files as the CLI — se
> L110: The renderer never talks to the SDK directly: the main process routes each request to the worker that owns the ses

## 星数曲线

```mermaid
xychart-beta
    title "justhil/pi-app 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 380 --> 430
    line [384, 396, 402, 403, 404, 405, 406, 409, 411, 412, 410, 409, 412, 413, 412, 417, 416, 419, 422, 425, 426, 426]
```

2026-11-07 384 → 2026-12-07 426（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0d741faf8f85` · [字段定义](../../DATASET.md)*
