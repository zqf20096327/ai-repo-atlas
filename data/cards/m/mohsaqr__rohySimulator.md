# mohsaqr/rohySimulator

⭐ 14 · JavaScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/mohsaqr/rohySimulator) · [官网](https://saqr.me/rohy/) · 个人维护

**AI 虚拟病人模拟平台，供临床与医学教育使用**

面向医学教育机构与教师/学员的虚拟病人仿真平台：提供文本与语音对话的 AI 病人及多角色（护士/顾问/家属）交互、动态生命体征监护、结构化查体、检验与影像医嘱流程、治疗干预、十二导联 ECG/PACS/数字病理工作站、病例复盘与学习分析。技术栈为 React/Vite 前端、Express/SQLite 服务端，对话可接托管或本地 LLM 端点，语音支持 Kokoro/Piper/Google/OpenAI。部署提供本地安装器、systemd 与 Docker Compose 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式 AI 病人与多临床角色交互，保留操作时序与上下文
- 十二导联 ECG、PACS DICOM 阅片与数字病理三个专用工作站
- 多模态学习分析：表情/注视估计、动作序列、转移网络与学习者聚类
- 支持托管或本地 LLM 端点（OpenAI 兼容），界面支持 8 种语言

## 适用场景

- 医学生练习问诊、查体、开检查并做出临床决策
- 教师创建病例与课程并回看学员操作序列
- 复盘环节中与讨论者角色反思诊疗过程
- 研究学习者行为模式与跨会话比较分析

## 场景标签

`多模态` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Rohy is an AI-enabled virtual patient simulation platform. It combines conversational virtual patients, physiologica
> L29: Conversation can use hosted or local LLM endpoints. Speech supports Kokoro, Piper, Google and OpenAI providers. The

## 星数曲线

```mermaid
xychart-beta
    title "mohsaqr/rohySimulator 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-26"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-19 13 → 2026-12-26 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8acb62af0b84` · [字段定义](../../DATASET.md)*
