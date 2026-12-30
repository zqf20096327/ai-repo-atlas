# XHToken/spark-ace-harness

⭐ 228 · JavaScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/XHToken/spark-ace-harness) · 个人维护 · 中文 README

**面向 1.7B 本地模型的边缘端 agent 运行时与办公基准**

针对本地小模型的 on-device agent 运行时：通过行为硬约束（流式重复守卫、预算强推）、注意力管理（技能路由、任务状态卡）、声明式结构化技能（确定性脚本处理计算与排版）、磁盘交付门（文件落盘校验与缺陷返工）四层机制运行本地 agent，覆盖表格计算、Word 报告、文件操作等办公任务。配套 Spark-ACE OfficeBench V1.1 20 任务基准与本地文本脱敏模块。支持任意 GGUF 模型或 OpenAI 兼容端点，原生 MCP 与 Agent Skills，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 磁盘交付门：检查生成文件而非采信模型自报，缺陷自动返工
- 云端编译 Skills、边缘离线执行：确定性脚本承担计算与排版
- 本地脱敏门：1.7B 权重+LoRA 的字符级实体脱敏
- 支持任意本地 GGUF 或 OpenAI 兼容端点，原生 MCP

## 适用场景

- 在 16GB 笔记本上离线运行办公自动化 agent
- 敏感文件不出设备地批量处理文档/表格/幻灯片
- 可复现地评测小模型与 agent harness 的办公任务能力
- 云端验证过的流程固化为 Skills 离线重复执行

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Edge Models Need Edge-Native Agent Harnesses · High-Floor, Low-Burden Runtime for 1.7B Local Models
> L81:  A reusable on-device harness reference—ships with Spark-X2.6-1.7B and works with any local GGUF or OpenAI-compatib
> L156: First launch automatically fetches the prebuilt inference runtime and opens the local web UI. Download or import a

## 星数曲线

```mermaid
xychart-beta
    title "XHToken/spark-ace-harness 星数(近 10 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 250
    line [6, 8, 120, 141, 154, 167, 177, 191, 202, 228]
```

2026-12-19 6 → 2026-12-30 228（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d0791cf2ffe3` · [字段定义](../../DATASET.md)*
