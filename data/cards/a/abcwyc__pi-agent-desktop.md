# abcwyc/pi-agent-desktop

⭐ 1,032 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/abcwyc/pi-agent-desktop) · [官网](https://pi.348580.xyz) · 个人维护 · 中文 README

**跨平台桌面应用：把 pi 编码 agent 装进 GUI**

将 pi 的 agent 能力封装为 macOS/Windows/Linux 可安装桌面应用的客户端：按项目浏览并恢复历史会话、实时显示思考/工具调用/上下文与成本、从任意消息分叉会话、管理模型与 OAuth/API key 及插件技能、切换 Git worktree、定时执行提示词任务，并预览代码/diff/Markdown/PDF 等文件。桌面包内置 Next.js 服务器与 Node.js 运行时，无需单独安装或使用终端；读取 ~/.pi/agent/ 本地数据，复用已有 pi CLI 的会话与认证，模型密钥与会话数据保留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按项目浏览与恢复 pi 会话，支持消息分叉与独立会话
- 可视化显示思考、工具调用、上下文占用与成本
- 定时任务按 cron/小时/日/周运行保存的提示词
- 内置 Node.js 运行时与 pi SDK，无需终端与环境配置

## 适用场景

- 不想用终端，也想在桌面窗口里使用 pi 编码 agent
- 按项目整理和恢复过去的 agent 会话
- 定时自动运行固定提示词并接收成功/失败通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: `pi-agent-desktop` is a local AI agent desktop app for macOS, Windows and Linux. It packages the agent capabilities 
> L10: - Talk to the agent in real time inside a desktop window, with thinking, tool calls, context usage, cost, and compa
> L47: Official releases support Macs (Apple Silicon or Intel) running macOS 11 or later, Windows 10/11 x64, and Linux x64

## 星数曲线

```mermaid
xychart-beta
    title "abcwyc/pi-agent-desktop 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 950 --> 1037
    line [957, 961, 965, 967, 969, 972, 973, 976, 977, 983, 987, 993, 995, 997, 1001, 1003, 1009, 1012, 1015, 1021, 1022, 1023, 1027, 1028, 1030, 1030]
```

2026-12-04 957 → 2027-01-02 1,030（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `8df80134d43d` · [字段定义](../../DATASET.md)*
