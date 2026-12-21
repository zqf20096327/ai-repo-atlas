# hoornet/home-mind

⭐ 100 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/hoornet/home-mind) · [官网](https://hoornet.github.io) · 个人维护

**给 Home Assistant 加认知记忆与语音控制的 AI 助手**

面向 Home Assistant 的自托管 AI 助手：通过 HA Assist（Wyoming 协议）接入语音或文本对话，服务端结合 LLM、Shodh Memory（长期记忆）与 HA REST API，实现跨会话记住传感器基线、设备昵称、用户偏好与纠正；可按请求删除指定记忆且先确认。提供楼层/房间索引与设备能力索引注入系统提示，暴露 REST API 与 6 个工具。安装方式为 HA add-on（amd64）或 Docker Compose；依赖外部 LLM API key（Ollama 本地除外）。README 自述处于 early access。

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

- 基于 Shodh Memory 的跨会话长期记忆与按需遗忘（先确认再删除）
- 多 LLM 支持：Anthropic、OpenAI、Ollama 本地推理及 OpenAI 兼容端点
- Home Layout Index 与 Device Capability Index 自动注入系统提示
- 通过 HA Assist 支持 Wyoming 协议语音控制

## 适用场景

- 让家庭助手跨会话记住我的设备昵称和偏好设置
- 用语音查询传感器读数并控制家中设备
- 本地 Ollama 推理实现不依赖云端的私有部署
- 让 AI 记住传感器正常基线并在异常时对比提示

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: AI assistant for Home Assistant with cognitive memory. Adds learning capabilities, persistent memory, and voice cont
> L80: The short path: **HA Assist (voice or text) → Home Mind integration → Home Mind server → LLM + Shodh Memory + HA RE
> L28: - **Multi-LLM support.** Anthropic (Claude), OpenAI, Ollama (local inference), or any OpenAI-compatible endpoint su

## 星数曲线

```mermaid
xychart-beta
    title "hoornet/home-mind 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-21"]
    y-axis "stars" 98 --> 101
    line [99, 100, 100]
```

2026-11-22 99 → 2026-12-21 100（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `15a33a0460e5` · [字段定义](../../DATASET.md)*
