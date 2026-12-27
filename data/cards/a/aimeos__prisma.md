# aimeos/prisma

⭐ 253 · PHP · MIT · 推送 2026-12-26 · [GitHub](https://github.com/aimeos/prisma) · [官网](https://php-prisma.org) · 组织维护

**PHP 多媒体/文本 LLM 统一接入库，覆盖音频图像视频文本 API**

面向 PHP 应用的 LLM 接入层：以统一接口聚合约 46 家提供商，覆盖音频（转写/配音/去噪/配乐）、图像（生成/抠图/OCR/重绘/放大/向量化）、文本（生成/流式/结构化输出/翻译/嵌入）、视频（文生视频/重绘/扩帧）四类 API。提供 Schema 构建器、工具调用（含人工审批与并行执行）、多轮消息、思考预算、异步任务轮询与队列、限流信息与错误映射；通过 Guzzle 发请求，支持自动重试与内部主机白名单。经 Composer 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口接入约 46 家提供商的音频/图像/文本/视频 API
- 工具调用支持 Schema 构建、人工审批、并行执行与错误定制
- 异步任务轮询、队列与取消，响应含引用来源与限流信息
- 支持 OpenAI Responses API 兼容网关与 Chat Completions 网关

## 适用场景

- 在 PHP 应用中一站式接入多家图像/音频/视频生成服务
- 给 LLM 加自定义工具并做人工审批与并行执行
- 生成结构化 JSON 输出或文本/音频/视频嵌入向量
- 对接自建 OpenAI 兼容网关或本地推理服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Light-weight PHP package for integrating multi-media and text related Large Language Models (LLMs) into your applica
> L109: ## Supported providers
> L106:  Custom providers

## 星数曲线

```mermaid
xychart-beta
    title "aimeos/prisma 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-27"]
    y-axis "stars" 248 --> 254
    line [249, 250, 251, 252, 253, 253]
```

2026-11-28 249 → 2026-12-27 253（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `370a4869eec1` · [字段定义](../../DATASET.md)*
