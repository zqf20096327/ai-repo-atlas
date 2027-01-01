# racetozero/kiss

⭐ 26 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/racetozero/kiss) · 个人维护

**Rust 编写的终端编码 Agent：接多模型、管会话与自动化**

一个运行在终端里的编码 Agent 工具（TUI），本地运行、不采集遥测。默认提供 read/write/edit/bash 四个工具，支持会话的恢复、分支、压缩、导入导出；内置 45 个模型 provider，可通过 Rust/Python/TypeScript/WASM/RPC 嵌入。自动化方面提供循环任务（/loop）、自研究（autoresearch，基于 .auto/ 目录的基准度量与回滚）和并行子 Agent。安装方式为脚本安装器（校验 SHA-256）或 Homebrew；autoresearch 要求干净的 Git 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 45 个 provider，含订阅登录（ChatGPT/Claude/Cursor OAuth）与 OpenAI 兼容自定义接入
- 会话持久化：恢复、分支、压缩、导入导出，可接续 KISS/Pi/Claude Code/Codex 会话
- /loop 定时循环与 autoresearch 基准驱动自动迭代（度量不提升即 Git 回滚）
- 可配置决策模型（压缩方式/动态推理力度）与顾问模型（advisor 工具）

## 适用场景

- 在终端里用订阅或 API key 驱动编码 Agent 完成改代码任务
- 长时间自动跑测试修复、依赖更新检查等循环任务
- 在 SSH/无浏览器环境通过设备登录接入模型
- 通过 SDK 把 Agent 能力嵌入自己的 Rust/Python/TS 项目

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: A ridiculously fast terminal coding agent that keeps the interface simple and gives you
> L39: - **Build on it.** Embed KISS through Rust, Python, TypeScript, WebAssembly,
> L41: - **Private by design.** The KISS harness runs locally and collects no

## 星数曲线

```mermaid
xychart-beta
    title "racetozero/kiss 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-12-02 23 → 2027-01-01 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `832a640c63a7` · [字段定义](../../DATASET.md)*
