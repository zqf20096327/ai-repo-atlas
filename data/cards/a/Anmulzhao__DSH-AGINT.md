# Anmulzhao/DSH-AGINT

⭐ 13 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Anmulzhao/DSH-AGINT) · 个人维护 · 中文 README

**基于 DeepSeek Harness 的自进化智能体插件框架**

AGINT 是运行在 DeepSeek Harness (dsh) 上游 runtime 之上的规范与插件集合（非 fork），通过 bundle/preset/plugin/data 四层结构提供记忆、反思、约束门槛、度量与可审计的进化循环。v0.34.4 含 37 个已挂载插件、25 个工具行、13 个 skills、33 个 cron job。新机制须过 D-QAF 四阶段判据并自带 kill-switch 与降级出口。安装依赖 Node.js、python3 与指定版本 dsh，支持 git clone 脚本或 npm 全局安装，提供 docker 容器方式。许可为 MIT + NO CLAUDE License（source-available，非 OSI 开源）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层结构：bundle / preset / 37 个插件（9 组）/ runtime 数据层
- D-QAF 四阶段 + HARM 四维指标 + 进化记忆层的可审计进化循环
- 新机制自带 kill-switch、降级与审计出口，默认自动化、人工兜底
- 提供自检脚本（check-patch-yaml / check-wiring / check-dsh-compat 等）

## 适用场景

- 在 dsh runtime 上部署带记忆与反思能力的智能体配置
- 为智能体框架补充约束、度量与评估骨架
- 需要可审计、可回滚的自进化智能体实验环境

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: > 基于 DeepSeek Harness (dsh) 的**自进化智能体框架**。
> L11: **哲学**：美 = 简洁 + 真实 + 靠谱 + 主动 + 安全，冲突取前者。**定位**：dsh 上游 runtime 之上的规范与插件集（非 fork、非 AGI 实现），补齐记忆/反思/约束/度量/评估骨架，新功能必过 D

## 星数曲线

```mermaid
xychart-beta
    title "Anmulzhao/DSH-AGINT 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-20", "2026-12-21", "2027-01-01"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-02 11 → 2027-01-01 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f5395d1b3d58` · [字段定义](../../DATASET.md)*
