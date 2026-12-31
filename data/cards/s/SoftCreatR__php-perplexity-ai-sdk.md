# SoftCreatR/php-perplexity-ai-sdk

⭐ 14 · PHP · ISC · 推送 2026-11-19 · [GitHub](https://github.com/SoftCreatR/php-perplexity-ai-sdk) · [官网](https://packagist.org/packages/softcreatr/php-perplexity-ai-sdk) · 组织维护

**为 PHP 开发者提供 Perplexity API 接入的 SDK**

面向 Perplexity API 的轻量级 PSR-17/PSR-18 PHP 客户端库。为当前 Perplexity API 参考目录中的各端点提供 SDK 方法与示例，覆盖 Agent API、Search、Monitors、Context、Embeddings、Models、Orchestrator 等分组；支持 SSE 流式回调、multipart 文件上传（含 Skills ZIP 上传）、结构化错误（异常保留响应头与 x-request-id）以及可选的响应包装器（ModelResponse DTO、JsonResponse）。SDK 本身只依赖 PSR 接口，HTTP 客户端可替换为任何 PSR-18 实现。要求 PHP 8.2.35+ 等特定补丁版本，通过 Composer 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖当前 Perplexity API 参考目录的端点方法（Agent/Search/Monitors/Context/Embeddings/Models/Orchestrator）
- SSE 流式回调与 multipart 上传（不 base64 编码，流式写入临时 body）
- 仅依赖 PSR-17/PSR-18 接口，可替换任意合规 HTTP 客户端实现
- 可选响应包装器：ModelResponse DTO 与 JsonResponse/JSONPayloadContract 校验

## 适用场景

- 在 PHP 项目中调用 Perplexity Agent API 生成回答
- 通过 Embeddings 端点为文档与查询生成向量
- 配置 Monitors 定时任务并接收 webhook 通知

## 场景标签

 · 领域:LLM 基础设施/API 接入

## 证据(README 行号)

> L8: A lightweight PSR-17/PSR-18 client for the current Perplexity API, with
> L243: The catalog follows the current Perplexity API reference.

## 星数曲线

```mermaid
xychart-beta
    title "SoftCreatR/php-perplexity-ai-sdk 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-13", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1fd66892ca11` · [字段定义](../../DATASET.md)*
