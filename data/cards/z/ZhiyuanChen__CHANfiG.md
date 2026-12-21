# ZhiyuanChen/CHANfiG

⭐ 29 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/ZhiyuanChen/CHANfiG) · [官网](https://chanfig.danling.org) · 个人维护

**为 ML 研究者简化训练配置管理的 Python 库**

面向机器学习模型训练的参数配置库：训练涉及大量可配置参数，研究者通常需要维护冗长的配置文件并逐项修改。CHANfiG 通过继承 dict 提供 FlatDict/DefaultDict/NestedDict/Config/Registry 等结构，支持属性式访问、变量插值、排序、合并、类型校验，并可从命令行覆盖参数、读取/写出 JSON 与 YAML。兼容旧有 json/yaml 配置，yacs 用户可替换 CfgNode。通过 PyPI 或源码安装，多许可证发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 属性式访问嵌套配置：dict.parent.children.name
- 变量插值 ${} 与惰性求值，支持基本算术
- ConfigParser 解析命令行参数，直接在 CLI 覆盖配置
- 支持 JSON/YAML 读写、merge/difference/intersect、freeze/defrost

## 适用场景

- 管理深度学习训练脚本的超参数配置
- 在命令行直接覆盖默认配置而无需编辑配置文件
- 从已有的 json/yaml 配置平滑迁移并保持向后兼容

## 场景标签

 · 领域:机器学习工具/配置管理

## 证据(README 行号)

> L16: CHANfiG aims to make your configuration easier.
> L18: There are tons of configurable parameters in training a Machine Learning model.
> L57: We also introduce [`Variable`][chanfig.Variable] to allow sharing a value across multiple places, and [`ConfigParse

## 星数曲线

```mermaid
xychart-beta
    title "ZhiyuanChen/CHANfiG 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-22 29 → 2026-12-21 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f70e90299fc1` · [字段定义](../../DATASET.md)*
