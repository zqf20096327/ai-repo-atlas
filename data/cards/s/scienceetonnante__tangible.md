# scienceetonnante/tangible

⭐ 37 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/scienceetonnante/tangible) · 个人维护

**面向教育创作者：制作带旁白与交互场景的互动课程工具包**

Tangible 是一个开源课程制作工具包，课程由 TypeScript 交互场景、Markdown 旁白脚本与 YAML 配置组成，编译器用 TTS 生成音轨并与场景操作同步；学习者可在浏览器中操作场景、拖动进度并提问（可选 LLM 助手，读课程脚本与场景状态）。基本创作与无声预览只需 Node.js 22、Git 和 pnpm，无需 API key；配音与助手按需配置 FFmpeg、密钥或 hf CLI。课程可发布为 Hugging Face Spaces。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TypeScript 场景 + Markdown 旁白脚本 + @ 指令的场景同步机制
- 无声预览路径无需 FFmpeg、语音模型或 API key
- 支持 Supertonic 离线语音、ElevenLabs 与 HF TTS 端点（Qwen 协议）
- 提供 coding agent 技能 create-tangible-lesson 与 AGENTS.md 辅助创作

## 适用场景

- 制作可拖动进度、可操作场景的科学讲解课程
- 为优化器等抽象概念做交互式演示并配合语音旁白
- 把互动课程一键发布到 Hugging Face Spaces 分享

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: *Tangible* is **an open-source toolkit for creating narrated, interactive lessons**.
> L5: Each lesson combines a scene that learners can manipulate with spoken explanation and synchronized visual changes. L
> L42: This requires no FFmpeg, speech model, or API key.

## 星数曲线

```mermaid
xychart-beta
    title "scienceetonnante/tangible 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-10 37 → 2026-12-11 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ada9b3400ff9` · [字段定义](../../DATASET.md)*
