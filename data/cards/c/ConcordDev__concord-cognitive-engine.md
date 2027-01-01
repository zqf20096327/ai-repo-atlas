# ConcordDev/concord-cognitive-engine

⭐ 13 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ConcordDev/concord-cognitive-engine) · [官网](https://concord-os.org) · 组织维护

**可验证计算的知识引擎与应用套件：可算就给计算过程**

包含 83 个面向工作、家居、学习、艺术与娱乐场景的应用套件，共享同一账号与记录。核心机制是答案分流：可精确计算的问题交给求解器并展示所用求解器、输入、单位与假设；不可计算的问题交由语言模型回答但不参与算术。技术栈为 Next.js 前端、Node.js/SQLite 后端、Unity 3D 世界。目前 44 个应用完成端到端重建，支付功能关闭，仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可计算问题路由至求解器并附带输入、单位与假设的可追溯记录
- LLM 仅处理不可计算问题，不用于算术
- 83 个应用共享账号与记录，无需复制粘贴
- 提供 git clone 后直接以 node --test 运行的测试验证路径

## 适用场景

- 工程计算题给出带公式与单位校验的解答过程
- 研究中查找论文、记录笔记并保持引用
- 浏览器内完成录音、混音与母带处理

## 场景标签

`知识库管理` `数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L29: The textbook formula is PL³/48EI = 1000 × 240³ / (48 × 29,000,000 × 200) = **0.04966 in**. Concord sends the questi
> L54: Your question ──► Can it be computed exactly?
> L63: - **Live** at concord-os.org. Free, with no ads and no subscriptions.

## 星数曲线

```mermaid
xychart-beta
    title "ConcordDev/concord-cognitive-engine 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d6f09ab3b112` · [字段定义](../../DATASET.md)*
