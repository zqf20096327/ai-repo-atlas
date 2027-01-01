# Xmax-AI/XmaxSDK-Web

⭐ 76 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-Web) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**给开发者的实时交互式视频生成 JavaScript SDK**

XmaxSDK 是面向 Web 端的 JavaScript SDK，通过 Xmax 模型实现实时交互式视频生成，管线覆盖媒体采集、视频流传输、逐帧生成与端上渲染。官方给出角色替换、虚拟试衣、视频风格重绘、AI 伴侣、Live Photo 五类用例及对应示例。传输层依赖腾讯 TRTC、Agora RTC、火山 VeRTC 等 RTC SDK，媒体存储用腾讯 COS SDK。前置条件包括支持 WebRTC 的浏览器、Node.js 18+ 与 Xmax API key，文档包含短时密钥的认证指引。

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

- 端到端管线：媒体采集、视频流传输、逐帧生成、端上渲染
- 五种实时用例：角色替换、虚拟试衣、视频重绘、AI 伴侣、Live Photo
- 提供 XLab 浏览器示例（摄像头/参考图/触控交互/录制）
- 支持三种 RTC 传输：TRTC、Agora RTC、VeRTC

## 适用场景

- 在直播或摄像头画面中实时替换人物为指定角色
- 为虚拟试衣应用接入实时换装生成
- 按参考图风格对视频流做实时风格化
- 在浏览器中构建可交互的虚拟角色陪伴应用

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: We introduce XmaxSDK, a JavaScript SDK designed for real-time interactive video generation via Xmax models. XmaxSDK 
> L106: - An Xmax API key
> L117: npm install @xmaxai/web-sdk

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-Web 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 70 --> 77
    line [71, 72, 73, 72, 73, 72, 73, 75, 76, 76]
```

2026-12-03 71 → 2027-01-01 76（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7c376e541702` · [字段定义](../../DATASET.md)*
