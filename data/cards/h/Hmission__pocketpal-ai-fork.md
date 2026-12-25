# Hmission/pocketpal-ai-fork

⭐ 20 · C++ · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Hmission/pocketpal-ai-fork) · 个人维护 · 中文 README

**手机端离线 AI 伙伴应用：聊天、生图、语音、绘本与冒险**

基于 PocketPal AI 二次开发的 React Native 应用，将多种 AI 能力全部在设备本地运行：GGUF 大模型聊天、端侧文生图与图像编辑（DreamLite / SD3.5 / Z-Image，ONNX Runtime）、RealESRGAN 4× 超分、离线语音转写（SenseVoice）与语音合成（Kokoro 等）、以及从 AIOS 裁剪的工具调用智能体框架。定位为「数字生命玩具」而非生产力工具。README 花大量篇幅记录真机踩坑与 OpenCL/Vulkan 内核优化数据，源码构建需 yarn + Gradle/Xcode。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完全离线运行：聊天、生图、语音均在设备本地，无服务器无上传
- 端侧生图支持 DreamLite / SD3.5 / Z-Image，并内置模型下载与断点续传
- 离线语音全链路：SenseVoice 转写 + Kokoro/Supertonic/系统音色合成
- 从 AIOS 裁剪的端侧智能体工具调用栈与上下文压缩治理

## 适用场景

- 在手机上离线与本地大模型聊天，对话不上传云端
- 端侧生图与 4× 超分，图片创作不离开设备
- 无网环境使用语音转文字与语音朗读
- 给孩子的离线绘本与冒险玩法（玩具工坊）

## 场景标签

`图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5: **一款住进手机的开源 AI 伙伴——聊天、生图、玩乐、绘本、冒险，多种玩法全部离线运行在您的设备上**
> L7: An open-source AI companion that lives on your phone — chat, image generation, play, picture books and adventures, a
> L28: 项目定位是「好玩的数字生命玩具」，刻意不追求生产力——AI 不一定是工具，也可以是伙伴。

## 星数曲线

```mermaid
xychart-beta
    title "Hmission/pocketpal-ai-fork 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-25"]
    y-axis "stars" 9 --> 21
    line [10, 11, 12, 13, 14, 16, 15, 17, 18, 20]
```

2026-11-26 10 → 2026-12-25 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `50045f3c871e` · [字段定义](../../DATASET.md)*
