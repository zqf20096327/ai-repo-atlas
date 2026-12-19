# censgate/redact

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/censgate/redact) · [官网](https://censgate.com) · 组织维护

**检测并脱敏提示词/代码/数据库中 PII 与密钥的 Rust 引擎**

单一 Rust 引擎提供四种形态：CLI（analyze/anonymize 命令，--fail-on-detect 用于 CI 与 pre-commit 拦截密钥）、OpenAI 兼容网关（请求转发至模型提供商前脱敏提示词）、Postgres 只读扫描器（redact-scan，输出位置与计数）、redact-core 库与 WASM。默认编译 61 类实体，NER 默认关闭、加载后按语言生效；证据链机制提供哈希链、Rekor 外部锚定与 redact-verify 离线第三方核验。面向需要在 CI 拦截密钥、盘点 Postgres PII、并向第三方提交证据包的团队。Apache-2.0，Cargo 安装，可从源码编译 WASM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI/网关/Postgres 扫描器/库+WASM 四种交付形态
- 哈希链 + Rekor 锚定的证据包，支持 redact-verify 离线核验
- 默认 61 类编译实体，NER 为可选 ONNX 模块
- 只读 Postgres 扫描，拒绝超级用户与写权限，样本值不出主机

## 适用场景

- CI/pre-commit 中检测到密钥即失败退出
- LLM 网关在提示词送达模型提供商前脱敏
- 为 GDPR Art.30 处理记录盘点数据库中的 PII 位置与数量
- 向第三方提供可离线核验的数据外发证据包

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: **Detect and redact PII and secrets — then prove what left.**
> L101: The gateway redacts prompts on the way to a provider. The ledger pack is what
> L22: - **Secrets in CI** — `redact analyze --fail-on-detect`. Deterministic, no NER, no network. Adjacent to gitleaks, a

## 星数曲线

```mermaid
xychart-beta
    title "censgate/redact 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-19"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-11-20 23 → 2026-12-19 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a1bb5c3bd048` · [字段定义](../../DATASET.md)*
