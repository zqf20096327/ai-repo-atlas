# hoornet/home-mind

⭐ 100 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/hoornet/home-mind) · [官网](https://hoornet.github.io) · 个人维护

**给 Home Assistant 加持久记忆与语音控制的 AI 助手**

面向 Home Assistant 的对话式 AI 助手：通过 Shodh Memory 提供跨会话的长期记忆（传感器基线、设备昵称、用户偏好），支持按需遗忘且删除前确认；经 HA Assist（Wyoming 协议）接入语音控制，服务端另暴露完整 REST API。提供 HA add-on 与 Docker Compose 两种部署方式，服务器首次构建需在本机从源码编译。AGPL v3 许可，README 自述处于 early access 阶段，建议仅作便利性使用而非关键依赖。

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

- 跨会话持久记忆：传感器基线、偏好与更正的存储与按需遗忘
- 多 LLM 后端：Anthropic、OpenAI、Ollama 本地推理及 OpenAI 兼容端点
- Home Layout Index 与 Device Capability Index 预扫描注入系统提示
- HA add-on 部署无需长期访问令牌，经 Supervisor 代理认证

## 适用场景

- 在 Home Assistant 中用自然语言查询传感器并控制设备
- 让智能家居助手记住家人偏好与设备昵称
- 通过 HA Assist 语音助手控制家里的灯光和气候设备

## 场景标签

`Agent 记忆` `AI 助手` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: AI assistant for Home Assistant with cognitive memory. Adds learning capabilities, persistent memory, and voice cont
> L80: The short path: **HA Assist (voice or text) → Home Mind integration → Home Mind server → LLM + Shodh Memory + HA RE
> L28: - **Multi-LLM support.** Anthropic (Claude), OpenAI, Ollama (local inference), or any OpenAI-compatible endpoint su

## 星数曲线

```mermaid
xychart-beta
    title "hoornet/home-mind 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-22"]
    y-axis "stars" 98 --> 101
    line [99, 100, 100]
```

2026-11-23 99 → 2026-12-22 100（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `29a0a0ba0e4a` · [字段定义](../../DATASET.md)*
