# hoornet/home-mind

⭐ 100 · TypeScript · AGPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/hoornet/home-mind) · [官网](https://hoornet.github.io) · 个人维护

**给 Home Assistant 加持久记忆与语音控制的 AI 助手**

面向 Home Assistant 的自托管 AI 助手，通过 HA Assist（Wyoming 协议）接入语音与文本对话，经集成→服务器→LLM+Shodh Memory+HA REST API 的链路控制设备。核心机制是认知记忆：跨会话记住传感器基线、设备昵称、用户偏好与纠正，支持按需遗忘（先引用原文再确认删除）。启动时构建 Home Layout Index 与 Device Capability Index 注入提示词。提供 HA add-on 与 Docker Compose 两种部署方式，服务器首次构建需在本机从源码编译。声明处于 early access，定位为便利助手而非可依赖组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 认知记忆支持语义检索与自然衰减，可跨会话记住传感器基线与偏好
- 多 LLM 支持：Anthropic、OpenAI、Ollama 本地推理及 OpenAI 兼容端点（如 Gemini）
- Home Layout Index 与 Device Capability Index 自动注入楼层/设备能力信息
- 按需遗忘前先引用确切记忆并等待确认，多匹配时不删除

## 适用场景

- 让智能家居助手记住我对设备的称呼和纠正
- 用语音通过 HA Assist 查询传感器并控制设备
- 本地 Ollama 推理实现隐私优先的自托管对话

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L8: AI assistant for Home Assistant with cognitive memory. Adds learning capabilities, persistent memory, and voice cont
> L80: The short path: **HA Assist (voice or text) → Home Mind integration → Home Mind server → LLM + Shodh Memory + HA RE

## 星数曲线

```mermaid
xychart-beta
    title "hoornet/home-mind 星数(近 7 点)"
    x-axis ["2026-10-26", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-26", "2026-11-28"]
    y-axis "stars" 96 --> 101
    line [97, 98, 97, 98, 99, 100, 100]
```

2026-10-26 97 → 2026-11-28 100（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `771fb18fcfea` · [字段定义](../../DATASET.md)*
