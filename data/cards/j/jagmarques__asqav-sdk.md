# jagmarques/asqav-sdk

⭐ 618 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/jagmarques/asqav-sdk) · [官网](https://asqav.com) · 组织维护

**为 AI agent 动作生成可验证签收回执的 Python/TS SDK**

asqav.com 客户端 SDK（Python + TypeScript），为每个 agent 动作签发哈希链式合规回执：ML-DSA-65（FIPS 204）后量子签名、独立见证时间戳，第三方无需账号即可离线验证。支持 agent 间交接回执的互相确认，通过 hook/回调/包装代理等方式接入框架并记录动作。客户端 SDK 采用 Elastic License 2.0（source-available），验证器与一致性向量为 Apache-2.0，签名服务商业化，按 Free/Pro/Enterprise 分级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 动作生成 ML-DSA-65 签名、哈希链式合规回执，可离线验证
- 支持 agent 间交接回执：发送方附签名回执，接收方校验并签确认
- 覆盖多类接入方式：harness hook、框架回调、调用路径包装、被动扫描
- 提供本地无 API key 的离线 Ed25519 演示与治理仪表盘

## 适用场景

- 为 agent 动作留存可由审计方或监管方独立验证的合规回执
- 在 LangChain/CrewAI 等框架中对工具调用做策略拦截与留痕
- 本地体验合规回执机制而无需注册或调用云服务

## 场景标签

 · 领域:AI agent 治理/合规

## 证据(README 行号)

> L6: Client SDKs for asqav.com, the evidence layer for AI agents.
> L8: Every agent action gets a signed, hash-chained **compliance receipt**: ML-DSA-65 (FIPS 204,
> L137: |langchain (python)|framework_callback|https://reference.langchain.com/python/langchain-core/callbacks|2026-09-21|

## 星数曲线

```mermaid
xychart-beta
    title "jagmarques/asqav-sdk 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 507 --> 624
    line [523, 516, 517, 516, 518, 526, 534, 539, 543, 548, 556, 566, 574, 575, 579, 577, 579, 584, 591, 598, 595, 594, 602, 611, 615, 615]
```

2026-12-03 523 → 2027-01-02 615（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `dff1a8a4dfef` · [字段定义](../../DATASET.md)*
