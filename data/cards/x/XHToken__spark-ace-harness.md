# XHToken/spark-ace-harness

⭐ 245 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/XHToken/spark-ace-harness) · 组织维护 · 中文 README

**面向 1.7B 本地模型的端侧 Agent 运行时：离线执行办公任务**

SparkACEHarness 是一个零编译的本地 agent 运行时，面向 1.7B 级小模型，围绕五大机制组织：行为边界硬控制（预算强制、流式重复拦截）、注意力管理（任务状态卡、技能路由）、声明式结构化技能（模型表达意图、确定性代码处理计算与排版）、基于磁盘的交付校验（检查生成文件、缺陷检测、定向返工），以及本地推理加速。云侧编译工作流为确定性 Skills，端侧离线重复执行；越界任务经本地脱敏模型把关后交云。附带 Spark-ACE OfficeBench V1.1 基准（20 任务、磁盘校验）。运行时目标为 macOS ARM64 与 Windows x64，Linux 未发布运行时清单。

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

- 1.7B 全本地模型 + 端侧 harness，100% 离线端到端执行 OfficeBench 20 任务
- 云侧编译 Skills 为确定性脚本，端侧离线零边际成本重复执行
- 同基座本地脱敏门控：1.7B 权重 + LoRA + 字符跨度头，1.35s 中位时延（iGPU）
- 支持任意本地 GGUF 或 OpenAI 兼容端点，原生 MCP 与 Agent Skills

## 适用场景

- 在 16GB 笔记本上离线运行办公 agent：文档综合、表格计算、幻灯片审阅
- 将云端验证过的业务工作流固化为 Skills 定期批量离线执行
- 上云前用本地脱敏模型清除敏感实体后再协同
- 以磁盘校验基准对比小模型与 harness 的可复现表现

## 场景标签

`工作流自动化` `模型评测` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L81:  A reusable on-device harness reference—ships with Spark-X2.6-1.7B and works with any local GGUF or OpenAI-compatib
> L5:  Edge Models Need Edge-Native Agent Harnesses · High-Floor, Low-Burden Runtime for 1.7B Local Models
> L69:  Compile and verify complex workflows once in the cloud into Skills with deterministic scripts, then run recurring 

## 星数曲线

```mermaid
xychart-beta
    title "XHToken/spark-ace-harness 星数(近 12 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 268
    line [6, 8, 120, 141, 154, 167, 177, 191, 202, 228, 242, 245]
```

2026-12-19 6 → 2027-01-01 245（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `ff28c428a8e9` · [字段定义](../../DATASET.md)*
