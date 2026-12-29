# usemoss/moss

⭐ 6,394 · Python · BSD-2-Clause · 推送 2026-12-21 · [GitHub](https://github.com/usemoss/moss) · [官网](https://moss.dev) · 组织维护

**面向语音与长时 agent 的低延迟推理 API（含内置检索）**

Moss Inference 是托管式 LLM 推理服务：平台侧将模型与检索、动作工具、嵌入/SLM 同机共置以降低延迟，支持在请求中命名索引使网关先检索再回答；提供 Python/TypeScript/Elixir/Swift SDK 及 OpenAI 兼容端点，已有 OpenAI 客户端可改 base URL 与 key 直接迁移。本仓库包含客户端 SDK、示例与集成（agent 框架、语音、浏览器任务、评测 recipe），不含网关与模型本体。调用按项目积分计费，需注册获取 project id/key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管推理 API，LLM 与检索、工具、嵌入同机共置以保持低延迟
- OpenAI 兼容端点，现有 OpenAI SDK 改 base URL 与 key 即可使用
- 内置索引检索：请求指定索引后网关先检索再生成回答
- Python/JavaScript/Elixir/Swift SDK 源码随仓库提供

## 适用场景

- 构建实时语音对话 agent 并接入 LiveKit/Pipecat 等框架
- 用自己的 FAQ 索引做有据回答（无法回答时明确拒答）
- 从 OpenAI SDK 迁移到带内置检索的推理服务
- 在自有问题上评测回答质量、延迟与成本

## 场景标签

`RAG` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L111: Moss Inference is a hosted API. This repo has the clients, examples and integrations, not the gateway or models.
> L113: Your query goes to one platform, where Moss Inference runs a co-located LLM with retrieval, action tools, and embe

## 星数曲线

```mermaid
xychart-beta
    title "usemoss/moss 星数(近 26 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 600 --> 6941
    line [1128, 1169, 1179, 1187, 1191, 1193, 1197, 3579, 4165, 4618, 5394, 5632, 5969, 6003, 6135, 6174, 6273, 6411, 6413, 6408, 6409, 6407, 6402, 6398, 6394, 6394]
```

2026-11-30 1,128 → 2026-12-29 6,394（+5,266）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `acb8dc9f0dc0` · [字段定义](../../DATASET.md)*
