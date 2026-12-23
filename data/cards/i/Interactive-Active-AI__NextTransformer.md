# Interactive-Active-AI/NextTransformer

⭐ 528 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**面向研究者的下一代 Transformer/LLM 统一评测与研究框架**

一个用于下一代 Transformer/LLM 架构研究的开源框架与基准平台：在相同数据（49.152B tokens）、相同训练 FLOPs 与相同检查点下训练与评估 65 种 Dense/MoE 架构方法，结果以可审计的文件记录形式发布。提供 PyPI 库与 PyTorch/Hugging Face Transformers 双 API、排行榜、observatory 可视化站点，以及供 AI agent 在同一协议下做架构研究的 Arena（带 MCP 工具、计量算力与研究轨迹）。GPU 训练路径依赖 Linux、NVIDIA GPU 与 uv 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一框架接入 65 种 Dense/MoE 方法，PyTorch 与 HF Transformers 同 ID
- compute-matched 训练协议（±1% 算力匹配、审计式结果记录）
- Arena v2 支持 AI agent 自主架构研究（MCP 工具、计量算力、研究轨迹）
- observatory 提供学习曲线、排行榜、模型图谱与模型卡

## 适用场景

- 在固定训练预算下公平对比不同注意力/残差/循环深度架构
- 复现并贡献新的语言模型架构到统一排行榜
- 让 AI agent 在同一协议下自动探索新架构

## 场景标签

`模型评测` `模型训练` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L25: result is an audited, file-backed record, and AI agents can research new architectures under the very same rules.
> L50: Agent-native research: hand the arena task to your agent; the full version, Arena v2, has been live since November 

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 489 --> 531
    line [492, 493, 498, 504, 506, 505, 508, 514, 516, 515, 516, 515, 519, 520, 522, 523, 518, 526, 525, 523, 526, 527, 528]
```

2026-11-24 492 → 2026-12-23 528（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b7f4e0380d1d` · [字段定义](../../DATASET.md)*
