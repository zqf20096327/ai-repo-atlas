# Xmax-AI/FaceNow

⭐ 26 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Xmax-AI/FaceNow) · [官网](https://xmaxai.com/facenow/guide) · 组织维护 · 中文 README

**把 AI 头像实时推送到视频会议与直播的桌面虚拟摄像头**

FaceNow 是一款桌面应用，通过虚拟摄像头将 Xmax AI 生成的实时头像视频流送入视频通话与直播；工作流程为：用 XmaxSDK 从摄像头画面实时生成视频，经虚拟摄像头输出给其他应用，并以虚拟麦克风保持音画同步。用户提供参考图与文本提示即可替换形象。支持 macOS 13+/Windows 11，需登录 Xmax API key，README 未提供安装包下载或源码编译说明，仅给出 setup guide 入口。附道德使用声明，禁止未经同意生成他人肖像及欺骗性内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄像头画面经 XmaxSDK 实时生成头像视频，经虚拟摄像头输出
- 虚拟麦克风保持音画同步
- 兼容支持虚拟摄像头接口的第三方应用（Zoom、Teams、微信等）
- 以参考图与文本提示定制形象

## 适用场景

- 视频会议中以虚拟形象出镜
- 直播中使用 AI 头像替代真人画面
- 基于开源代码扩展自定义用途

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Introducing FaceNow, a desktop app that streams Xmax AI avatars into your video calls and live streams via a virtual
> L13: - Use XmaxSDK to generate video from your camera feed in real time.
> L37: 2. Sign in with your Xmax API key.

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/FaceNow 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 27
    line [9, 19, 23, 24, 22, 24, 25, 26, 26]
```

2026-12-03 9 → 2027-01-01 26（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `184400400be3` · [字段定义](../../DATASET.md)*
