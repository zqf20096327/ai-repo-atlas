# aning0922/chat2pcb

⭐ 37 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/aning0922/chat2pcb) · 个人维护 · 中文 README

**面向嘉立创 EDA Pro 的 AI 对话式 PCB 设计工具**

Chat2PCB 是一个连接 AI 编码客户端与嘉立创 EDA 专业版的命令行工具：用户描述电路需求，通过 Codex CLI、Claude Code 或 DeepSeek Harness 调用其 CLI/MCP 工具（37 个工具），离线规划器件选型、引脚分配与功耗预算，生成可编辑原理图、布线双层 PCB 及 Gerber、钻孔、BOM、贴片文件。公开 alpha 仅支持部分低压双层板；完整布线需 Apple silicon Mac 与嘉立创 Pro CLI；不打样下单，硬件电气性能需实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Codex CLI、Claude Code、DeepSeek Harness 三种客户端接入，并提供 stdio MCP 接口供其他客户端使用
- 离线规划器输出器件选型、引脚映射与功耗预算，可在建板前核验
- 生成可编辑嘉立创 Pro 工程与制造文件（Gerber、NC 钻孔、BOM、贴片）
- jlc_eda_doctor 可对比原理图网络与 PCB 焊盘并列出不匹配项

## 适用场景

- 用自然语言描述板框与接口布局，生成双层 PCB 工程
- 打样前离线检查引脚分配、功耗预算与网络一致性
- 让 AI agent 在现有嘉立创 Pro 项目副本上做网络比对检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L59: ## Connect an agent
> L77: For editor work, check that `jlc_eda_doctor` reports `0.12.0-alpha.3`, 37 tools and `editorConnected: true`. Other 
> L16:  Give Codex, Claude Code or DeepSeek Harness your board dimensions and connector positions. Check the pins and powe

## 星数曲线

```mermaid
xychart-beta
    title "aning0922/chat2pcb 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 7 --> 43
    line [10, 25, 30, 33, 40, 39, 38, 37, 36, 37, 37]
```

2026-12-18 10 → 2027-01-02 37（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `64de7ae1a5df` · [字段定义](../../DATASET.md)*
