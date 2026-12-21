# NotYuSheng/Doppelganger

⭐ 19 · Python · MIT · 推送 2026-11-07 · [GitHub](https://github.com/NotYuSheng/Doppelganger) · 个人维护

**在个人聊天记录上微调本地 LLM 的数字分身工具包**

将各聊天平台的导出文件解析为标准化消息流，重建会话与回复关系，经敏感数据扫描（正则+可选 LLM 标记）与可选质量审计后输出 ShareGPT 格式数据集，再基于 LLaMA-Factory 0.9.4 做 LoRA SFT，训练出模仿用户写作风格的适配器。支持 Telegram、WhatsApp、Instagram、Messenger、LINE、Signal、KakaoTalk 七种来源，可合并多平台导出，并提供回复演练与人物访谈生成 persona card。README 声明为实验性项目，训练需 CUDA GPU，摄入环节可在 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 来源无关的摄入架构：每平台一个适配器，共享后续流水线
- 非破坏性敏感数据扫描（邮箱/银行卡/IP/密钥等）并输出审计报告
- 可选本地 LLM 质量审计与上下文 PII 标记，经 OpenAI 兼容 API 接入
- 回复演练与人物访谈生成 persona card 作为系统提示

## 适用场景

- 用自己的聊天导出微调一个模仿本人文风的本地模型
- 多平台聊天记录合并为一份训练数据集
- 训练前对聊天数据做敏感信息审计与清理

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L28: Doppelganger fine-tunes large language models (like Qwen) on your own chat conversations, capturing how *you* write
> L56: |**ShareGPT output**|Emits exactly the format LLaMA-Factory consumes for SFT, with loss masked to your own turns.|
> L57: |**LoRA fine-tuning**|Ready-made train / export / chat configs; swap the base model in one place.|

## 星数曲线

```mermaid
xychart-beta
    title "NotYuSheng/Doppelganger 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-05", "2026-12-12", "2026-12-21"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-22 16 → 2026-12-21 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `03462520e5a7` · [字段定义](../../DATASET.md)*
