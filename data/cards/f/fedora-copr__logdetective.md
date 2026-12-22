# fedora-copr/logdetective

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/fedora-copr/logdetective) · 组织维护

**给 RPM 打包者分析构建日志、解释失败原因的 LLM 服务**

围绕日志分析构建的工具、服务与 RHEL 流程集成，结合 LLM 与 Drain 模板挖掘器，在 BeeAI agentic 框架内解释日志失败原因。当前仓库形态为 FastAPI 服务器（原 CLI 工具已自 5.0 起弃用移除），设计为推理无关——任何提供 OpenAI API 的推理服务器均可接入，提供开发/生产两套 podman-compose 部署配置，支持 Vertex AI 后端。要求 instruction tuned 且支持工具调用的模型，依赖 PostgreSQL。提供公开解释服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 结合 Drain 模板挖掘器在 BeeAI 框架内分析日志
- 推理无关设计：任何提供 OpenAI API 的推理服务器可用
- 提供开发（llama.cpp）与生产（4 个负载均衡 vLLM）两套部署配置
- 支持 Vertex AI 后端与 Nvidia GPU 容器运行

## 适用场景

- 分析 RPM/COPR 构建日志失败原因
- RHEL 流程中集成自动日志解释
- 在 Testing Farm 工作流中运行日志分析 agent

## 场景标签

 · 领域:开发者工具/日志分析

## 证据(README 行号)

> L5: A tool, service and RHEL process integration to analyze logs using Large Language Model (LLM) and a Drain template m
> L19: Log Detective has been built as inference agnostic service. The only requirement, is that the inference server must

## 星数曲线

```mermaid
xychart-beta
    title "fedora-copr/logdetective 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-22"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 46, 46]
```

2026-11-23 46 → 2026-12-22 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `f8d5de762f59` · [字段定义](../../DATASET.md)*
