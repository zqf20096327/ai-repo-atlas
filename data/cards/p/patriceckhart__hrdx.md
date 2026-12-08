# patriceckhart/hrdx

⭐ 51 · Go · MIT · 推送 2026-11-21 · [GitHub](https://github.com/patriceckhart/hrdx) · [官网](https://hrdx.dev) · 个人维护

**在单个终端内并行运行多个编码 agent 的工作台**

用 Go 编写的终端复用器式工作台：把项目组织为侧边栏工作区，每个窗格是真实 PTY 终端，可在其中并排运行 Codex CLI、Claude Code、pi、zot 或普通 shell；提供工作状态旋转指示、会话持久化（退出后进程保持并可重连）、JSON socket 外部脚本 API、可注册任意 agent CLI 的自定义 harness、JSON 主题与按键配置。安装需系统 PATH 上至少有一个 agent CLI；Windows 通过 ConPTY 支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个窗格为真实 PTY 会话，agent TUI 完整功能可用
- 会话持久化：退出后 shell 与 agent 继续运行，重连恢复现场
- JSON socket API 支持脚本打开项目、生成窗格、读取屏幕、订阅事件
- 自定义 harness：以 JSON 文件注册任意 agent CLI 及其忙碌检测

## 适用场景

- 同时推进多个项目中的编码 agent 并监控其完成状态
- 在一个终端里并排使用多个 agent CLI 与普通 shell
- 通过脚本自动化操作 agent 窗格与工作区

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: hrdx is an experimental, minimal and lightweight agent workbench: your projects as workspaces in a sidebar, tabs pe
> L20: - **Scriptable from outside.** A JSON socket API lets scripts and editors inspect workspaces and pane states, open 

## 星数曲线

```mermaid
xychart-beta
    title "patriceckhart/hrdx 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-18", "2026-11-21", "2026-11-25", "2026-12-08"]
    y-axis "stars" 47 --> 52
    line [49, 48, 49, 50, 51, 51]
```

2026-11-08 49 → 2026-12-08 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ebeae96ea462` · [字段定义](../../DATASET.md)*
