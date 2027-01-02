# john-rocky/coreai-model-zoo

⭐ 472 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/john-rocky/coreai-model-zoo) · [官网](https://john-rocky.github.io/coreai-model-zoo/) · 个人维护

**面向 iOS/macOS 开发者的 Apple Core AI 模型转换目录**

社区维护的 Core AI 模型目录：将 90 多个开源模型转换为 iOS 27 / macOS 27 上 Core AI 运行时可用的 .aimodel 包，从 Hugging Face 下载，附每模型的验证记录与转换配方（PORTING.md、zoo_convert.py / zoo_verify.py）。使用方式包括 CoreAI Zoo 应用直接试用，或在 Swift 应用中通过 CoreAIKit 包按目录 id 加载模型。维护者为个人（MLBoy/Daisuke Majima），声明与 Apple 无隶属关系。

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

- 90+ 个已转换并逐项验证的开源模型，附转换配方
- CoreAIKit Swift 包按目录 id 加载模型，含 ChatDemo、TTS 示例
- 提供面向编码 agent 的两个技能插件与 AGENTS.md
- 社区基准数据收录在 BENCHMARKS.md，可经 app Bench 标签页提交

## 适用场景

- 在 iPhone/Mac 上试用端侧聊天、语音转文字、图像生成等模型
- 在自己的 Swift 应用中集成已验证的 .aimodel 模型
- 按 PORTING.md 将新模型移植到 Core AI 并发布

## 场景标签

`图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L6: Core AI is Apple's on-device ML runtime in iOS 27 / macOS 27 and the successor to Core ML. This repo is a community 
> L18: To use one in your own Swift app, add the package `https://github.com/john-rocky/coreai-kit` in Xcode. CoreAIKit is

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/coreai-model-zoo 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-28", "2027-01-02"]
    y-axis "stars" 467 --> 473
    line [468, 469, 470, 471, 472, 472]
```

2026-12-04 468 → 2027-01-02 472（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b7a47b7f5286` · [字段定义](../../DATASET.md)*
