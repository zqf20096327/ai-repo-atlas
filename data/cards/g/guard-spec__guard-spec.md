# guard-spec/guard-spec

⭐ 22 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/guard-spec/guard-spec) · [官网](https://guardspec.io) · 组织维护

**给 LLM 应用部署的自托管提示注入防火墙网关**

以 Go 编写的自托管网关，部署在应用与 LLM API 之间，在请求到达模型前检查用户消息、工具结果、检索文档与 MCP 工具描述；对模型回答检查外传链接、个人数据与泄漏金丝雀标记。检测由三层融合：L1 规则、L2 自研 ONNX 分类器（int8、多语言 e5 微调）、L3 攻击样本相似度，经 Platt 校准与逻辑回归融合成分数。提供 OpenAI 兼容接口与 Anthropic Messages API，支持 CEL 策略、多租户、SSO、审计与告警。支持英文与越南语，v0.11.1 尚为 pre-1.0，API 与数据库模式仍可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- L1 规则 + L2 ONNX 分类器 + L3 样本相似度三层融合的注入检测
- 输出防护：外传链接/图片、个人数据（含越南语手机号/身份证/银行卡）、泄漏金丝雀，支持流式
- OpenAI 兼容 API 与 Anthropic Messages API，改 base URL 即接入；可路由到多个上游
- CEL 策略、多租户、OIDC/SAML SSO、SCIM、审计与多渠道告警

## 适用场景

- 为自建聊天机器人/RAG/Agent 加一层提示注入拦截，不把提示词发给第三方审核 API
- 平台团队为多个内部团队或客户提供统一 LLM 网关与策略审计
- 服务越南语用户，处理带/不带声调、teencode 与 leetspeak 的注入尝试

## 场景标签

`网络安全` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Guard Spec is a self-hosted gateway that sits between your application and an
> L64: - OpenAI-compatible (chat completions, the Responses API and embeddings), and
> L67:  upstreams (OpenAI, Azure OpenAI, Anthropic, Gemini, vLLM, Ollama).

## 星数曲线

```mermaid
xychart-beta
    title "guard-spec/guard-spec 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-10", "2026-12-26"]
    y-axis "stars" 17 --> 23
    line [18, 21, 22, 22]
```

2026-11-27 18 → 2026-12-26 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `357f083efa8a` · [字段定义](../../DATASET.md)*
