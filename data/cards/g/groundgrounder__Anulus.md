# groundgrounder/Anulus

⭐ 3 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/groundgrounder/Anulus) · 个人维护 · 中文 README

**给开发者在 macOS/Linux 上编排本机 CLI Agent 的原生宿主**

Anulus 是运行于 macOS 26.0+ 与 Linux 的原生桌面与终端宿主，通过 ACP 与 Codex `app-server` stdio 协议直接启动官方 CLI Agent 二进制文件，把对话流、文件检查、内联审批、计划与执行统计合并到一个无 WebView 的界面。三层工作区（L1 日常对话、L2 规划派发、L3 执行验证）配合 Workflow v2 套件、plan.yaml 与 jsonl 执行账本支持多项目并行派发与异构验证；自带 MCP 服务器暴露 7 个宿主工具。本身不捆绑模型与 API key，需预先安装并登录至少一个受支持的 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接通过 stdio 协议启动未修改的官方 CLI 二进制（ACP 与 Codex app-server），13 个内置预设
- 三层工作区编排：并行批量派发、gap_blocked 暂停、自动异构验证与 L2↔L2 交接
- 跨主机合并 runs/*.jsonl 的统计窗口，含四类 token 与四角色份额及 JSON/CSV/Markdown 导出
- macOS AppKit/SwiftUI 与 Linux GTK4/libadwaita 原生实现，无 WebView

## 适用场景

- 在统一原生界面里同时使用多个本地 CLI Agent 处理项目
- 对多项目多步骤任务做规划、派发与独立验证
- 汇总跨主机的 Agent 用量与交付质量统计

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Anulus is a native desktop and terminal host for running local CLI agents alongside your project files on macOS 26.
> L12: As a single-user local interactive client, Anulus launches unmodified official CLI binaries directly over their pub
> L97: Anulus connects to local ACP tools and native Codex `app-server` CLIs, with 13 built-in presets (Antigravity, Oh My

## 星数曲线

```mermaid
xychart-beta
    title "groundgrounder/Anulus 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a1058e168097` · [字段定义](../../DATASET.md)*
