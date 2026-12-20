# fahmiwol/sidix

⭐ 27 · Python · MIT · 推送 2026-10-28 · [GitHub](https://github.com/fahmiwol/sidix) · [官网](https://sidixlab.com) · 个人维护

**自托管开源 AI Agent：本地 LLM+多工具，免厂商 API**

SIDIX 是 2026 年 4-8 月的开源研究项目，现已停止托管服务，仓库保留为无人维护的研究存档：apps/（brain_qa agent 循环、MCP server、网关、图像/音频/视觉）、extension/、api/ 与部分合成文档。架构为三层认知 agent，基于 Qwen2.5-7B + 4-bit QLoRA 适配器、RAG 记忆、多 agent 并行编排（Raudah），并按 IHOS 认识论框架引入 [FACT]/[OPINION]/[UNKNOWN] 标签与出处链。用户需自行下载代码在本机运行，数据集与模型权重未随仓库发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Qwen2.5-7B + LoRA 本地推理，历史栈使用 vLLM 与 FastAPI
- Raudah 多 agent 并行编排与共识合成
- 35 个工具及可选 MCP 插件服务器（兼容 Claude Desktop/Cursor 等客户端）
- IHOS 框架：sanad 出处链、naskh 知识冲突处理、课程学习引擎

## 适用场景

- 在自己机器上运行不依赖厂商 API 的本地 agent
- 研究基于出处链标签的事实/观点/未知标注机制
- 通过 MCP 将本地工具暴露给兼容客户端

## 场景标签

`多智能体` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L75: > **Not a chatbot. SIDIX is an AI Agent with initiative, opinions, and creativity.**
> L160: |**Zahir** — the explicit text|Frozen Foundation Model|`Qwen2.5-7B + LoRA` — immutable base weights|
> L185: SIDIX is not a chatbot with a nice UI. It's a **three-layer cognitive agent** running 100% on your own stack:

## 星数曲线

```mermaid
xychart-beta
    title "fahmiwol/sidix 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-20"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-21 26 → 2026-12-20 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ad1292a2cac3` · [字段定义](../../DATASET.md)*
