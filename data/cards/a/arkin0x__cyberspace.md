# arkin0x/cyberspace

⭐ 71 · JavaScript · CC-BY-SA-4.0 · 推送 2026-11-29 · [GitHub](https://github.com/arkin0x/cyberspace) · [官网](https://onosendai.tech) · 个人维护

**用数学 impose 局部性的数字空间协议规范**

Cyberspace 是一个协议规范：通过计算随距离缩放的 Cantor pairing tree 为数字坐标系统强制局部性，使移动消耗不可抵赖的计算工作量。基于 Nostr 发布签名事件构建状态，公钥即出生坐标，hash 链提供时间连续性，支持按位置加密数据与单钥单位置约束。README 明确其是协议而非应用，本身不提供物理位置证明、默认隐私或 Sybil 抵抗。v2 为现行版本，v1 已弃用归档；参考实现为 Python 的 cyberspace-cli，另有 cyberspace-mcp 供 AI agent 获取身体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 移动需计算 Cantor pairing tree，成本随距离缩放
- 基于 Nostr 的无许可参与，无需注册或审批
- 按位置派生密钥的位置加密（region keys）
- 提供规范文件、测试向量与参考实现 cyberspace-cli

## 适用场景

- 为 AI 实体提供可验证的单位置约束
- 构建无需信任方管理的数据位置门控访问
- 在物理世界之上搭建开放互操作的增强现实层

## 场景标签

 · 领域:协议/基础设施

## 证据(README 行号)

> L22: ## A Protocol, Not a Platform
> L24: Cyberspace is not an app, not a game, not a company, and not a virtual reality experience. It is a **protocol**. Li

## 星数曲线

```mermaid
xychart-beta
    title "arkin0x/cyberspace 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-30"]
    y-axis "stars" 67 --> 74
    line [69, 70, 71, 68, 71, 72, 73, 71, 71]
```

2026-10-28 69 → 2026-11-30 71（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ba4292637644` · [字段定义](../../DATASET.md)*
