# XHToken/spark-ace-harness

⭐ 245 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/XHToken/spark-ace-harness) · 组织维护 · 中文 README

**面向 1.7B 本地模型的边缘 Agent 运行时：技能化执行与本地脱敏**

为 1.7B 级本地模型设计的设备端 Agent 运行时，主打边界约束（流重复防护、预算强制）、注意力管理（每轮技能路由、任务状态卡）、声明式技能（确定性脚本处理计算与排版）与磁盘事实校验（交付前检查文件、缺陷检测与定向返工）。支持云端轨迹编译为技能后离线批量执行，内置基于同底座模型加 LoRA 的本地文本脱敏门控，并附带开源 20 任务 OfficeBench 基准。零编译运行，要求 Node.js 与 pnpm，当前推理运行时仅覆盖 macOS ARM64 与 Windows x64，Linux 报缺失清单。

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

- 声明式技能：模型表达意图，确定性脚本处理计算与排版
- 磁盘交付门：落盘校验文件、检测空表/坏文件/未填占位符
- 本地脱敏门控：同底座权重加 LoRA，1.35s 中位延迟（集成 GPU）
- 附带 Spark-ACE OfficeBench V1.1：20 任务、14 准则、磁盘校验基准

## 适用场景

- 在 16GB 内存笔记本上离线跑文档/表格/幻灯片办公任务
- 把云端验证过的工作流编译成技能，离线重复批量执行
- 调用云端前先用本地模型对敏感文本做实体脱敏

## 场景标签

`模型评测` `推理引擎` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L61:  An on-device execution harness for small models—research, spreadsheet calculation, formatted Word reports, and fil
> L81:  A reusable on-device harness reference—ships with Spark-X2.6-1.7B and works with any local GGUF or OpenAI-compatib
> L156: On macOS ARM64 and Windows x64, first launch fetches the prebuilt inference runtime and opens the local web UI. Do

## 星数曲线

```mermaid
xychart-beta
    title "XHToken/spark-ace-harness 星数(近 13 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 268
    line [6, 8, 120, 141, 154, 167, 177, 191, 202, 228, 242, 245, 245]
```

2026-12-19 6 → 2027-01-02 245（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `42dabeb7b52b` · [字段定义](../../DATASET.md)*
