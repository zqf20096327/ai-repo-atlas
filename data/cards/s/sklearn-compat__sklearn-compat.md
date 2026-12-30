# sklearn-compat/sklearn-compat

⭐ 14 · Python · BSD-3-Clause · 推送 2026-12-28 · [GitHub](https://github.com/sklearn-compat/sklearn-compat) · [官网](https://sklearn-compat.readthedocs.io/en/latest/) · 组织维护

**帮助开发者编写兼容多版本 scikit-learn 的估计器的工具包**

面向开发 scikit-learn 兼容第三方库的维护者：将各家库为支持多版本 scikit-learn 而重复实现的功能抽取为共享包，随每次 scikit-learn 发布更新。提供跨版本的工具函数包装与 backport，如版本比较 sklearn_version/parse_version、_check_targets 返回值统一为 5 值、validate_data/check_array 参数迁移、AutoRequestMixin 兼容等。支持 scikit-learn >= 1.2，遵循 SPEC0 至少支持两年或约 4 个版本。可作 PyPI/conda-forge 包依赖，也可将单文件 _sklearn_compat.py vendor 进项目避免包依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为多个 scikit-learn 版本提供私有工具函数的包装与 backport
- 提供可 vendor 的单文件 _sklearn_compat.py，无需依赖包
- sklearn_version 语义化版本比较，修正字符串字典序误判
- 遵循 SPEC0，随每次 scikit-learn 发布更新

## 适用场景

- 维护依赖 scikit-learn 的第三方估计器库并支持多版本
- scikit-learn 升级后处理私有 API 变更（如 validate_data、force_all_finite 弃用）
- 将兼容层 vendor 进项目以避免额外包依赖

## 场景标签

 · 领域:机器学习/开发工具

## 证据(README 行号)

> L9: `sklearn-compat` is a small Python package that help developer writing scikit-learn
> L22: `scikit-learn` versions. We therefore decided to factorize these utilities in a
> L28: versions up to 2 years or about 4 versions. The current version of `sklearn-compat`

## 星数曲线

```mermaid
xychart-beta
    title "sklearn-compat/sklearn-compat 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6a1f8c8fe085` · [字段定义](../../DATASET.md)*
