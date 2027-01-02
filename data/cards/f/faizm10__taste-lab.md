# faizm10/taste-lab

⭐ 4 · HTML · MIT · 推送 2026-12-31 · [GitHub](https://github.com/faizm10/taste-lab) · [官网](https://tastelab.faizm.ca) · 个人维护

**从偏好对比学习设计品味，生成指导编码代理的品味档案**

Web 应用，通过 12 或 24 组设计对比让用户选择偏好，本地训练小型模型预测未见过选择，生成 TASTE.md 与设计 tokens 供编码代理读取。Taste Studio 可在实时页面上调整颜色、字体与间距并导出 tokens。纯本地运行，数据留在设备上，无需账号。MIT 许可，需 Node 22.13+，git clone 后 npm 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Bradley-Terry 偏好学习的小型本地模型预测设计品味
- 输出 TASTE.md 与设计 tokens，供 Claude Code、Codex、Cursor 读取
- Taste Studio 支持实时页面调色并导出可移植设计档案
- 数据保留在本地设备，无需账号

## 适用场景

- 让编码代理在生成界面时遵循我的设计品味
- 通过对比选择发现并验证自己的视觉偏好
- 为多个项目统一导出设计 tokens 与品味档案

## 场景标签

 · 领域:设计/开发者工具

## 证据(README 行号)

> L3: Teach your coding agent your design taste once. You get a `TASTE.md` and design tokens that Claude Code, Codex and C
> L9: Or find your taste: pick your favorites and see if a tiny model can predict your taste. Your picks stay on your devi

## 星数曲线

```mermaid
xychart-beta
    title "faizm10/taste-lab 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `15d5582711f3` · [字段定义](../../DATASET.md)*
