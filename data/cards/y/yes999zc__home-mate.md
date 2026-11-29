# yes999zc/home-mate

⭐ 113 · Rust · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/yes999zc/home-mate) · [官网](https://mymate.homes) · 个人维护 · 中文 README

**自托管 AI 家庭语音伴侣：把语音大脑装进智能音箱/NAS**

纯 Rust + Vue 3 实现的家庭语音助手核心（hm-core）：可在 ARM64 智能音箱（Echo Dot 2、小米 LX06）上 100% 本地运行语音运行时，也可在 NAS/家庭服务器以 Docker 模式作为多房间中枢，管理多种网关设备。提供唤醒词（Zipformer KWS + Silero VAD）、本地问答、音乐/提醒、Home Assistant 闭环控制（执行后强制语音回读），并把长时任务异步委派给 Hermes/OpenAI 兼容的家庭主脑 Agent。面向希望自托管家庭语音入口的个人与研究者；README 声明第三方音箱适配仅供研究与个人非商业实验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- hm-core 可 100% 运行于 ARM64 音箱内（256 MB LX06 全量 / 128 MB 瘦网关自适应）
- 单核心同时管理多个异构网关，按设备隔离会话与唤醒灵敏度
- Home Assistant 闭环控制并强制执行后状态语音回读
- 复杂任务异步委派给家庭主脑 Agent（Hermes / OpenAI 兼容网关），不阻塞日常语音对话

## 适用场景

- 把 Echo Dot 2 或小米 LX06 改造为本地语音助手终端
- 在 NAS 上跑 Docker 中枢，让全屋安卓设备/壁挂面板变语音入口
- 通过语音闭环控制 Home Assistant 设备并回读执行结果
- 分房间部署多房间语音助手与对话隔离

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L16:  - Unlike first-generation `rui`, Home Mate compresses the voice runtime (`hm-core` + Vue 3 Web Console `:8930` + `
> L19:  - The edge speaker handles low-latency wake, instant Q&A, music/stories/reminders, and closed-loop Home Assistant 
> L120:  5. LLM, ASR, TTS &amp; Master Brain (<code>/services</code>) Primary/fallback LLMs (DeepSeek / GLM / OpenAI), Qwe

## 星数曲线

```mermaid
xychart-beta
    title "yes999zc/home-mate 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 61 --> 117
    line [65, 77, 99, 113]
```

2026-11-26 65 → 2026-11-29 113（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d9da0b96e585` · [字段定义](../../DATASET.md)*
