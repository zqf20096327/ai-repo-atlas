# galacean/kiwi-beat

⭐ 9 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/galacean/kiwi-beat) · [官网](https://galacean.github.io/kiwi-beat/) · 组织维护 · 中文 README

**AI 动效 agent：把提示词与图片转成可编辑 Lottie/Galacean 动画**

提供 Python CLI 与 coding agent 技能两种形态：将自然语言与用户图层图片（或单张图自动拆层）生成可编辑的运动动画 DSL，绑定粒子预设后经 Design Bridge 转换为 Lottie 与 Galacean Effects JSONScene。内置九种 2.5D 粒子预设，DSL 校验与自动修复循环贯穿生成流程。使用方式一为复制技能到 Claude Code/Codex 等 agent 目录（无需额外模型 key），二为自配 OpenAI 兼容 API 端点运行 CLI。需 Python 3.9+ 与 Node.js 20.19+，MIT 许可，由 Ant Group 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张静态图经 ming/gemini 等 splitter 自动拆层后驱动动画
- kiwibeat generate 提供生成-校验-自修复的端到端循环
- 九种内置 2.5D 粒子预设（bubbles/sparkle_burst/golden_rain 等）
- 导出 Lottie 与 Galacean Effects JSONScene 双格式

## 适用场景

- 从运营海报或产品图生成可编辑的动效横幅
- 为活动弹窗添加粒子庆祝动画并导出给前端播放
- 在 coding agent 中用自然语言编排多图层动画

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: KiwiBeat is an AI motion-graphics agent (Python CLI and Agent Skill) for generating, validating, and editing
> L44: kiwibeat generate --request examples/particles/celebration-gift/request.json --out out/gift # Generate & validate D
> L111: |`kiwibeat convert`|Convert validated DSL into Lottie, Galacean Effects JSONScene, and a standalone browser previe

## 星数曲线

```mermaid
xychart-beta
    title "galacean/kiwi-beat 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 10
    line [3, 9, 9]
```

2026-12-23 3 → 2026-12-26 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3016ab4edd28` · [字段定义](../../DATASET.md)*
