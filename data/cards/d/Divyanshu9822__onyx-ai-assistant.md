# Divyanshu9822/onyx-ai-assistant

⭐ 10 · Python · 推送 2026-12-20 · [GitHub](https://github.com/Divyanshu9822/onyx-ai-assistant) · 个人维护

**面向开发者与普通用户的 Python 虚拟助手：长期记忆、人脸识别、视觉交互**

Python 编写的 AI 虚拟助手，通过持久化记忆存储记住历史交互并识别用户；具备摄像头物体检测与描述、屏幕内容分析、类 Google Lens 搜索以及 GitHub 仓库创建/克隆功能。文本助手在 main 分支，语音对话版在 speech-based-assistant 分支。安装方式为 git clone 后建虚拟环境并 pip 安装依赖。记忆与视觉能力依赖 Gemini/OpenAI、Deepface、Mem0 等外部服务，需要相应 API 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化长期记忆，可记住历史交互并识别用户
- 摄像头物体检测/描述与类 Google Lens 搜索
- 屏幕内容分析，回答可见内容相关问题
- GitHub 集成：创建与克隆仓库

## 适用场景

- 免提方式的编码辅助与问答
- 通过摄像头识别物体并进行视觉搜索
- 需要跨会话记忆的个人助理场景

## 场景标签

`AI 助手` `人脸识别` `目标检测` · 领域:对话与助手

## 证据(README 行号)

> L3: Onyx AI Assistant is an advanced AI-powered virtual assistant capable of long-term memory and real-time interaction 
> L22: - **Long-Term Memory**: Uses persistent memory storage to remember interactions over time.
> L86: - **Gemini and OpenAI**: For graph-based memory and general AI processing.

## 星数曲线

```mermaid
xychart-beta
    title "Divyanshu9822/onyx-ai-assistant 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `25b6174cd589` · [字段定义](../../DATASET.md)*
