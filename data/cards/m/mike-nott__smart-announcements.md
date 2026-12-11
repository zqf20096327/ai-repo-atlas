# mike-nott/smart-announcements

⭐ 10 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/mike-nott/smart-announcements) · 个人维护

**Home Assistant 智能语音播报集成：按人所在房间自动路由消息**

Home Assistant 自定义集成，通过设备追踪器或房间存在传感器定位人员，将播报消息自动路由到其所在房间的媒体播放器；支持按人配置 TTS 平台、语音、语言（21 种 UI 语言），可选用对话 agent 做消息改写与翻译，并提供备用 agent、音频压低、群组检测、开关控制等机制。安装方式为 HACS 或手动复制组件目录，要求 HA 2024.1+ 且至少一个 TTS 平台。AI 功能为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于房间追踪实体自动定位人员并路由到对应媒体播放器
- 可选对话 agent 做消息增强与翻译，支持自定义提示词模板
- 按人/按群组独立配置 TTS、语音、语言与 AI 设置
- 音频压低：播报时自动降低背景音乐并恢复

## 适用场景

- 家中有人移动时自动在其当前房间播报提醒
- 为家庭成员配置不同语言和语音的个性化播报
- 通过 HA 自动化发送紧急全屋广播

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: A Home Assistant custom integration for intelligent, context-aware voice announcements that automatically route mess
> L41: 6. **Enhances with AI** (optional) for natural, conversational announcements
> L73: - Home Assistant 2024.1+

## 星数曲线

```mermaid
xychart-beta
    title "mike-nott/smart-announcements 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-06 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `857f34fe79ff` · [字段定义](../../DATASET.md)*
