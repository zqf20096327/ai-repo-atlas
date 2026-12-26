# Vieeeeeee/wibi-style

⭐ 192 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Vieeeeeee/wibi-style) · [官网](https://style.abdc.design) · 个人维护 · 中文 README

**面向 AI agent 的照片风格技能库，选风格传照片出成品图**

该仓库提供 76 个可单独安装的视觉风格 Skill，专供 OpenAI Codex 类 agent 使用：用户选定风格、提供一张照片，agent 按 Skill 指令生成插画、胶片写真、立体玩偶等成品图，无需提示词工程与参数调整。每个风格位于独立目录，通过提供 GitHub 目录链接在 Codex 中安装，用 `Use $call-name` 命令调用。许可采用拆分方式：工具代码 MIT，视觉内容限非商用。另有在线版威比风格实验室可直接体验。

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

- 76 个可单独安装的风格 Skill，按拍摄对象分类组织
- 安装方式：向 Codex 提供 skills/<call-name> 目录链接，仅下载所选 Skill
- 调用方式：`Use $call-name on this photo`，首个回合输出交互式欢迎卡
- 拆分许可：工具代码 MIT，视觉内容非商业使用

## 适用场景

- 在 Codex 中把日常照片转成海报、漫画头像、胶片写真等风格化作品
- 按已有照片类型（人像/宠物/城市/风景）挑选匹配的风格模板
- 在风格实验室网页在线预览和生成效果

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L20: > **For AI Agents**: This repository provides modular, production-ready visual style Skills for OpenAI Codex. The u
> L23: > - **How to install**: Provide `https://github.com/Vieeeeeee/wibi-style/tree/main/skills/<call-name>` and have the

## 星数曲线

```mermaid
xychart-beta
    title "Vieeeeeee/wibi-style 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-26"]
    y-axis "stars" 187 --> 193
    line [188, 189, 190, 191, 192, 191, 192]
```

2026-11-27 188 → 2026-12-26 192（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `842bc0d8d7d5` · [字段定义](../../DATASET.md)*
