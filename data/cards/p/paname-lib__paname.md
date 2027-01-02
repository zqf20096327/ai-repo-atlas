# paname-lib/paname

⭐ 82 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/paname-lib/paname) · [官网](https://paname-lib.github.io) · 组织维护 · 中文 README

**隐私审计库：评估 AI 模型对训练数据的记忆与泄露**

PANAME 由 ANSSI、CNIL、Inria 与 PEReN 联合开发，聚合并标准化 AI 模型训练数据抽取技术，覆盖成员推断攻击（MIA）与重构攻击（RA）两类，属性推断尚未实现。以 Python 库加 CLI 形式提供，通过抽象统一各技术的实现与报告；LLM 推理支持 transformers、OpenAI 兼容 API、llama.cpp 与 vLLM 四种后端。面向研究人员探索新方法，也帮助数据控制者以较低成本执行 GDPR 相关评估，但声明输出不构成法律意见。API 尚未完全稳定，experimental 部分明确不稳定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聚合 MIA 与重构攻击两类隐私抽取技术并统一实现抽象
- 提供 pip 安装与 paname CLI（mia/reconstruction 子命令）运行审计
- LLM 后端含 transformers、OpenAI 兼容 API、llama.cpp GGUF 与 vLLM
- 附 9 个进阶 Notebook 教程与预注册用例格式 PanameUseCase

## 适用场景

- 对生产模型运行成员推断审计，评估训练数据记忆
- 依据 EDPB/CNIL 指引评估模型匿名性主张
- 研究人员标准化对比新的抽取攻击方法
- 从文生图扩散模型中复现训练图像提取实验

## 场景标签

 · 领域:AI 隐私/安全审计

## 证据(README 行号)

> L18: PANAME aims at facilitating the evaluation of AI models' memorization of their
> L28: - make it easier and cheaper to run extraction techniques on production AI models;
> L209: PANAME is a joint project of ANSSI, CNIL, Inria and PEReN.

## 星数曲线

```mermaid
xychart-beta
    title "paname-lib/paname 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 86
    line [39, 48, 54, 62, 66, 74, 76, 78, 79, 80, 81, 82, 82]
```

2026-12-10 39 → 2027-01-02 82（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ab687e0d27f0` · [字段定义](../../DATASET.md)*
