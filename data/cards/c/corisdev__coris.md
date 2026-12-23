# corisdev/coris

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/corisdev/coris) · 组织维护

**并行运行与监督 AI 编码代理的桌面开发环境**

Coris 是一个用 Rust 与 GPUI 构建的桌面应用（ADE），用于运行和监督 AI 编码代理（Claude Code、Codex 等），侧边提供文件浏览器、代码编辑器、源码控制与提交图谱；核心工作流是并行运行多个代理、审查其改动、再合并。当前为早期 alpha，主窗口为占位数据，功能按里程碑推进。提供 macOS 与 Linux 安装包及一键安装脚本，支持自动更新；macOS 版本未经公证，首次启动需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 并行运行 AI 编码代理并审查/合并其改动
- 内置文件浏览器、代码编辑器、源码控制与提交图谱
- 基于 GPUI（经 GPUI Kit）的 Rust 原生桌面应用
- 支持自动更新（后台下载并校验签名）

## 适用场景

- 同时让多个编码代理并行处理任务后统一审查合并
- 在桌面端集中管理 Claude Code / Codex 等代理的产出
- 以编辑器+提交图谱的方式查看代理的代码改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Coris is an agent development environment (ADE): a Rust-native desktop app for
> L9: running and supervising AI coding agents (Claude Code, Codex and others), with
> L17: **Status:** early alpha. The app opens the main window shell with placeholder

## 星数曲线

```mermaid
xychart-beta
    title "corisdev/coris 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4]
```

2026-12-21 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e563129a02db` · [字段定义](../../DATASET.md)*
