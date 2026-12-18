# linux4life1/front-porch-AI

⭐ 103 · Dart · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/linux4life1/front-porch-AI) · [官网](https://frontporchai.app) · 个人维护

**本地优先的角色聊天与 roleplay 桌面应用，内置 Realism Engine**

基于 Flutter 的开源桌面应用，支持 Windows/macOS/Linux，面向角色聊天与 roleplay 用户。核心机制 Porch Life：每条消息由模型判定对好感、信任、心情的影响，故事时钟推进七项需求衰减，每个聊天维护独立 Journal 与长期变化记录，可精确回退。内置本地 RAG 记忆、世界与天气系统、群像场景、聊天转小说导出 EPUB/有声书。默认完全离线，需自行配置 KoboldCpp、oMLX、LM Studio 等后端或远程 API；The Stoop 社区功能需账号且限 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Porch Life：bond/trust/mood 评分、故事时钟、七项需求衰减与可回退的状态变化
- 应用自动下载并管理 KoboldCpp，按 GPU（NVIDIA/AMD ROCm/Vulkan/Metal/旧 CPU）选择构建
- 内置本地 TTS（Kokoro/Piper）与 Whisper 按键说话，图像生成对接 A1111/Forge/ComfyUI 等
- 支持导入 Backyard AI .byaf、SillyTavern、Chub、Risu V2 角色卡

## 适用场景

- 在本地离线运行角色扮演聊天，数据留在自己控制的文件夹
- 经营带状态变化与长期成长的角色故事
- 把聊天内容整理成小说、EPUB 或配音有声书
- 从已停运的 Backyard AI 迁移 .byaf 角色档案

## 场景标签

`聊天机器人` `语音合成` `语音识别` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L11: Front Porch AI is a free, open-source desktop app (Windows, macOS, Linux) for character chat and roleplay. It runs 
> L68: The app downloads KoboldCpp, picks the right build for your GPU (NVIDIA, AMD ROCm, Vulkan, Metal, or a build for ol
> L90: - **Chat:** streamed replies; regenerate, swipe, continue, impersonate, edit, fork; photo attach (vision models, or

## 星数曲线

```mermaid
xychart-beta
    title "linux4life1/front-porch-AI 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 91 --> 104
    line [92, 93, 95, 96, 97, 98, 101, 102, 103, 103]
```

2026-11-19 92 → 2026-12-18 103（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f280279acd81` · [字段定义](../../DATASET.md)*
