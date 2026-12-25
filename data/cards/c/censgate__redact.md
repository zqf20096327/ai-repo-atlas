# censgate/redact

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/censgate/redact) · [官网](https://censgate.com) · 组织维护

**Rust 编写的 PII/密钥检测与脱敏引擎，含 CLI、网关、扫描器**

单一 Rust 引擎提供四种形态：CLI（CI 中拦截密钥）、OpenAI 兼容网关、Postgres 只读 PII 发现扫描器（redact-scan）、嵌入库与 WASM（redact-core/pattern WASM）。默认编译 61 种实体类型的确定性模式识别，NER 为可选 ONNX 组件，需另行加载。审计侧通过 JetStream 发布 CBOR 记录并用 Ed25519 签名离线验证决策证据。面向需在 CI 拦密钥、盘点数据库 PII、或将提示词发送给模型服务商前做脱敏的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI/网关/Postgres 扫描器/WASM/REST 多形态同一引擎
- 确定性模式引擎无需网络，默认 61 种实体类型，NER 可选
- redact-scan 只读扫描，输出位置与计数，不外传样本值
- CBOR 证据流 + Ed25519 签名的离线决策审计链

## 适用场景

- 在 CI 与 pre-commit 中拦截含密钥的提交
- 对 Postgres 库做只读 PII 盘点以支撑 GDPR Art.30 记录
- 将含 PII 的提示词发送给模型服务商前做脱敏与网关审计
- 在 Rust/WASM 应用中嵌入检测引擎

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: For teams that gate secrets in CI, inventory PII in Postgres, or send prompts
> L12: to a model provider and need a third party to verify the evidence pack.
> L116: Image: `ghcr.io/censgate/redact-gateway:latest`.

## 星数曲线

```mermaid
xychart-beta
    title "censgate/redact 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-26 26 → 2026-12-25 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d7fa9b9d563f` · [字段定义](../../DATASET.md)*
