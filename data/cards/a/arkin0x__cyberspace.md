# arkin0x/cyberspace

⭐ 71 · JavaScript · CC-BY-SA-4.0 · 推送 2026-12-19 · [GitHub](https://github.com/arkin0x/cyberspace) · [官网](https://onosendai.tech) · 个人维护

**给数字系统强制空间局部性的免许可协议规范**

一套规范而非平台：通过计算 Cantor pairing tree 的工作量证明为数字坐标系统施加局部性，移动成本随距离增长，配合哈希链保证时间连续性。身份即 Nostr 公钥兼出生坐标，事件经 Nostr 中继发布，无需新网络基础设施。用途方向包括 AI 实体单点在场约束、按位置加密的数据访问、开放 AR 层。协议 v1 已弃用归档，v2 为当前版本，附 Python 参考实现 cyberspace-cli、规范文档、DECK 扩展与测试向量。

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

- 移动即计算 Cantor pairing tree，成本随距离伸缩
- 基于 Nostr 的免许可参与：有密钥对即可加入
- 区域密钥支持按位置加密，观测与行走的计算成本相同
- 附 Python 参考实现 cyberspace-cli 与规范性测试向量

## 适用场景

- 为 AI agent 施加单一可验证位置约束
- 构建按位置解密的门控数据层
- 在物理世界之上搭建无人拥有的开放 AR 覆盖层
- 实现协议并对照测试向量做一致性验证

## 场景标签

 · 领域:去中心化协议/空间计算基础设施

## 证据(README 行号)

> L17: - Constrain a digital entity to one verifiable location at a time (AI embodiment, single-presence restriction)
> L82: - `docs/agents.md` is the guide for AI agents that get a body in cyberspace through cyberspace-mcp: the rules with 

## 星数曲线

```mermaid
xychart-beta
    title "arkin0x/cyberspace 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-12-21"]
    y-axis "stars" 70 --> 74
    line [72, 73, 71, 71]
```

2026-11-22 72 → 2026-12-21 71（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `336fc76582b4` · [字段定义](../../DATASET.md)*
