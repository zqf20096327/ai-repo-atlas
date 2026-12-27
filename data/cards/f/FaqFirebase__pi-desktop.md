# FaqFirebase/pi-desktop

⭐ 511 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/FaqFirebase/pi-desktop) · [官网](https://pi-desktop.com) · 组织维护 · 中文 README

**为 Pi / oh-my-pi 编码 agent 提供的免费开源桌面 GUI**

基于 Electron 的桌面图形界面，通过 Pi 的 RPC 协议连接 pi CLI 或兼容的 omp 引擎，在单一窗口内提供流式对话（含思考块、工具调用、diff 展示）、文件树、CodeMirror 编辑器、终端、diff 查看与 Git 操作（Commit/Push/PR）。支持多工作区与后台会话进程、链接任务跨多仓库协同、四级权限模式与 allow/deny 规则、自定义主题与五种界面语言。处于 alpha 阶段，面向使用 Pi/OMP 编码 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 RPC 协议同时支持 Pi 与 oh-my-pi（omp）两种引擎，会话互通
- 四级权限模式与基于工具名/glob 的 allow/deny 规则，支持工作区级规则文件
- 链接任务：一个任务跨多个 Git 仓库，批量提交并开出关联 PR
- 本地语音听写、7 个内置主题加自定义主题编辑器

## 适用场景

- 在图形界面中管理 Pi/OMP 编码 agent 的会话与权限
- 审查 agent 产生的文件改动并一键提交、推送、开 PR
- 跨多个仓库让 agent 协同修改并批量交付

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A desktop GUI for the Pi and oh-my-pi coding agents. Chat, manage projects, browse files, run commands, and install 
> L55: Pi Desktop speaks Pi's RPC protocol, so it can run either the standard `pi` CLI or the compatible `omp` binary from

## 星数曲线

```mermaid
xychart-beta
    title "FaqFirebase/pi-desktop 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 439 --> 515
    line [445, 448, 449, 454, 457, 460, 462, 465, 466, 469, 474, 476, 480, 483, 486, 487, 488, 489, 491, 493, 496, 501, 503, 505, 507, 509]
```

2026-11-28 445 → 2026-12-27 509（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `caf8f504de8d` · [字段定义](../../DATASET.md)*
