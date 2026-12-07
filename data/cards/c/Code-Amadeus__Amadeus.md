# Code-Amadeus/Amadeus

⭐ 606 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/Code-Amadeus/Amadeus) · 组织维护 · 中文 README

**实时多模态桌面 AI Agent，向常驻 AI OS 界面演进**

以 Electron 桌面应用加本地 Host 后端形式运行的桌面 Agent：将语音对话、虚拟角色演出与任务执行整合到同一界面。Talk/Embody/Act/Control 四个环节构成闭环——可打断的实时语音（独立 ASR、GPT-SoVITS 流式合成、唇同步）、任务委派给注册的 Work Provider 执行、由 Host 统一管理权限、状态、产物与恢复。分 T1-T4 四个安装档位，T1/T2 无需 Torch。0.18 Alpha 为源码预览，AGPL-3.0，角色包、模型权重等第三方资产不含在公共源码中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 可打断实时语音对话：唤醒/ASR/AEC/barge-in，打断覆盖 LLM、TTS 与播放
- 角色演出：字幕、唇同步、表情与场景行为共享一条播放时间线
- Work Provider 委派架构与 Host 权限/产物/恢复控制面
- AUIP 应用会话协议：有界 AppSession 与动作回执

## 适用场景

- 通过语音或文字与桌面 AI 角色实时对话
- 把研究、编码、浏览任务委派给 Agent 并保留接管与恢复控制
- 本地运行语音模型避免数据上传

## 场景标签

`语音 Agent` `多模态` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: Amadeus is a **real-time multimodal desktop agent** that brings voice, character presence, and Agent work into one 
> L35: 3. **Act — delegate real work:** the main role delegates to registered Work Providers instead of receiving every to
> L80: |**Interruptible real-time conversation**|Shared microphone lifecycle, independent Wake / Conversation ASR, two-sta

## 星数曲线

```mermaid
xychart-beta
    title "Code-Amadeus/Amadeus 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 451 --> 620
    line [465, 535, 544, 549, 552, 553, 555, 561, 564, 565, 567, 570, 572, 578, 585, 587, 588, 590, 594, 596, 600, 603, 605, 606]
```

2026-11-07 465 → 2026-12-07 606（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `078dd9eb0b3a` · [字段定义](../../DATASET.md)*
