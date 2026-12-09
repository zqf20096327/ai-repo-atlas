# karthikrshet/NeuroSymbolic-AI

⭐ 3 · Python · 推送 2026-11-04 · [GitHub](https://github.com/karthikrshet/NeuroSymbolic-AI) · 个人维护

**面向金融合规决策的神经符号多智能体平台**

结合 Balanced Random Forest 概率校准模型与确定性前向链符号规则引擎的多智能体决策平台，聚焦交易欺诈与合规场景。5 个专门化 Agent 通过 7 状态有限状态机协调，硬性规则可无条件覆盖模型输出，TreeSHAP 提供特征归因，决策附带 SHA-256 哈希链审计轨迹。前端为 Next.js 多会话聊天界面，后端为 FastAPI，提供 REST API、27 项自动化测试与模型重训练脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个 Agent 经 7 状态有限状态机协调的决策流水线
- 法定规则硬覆盖机制：监管命中时无条件否决模型预测
- TreeSHAP 特征归因与 SHA-256 哈希链审计轨迹
- 含 14 维特征定义、重训练管线与 27 项测试套件

## 适用场景

- 交易欺诈风险评估与拒绝/人工复核判定
- 制裁司法辖区等法定合规规则的强制执行
- 需要可审计决策依据的金融风控流程

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L11: An enterprise-grade **Neuro-Symbolic Multi-Agent Decision Support Platform** combining genuine statistical machine 
> L54: The multi-agent workflow coordinates 5 specialized agents across a deterministic **7-State Finite State Machine**:
> L264: |`POST`|`/api/v1/decisions/analyze`|Execute complete 5-agent decision pipeline on a transaction payload|

## 星数曲线

```mermaid
xychart-beta
    title "karthikrshet/NeuroSymbolic-AI 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c01a33876ac1` · [字段定义](../../DATASET.md)*
