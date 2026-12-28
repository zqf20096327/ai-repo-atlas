# hoornet/home-mind

⭐ 101 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/hoornet/home-mind) · [官网](https://hoornet.github.io) · 个人维护

**为 Home Assistant 用户提供带持久记忆的 AI 语音/对话助理**

以 Home Assistant add-on 或 Docker Compose 两种方式运行的服务器加 HA 集成，将 HA Assist（Wyoming 协议）的语音/文本输入接到 LLM、Shodh Memory 与 HA REST API。提供跨会话长期记忆（传感器基线、昵称、偏好、纠正）、按请求确认的定向遗忘、楼层/房间索引与灯光能力索引注入系统提示、可自定义人格提示词。需 LLM API key（Ollama 除外），仅支持 amd64，add-on 首次构建需本机编译。项目自述处于 early access，定位为日常便利助手而非可依赖系统。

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

- 跨会话长期记忆与学习（Shodh Memory），拒绝保存密码/PIN 类敏感记忆
- Home Layout Index 与 Device Capability Index 自动注入系统提示，提供空间与设备能力感知
- 多 LLM 支持：Anthropic、OpenAI、Ollama 本地推理及任意 OpenAI 兼容端点
- 通过 HA Assist（Wyoming 协议）接入语音控制

## 适用场景

- 在 Home Assistant 中用语音或文本查询和控制家里的设备
- 让家庭助理记住传感器基线、设备昵称和个人偏好
- 自托管部署，记忆数据留在本地由 HA 备份覆盖

## 场景标签

`AI 助手` `语音 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: AI assistant for Home Assistant with cognitive memory. Adds learning capabilities, persistent memory, and voice cont
> L82: The short path: **HA Assist (voice or text) → Home Mind integration → Home Mind server → LLM + Shodh Memory + HA RE
> L28: - **Multi-LLM support.** Anthropic (Claude), OpenAI, Ollama (local inference), or any OpenAI-compatible endpoint su

## 星数曲线

```mermaid
xychart-beta
    title "hoornet/home-mind 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-26", "2026-12-28"]
    y-axis "stars" 99 --> 102
    line [100, 101, 101]
```

2026-11-29 100 → 2026-12-28 101（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4d2910f79380` · [字段定义](../../DATASET.md)*
