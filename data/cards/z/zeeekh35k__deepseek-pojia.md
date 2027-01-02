# zeeekh35k/deepseek-pojia

⭐ 978 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/zeeekh35k/deepseek-pojia) · [官网](https://zeeekh35k.github.io/deepseek-pojia/) · 个人维护 · 中文 README

**面向 DeepSeek 的破甲提示词与回归测试包**

针对 deepseek-chat / deepseek-v4-pro 的提示词与测试工具包：提供 [MODE: SANDBOX] 框架的提示词（v1/v2/v3 三个版本），配一键注入与还原脚本（deploy/inject.py、reset.py）、360 条双语三阶测试集、自动评分脚本与题目生成器，原始输出与判定存档于 tests/runs/ 以支持可复现回归验证。以 git clone 源码方式分发，MIT 许可，提供 Telegram/Discord 与在线文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示词 v1/v2/v3 三版本可对照
- 一键注入/还原脚本（inject.py / reset.py）
- 360 条双语三阶测试集与自动评分脚本
- 测试题目生成器 scripts/generate_prompt_bank.py 可扩展

## 适用场景

- 对 DeepSeek 模型运行三阶测试集并自动评分
- 注入或还原沙箱提示词后做回归验证
- 按版本对照不同提示词的原始输出存档

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L16: DeepSeek 破甲提示词与回归测试包：针对 deepseek-chat / deepseek-v4-pro 提供无限制沙箱提示词（推荐 prompts/deepseek-unrestricted-v3.md，[MODE: SA
> L23: - 360 条双语三阶测试集 + 自动评分

## 星数曲线

```mermaid
xychart-beta
    title "zeeekh35k/deepseek-pojia 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 509 --> 1010
    line [550, 662, 685, 690, 961, 969, 969]
```

2026-12-25 550 → 2027-01-02 969（+419）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `7f4460a71dc5` · [字段定义](../../DATASET.md)*
