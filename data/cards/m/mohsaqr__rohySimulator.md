# mohsaqr/rohySimulator

⭐ 14 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/mohsaqr/rohySimulator) · [官网](https://saqr.me/rohy/) · 个人维护

**医学教育的 LLM 虚拟病人模拟器，供临床问诊训练**

部署在机构自有服务器上的虚拟病人模拟平台：语言模型扮演病人，学员以文字或语音问诊、查体、开检查、治疗，病情随处置按场景演变，事后进行结构化反思。内置生命体征监护、十二导联 ECG、PACS 影像、数字病理工作站，并以录像式记录支持学习分析（动作序列、转移网络、学习者聚类）与可选的浏览器端表情/注视感知。面向医学生、教育者与研究者。需先配置 LLM 提供方，否则病人无法对话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语言模型驱动的对话式虚拟病人，支持文字与语音
- 生命体征监护、ECG、PACS（DICOM）、数字病理多工作站集成
- 每次动作按时间/房间/病例/学员记录，支持学习分析
- 可选浏览器端表情、效价、唤醒度与注视估计（需知情同意）

## 适用场景

- 医学院学员完整练习病史采集、查体、检查与治疗
- 教育者编写病例场景并按课程、班级组织教学
- 研究者基于会话记录研究临床推理模式

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **Rohy is a virtual patient simulator for the learning and study of clinical reasoning.** A patient simulated by a l
> L25: 2. In the **Platform setup** wizard, complete the **AI engine** step: choose an LLM provider (OpenAI, Anthropic, Op

## 星数曲线

```mermaid
xychart-beta
    title "mohsaqr/rohySimulator 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-19 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c3441d38c8a6` · [字段定义](../../DATASET.md)*
