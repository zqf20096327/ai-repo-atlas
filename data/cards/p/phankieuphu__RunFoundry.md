# phankieuphu/RunFoundry

⭐ 14 · Go · 推送 2026-12-24 · [GitHub](https://github.com/phankieuphu/RunFoundry) · 个人维护

**自托管工作流运行器：用本地已登录 AI CLI 编排多步任务**

Go 编写的自托管编排平台，内置 Vue 3 界面与 PostgreSQL 存储，发布为单一二进制。用户以声明式 YAML 定义顺序或 DAG 并行工作流，步骤调用本机已登录的 Claude Code、Codex、Antigravity CLI 生成文本；支持附件文件作为提示、嵌套工作流、可复用 Skills/Scripts 库、GitHub/Jira/Signal 步骤、SSE 流式日志、实时 DAG 视图与产物下载。限制：同一时间仅运行一个工作流（并行多 run 为规划中），部分能力（Agent、审批门、调度器）标注 planned。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以单一 Go 二进制交付，UI 与工作流嵌入其中
- YAML 声明式工作流，支持 DAG 并行步骤与嵌套 uses
- 复用本地已登录的 Claude Code/Codex/Antigravity CLI 凭证，无需 API key 声明
- Web 控制台提供实时 DAG 管线、SSE 流式输出与运行检查器

## 适用场景

- 把一个 RFC 文件分发给多个 AI CLI 按阶段并行处理并汇总产物
- 将 GitHub、Jira、Signal 通知串进多步骤自动化流程
- 在本地自托管环境中审计每次运行的步骤状态与日志

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: A lightweight, self-hosted AI automation and orchestration platform built with Go, Vue 3, and PostgreSQL. Define de
> L26: > **Status (`v1.0.0`).** Shipped today: one-command Homebrew install (`brew install phankieuphu/tap/runfoundry`) an
> L104: |**Provider**|A way to get text from an AI, such as the `codex`, `claude` or `agy` CLI, or the demo stub. Interfac

## 星数曲线

```mermaid
xychart-beta
    title "phankieuphu/RunFoundry 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-18 14 → 2026-12-25 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c5a83ece0710` · [字段定义](../../DATASET.md)*
