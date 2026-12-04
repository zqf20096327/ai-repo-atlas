# pulseaiclub/phi

⭐ 1,014 · Go · MIT · 推送 2026-12-03 · [GitHub](https://github.com/pulseaiclub/phi) · [官网](https://pulseaiclub.github.io/) · 组织维护 · 中文 README

**终端里的轻量 AI 编码 agent，含 TUI、子代理与 MCP 管理**

以 Go 编写的终端编码 agent：提供 TUI 交互界面与 headless 两种运行方式，给模型提供 read/write/edit/bash 等工具执行编码任务。内置 diff 审查、源码查看器、分支切换、会话持久化与 fork/compact、子代理任务记录，支持 SKILL.md 技能文件与扩展插件，`phi mcp` 命令管理 MCP 服务器。二进制约 15 MB，仅链接系统库；从源码构建需 Go 1.26.3+。面向在终端进行编码工作的开发者。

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

- TUI 与 headless（`phi run -p`，--jsonl 输出）两种模式
- TUI 内置 /diff git 审查、/code 源码查看、/branch 分支切换
- 按工作目录持久化会话（JSONL），支持 fork 与 /compact 上下文压缩
- 子代理、SKILL.md 技能、PXB 扩展与 `phi mcp` 服务器管理

## 适用场景

- 在终端中让 agent 读写代码、执行命令完成编码任务
- 无头模式下批量运行 agent 循环并解析 JSONL 事件
- 在 TUI 中审查 agent 产生的 diff 并把行级注释交给 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Lean, high-performance AI coding agent for your terminal.
> L83: The TUI gives the model four core tools — `read`, `write`, `edit`, and
> L274: |`phi run -p "…"`|Run one agent loop headlessly (see below)|

## 星数曲线

```mermaid
xychart-beta
    title "pulseaiclub/phi 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04"]
    y-axis "stars" 598 --> 1051
    line [785, 803, 635, 951, 1002, 1003, 1004, 1005, 1007, 1008, 1010, 1013, 1011, 1012, 1013, 1014, 1014]
```

2026-11-01 785 → 2026-12-04 1,014（+229）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `1cfc4dbedaa1` · [字段定义](../../DATASET.md)*
