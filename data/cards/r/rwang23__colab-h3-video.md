# rwang23/colab-h3-video

⭐ 4 · Jupyter Notebook · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/rwang23/colab-h3-video) · 个人维护 · 中文 README

**在 Google Colab 用 MiniMax H3 免费生成商品广告视频**

提供 Colab 笔记本、关键帧写作指南与 Agent Skill 三部分：输入每镜头 1-2 张商品关键帧图，输出 1080×1920、30 fps、带环境声的 5 秒竖屏视频片段。流程为生成首尾帧、运行 MiniMax H3 出片，再用 SeedVR2 超分与 RIFE 补帧达到投放规格。依托 Google AI Pro/Ultra 会员自带的 Colab 算力单元计费，含显存不足中断、自动断开等额度保护；也支持由 Claude Code 等 agent 通过 SKILL.md 自动写分镜并操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 关键帧→视频→超分补帧→成片的完整流水线（1080×1920、30 fps）
- 自带 Agent Skill（SKILL.md、提示词模板、13 条测试用例）可被 Claude Code/Codex 调用
- 显存不足即停、关键帧前置校验、单元格 7 断开运行时等额度保护
- 附带手冲咖啡具示例关键帧与逐镜头费用参考表

## 适用场景

- 为独立站商品制作竖屏信息流广告素材
- 用会员自带的 Colab 算力额度低成本批量出片
- 让 Claude Code 类代理代写分镜与提示词并跑通全流程

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **开了 Gemini 会员（Google AI Pro / Ultra），你每个月就有一段 Google 显卡时间。这个仓库把它变成商品广告视频的流水线：几张商品图进去，1080×1920、30 fps、带环境声的广告素材出来，除
> L20: - **交给 AI 也行。** 自带一个 Agent Skill，Claude Code、Codex 这类代理能替你写分镜、关键帧和视频提示词，算好预算，再带你出片。下面有直接复制的提示词。
> L118: skill/colab-h3-video/                 Agent Skill（SKILL.md，提示词模板，交接说明，13 条测试用例）

## 星数曲线

```mermaid
xychart-beta
    title "rwang23/colab-h3-video 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-06 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `266b644db943` · [字段定义](../../DATASET.md)*
