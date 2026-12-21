# Trac-Systems/openmayhem

⭐ 22 · Rust · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Trac-Systems/openmayhem) · [官网](https://www.openmayhem.ai) · 组织维护

**点对点推理市场：个人硬件出售算力，用户按市场价购买推理**

OpenMayhem 是一个开源去中心化 AI 推理市场，运行在 Trac Network 之上。提供者（游戏 PC、Mac、homelab、H100 服务器）接入硬件出售推理按 token 获得报酬；用户将任意 OpenAI 兼容客户端指向本地网关 127.0.0.1 购买推理，支持信用卡（Stripe）或链上支付（TAP/TNK）。分 native（签名模型目录）与 proxy（自带模型 API）两条供给通道，带信任分级定价、签名收据与公共账本结算。当前版本为源码发布，需克隆指定 tag 并用安装脚本从源码构建，无预编译可执行文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容网关（chat、tools、JSON mode、streaming、vision、embeddings、图像生成、语音）
- native/proxy 双供给通道与信任分级定价（社区硬件到机密计算 Tier 3）
- 签名收据与公共账本 epoch 结算，价格公开可查
- 一条命令将 opencode 编码 agent 接入本地网关

## 适用场景

- 用闲置的游戏 PC/Mac/homelab 出售推理算力赚取收益
- 让 OpenAI 兼容客户端通过本地网关以市场价购买推理
- 为 agent 循环提供工具调用已验证的 8B–14B 模型路由
- 通过同一网关提交有界的 ComfyUI 工作流

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Sell inference from your hardware or connect your model API. Buy inference through native and proxy markets.**
> L15: OpenMayhem is a peer-to-peer AI inference marketplace. Providers plug in machines and earn on every token they serv
> L17: The CLI binary is `mayhem`. The network runs on Trac Network, which carries the peer-to-peer transport and the repl

## 星数曲线

```mermaid
xychart-beta
    title "Trac-Systems/openmayhem 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-04", "2026-12-21"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-22 20 → 2026-12-21 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `45960b1432f3` · [字段定义](../../DATASET.md)*
