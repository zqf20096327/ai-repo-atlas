# yes999zc/home-mate

⭐ 130 · Rust · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/yes999zc/home-mate) · [官网](https://mymate.homes) · 个人维护 · 中文 README

**自托管 AI 家庭语音助手核心：音箱/NAS 上运行语音大脑**

以纯 Rust + Vue 3 重写的自托管家庭语音助手核心：可整体运行于 ARM64 智能音箱（Echo Dot 2、LX06）内部，或在 NAS/家庭服务器以 Docker 模式运行并连接多个瘦网关。语音链路包含唤醒词（hm-kws Zipformer、Silero VAD）、流式语音交互、问答与 Home Assistant 闭环控制；长时任务通过 brain.delegate 异步委托给 Hermes/OpenAI 兼容的家庭主脑 Agent。限制：128 MB LX06 模式为实验性且未经硬件验证；全双工仍在开发中。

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

- hm-core 可 100% 运行于 ARM64 音箱内或 NAS Docker 多房间中枢
- 多网关严格隔离：按设备会话隔离、按硬件族 KWS 灵敏度隔离
- 复杂任务异步委托家庭主脑 Agent（Hermes/OpenAI 兼容网关）并语音回调
- 双唤醒词切换：小爱同学原生应答、自定义唤醒词进入 Home Mate

## 适用场景

- 把闲置 Echo Dot 2 或小爱音箱改造成本地语音助手
- NAS 上部署多房间全屋语音中枢并控制 Home Assistant
- 用 Android 手机/平板/86 面板作为语音终端

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11: ## What is Home Mate (XiaoRui / 小瑞)?
> L16:  - Unlike first-generation `rui`, Home Mate compresses the voice runtime (`hm-core` + Vue 3 Web Console `:8930` + `
> L19:  - The edge speaker handles low-latency wake, instant Q&A, music/stories/reminders, and closed-loop Home Assistant 
> L20:  - Complex long-horizon tasks, cross-tool research, briefings, and fleet diagnostics (`skills/home-mate-fleet`) are

## 星数曲线

```mermaid
xychart-beta
    title "yes999zc/home-mate 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 59 --> 136
    line [65, 77, 99, 113, 117, 124, 127, 129, 130]
```

2026-11-26 65 → 2026-12-05 130（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1ed34eb12757` · [字段定义](../../DATASET.md)*
