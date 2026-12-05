# fedora-copr/logdetective

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/fedora-copr/logdetective) · 组织维护

**用 LLM 与 Drain 模板挖掘分析构建日志的服务**

面向 Fedora/RHEL 流程的日志分析服务：通过 FastAPI 服务端接收日志（如 build.log），在 BeeAI agentic 框架内结合 LLM 与 Drain 模板挖掘生成日志解释，官方提供 logdetective.com 在线解释端点。项目原为 CLI + FastAPI 双形态，5.0 起移除 CLI，仅保留服务端。部署依赖 PostgreSQL 与推理服务器，要求推理端点兼容 OpenAI API 并支持 system/user 角色；模型需为带工具调用的指令微调模型，可从其 Hugging Space 下载。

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

- BeeAI agentic 框架内结合 LLM 与 Drain 模板挖掘分析日志
- 推理后端无关：任何提供 OpenAI API 的推理服务器均可接入
- 提供开发（llama.cpp 镜像）与生产（4 个负载均衡 vLLM）两套 compose 部署配置
- 支持 Vertex AI 作为推理提供方，凭据经 JSON 文件挂载

## 适用场景

- 分析 RPM 构建失败的 build.log 并获得解释
- 在 RHEL/Fedora 打包流程中集成日志诊断服务
- 自托管日志解释服务，本地 LLM 文件经 MODELS_PATH 挂载

## 场景标签

 · 领域:开发运维/日志分析

## 证据(README 行号)

> L5: A tool, service and RHEL process integration to analyze logs using Large Language Model (LLM) and a Drain template m
> L19: Log Detective has been built as inference agnostic service. The only requirement, is that the inference server must
> L126: Log Detective requires an instruction tuned model with tool calling to function properly.

## 星数曲线

```mermaid
xychart-beta
    title "fedora-copr/logdetective 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-20", "2026-12-03", "2026-12-05"]
    y-axis "stars" 43 --> 48
    line [45, 44, 45, 46, 47, 47]
```

2026-11-02 45 → 2026-12-05 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `d35dd0865fd7` · [字段定义](../../DATASET.md)*
