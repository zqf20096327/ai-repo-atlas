# jatoran/swe-mux

⭐ 44 · Python · Apache-2.0 · 推送 2026-11-09 · [GitHub](https://github.com/jatoran/swe-mux) · [官网](https://swemux.dev) · 个人维护 · 中文 README

**在手机上统一操控各类 coding agent 会话的终端复用器**

swe-mux 在本机真实终端中运行 Claude Code、Codex、pi、opencode 等多种 agent CLI，为所有已识别 agent 提供统一的按键与控制方式，并通过 Tailscale 让手机以 Web 应用形式访问同一工作区。机制上依赖 agent 的 hooks、transcript 与进程树来判定会话状态；本产品不安装、管理或代理这些 agent CLI，要求用户已自行安装并登录至少一个 agent CLI。语音识别在本机运行，无云端语音路径。Apache-2.0 协议，无账号、中继或遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一控制多种 agent CLI（Claude Code/Codex/pi/opencode 等），会话在原终端原地升级为被跟踪会话
- 手机经自有 Tailscale 网络访问完整工作区：终端、审批、git diff、笔记、通知
- 免提交语音对话模式：唤醒词+命令短语，语音转写在本机解码（faster-whisper 或 Windows Speech Recognition）
- 会话状态从 hooks/transcript/终端/进程树读取，能区分空闲但后台任务仍在运行的情况

## 适用场景

- 在手机上审批 agent 请求、查看 git diff 并继续开发
- 在多个项目里同时跑多个 Claude Code/Codex 会话并统一管理
- 通过语音口述指令控制 agent 而不占用手
- 查看各账号的 5 小时/每周配额窗口并在账号间切换

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A terminal multiplexer for all your agent sessions, highly optimized for mobile use.**
> L7: swe-mux runs Claude Code, Codex, pi, oh-my-pi, opencode or any shell in real terminals on your own machine, with the
> L102: - At least one agent CLI, already installed and logged in. swe-mux does not install, manage, or proxy them.

## 星数曲线

```mermaid
xychart-beta
    title "jatoran/swe-mux 星数(近 17 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-30", "2026-12-01"]
    y-axis "stars" 10 --> 47
    line [14, 24, 28, 30, 13, 33, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 44]
```

2026-10-29 14 → 2026-12-01 44（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ba997f881b73` · [字段定义](../../DATASET.md)*
