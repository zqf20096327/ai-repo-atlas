# FURUYAN1234/nano-banana-pro

⭐ 26 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/FURUYAN1234/nano-banana-pro) · [官网](https://furuyan1234.github.io/nano-banana-pro/) · 个人维护

**调用 Gemini/OpenAI API 的自律式 AI 四格漫画制作系统**

面向漫画作者的制作与演出辅助系统：输入角色参照图或文字设定与题材后，按 STEP1–STEP4 流程生成台本、演技、镜头指示与图像指令，最终产出 4–8 格彩色或黑白漫画页并保存 PNG+JSON。支持全自动连续生成与逐环节人工确认编辑，强制人物参照校验以保持角色一致性。提供公开网页 demo（单页制作）与 Windows 本地应用 ZIP（含本地 MCP 服务器，支持多页制作），API 生成需自备 Gemini/OpenAI 密钥并承担外部费用。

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

- STEP1–4 流程：人物设定→台本→指示构建→图像生成，各步可编辑
- MCP 兼容：制作 AI 可复用同一引擎跨页继承角色/道具/背景生成多页作品
- 人物参照校验机制：无注册人物时阻止背景生成并拦截无效输入
- 可选单体或五应用联动制作技能（含 Story Maker/Character Maker 协作）

## 适用场景

- 给角色设定图和题材，自动生成完整四格漫画页
- 逐环节审核并修改台本、镜头与最终提示词后再出图
- 通过 MCP 让外部制作 AI 批量产出多页漫画作品

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: An AI-assisted manga production and direction system that turns character references and a topic into a scenario, a
> L15: OpenAI and Gemini support free page composition with four to eight panels in color or monochrome. Full-auto can con
> L9: MCP-compatible production AI can use this same manga engine to create multipage works in color or monochrome, carry 

## 星数曲线

```mermaid
xychart-beta
    title "FURUYAN1234/nano-banana-pro 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-26"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 26, 26]
```

2026-11-27 22 → 2026-12-26 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ddb504062fff` · [字段定义](../../DATASET.md)*
