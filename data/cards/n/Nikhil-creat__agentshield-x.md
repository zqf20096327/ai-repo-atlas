# Nikhil-creat/agentshield-x

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Nikhil-creat/agentshield-x) · [官网](https://nikhil-creat.github.io/agentshield-x/) · 个人维护

**为 LLM/RAG/多 Agent 系统提供零信任安全与治理的防护层**

面向 LLM、RAG 与多 Agent 系统的安全治理组件：对输入做规范化与签名/提示注入检测、多模态图像扫描（OCR、隐写、二维码）、RAG 消毒与可选 ONNX 分类器；对工具调用做 RBAC/ABAC 策略（Rego）授权、MCP guard、人在环路审批；执行走 Docker/Kubernetes 沙箱与 eBPF 策略；证据以 Ed25519+ML-DSA-65 签名的 Merkle 账本保存，并生成 CycloneDX AI-BOM。README 同时列出未验证项与已知局限（如规则层对改写注入检测较弱）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输入扫描含提示注入检测、多模态图像扫描与 RAG 消毒
- RBAC/ABAC 策略即代码（Rego）、MCP guard 与人在环路审批
- Ed25519+ML-DSA-65 签名的 Merkle 账本与 CycloneDX AI-BOM
- README 公开各组件验证状态与已知局限

## 适用场景

- 为自建的 RAG 服务加上提示注入防护与审计留痕
- 给多 Agent 系统的工具调用加策略授权与沙箱执行
- 生成 AI 系统的 AI-BOM 供应链证据

## 场景标签

`多智能体` `RAG` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: Zero-trust security and governance fabric for LLM, RAG and multi-agent systems: scan and heal every input, authorize
> L8: |Inputs|text normalization + signature/cue detection, multi-modal image scan (OCR, stego, QR), RAG sanitizer, option

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/agentshield-x 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9d1cc2f19085` · [字段定义](../../DATASET.md)*
