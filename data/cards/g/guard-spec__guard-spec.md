# guard-spec/guard-spec

⭐ 22 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/guard-spec/guard-spec) · [官网](https://guardspec.io) · 组织维护 · 中文 README

**给自托管 LLM 应用拦截提示注入的开源网关**

以 Go 编写的自托管网关，部署在应用与 LLM API 之间，检查用户消息、工具结果、检索文档与 MCP 工具描述中的注入尝试，并在输出发给用户前检查外泄链接、个人数据与金丝雀泄漏。检测含三层融合：规则层（支持越南语声调、teencode、leetspeak）、自训练 ONNX 分类器与攻击样本相似度。运行需 Postgres 17，作为两个服务部署。明确声明 pre-1.0，API 与数据库模式可能变动。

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

- 三层检测融合：规则、ONNX 分类器、攻击样本相似度，输出统一注入分数
- OpenAI 兼容与 Anthropic Messages API 接口，改 base_url 即接入
- 输出防护：外泄链接、个人数据（含越南语电话/证件号）、流式响应同样覆盖
- 管理控制台支持英文与越南语，含策略可视化编辑、审计日志与多租户管理

## 适用场景

- 为自托管的聊天机器人或 RAG 系统拦截提示注入
- 服务越南语用户团队的注入检测（含无声调文本与 teencode）
- 平台团队按组织隔离 API 密钥、策略与审计记录
- 不给第三方审核 API 发送 prompt 的本地化防护需求

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L27: Guard Spec is a self-hosted gateway that sits between your application and an
> L32: answer reaches your users. It is written in Go, runs as two services next to Postgres, and has
> L58:  upstreams (OpenAI, Azure OpenAI, Anthropic, Gemini, vLLM, Ollama).

## 星数曲线

```mermaid
xychart-beta
    title "guard-spec/guard-spec 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-10", "2026-12-25"]
    y-axis "stars" 17 --> 23
    line [18, 21, 22, 22]
```

2026-11-26 18 → 2026-12-25 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `448d8e94d389` · [字段定义](../../DATASET.md)*
