# Xmax-AI/XmaxSDK-Web

⭐ 71 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-Web) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**面向开发者的实时交互式视频生成 JavaScript SDK**

XmaxSDK 是连接 Xmax 视频生成模型的 JavaScript SDK（ES2020），覆盖媒体采集、视频流传输、逐帧生成与端侧渲染的端到端流程。开发者通过 API key 接入后，可用提示词与参考图驱动摄像头画面的实时生成。支持 1080p 实时输出、毫秒级交互反馈，提供可选的 React 组件包与浏览器分发版，依赖 TRTC/Agora/VeRTC 等 RTC SDK 作为传输层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端流程：媒体采集→视频流→逐帧生成→端侧渲染
- 提供角色替换、虚拟试衣、视频重风格化、AI 伙伴、Live Photo 等用例
- 支持 1080p 实时生成，可选 React 组件包与免构建浏览器分发版
- 会话心跳机制自动上报生成启动时长，用于过期与计费判定

## 适用场景

- 在直播/摄像头画面中实时替换人物角色或服装
- 用参考图对视频做风格化重绘
- 向摄像头画面叠加可交互的虚拟角色
- 通过手势轨迹让静态图片中的角色动起来

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: We introduce XmaxSDK, a JavaScript SDK designed for real-time interactive video generation via Xmax models. XmaxSDK 
> L106: - An Xmax API key

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-Web 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-29"]
    y-axis "stars" 60 --> 72
    line [63, 65, 64, 65, 66, 61, 67, 68, 69, 70, 71, 71]
```

2026-10-27 63 → 2026-11-29 71（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9f17483b4ecd` · [字段定义](../../DATASET.md)*
