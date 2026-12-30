# SoftCreatR/php-openai-sdk

⭐ 13 · PHP · ISC · 推送 2026-12-04 · [GitHub](https://github.com/SoftCreatR/php-openai-sdk) · [官网](https://packagist.org/packages/softcreatr/php-openai-sdk) · 组织维护

**为 PHP 开发者提供的 OpenAI API 接入 SDK**

基于 PSR-17/PSR-18 接口的轻量 PHP 客户端库，用于接入 OpenAI API。要求 PHP 8.1+、PSR-17 工厂与 PSR-18 HTTP 客户端（默认示例用 Guzzle）。提供 Responses API、Agents API 等全部端点方法的封装，支持 SSE 流式回调、流式 multipart 上传、结构化错误（OpenAIException 保留状态码与 x-request-id）、PSR-7 原始响应与可选 DTO 包装（ModelResponse/JsonResponse）、webhook 签名校验（含密钥轮换多签名与 300 秒重放容差）。方法目录跟随当前 OpenAI API 参考，已移除部分遗留 beta 路由。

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

- 覆盖当前 OpenAI API 参考的端点方法目录，自动附加 Agents beta 头
- SSE 流式解码支持任意分块、CRLF/LF 分隔与 [DONE] 帧
- 可选 ResponseContract 包装：toArray/getRawBody/getRequestId 与 DTO
- webhook 签名校验支持密钥轮换期间的多个 v1 签名

## 适用场景

- 在 PHP 项目中调用 GPT、嵌入、文件上传等 OpenAI 端点
- 用 SSE 回调实现流式输出到 PHP 应用
- 在服务端校验 OpenAI webhook 请求签名
- 通过 Agents API 管理会话、artifacts 与定时自动化

## 场景标签

 · 领域:AI 开发工具/SDK

## 证据(README 行号)

> L8: A lightweight, underrated PSR-17/PSR-18 client for the current OpenAI API, with
> L20: Guzzle is used below because it provides both the PSR-17 factories and PSR-18 client implementation. The SDK itself
> L246: The catalog follows the current OpenAI API reference. Evals and

## 星数曲线

```mermaid
xychart-beta
    title "SoftCreatR/php-openai-sdk 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3fc740f8fa5b` · [字段定义](../../DATASET.md)*
