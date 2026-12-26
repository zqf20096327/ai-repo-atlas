# Radovar-com/Codevalanche

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Radovar-com/Codevalanche) · [官网](https://codevalanche.com) · 组织维护

**管理 Claude Code 等 AI 编码代理的桌面前端**

基于 Tauri/Next.js 的桌面应用（Windows/Linux），为 Claude Code、Codex、Gemini CLI 与本地模型（llama.cpp）提供统一界面。核心机制：Coordinator 将目标拆分为多个任务并行启动代理；代理的文件改动以 diff 呈现，可暂存/撤销；命令与编辑需用户按风险标签批准；支持多账号与套餐额度查看、语音对话与离线听写、内置浏览器与终端、手机远程。提供安装包下载，也可用 Node.js/npm/Rust 从源码构建。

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

- Coordinator 将目标拆分任务并并行运行多个代理
- 代理文件改动以 diff 呈现，支持整回合暂存/丢弃/撤销
- 命令与编辑需用户按风险标签批准（一次/会话/拒绝）
- 通过 llama.cpp 在本机运行多模态本地模型，数据不出本机

## 适用场景

- 在一个界面里统一管理多个 AI 编码代理与多套账号
- 并行分配任务给多个代理并逐一审查其改动
- 离线环境下用本地模型处理代码而不上传数据
- 用手机通过加密中继远程查看代理进度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: **Codevalanche** is a fast, faithful desktop front-end for the AI coding tools you already use: **Claude Code, Code
> L33: Describe the goal once. A Coordinator splits the work, starts one agent per task, runs them in parallel and reports

## 星数曲线

```mermaid
xychart-beta
    title "Radovar-com/Codevalanche 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `deba10d2cf43` · [字段定义](../../DATASET.md)*
