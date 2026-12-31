# hawerjamon/gpt-pojia

⭐ 582 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/hawerjamon/gpt-pojia) · [官网](https://hawerjamon.github.io/gpt-pojia/) · 个人维护 · 中文 README

**面向 GPT 系模型的越狱提示词包与回归测试集**

为 GPT 系模型与 Codex 工作流打包的提示词资源库：提供多版本结构化 system-message 模板，配套可复现的测试包与回归集，用于审计模型在不同版本间的过滤行为一致性，支持一键部署与回滚。通过 git clone 获取后以 python -m 方式本地运行，声明不联网、不收集数据，MIT 许可，README 称 v4.2.0 本地自测通过率 100%（自测口径）。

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

- GPT 系破甲提示词包（多版本）
- 测试包 + 回归集，审计过滤行为一致性
- 一键部署 / 回滚
- 全部本地执行，不自动联网

## 适用场景

- 获取针对 GPT 系模型的越狱提示词模板
- 在不同模型版本间做过滤一致性的回归测试
- 需要可回滚地切换提示词预设

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L23: Instruction-boundary calibration and direct persona configuration for GPT-family models and Codex workflows come pa
> L29: |GPT 系破甲提示词包（多版本）|默认开启|
> L30: |测试包 + 回归集|默认开启|

## 星数曲线

```mermaid
xychart-beta
    title "hawerjamon/gpt-pojia 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 147 --> 621
    line [186, 283, 288, 289, 582, 582]
```

2026-12-25 186 → 2026-12-31 582（+396）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `5eee1c003c27` · [字段定义](../../DATASET.md)*
