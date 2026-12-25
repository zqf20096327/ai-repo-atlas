# Fliplabink/fliplab

⭐ 29 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Fliplabink/fliplab) · [官网](https://www.fliplab.ink) · 组织维护

**GPU 矿工以质押承接开放权重模型推理的去中心化市场**

以 $FLIP 代币结算的 AI 推理市场：用户与 agent 通过网关（兼容 OpenAI 与 Anthropic 格式）付费调用 GPU 矿工运行的开放权重模型，每条回答生成计算指纹与签名转录，按比例抽样重放审计，作弊矿工被罚没全部质押。内置支付通道、SpendVault 会话预算、争议与 48 小时申诉流程，并提供 Solidity 合约、自有 Cosmos 链、SDK、CLI 与本地一键演示。README 明示未经外部审计、8-bit 量化多数检测不到。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 网关兼容 OpenAI 与 Anthropic 格式并支持流式
- 每 32 token 生成 258 字节指纹，Merkle 根上链，抽样审计可公开复算
- 支付通道与 SpendVault 会话密钥预算机制
- pnpm demo 启动含故意作弊矿工的本地全栈演示

## 适用场景

- 以按轮付费方式通过 API 调用开放权重模型
- 为 agent 配置带消费上限的会话密钥
- 运行 GPU 矿工承接推理任务并质押获利
- 本地运行全系统演示观察审计捕获作弊

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  A marketplace for AI inference, where miners back their answers with a stake.
> L41: |**Familiar API**|The gateway speaks the OpenAI and Anthropic formats, with streaming. Tool calls depend on the mod
> L157: |Gateway|`POST /v1/chat/completions` (OpenAI), `POST /v1/messages` (Anthropic), `GET /v1/models`, `GET /v1/miners`

## 星数曲线

```mermaid
xychart-beta
    title "Fliplabink/fliplab 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-24 29 → 2026-12-25 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fb4af90cb4a2` · [字段定义](../../DATASET.md)*
