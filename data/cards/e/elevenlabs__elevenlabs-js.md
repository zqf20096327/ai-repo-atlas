# elevenlabs/elevenlabs-js

⭐ 457 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/elevenlabs/elevenlabs-js) · [官网](https://elevenlabs.io) · 组织维护

**Node 开发者接入 ElevenLabs 语音 API 的官方 SDK**

ElevenLabs 官方 Node.js SDK：封装文本转语音、语音转文本（Scribe v2）、音乐生成（Eleven Music）等模型调用，提供实时音频流式输出、语音列表查询；支持 Speech Engine 搭建语音对话代理（可对接自定义 LLM，示例使用 OpenAI）；提供 Workflow/Tool/Agent 的链式代码化定义、校验与 git 存储（兼容 ElevenLabs CLI 项目格式），以及 OIDC 工作负载身份联邦认证。播放音频需本机安装 MPV 与 ffmpeg。另有 @elevenlabs/client 与 @elevenlabs/react 分别面向浏览器与 React。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 TTS、语音转文本、音乐生成等 ElevenLabs 模型调用与实时流式输出
- Speech Engine：WebSocket 语音代理服务器，可接自定义 LLM（示例用 OpenAI）
- Workflow/Tool/Agent 链式代码化定义，含 build() 校验与 CLI 项目格式互通
- 支持 OIDC 工作负载身份联邦，替代静态 API key

## 适用场景

- 在 Node 应用中调用 ElevenLabs 生成语音与实时音频流
- 用 Speech Engine 为已有聊天代理添加语音能力
- 以代码方式定义并版本化管理对话代理与工具配置

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L12: The official Node SDK for ElevenLabs. ElevenLabs brings the most compelling, rich and lifelike voices to creators a
> L93: Speech Engine lets you build voice-powered AI agents with a custom LLM or add voice to your existing chat agent. Th

## 星数曲线

```mermaid
xychart-beta
    title "elevenlabs/elevenlabs-js 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-12-03", "2026-12-13"]
    y-axis "stars" 451 --> 458
    line [452, 453, 454, 456, 455, 456, 457, 457]
```

2026-11-14 452 → 2026-12-13 457（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `4aca53bf6c43` · [字段定义](../../DATASET.md)*
