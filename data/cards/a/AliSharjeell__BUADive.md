# AliSharjeell/BUADive

⭐ 1,277 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/AliSharjeell/BUADive) · 个人维护

**给电脑用户一个用语音驱动、可中途改口的桌面自动化 Agent**

Rust 编写的 Computer Use Agent，支持 Windows/macOS/Linux。用户按 Alt+Shift+Space 语音或文字下达桌面任务，本地命令路由将可本地执行的指令不经模型处理；模型决策部分通过用户已有的 CLI 订阅（Codex、Claude Code 等）或 BYOK API 接入，语音识别与 VAD 在本地运行，界面提供 notch 状态展示与时间线回放。限制：Windows 安装包尚未发布（Releases 'when available'），部分 Provider（Freebuff）需单独 API 额度，API key 明文存本地配置需自行保管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音边说边改：约每三个词发送部分转写，支持任务中断/暂停/恢复/作废
- 本地命令路由、语义等待与本地 CV 变化检测，减少模型调用次数
- 复用已有订阅：接入 Codex、Claude Code、Antigravity、Cursor、OpenCode、Grok、Kiro、Pi
- 每 10 轮后台预热与预压缩会话上下文，长会话保持响应速度

## 适用场景

- 语音让电脑打开应用、点按钮、填表等日常桌面操作
- 让 Agent 画图并在过程中说『改成红色』即时调整
- 用已有的 ChatGPT/Claude 订阅驱动桌面 Agent 而不额外付费
- 通过时间线检查每一步语音指令、UI 快照与工具调用记录

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A Ultra Fast Computer Use Agent for Windows, macOS and Linux, built in Rust.**
> L7: Speak while it works. Change your mind mid-task. See every move.
> L57: BUA Dive saves time by deciding which work Windows can do locally and which decisions need a model. Before the firs
> L87: The design keeps the model’s job small. It chooses a target and a sequence of tools. Rust handles coordinate resolu

## 星数曲线

```mermaid
xychart-beta
    title "AliSharjeell/BUADive 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 148 --> 1379
    line [250, 967, 1277]
```

2026-12-28 250 → 2026-12-31 1,277（+1,027）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `3101174a21d7` · [字段定义](../../DATASET.md)*
