# Orenda-Project/rumi-platform

⭐ 26 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Orenda-Project/rumi-platform) · [官网](https://hellorumi.ai) · 组织维护

**基于 WhatsApp 的开源 AI 教学助手：面向教师提供课程教练与阅读测评**

Rumi 运行在 WhatsApp 上，为缺乏培训资源的教师提供课堂教练服务：教师发送课堂录音后生成框架化评分报告与反思对话，从语音笔记测评儿童朗读的流利度与理解力，并根据主题或教材照片生成教案 PDF、测验与作业。支持文本、STT/TTS 全链路 15 种语言，还可接入 Slack、Discord、Matrix。部署需 Node.js 22+、数据库、Redis、OpenRouter key 和两个 WhatsApp 号码，提供 rumi CLI 与浏览器安装向导。仓库内置 agent 技能与 CI 密钥扫描，供编码 agent 协助部署与定制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 课堂录音→评分报告与反思对话，阅读语音测评输出流利度/准确度/发音/理解力
- 15 种语言覆盖文本、STT 转写与 TTS 语音回复，含巴基斯坦区域语言（MMS-ASR 转写）
- 890 个课程视频、10,929 道题目的内容库一键导入
- 仓库按 agent-native 布局，含 CLAUDE.md/AGENTS.md 与 19 个技能，支持编码 agent 部署定制

## 适用场景

- 教师通过 WhatsApp 在课后获得课堂反思教练与改进建议
- 用语音笔记对学生做朗读流利度与理解力测评
- 按主题或教材照片生成本地化教案与测验
- NGO/学校网络自托管部署并按区域配置语言与课程内容

## 场景标签

`聊天机器人` `语音识别` `语音合成` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L23: **Rumi gives every teacher a coach in their pocket.** On WhatsApp, the app teachers already have, it coaches
> L43: |**Open source, no lock-in**|Any ministry, NGO or school network can run its own, with their frameworks, languages 
> L257: |AI|OpenRouter (any model); Gemini for vision|

## 星数曲线

```mermaid
xychart-beta
    title "Orenda-Project/rumi-platform 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-26", "2027-01-01"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-03 25 → 2027-01-01 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7e2cb44f231b` · [字段定义](../../DATASET.md)*
