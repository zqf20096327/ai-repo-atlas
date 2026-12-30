# john-rocky/coreai-model-zoo

⭐ 472 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/john-rocky/coreai-model-zoo) · [官网](https://john-rocky.github.io/coreai-model-zoo/) · 个人维护

**苹果 Core AI 端侧模型目录：90+ 可下载模型与转换配方**

面向 iOS/macOS 开发者的社区维护模型目录（非 Apple 官方）：将 90 余个开源模型转换为 Apple Core AI 运行时的 .aimodel 格式，托管于 Hugging Face，覆盖聊天、视觉、语音、图像生成、时序等任务，每个模型附转换配方与与原模型输出的比对验证。提供三种使用途径：CoreAI Zoo 应用内下载运行、通过 CoreAIKit Swift 包按 catalog id 加载、按 PORTING.md 自行移植新模型；另为 Claude Code/Codex CLI/Gemini CLI 提供移植技能插件。运行需 iOS 27/macOS 27 与 Apple silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90+ 已转换并验证的开源模型，按 14 类任务组织（chat/VL/ASR/TTS/检测/图像生成等）
- 每模型附转换配方（recipe）与输出比对验证记录
- CoreAIKit Swift 包按 catalog id 加载模型，含 ChatDemo 示例
- 内置 AGENTS.md 与两个 coding agent 技能：复现已有模型/移植新模型

## 适用场景

- 在 iPhone/Mac 上找可端侧运行的模型并直接下载试用
- 在 Swift 应用中通过 CoreAIKit 集成聊天/语音/视觉模型
- 把新的 Hugging Face 模型移植为 Core AI 格式并验证发布
- 查阅社区设备实测吞吐数据（BENCHMARKS.md）

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L6: Core AI is Apple's on-device ML runtime in iOS 27 / macOS 27 and the successor to Core ML. This repo is a community 
> L31: ## Models
> L53: See MODELS.md for downloads, licenses and measured speeds.

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/coreai-model-zoo 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 465 --> 473
    line [466, 467, 468, 469, 470, 471, 472, 472]
```

2026-12-01 466 → 2026-12-30 472（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `79f02e547baa` · [字段定义](../../DATASET.md)*
