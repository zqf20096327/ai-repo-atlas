# SoftCreatR/php-mistral-ai-sdk

⭐ 19 · PHP · ISC · 推送 2026-12-04 · [GitHub](https://github.com/SoftCreatR/php-mistral-ai-sdk) · [官网](https://packagist.org/packages/softcreatr/php-mistral-ai-sdk) · 组织维护

**Mistral AI API 的 PHP SDK：在 PHP 项目中接入 Mistral 各端点**

面向 PHP 开发者的 Mistral AI API 客户端库，基于 PSR-17/PSR-18 接口实现，覆盖 chat completions、Responses、FIM、embeddings、分类/审核、OCR、水印检测、音频（语音合成、转录、audio agents/sessions）、realtime、模型管理等端点。支持 SSE 流式回调、流式 multipart 上传、结构化异常（保留原始响应、头部、x-request-id）、可选响应 DTO 包装与 JSON 合同校验。要求 PHP 8.2+ 与任意 PSR-18 HTTP 客户端（示例用 Guzzle），通过 Composer 安装。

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

- 覆盖 Mistral AI API 全部端点目录，含 Beta 端点分组与 v2 Prompts/Skills 路由
- SSE 流式解码支持任意分块、CRLF/LF、注释与 [DONE] 帧
- 结构化错误：异常保留解析后的 API 错误、原始响应体与 x-request-id
- SDK 仅依赖 PSR 接口，可替换任意合规 HTTP 客户端实现

## 适用场景

- 在 PHP 项目中调用 Mistral 聊天补全与嵌入接口
- 实现流式输出的对话应用（SSE 回调）
- 调用 Mistral 的 OCR、审核与音频转录端点
- 上传文件到 Mistral 批处理接口

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L8: A lightweight PSR-17/PSR-18 client for the current Mistral AI API, with examples for
> L25: composer require softcreatr/php-mistral-ai-sdk guzzlehttp/guzzle

## 星数曲线

```mermaid
xychart-beta
    title "SoftCreatR/php-mistral-ai-sdk 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-23 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `142673f6244d` · [字段定义](../../DATASET.md)*
