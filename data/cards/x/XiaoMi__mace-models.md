# XiaoMi/mace-models

⭐ 377 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/XiaoMi/mace-models) · 组织维护

**MACE 的移动端模型库：以 yml 描述模型部署配置**

该仓库托管 Mobile AI Compute Engine (MACE) 的模型集合。每个 yml 部署脚本描述一个部署案例，运行后生成一个或一组（按指定 ABI 数量）静态库与头文件；添加新模型的方法参考 MACE 文档。仓库采用 Apache 2.0 许可，并注明原始预训练模型各自拥有独立许可。主题标签包含 deeplabv3、inceptionv3、mobilenet、风格迁移等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 yml 部署脚本生成静态库与头文件
- 支持按多个 ABI 生成一组模型产物
- 原始预训练模型保留各自许可

## 适用场景

- 为 MACE 部署查找现成模型配置
- 将模型编译为移动端可用的静态库

## 场景标签

 · 领域:深度学习/移动端推理

## 证据(README 行号)

> L6: This project hosts Mobile AI Compute Engine (MACE) models.
> L9: Each `yml` deployment script describes a case of deployments, which will

## 星数曲线

```mermaid
xychart-beta
    title "XiaoMi/mace-models 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 376 --> 378
    line [377, 377]
```

2026-12-31 377 → 2027-01-02 377（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `33be2fb3dff8` · [字段定义](../../DATASET.md)*
