# ktastic7/decomp-doctrine

⭐ 18 · CC-BY-SA-4.0 · 推送 2026-11-30 · [GitHub](https://github.com/ktastic7/decomp-doctrine) · 个人维护

**给逆向工程/反编译者：保存 LLM 辅助工作知识的方法论与模板**

一套知识保存与可复现方法论框架：由文本格式的 "Doctrine" 文件、主 Bootstrap 提示词、使用指南和模板组成，用于在 LLM 辅助的游戏逆向与反编译过程中记录发现、架构关系、成败原因与测试结果。采用 Archive-first 更新策略防止信息丢失，同时输出人类可读与 LLM 可用两种格式。仓库明确不分发专有游戏二进制或资产，材料以 CC BY-SA 4.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Doctrine 文本文件集：规则、历史存档与百科式知识库
- Archive-first 更新策略，LLM 错误不永久删除有用信息
- 同时保存人类可读与 LLM 优化两种知识格式
- 提供 Master Bootstrap Prompt 与交互操作指南

## 适用场景

- 为反编译项目保存产生最终成果的知识路线图
- 在 LLM 会话丢失或更换模型时迁移工作上下文
- 分析其他模组的结构、缺陷与兼容性问题
- 让反编译过程具有教育参考价值

## 场景标签

`提示工程` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3: *A knowledge-preservation and reproducibility framework for LLM-assisted reverse engineering and decompilation.*
> L24: What I created is primarily a series of text files that I came to refer to as a **"Doctrine."** These files can be 
> L6: > **Project scope:** This repository contains a general-purpose framework, methodology, prompts, documentation, and 

## 星数曲线

```mermaid
xychart-beta
    title "ktastic7/decomp-doctrine 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-12"]
    y-axis "stars" 11 --> 19
    line [12, 14, 16, 17, 18, 18]
```

2026-12-02 12 → 2026-12-12 18（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `26bb0a5c0d99` · [字段定义](../../DATASET.md)*
