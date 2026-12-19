# FerrumVir/arc-chain

⭐ 29 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/FerrumVir/arc-chain) · [官网](https://arc.ai) · 个人维护

**让 AI 推理结果可复现验证的 Rust Layer 1 测试网**

以 Rust 编写的 Layer 1 测试网，目标是使 AI 推理可复现、可被验证者独立重算，并在社区奖励结算前完成显式授权。机制上：CPU 引擎用整数运算保证跨平台逐位一致，验证者重算并比较 32 字节承诺；社区路径要求协调者获得 2-of-3 认证仲裁才接受 worker 结果。当前候选版本仅覆盖 ARM/x86 的有界 CPU 路径，不含 GPU 后端与生产 7B GGUF，自动罚没未接线。提供 install.sh 一键安装，发布 Linux amd64/arm64、macOS（Intel/Apple Silicon）与 Windows 二进制及桌面安装器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CPU I8/I16 整数运算实现在 ARM 与 x86 上的确定性 KAT
- 验证者重算推理并比较 32 字节承诺，2-of-3 认证仲裁
- 包含 ML-DSA-65 与 Falcon-512 后量子签名验证及 falcon512_verify 预编译
- 基于 StarkWare Stwo 的 STARK 电路证明 Llama-2-7B 密集层

## 适用场景

- 在 Linux/macOS/Windows 上运行测试网节点并参与推理重算
- 验证推理结果在不同 CPU 上是否逐位一致
- 测试合约内 Falcon-512 后量子签名验证预编译

## 场景标签

 · 领域:区块链/AI 推理验证

## 证据(README 行号)

> L8: **A Rust Layer 1 testnet designed to make AI inference
> L167: ARC's release candidate makes inference reproducible enough for validators to
> L177: The design goal is AI that can pass consensus. The current candidate proves a

## 星数曲线

```mermaid
xychart-beta
    title "FerrumVir/arc-chain 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-13", "2026-12-15", "2026-12-19"]
    y-axis "stars" 24 --> 30
    line [25, 26, 27, 29, 29]
```

2026-11-20 25 → 2026-12-19 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `20f2f8b500f7` · [字段定义](../../DATASET.md)*
