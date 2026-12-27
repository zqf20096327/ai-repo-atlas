# john-rocky/coreai-model-zoo

⭐ 471 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/john-rocky/coreai-model-zoo) · [官网](https://john-rocky.github.io/coreai-model-zoo/) · 个人维护

**为 iOS/macOS 开发者提供 Core AI 端侧模型目录与转换配方**

面向 Apple Core AI 运行时（iOS 27/macOS 27，Core ML 后继者）的社区模型目录，收录 90+ 个转换为 .aimodel 的开源模型，覆盖聊天、视觉语言、语音识别、TTS、图像生成、时间序列等任务；每个模型附验证记录与转换配方，经 Hugging Face 下载，可用 CoreAI Zoo 应用试用，或经 CoreAIKit Swift 包按目录 id 加载集成。另为编程 agent 提供重建/移植模型的插件技能。声明非 Apple 官方项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90+ 转换模型按任务分类，每个附验证记录与转换配方
- CoreAIKit Swift 包支持按目录 id 加载模型
- coreai-torch 导出 .aimodel，运行于 GPU 或 Neural Engine
- 提供 Claude Code/Codex CLI/Gemini CLI 的插件技能用于重建或移植模型

## 适用场景

- 在 iPhone/Mac Swift 应用中集成端侧聊天、语音识别或图像生成模型
- 将新的 Hugging Face 模型移植为 Core AI .aimodel 并发布
- 参考各设备的实测基准选择适配 Apple 芯片的模型

## 场景标签

`图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L6: Core AI is Apple's on-device ML runtime in iOS 27 / macOS 27 and the successor to Core ML. This repo is a community 
> L18: To use one in your own Swift app, add the package `https://github.com/john-rocky/coreai-kit` in Xcode. CoreAIKit is
> L51: See MODELS.md for downloads, licenses and measured speeds.

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/coreai-model-zoo 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-27"]
    y-axis "stars" 465 --> 472
    line [467, 466, 467, 468, 469, 470, 471, 471]
```

2026-11-28 467 → 2026-12-27 471（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `069f2343948a` · [字段定义](../../DATASET.md)*
