# Dirgha-AI/dirgha

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Dirgha-AI/dirgha) · [官网](https://dirgha.ai) · 组织维护

**本地运行的终端/桌面编码代理：每次工具调用前置规则与签收**

运行于本机的编码代理，对每次 shell、文件、git、MCP 调用在执行前经确定性策略门控检查人类编写的规则，审批绑定动作摘要，执行在沙箱中，每个动作产出可离线验证的 Ed25519 签名回执，支出受合同上限约束。以 npm 包分发，需 Node.js 22+，桌面客户端基于 Tauri。治理分 developer/safe-dev/team/enterprise/robotics 五档配置文件逐级收紧，限制包括单机控制平面、安装包为未签名的预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次工具调用前经确定性策略门控检查人类编写规则
- 每个动作产出可离线验证的签名回执（Ed25519、Merkle 检查点）
- 五种治理配置文件从无门控到强制执行逐级切换
- 本地回环网关让已有编码代理的调用经过同一门控

## 适用场景

- 在本地或气隙环境运行有策略控制的编码代理
- 团队对共享仓库中的代理操作实施强制门控与可验证追溯
- 为机器人/物理 AI 流水线接入人工审批门控

## 场景标签

`多智能体` `编码 Agent` `LLM 可观测性` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: A complete coding agent for the terminal and desktop, against any model provider you hold a key for or a local model
> L9: Five mechanisms run in order: a deterministic policy gate checks a human-authored rule (Dirgha Guard, the `lokahi` m
> L97: |**Dirgha** (this repository)|Coding agent, loopback gateway, digest-bound approvals, signed receipts, desktop clie

## 星数曲线

```mermaid
xychart-beta
    title "Dirgha-AI/dirgha 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-14", "2026-12-28"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-29 16 → 2026-12-28 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `64b5b2028d23` · [字段定义](../../DATASET.md)*
