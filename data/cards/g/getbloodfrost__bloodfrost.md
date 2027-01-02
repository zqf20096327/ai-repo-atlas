# getbloodfrost/bloodfrost

⭐ 7 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/getbloodfrost/bloodfrost) · [官网](https://www.bloodfrost.ai) · 组织维护

**单二进制 OpenAI 兼容 LLM 网关：代理、鉴权与用量治理**

以 Blood 0.0.25 语言编写的零外部运行时依赖、单二进制 LLM 网关，代理 OpenAI 兼容接口（/v1/chat/completions、/v1/embeddings、/v1/models），支持 SSE 流式、多上游故障转移与模型别名改写。内置 Argon2id 账户、团队 RBAC、bfrost_ 虚拟密钥、令牌/RPM 限流与嵌入式管理控制台。采用 Apache-2.0 开放核心模式，商业版提供 SSO/SCIM、语义缓存、HA 集群等；当前为 pre-alpha，标准库加密未经审计，README 建议在加固反代后终止 TLS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容流式代理，多上游故障转移与模型别名改写
- Argon2id 账户、团队 RBAC 与 bfrost_ 虚拟密钥管理
- 令牌与 RPM 限流（max_requests/max_tokens/rpm_limit）
- 零外部 CDN 依赖的嵌入式 /admin 管理控制台

## 适用场景

- 为团队或应用统一代理多个 OpenAI 兼容推理后端
- 给不同团队签发虚拟密钥并做用量与速率管控
- 对上游故障进行自动转移保证接口可用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Clean-room, zero-dependency, single-binary OpenAI-compatible LLM gateway written in Blood 0.0.25.
> L16: - **OpenAI-Compatible Streaming Proxy** — `POST /v1/chat/completions`, `POST /v1/embeddings`, `GET /v1/models`, `GE
> L79: Bloodfrost follows a three-repository open-core model: **100% Apache-2.0** for the core gateway and governance cons

## 星数曲线

```mermaid
xychart-beta
    title "getbloodfrost/bloodfrost 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 7, 7]
```

2026-12-28 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `55fc6a2b5987` · [字段定义](../../DATASET.md)*
