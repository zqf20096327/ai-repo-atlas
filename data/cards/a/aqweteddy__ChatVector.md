# aqweteddy/ChatVector

⭐ 61 · Python · 推送 2026-11-29 · [GitHub](https://github.com/aqweteddy/ChatVector) · [官网](https://arxiv.org/pdf/2310.04799) · 组织维护 · 中文 README

**研究者：用 chat vector 让基座 LLM 获得新语言指令能力**

ACL 2024 论文 Chat Vector 的官方代码实现：从对话版模型中提取权重差值（chat vector），将其叠加到经过持续预训练的基座模型上，使其获得指令遵循与对齐能力，无需对目标语言做指令微调。支持提取、叠加、跳过 embedding/lm_head 层（--skip_embed）、特殊 token 映射替换，以及合并多个 chat vector；附带 chat.py 交互脚本。面向模型合并方向的研究者，基于 torch 与 transformers 实现，需 CUDA 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提取对话模型与基座模型的权重差值作为 chat vector
- 叠加 chat vector 到持续预训练模型，支持 --ratio 调节
- 支持 --skip_embed 与 special_tokens_map 处理扩展词表
- 支持合并多个 chat vector 复用不同对话模型能力

## 适用场景

- 让新语言的持续预训练基座模型获得指令遵循能力
- 复用已有对话模型的对齐能力而无需重新指令微调
- 合并多个 chat vector 引入多来源能力
- 复现 ACL 2024 论文实验结果

## 场景标签

 · 领域:NLP/大语言模型训练与合并

## 证据(README 行号)

> L3: This repository contains the official code for the ACL 2024 paper: Chat Vector: A Simple Approach to Equip LLMs with
> L31: python extract_chat_vector.py $BASE_MODEL_PATH $CHAT_MODEL_PATH $CHAT_VECTOR_PATH
> L42: python add_chat_vector.py $CP_MODEL_PATH "['$CHAT_VECTOR_PATH']" $OUTPUT_PATH \

## 星数曲线

```mermaid
xychart-beta
    title "aqweteddy/ChatVector 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-03"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-30 61 → 2026-12-03 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `1bf89e5cd9c8` · [字段定义](../../DATASET.md)*
