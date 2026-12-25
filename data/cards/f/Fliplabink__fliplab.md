# Fliplabink/fliplab

⭐ 29 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Fliplabink/fliplab) · [官网](https://www.fliplab.ink) · 组织维护

**GPU 矿工质押服务的开放权重模型推理市场**

以智能合约与自有链结算的 AI 推理市场：买方与 agent 通过网关（兼容 OpenAI/Anthropic 格式）按次付费，GPU 矿工以 vLLM 运行开放权重模型并质押 $FLIP；每轮回答生成计算指纹与签名记录，抽样复核，被证明作弊的矿工罚没全部质押。含争议申诉、ERC-1155 算力预留、SpendVault 会话预算密钥等机制。README 声明合约尚未部署主网、代币未发行、无外部审计。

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

- 网关提供 OpenAI/Anthropic 格式接口与流式输出
- 每 32 tokens 生成 258 字节指纹，Merkle 根上链，支持事后可复算的抽样审计
- 支付通道结算：一次充值、每轮回答一次签名，SpendVault 提供带预算的会话密钥
- 提供 TypeScript/Python SDK、infer CLI 与只读 MCP 服务

## 适用场景

- 让 agent 按预算密钥调用开放权重模型并为每轮回答付费
- 作为 GPU 矿工质押提供服务并接受抽样审计
- 本地跑 pnpm demo 观察作弊矿工被审计捕获的完整流程

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A marketplace for AI inference, where miners back their answers with a stake.
> L18: People and AI agents pay GPU miners in $FLIP to run open-weight models. Each answer leaves fingerprints of the comp
> L40: |**Familiar API**|The gateway speaks the OpenAI and Anthropic formats, with streaming. Tool calls depend on the mod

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `aec5ac5d38a7` · [字段定义](../../DATASET.md)*
