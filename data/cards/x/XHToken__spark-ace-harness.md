# XHToken/spark-ace-harness

⭐ 120 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/XHToken/spark-ace-harness) · 组织维护 · 中文 README

**让 1.7B 本地模型在笔记本上运行办公 agent 的 harness**

面向端侧小模型的 agent 运行框架，提出“云边不对称”方法：将复杂工作流先在云端编译为带确定性脚本的 Skills，再由本地 1.7B 模型离线批量执行，产出文档、表格、幻灯片等文件并以磁盘校验交付。内置解码护栏、声明式技能、本地文本脱敏模型（同底座加 LoRA）、MCP 与 Agent Skills 支持，附带开源 OfficeBench 20 任务基准。Node.js/pnpm 从源码运行，首次启动自动拉取预构建推理运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 云端编译 Skills、端侧离线执行的云到边工作流（skill-from-success）
- 同底座本地脱敏门控：1.7B 权重 + LoRA + 字符 span 头
- 磁盘级交付校验（缺陷检测与定向返工）
- 兼容任意本地 GGUF 或 OpenAI 兼容端点，原生支持 MCP 与 Agent Skills

## 适用场景

- 在 16GB 内存笔记本上离线运行本地办公 agent
- 将云端验证过的业务流程固化为可重复执行的本地技能
- 云端协作前对敏感文本做端上脱敏

## 场景标签

`工作流自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L61:  An on-device execution harness for small models—research, spreadsheet calculation, formatted Word reports, and fil
> L81:  A reusable on-device harness reference—ships with Spark-X2.6-1.7B and works with any local GGUF or OpenAI-compatib

## 星数曲线

```mermaid
xychart-beta
    title "XHToken/spark-ace-harness 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 0 --> 131
    line [6, 8, 120]
```

2026-12-19 6 → 2026-12-22 120（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `39775dc1ac1c` · [字段定义](../../DATASET.md)*
