# linux4life1/front-porch-AI

⭐ 106 · Dart · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/linux4life1/front-porch-AI) · [官网](https://frontporchai.app) · 个人维护

**本地优先的 AI 角色聊天与角色扮演桌面应用**

基于 Flutter 的开源桌面应用（Windows/macOS/Linux），提供角色聊天与角色扮演。核心机制是 Porch Life（Realism Engine）：每条消息影响角色的 bond、trust、mood，带故事时钟、七项需求衰减、每聊天独立的 Journal 与可回滚的 Growth Rings，长程记忆用本地 RAG。内置 KoboldCpp 下载与 GPU 构建选择、本地 TTS（Kokoro/Piper）与语音输入（Whisper）、Image Studio 生图。后端可换 KoboldCpp/oMLX/LM Studio 或远程 API；桌面应用可在局域网向手机分发界面。Stoop 社区中心需账号，其余功能完全离线。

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

- Porch Life 状态引擎：bond/trust/mood、故事时钟、七项需求与可回滚的角色成长
- 本地 RAG 长程记忆、每聊天独立 Journal、群组场景与 Director 模式
- 自动下载 KoboldCpp 并按 GPU（NVIDIA/ROCm/Vulkan/Metal/CPU）选择构建，加载前估算显存占用
- 内置语音（Kokoro/Piper/Whisper 按键说话）与图像生成（A1111/Forge/ComfyUI 等）

## 适用场景

- 本地离线进行 AI 角色聊天与长线角色扮演故事
- 从 Backyard AI/SillyTavern/Chub 导入既有角色卡与设定
- 与角色组成编码团队协作完成代码项目（Waifu Coder）
- 把聊天内容整理成小说并导出 EPUB 或有声书

## 场景标签

`聊天机器人` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L11: Front Porch AI is a free, open-source desktop app (Windows, macOS, Linux) for character chat and roleplay. It runs 
> L80: The app downloads KoboldCpp, picks the right build for your GPU (NVIDIA, AMD ROCm, Vulkan, Metal, or a build for ol
> L105: - **Pictures:** Image Studio drives A1111, Forge, SD.Next, ComfyUI or Draw Things on your machine, or Nano-GPT, Op

## 星数曲线

```mermaid
xychart-beta
    title "linux4life1/front-porch-AI 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 95 --> 107
    line [96, 97, 98, 101, 102, 103, 104, 105, 106, 106]
```

2026-12-02 96 → 2026-12-31 106（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `eb726de3ffa4` · [字段定义](../../DATASET.md)*
