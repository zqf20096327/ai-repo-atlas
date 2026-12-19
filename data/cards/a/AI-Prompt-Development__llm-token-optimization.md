# AI-Prompt-Development/llm-token-optimization

⭐ 23 · 推送 2026-12-02 · [GitHub](https://github.com/AI-Prompt-Development/llm-token-optimization) · [官网](https://AI-Prompt-Development.github.io/llm-token-optimization) · 个人维护 · 中文 README

**面向 LLM 用户的提示词 token 削减策略与成本计算指南**

以文档形式整理降低 LLM API 成本的 6 类提示词优化策略：去除客套用语、使用结构化分隔符、缩写重复概念、前置输出约束、合并提问、压缩系统提示词，并附 token 计数说明与 Python 成本计算函数。基准部分声称在 5 个领域共 500 条真实提示词上测试了 token 削减比例。仓库为 MIT 许可，README 未提供安装命令、独立工具包或可执行程序，内容以表格与代码示例为主，含 11 种语言的摘要翻译与关键词列表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 类提示词 token 削减策略与逐条对照示例
- Python 成本计算函数（含 gpt-4o 等模型单价表）
- 5 个领域 500 条提示词的削减比例基准表
- 11 种语言的摘要翻译

## 适用场景

- 编写 API 调用密集的应用前参考提示词压缩方法
- 估算不同模型单价下的调用成本
- 优化多语言场景下的 token 消耗

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L32: ## Optimization Strategies
> L83: ```python
> L115: ## License

## 星数曲线

```mermaid
xychart-beta
    title "AI-Prompt-Development/llm-token-optimization 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 10 --> 24
    line [11, 12, 14, 23, 23]
```

2026-12-04 11 → 2026-12-19 23（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `43e41a5123aa` · [字段定义](../../DATASET.md)*
