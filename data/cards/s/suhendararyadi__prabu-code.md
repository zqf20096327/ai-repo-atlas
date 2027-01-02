# suhendararyadi/prabu-code

⭐ 3 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/suhendararyadi/prabu-code) · 个人维护

**在 Android ARM64 手机上原生运行多个编程 agent CLI 的移动开发环境**

原生 Android ARM64 多 agent 开发环境（ADE）：以 APK 形式直接在手机/平板上运行 12 个官方编程 agent CLI（Claude Code、OpenCode、Codex CLI 等），无需 PRoot、容器或 Termux。通过 Engines 页统一安装/更新/启动各引擎，支持 Direct API 模型与远程 SSH 主机；提供跨 agent 会话上下文交接、Git worktree 隔离的并行子任务、内置终端、Git/PR/Issues 操作，以及 Hybrid 2-Tier OTA 自动更新。安装需 Android 9+ ARM64 设备；引擎二进制从上游下载并校验，不随包捆绑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生运行 12 个 ARM64 编程 agent CLI，无 PRoot/容器/Termux
- 跨 agent 会话交接与 Git worktree 隔离的并行子任务
- 内置 prabu-ctl MCP 服务器（9 个工具）协调 agent
- Hybrid 2-Tier OTA：Web 热更新与应用内 APK 更新

## 适用场景

- 在手机或平板上进行多 agent 协作的编码会话
- 并行运行多个 agent 并在隔离 Git worktree 中管理变更
- 在移动端完成 Git 提交、PR 创建与 GitHub Issue 处理

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Prabu Code** is a native Android ARM64 Multi-Agent Development Environment (ADE) that runs official coding agent C
> L10: Orchestrate **12 native Android ARM64 coding agent CLIs** — **Claude Code**, **OpenCode**, **AGY CLI**, **Codex CLI
> L23: ## Supported Native Engines (12)

## 星数曲线

```mermaid
xychart-beta
    title "suhendararyadi/prabu-code 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `98fc0ed47e0a` · [字段定义](../../DATASET.md)*
