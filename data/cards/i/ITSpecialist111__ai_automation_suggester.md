# ITSpecialist111/ai_automation_suggester

⭐ 817 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ITSpecialist111/ai_automation_suggester) · 个人维护

**Home Assistant 集成：用 AI 分析设备并生成自动化 YAML 建议**

一个 Home Assistant 自定义集成，扫描用户的实体、设备、区域与既有自动化，构建系统提示后发送给所配置的 AI 提供商，返回可直接粘贴的自动化 YAML 建议。支持云与本地多提供商接入、温度/token 控制、实体与域过滤、随机实体抽样、建议历史存储与复核动作（接受/拒绝/忽略），结果经持久通知与传感器属性呈现，并附仪表盘卡片示例。需 Home Assistant 2024.1+，经 HACS 或手动复制安装，建议不自动实施而由用户确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描实体/设备/区域/既有自动化并生成可粘贴 YAML 建议
- 多提供商接入：OpenAI、Anthropic、Google、Groq、Ollama、LiteLLM 等及 OpenAI 兼容端点
- 建议历史持久化与接受/拒绝/忽略复核动作
- 随机实体抽样与自定义系统提示/域过滤

## 适用场景

- 为积累大量设备却缺少自动化的 Home Assistant 实例生成自动化方案
- 将自然语言描述的自动化想法转为可用的 YAML
- 在本地 Ollama/LocalAI 环境下基于隐私考虑用本地模型生成建议

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L43: |**3&nbsp;· Provider Call**|Sends the prompt to the AI.|The crafted prompt is sent to your configured AI provider (
> L80: * **Multi-Provider Support:** Connect to OpenAI, OpenAI Azure, Anthropic, Google, Groq, LocalAI, Ollama, Mistral, P

## 星数曲线

```mermaid
xychart-beta
    title "ITSpecialist111/ai_automation_suggester 星数(近 14 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 806 --> 818
    line [807, 810, 811, 812, 811, 812, 811, 813, 814, 815, 814, 816, 817, 817]
```

2026-11-12 807 → 2026-12-11 817（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9b8972eba496` · [字段定义](../../DATASET.md)*
