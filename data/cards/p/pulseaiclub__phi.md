# pulseaiclub/phi

⭐ 1,014 · Go · MIT · 推送 2026-12-02 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://pulseaiclub.github.io/) · 组织维护 · 中文 README

**终端里的 AI 编码 Agent，支持子 Agent、MCP 与 diff 审查**

基于 Go 编写的终端 AI 编码 Agent：启动 TUI 后模型通过 read/write/edit/bash/grep 等工具读取与修改代码；支持子 Agent（jobs）、SKILL.md 技能、渐进式 MCP、PXB 扩展、会话持久化与 fork/compact、headless 单轮运行（--jsonl 输出）。内建 /diff 全屏 git 审查、/code 源码查看器、/branch 分支切换。默认以安装脚本分发二进制，也可用 Go 从源码构建；首次运行需配置模型与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 提供 read/write/edit/bash/grep 等核心工具，模型直接操作代码
- 子 Agent 任务转录、SKILL.md 技能与 PXB 扩展机制
- 内建 /diff 全屏 git 审查，可把行级备注交给 Agent
- headless 模式 phi run -p 单轮运行，支持 JSONL 事件输出

## 适用场景

- 在终端里让 Agent 读取、修改代码并审查 diff
- 无界面环境下用 phi run 批量执行一次编码任务
- 按项目目录持久化会话并在不同会话间 fork/续跑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L82: The TUI gives the model four core tools — `read`, `write`, `edit`, and
> L167: Provider routing uses the explicit `api` field (`OpenAI` / `Anthropic` /

## 星数曲线

```mermaid
xychart-beta
    title "pulseaiclub/phi 星数(近 18 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 598 --> 1051
    line [768, 785, 803, 635, 951, 1002, 1003, 1004, 1005, 1007, 1008, 1010, 1013, 1011, 1012, 1013, 1014, 1014]
```

2026-10-31 768 → 2026-12-03 1,014（+246）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `003803ffa35c` · [字段定义](../../DATASET.md)*
