# MadeAgents/mobile-use

⭐ 284 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/MadeAgents/mobile-use) · [官网](https://arxiv.org/abs/2507.16853) · 组织维护 · 中文 README

**用多模态 LLM 自动操控安卓手机完成任务的 GUI Agent**

通过 ADB 控制真实安卓设备的开源移动 GUI Agent：接收用户任务描述后，用多模态 VLM 解析屏幕截图与 GUI 布局，结合层级反思、主动探索与多智能体框架（规划/反思/记忆/进度机制）执行多步长程任务。提供 WebUI 与 Python API 两种使用方式，内置 AndroidWorld 与 AndroidLab 基准评测流程，支持远程 ADB 设备与多设备指定序列号。需要自备 VLM 的 Base URL 与 API Key，操作由 Agent 自主决策、存在误操作风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截图驱动的 GUI 元素识别与任务自动分解执行
- 层级反思与多智能体框架（规划/反思/记忆/进度）
- 支持 AndroidWorld（截图类方案 75% 成功率）与 AndroidLab 评测
- WebUI 与 Python API 双使用方式，可配置 ADB 远程与多设备

## 适用场景

- 让 AI 替我在美团、瑞幸等 App 里完成点单等日常操作
- 跨多个 App 的长链任务自动化，如截图后发小红书
- 在 AndroidWorld/AndroidLab 上评测移动 GUI Agent 方案

## 场景标签

`多智能体` `GUI 自动化` `模型评测` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L3: MobileUse is an open-source mobile GUI agent that controls real Android devices through ADB. It uses multimodal LLMs
> L33: - **Auto-operating the phone**: Automatically operate the UI to complete tasks based on user input descriptions.
> L93: Click VLM Configuration to set the Base URL and API Key of the multimodal large language model. It is recommended t

## 星数曲线

```mermaid
xychart-beta
    title "MadeAgents/mobile-use 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 273 --> 285
    line [274, 276, 277, 278, 281, 282, 281, 283, 284, 284]
```

2026-11-25 274 → 2026-12-24 284（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `04fe0027e135` · [字段定义](../../DATASET.md)*
