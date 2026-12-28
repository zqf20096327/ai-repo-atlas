# face-hh/eblan

⭐ 170 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/face-hh/eblan) · [官网](https://eblan.basaltlabs.org) · 个人维护

**基于 CS2 游戏聊天训练的毒性聊天机器人及基准**

EBLAN 是在 Counter-Strike 2 对局聊天语料上训练的小型语言模型，基座为 Qwen3.5-4B-Base 的 LoRA，经多轮后训练刻意提高毒性。仓库提供 450 条侮辱语料的毒性基准（含提示词与 LLM 评委打分脚本）和训练流水线；模型权重不公开，脱敏标注样本发布在 Hugging Face。用户可在网站限时以文本或语音对话，内容 18+、仅供娱乐，默认过滤回复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Qwen3.5-4B-Base 的 LoRA，多轮后训练提高毒性
- 450 条侮辱语料的毒性基准，LLM 评委打分脚本
- 训练中对单一侮辱词出现频率设上限，避免重复退化
- 提供 5M 条脱敏标注聊天样本用于毒性检测

## 适用场景

- 浏览/复现毒性评测基准与打分流程
- 研究游戏社区语料训练后的模型行为
- 获取脱敏标注数据用于毒性检测

## 场景标签

`聊天机器人` `模型评测` `微调` · 领域:对话与助手

## 证据(README 行号)

> L7: EBLAN is a small language model trained on Counter-Strike 2 match chat. It's a LoRA on Qwen3.5-4B-Base, refined to b
> L9: You can talk to it on the website, for a limited time, by text or by voice. It's made for entertainment only, and it

## 星数曲线

```mermaid
xychart-beta
    title "face-hh/eblan 星数(近 21 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 111 --> 175
    line [116, 122, 129, 133, 142, 144, 145, 149, 154, 157, 159, 160, 162, 163, 164, 165, 166, 168, 169, 170, 170]
```

2026-11-29 116 → 2026-12-28 170（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5a2ff1d54175` · [字段定义](../../DATASET.md)*
