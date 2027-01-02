# The-AI-Alliance/tapestry

⭐ 336 · Python · 推送 2026-12-29 · [GitHub](https://github.com/The-AI-Alliance/tapestry) · [官网](https://thealliance.ai/projects/tapestry/) · 组织维护

**多方联合训练主权基础模型的开源训练平台与规范仓库**

由 The AI Alliance 发起的联盟项目仓库，目标是联合多家组织的数据与算力，训练一个共享的基础模型家族，各参与方可在其上构建并拥有符合本国文化与社会需求的衍生主权模型。仓库内容目前包含：联合训练（consortium training）原型代码与演示、文化对齐技术方向、数据合规要求文档、架构设计记录与工作组文档。开发流程基于 GNU make 与 uv 管理 Python 依赖，提供测试、格式化、lint、类型检查等 make 目标。当前处于早期工作流阶段，README 主要面向贡献者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 联合训练原型（src/tapestry/training/consortium/）附 make consortium-demo 演示
- 文化对齐方向以 Inglehart–Welzel 文化地图作为初始度量
- 数据主权机制：数据与算力所有权保留在参与方
- 技术文档含架构决策记录、治理原则与工作组文件

## 适用场景

- 作为研究机构参与联盟训练基础模型
- 为国家或行业构建自有主权衍生模型
- 贡献大规模分布式/联邦训练技术或合观数据集

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: > Project Tapestry is a global consortium of partner organizations and individuals who bring expertise, data sets, a
> L8: > Our aim is to enable truly _sovereign AI_ by ensuring that ownership of data and compute remains with partners, an
> L23: * Consortium Training - Tapestry's approach to global model development relies on a balance between centralized and

## 星数曲线

```mermaid
xychart-beta
    title "The-AI-Alliance/tapestry 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 317 --> 336
    line [318, 319, 320, 319, 320, 321, 322, 323, 324, 326, 327, 328, 332, 333, 335, 335]
```

2026-12-04 318 → 2027-01-02 335（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6c2ccd43e27d` · [字段定义](../../DATASET.md)*
