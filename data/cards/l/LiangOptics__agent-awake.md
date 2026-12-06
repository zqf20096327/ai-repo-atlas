# LiangOptics/agent-awake

⭐ 5 · Rust · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/LiangOptics/agent-awake) · 个人维护 · 中文 README

**AI agent 运行时防止 Windows 误休眠的工具**

Rust 编写的 Windows 原生工具，通过多种信号检测 OpenAI Codex 与 Google Antigravity 的活动任务，仅在任务运行期间通过 PowerRequestSystemRequired 阻止系统休眠，任务结束后释放电源请求；屏幕关闭、锁屏与手动休眠不受影响。还支持配额重置后的任务自动恢复（Mode A 定时唤醒 / Mode B 保持唤醒两种模式）。提供 Windows x64 便携包与 PowerShell 安装脚本，纯本地运行、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 agent 任务检测：Hooks + rollout 日志 + Antigravity 本地 DB + 进程指纹 + 可选 MCP 租约
- 仅使用 PowerRequestSystemRequired，锁屏/显示关闭/手动休眠仍正常工作
- 配额耗尽时保存非敏感上下文并在配额重置后自动恢复会话
- 纯 Rust 原生实现，约 1.1 MB 可执行文件，零网络端口零遥测

## 适用场景

- 长时间运行 Codex/Antigravity 任务时避免 Windows 自动休眠中断
- 配额用尽后定时唤醒电脑自动继续未完成的 agent 任务
- 笔记本使用 Modern Standby 无法 RTC 唤醒时切换到保持唤醒模式

## 场景标签

 · 领域:开发工具/电源管理

## 证据(README 行号)

> L5:  Keep Windows awake while AI agents are working — let Windows sleep normally when they are idle.
> L14: **Agent Awake** is a lightweight, native Rust utility for Windows that accurately tracks active tasks in **OpenAI C
> L63: ## Supported AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "LiangOptics/agent-awake 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-06"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-11-30 5 → 2026-12-06 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6521468344ed` · [字段定义](../../DATASET.md)*
