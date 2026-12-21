# Minglink/BabelTele-Whitepaper

⭐ 13 · TypeScript · NOASSERTION · 推送 2026-11-20 · [GitHub](https://github.com/Minglink/BabelTele-Whitepaper) · [官网](https://minglink.github.io/BabelTele-Whitepaper/) · 个人维护 · 中文 README

**面向 LLM 间通信与记忆的高密度语义编码规范白皮书**

本文档是 BT-Spec v1.0 规范白皮书：定义一套不修改模型权重、经 API 黑盒使用的模型间高密度文本编码，含三大公理、六大算子簇、BT-L0~L3 四级压缩档位、SMFT 记忆树与三层安全审计网关，并给出实证基准数据与分章节数学推导（docs/ 分册）。定位为 MCP/A2A 之上的语义载荷层，不做协议取代。仓库另内置基于 deepseek-harness 重构的 babeltele-agent 旗舰实现（Web 界面 + CLI），提供可直接复制到任意主流大模型的编译/解码提示词。正文采用 CC BY 4.0，提示词模板与 Schema 采用 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BT-Spec v1.0：三大公理、六大算子簇、BT-L0~L3 四级压缩档位与 SMFT 记忆树
- 三层确定性安全审计网关（正则数字比对、语义护栏模型、人类旁路解码器）
- 提供开箱即用的中英双语编译器与解码器系统提示词（第七章）
- 提供 llms.txt / llms-full.txt / llms-bt.txt 机器可读索引入口

## 适用场景

- 为多智能体系统设计压缩 Agent 间通信与长期记忆的上下文开销方案
- 查阅模型原生文本压缩的数学推导与分词器收益判据
- 直接复制提示词让大模型编译/解码高密度文本
- 了解 MCP/A2A 生态之上的语义载荷层规范设计

## 场景标签

`Agent 记忆` `多智能体` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L23: **巴别语标准体系（BT-Spec v1.0）** 旨在彻底剥离机器间通信的人类语法冗余，构建一套无需修改模型权重、纯黑盒 API 兼容且支持异构跨模型零样本直读的高密度语义底座。
> L92: **巴别语（BabelTele，又称巴别塔电报、巴别电报）** 是一类面向大语言模型（LLM）而非人类阅读优化的**模型原生高密度离散文本表示（Model-Native Textual Representation）**。该概念最
> L65: |**单卷本**|**`WHITEPAPER.md`**|**《巴别语：一种模型原生的高密度语义通信与记忆体系》完整单页典藏版**（致敬经典白皮书十节体例）|

## 星数曲线

```mermaid
xychart-beta
    title "Minglink/BabelTele-Whitepaper 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 2 --> 14
    line [3, 4, 5, 8, 9, 11, 13, 13]
```

2026-12-03 3 → 2026-12-21 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d60abfe26195` · [字段定义](../../DATASET.md)*
