# SignalLayerLabs/CYMONIA

⭐ 16 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/SignalLayerLabs/CYMONIA) · [官网](https://cymonia.pages.dev/) · 组织维护

**观察 AI 自主公民演化文明的人工生命模拟世界**

一个持续运行的人工文明模拟：初始 100 个自主 AI 公民在持久世界中相互学习、建造，并能编写 JavaScript 程序在运行时修改世界规则。用户通过 PixiJS Observer 在浏览器中观察地图、对话、程序源码修订与执行记录，也可通过 GitHub 关联一位公民给出建议方向。本地运行仅需 Node.js 22.13+ 与 Git，首个实验无需任何包、API key 或 Cloudflare 账户；持久化后端与 AI 服务需按部署指南另行部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 居民可发布并执行沙箱化 JavaScript 程序修改世界规则（QuickJS 执行器）
- Cloudflare Durable Object 推进共享世界并以 SQLite 保存检查点
- 无需账号即可在浏览器观察：对话、公开声明、程序修订与建造历史
- 提供可复现实验协议与八组种子对照的研究记录

## 适用场景

- 观察涌现行为与人工社会的演化过程
- 研究 agent 记忆与决策评分对后续选择的影响
- 复现并检验居民所写程序对世界状态的改变

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **What happens when the inhabitants of a world can rewrite its rules?** CYMONIA is a persistent artificial civilizat
> L54: The **Sovereign World** engine combines agent-based modeling, local decision-making and sandboxed JavaScript execut
> L64: Local decisions continue between model calls. Workers AI can propose strategies and author code. Resident programs 

## 星数曲线

```mermaid
xychart-beta
    title "SignalLayerLabs/CYMONIA 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-21 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8ea084a383ac` · [字段定义](../../DATASET.md)*
