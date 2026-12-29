# grasponcrypto/venice_ai

⭐ 17 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/grasponcrypto/venice_ai) · 个人维护

**Home Assistant 对话代理集成：用 Venice AI 控制智能家居**

面向 Home Assistant 用户的自定义集成，将 Venice AI API 接入 Assist 语音助手管道，实现自然语言控制设备。提供对话代理、AI Task 结构化数据生成、TTS 语音合成、用量 sensor 实体及生成图片 action 等多个接入面。模型列表动态拉取自 Venice，设备控制需选用支持 function calling 的模型；默认关闭 thinking 以加快响应。安装支持 HACS 与手动复制到 custom_components 两种方式，配置需填入 Venice AI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话代理可接入任意 Assist 语音管道，支持自然语言控制设备
- 提供 AI Task、TTS、sensor 等多种 Home Assistant 实体与 action
- 动态拉取 Venice AI 全部文本模型，可选模型与参数（temperature/max tokens/system prompt）
- 内置重试与故障排查表，覆盖 401/429/5xx 等错误场景

## 适用场景

- 用自然语言通过语音助手控制 Home Assistant 设备
- 在仪表盘和自动化中调用 LLM 生成结构化数据
- 为媒体播放器与播报自动化接入 TTS 语音合成
- 统计 token 用量并监控集成运行错误

## 场景标签

`语音 Agent` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L2: Home Assistant Venice AI Conversation Integration
> L61: * **Conversation agent** — A "Venice AI" agent appears in Settings → Voice Assistants → Expose, and can be selected

## 星数曲线

```mermaid
xychart-beta
    title "grasponcrypto/venice_ai 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-19", "2026-12-29"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-30 16 → 2026-12-29 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `05f01bee2190` · [字段定义](../../DATASET.md)*
