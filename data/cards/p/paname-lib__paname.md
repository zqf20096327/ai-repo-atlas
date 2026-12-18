# paname-lib/paname

⭐ 78 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/paname-lib/paname) · [官网](https://paname-lib.github.io) · 组织维护

**评估 AI 模型训练数据记忆的隐私审计库**

PANAME 聚合并标准化针对 AI 模型的数据抽取技术，用于评估模型对训练数据的记忆：覆盖成员推断攻击（MIA）与重建攻击（RA）两类，属性推断尚未实现。以 Python 库+CLI 形式提供，按威胁模型（先验知识与访问程度）组织技术实现，支持 transformers、OpenAI 兼容 API、llama.cpp、vLLM 四种推理后端，附带教程 notebooks 与预注册用例格式。由 ANSSI、CNIL、Inria、PEReN 联合维护，MIT 许可，README 声明其输出不构成法律意见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 成员推断与重建两类攻击的抽象化实现与标准化报告
- 四类 LLM 推理后端适配（transformers/OpenAI 兼容 API/llama.cpp/vLLM）
- CLI 按抽取技术组织，支持参数覆盖与 PanameUseCase 格式复用
- 提供 8 个渐进式教程 notebooks 与威胁模型理论文档

## 适用场景

- 按 GDPR 要求评估自有模型是否记忆个人数据
- 研究者在新数据集与模型对上运行成员推断审计
- 比较同一 MIA 在不同推理后端下的表现
- 构建文本转图像扩散模型的训练样本重建实验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: PANAME aims at facilitating the evaluation of AI models' memorization of their
> L33: - **Membership Inference Attacks (MIA)**: guess whether a sample was present in the training data (binary classific
> L112: There are 4 implementations for LLM inference in PANAME:

## 星数曲线

```mermaid
xychart-beta
    title "paname-lib/paname 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 36 --> 81
    line [39, 48, 54, 62, 66, 74, 76, 78]
```

2026-12-10 39 → 2026-12-18 78（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d855cc12cf51` · [字段定义](../../DATASET.md)*
