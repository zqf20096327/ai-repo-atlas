# mapleleavessssssss-wq/vivado-mcp

⭐ 190 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/mapleleavessssssss-wq/vivado-mcp) · [官网](https://pypi.org/project/vivado-mcp/) · 个人维护 · 中文 README

**让 Claude Code/Codex 等 AI 助手操作本地 Vivado 的 MCP server**

vivado-mcp 是一个 MCP server，让支持 MCP 的 AI 助手（Claude Code、Codex 等）通过自然语言驱动本机的 Vivado：运行综合与实现、分析时序与 CDC、检查 XDC 约束、下载比特流并配合 ILA 抓波形，出错时解释原因并给出修改步骤。提供 32 个工具、11 个 Prompt 和 5 个 Skill，未覆盖的操作由 AI 自行写 Tcl 执行。需 Python 3.10+ 且 Vivado 装在同一台电脑，支持 Windows 与 Linux，主要通过 Vivado 2019.1 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 个专用工具覆盖综合、实现、时序/资源/功耗报告分析与比特流下载
- 内置 19 种 Vivado 错误编号的原因与修复步骤
- 支持 gui/tcl/attach 三种连接方式，tcl 模式可用于批量运行或 CI
- 附带 11 个工作流 Prompt 与 5 个 Skill 规定时序收敛等任务步骤

## 适用场景

- 让 AI 助手分析实现失败与时序违例的原因并给出改法
- 烧板前检查布线、时序、DRC 并下载比特流到开发板
- 在 CI 或批量场景中以无界面方式运行 Vivado 流程

## 场景标签

 · 领域:FPGA/EDA 开发工具

## 证据(README 行号)

> L10: **vivado-mcp 让 AI 助手直接操作你电脑上的 Vivado。**
> L14: **适合谁：** 用 Vivado 做 FPGA 开发，并且在用 Claude Code、Codex 或其他支持 MCP 的 AI 助手。Vivado 要装在同一台电脑上，支持 Windows 和 Linux。免费开源，不是 AM
> L41: ## 安装

## 星数曲线

```mermaid
xychart-beta
    title "mapleleavessssssss-wq/vivado-mcp 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 179 --> 191
    line [181, 180, 181, 182, 183, 185, 186, 187, 188, 189, 190, 190]
```

2026-12-04 181 → 2027-01-02 190（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7138894fe610` · [字段定义](../../DATASET.md)*
