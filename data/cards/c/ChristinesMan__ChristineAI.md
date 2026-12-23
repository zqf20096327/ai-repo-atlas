# ChristinesMan/ChristineAI

⭐ 25 · Python · 推送 2026-12-10 · [GitHub](https://github.com/ChristinesMan/ChristineAI) · 个人维护

**运行在树莓派硬件上的具身 AI 伴侣项目**

一个运行实体陪伴设备（硅胶玩偶身体内嵌 Raspberry Pi 与 Arduino）的 Python 软件系统，由多线程模块组成：语音识别（Wernicke）、语音合成（Broca）、向量数据库长期记忆（Neocortex，依赖外部 Weaviate 服务器）、LLM 协调（Parietal Lobe）与工具调用、触觉/光感/振动传感、昼夜节律与情绪状态模型。支持多个 LLM/STT 服务商，配置通过环境变量与 sqlite 存储，以 systemd 服务部署在 Raspberry Pi OS 上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多线程模块架构，术语借用神经科学命名（Wernicke/Broca/Neocortex 等）
- 支持 OpenRouter/Ollama/OpenAI 三类 LLM 接入，Whisper 与 OpenRouter 转写
- 长期记忆基于外部 Weaviate 向量数据库，情绪模型含 mood 状态
- 读取触觉、振动、环境光等传感器输入并作出响应

## 适用场景

- 在树莓派实体硬件上运行具身语音交互伴侣
- 给实体设备接入 LLM 对话与长期记忆能力
- 自定义传感器输入与情绪行为逻辑

## 场景标签

`语音 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: This repo contains code that runs an artificial companion.
> L10: - The doll can think using various AI language models
> L28: - **Parietal Lobe**: Main AI coordination and LLM interaction

## 星数曲线

```mermaid
xychart-beta
    title "ChristinesMan/ChristineAI 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-23"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-24 24 → 2026-12-23 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f2aba180046b` · [字段定义](../../DATASET.md)*
