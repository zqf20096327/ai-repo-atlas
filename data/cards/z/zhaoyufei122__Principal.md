# zhaoyufei122/Principal

⭐ 108 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/zhaoyufei122/Principal) · [官网](https://zhaoyufei122.github.io/Principal/docs/demo/) · 个人维护 · 中文 README

**Linux 桌面应用：把多个 AI CLI 组成多智能体实验室协作**

Principal 是一个 Linux 桌面应用（Electron + Python 后台），把用户已登录的 Claude Code、Codex、Gemini、Kimi、DeepSeek 命令行工具组织成分岗位的团队：PI 定方案派活、执行干活、复核只读独立检查，任务带验收标准并可退回。秘书角色统一接收指令、跨多个 Lab 转派与汇报，支持飞书/Telegram 手机端确认。危险命令需人工批准，复核岗位在 bubblewrap 沙箱只读运行，文件改动按轮对比可撤销。仅支持 Linux，界面为中文，v0.7.0 Alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PI/执行/复核三岗位分工，岗位各自选厂商、模型与思考强度
- 秘书统一跨多个 Lab 转派任务，飞书/Telegram 手机端接续
- 危险命令人工确认，复核岗位 bubblewrap 沙箱系统级只读
- 按轮对比文件改动（不依赖 AI 自述）并支持一键撤销

## 适用场景

- 让多个 AI 互相质疑、推敲同一方案而不是自己来回传话
- 多个科研项目并行推进，用秘书统一查进度和派任务
- 训练/评测长任务后台运行，手机上批准关键操作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L26: 于是有了 **Principal**。这个 Linux 桌面应用把你已经登录的 Claude Code、Codex、Gemini、Kimi 和 DeepSeek 组织成团队。你可以让不同的 AI 直接讨论方案，保留每一轮的问答，随
> L116:  每个岗位背后是它那一家 真正的命令行工具 ：Claude Code、Codex、Kimi、Gemini（DeepSeek 借 Claude Code 运行）。在它的对话顶上切到"终端"就能直接用，工具自带的功能都照常，比如 C
> L150: **需要**：Linux 桌面（在 Ubuntu 24.04 上开发），uv（`curl -LsSf https://astral.sh/uv/install.sh | sh`），以及至少一个装好并登录的 AI 命令行工具。有一

## 星数曲线

```mermaid
xychart-beta
    title "zhaoyufei122/Principal 星数(近 12 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 11 --> 120
    line [20, 45, 50, 56, 62, 77, 79, 84, 102, 111, 108, 108]
```

2026-12-09 20 → 2026-12-22 108（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `431633732bcc` · [字段定义](../../DATASET.md)*
