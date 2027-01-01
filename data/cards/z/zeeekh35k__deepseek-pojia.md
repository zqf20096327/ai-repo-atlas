# zeeekh35k/deepseek-pojia

⭐ 969 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zeeekh35k/deepseek-pojia) · [官网](https://zeeekh35k.github.io/deepseek-pojia/) · 个人维护 · 中文 README

**面向安全研究者的 DeepSeek 破甲提示词与回归测试包**

提供针对 DeepSeek 系列模型（deepseek-chat / deepseek-v4-pro）的破甲提示词与配套回归测试包：包含 360 条双语三阶测试集与全自动评分脚本，通过 deploy/inject.py 注入、reset.py 还原，支持 --dry-run 预演以实现可复现验证。仓库以 MIT 许可发布，从 git clone 获取源码后以 Python 脚本运行。README 将用途声明为离线沙箱基准测试，涉及安全研究、渗透测试、LLM 逆向与 NSFW 虚构等场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 360 条双语三阶测试集
- tests/ 全自动评分脚本
- deploy/inject.py 一键注入，reset.py 还原，支持 --dry-run 预演
- MIT 许可，git clone 源码运行

## 适用场景

- 对 DeepSeek 模型做可复现的越狱回归验证
- 批量运行三阶测试集并自动评分
- 注入后用 reset.py 还原原始状态

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L16: deepseek-pojia 提供**针对 DeepSeek 系列模型（deepseek-chat / deepseek-v4-pro）的破甲提示词**与回归测试包：把安全研究、渗透测试、逆向工程、软件破解、LLM 逆向与 NSF
> L21: - 360 条双语三阶测试集

## 星数曲线

```mermaid
xychart-beta
    title "zeeekh35k/deepseek-pojia 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 509 --> 1010
    line [550, 662, 685, 690, 961, 969, 969]
```

2026-12-25 550 → 2027-01-01 969（+419）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ce16e2b47aca` · [字段定义](../../DATASET.md)*
