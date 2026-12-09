# Vieeeeeee/wibi-style

⭐ 189 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Vieeeeeee/wibi-style) · [官网](https://style.abdc.design) · 个人维护 · 中文 README

**为 Codex Agent 提供的照片转艺术风格技能集**

面向 OpenAI Codex 的可安装视觉风格 Skill 仓库：每个风格为独立目录，Agent 通过安装 URL 按需下载单个 Skill，用户选择风格、提交照片后由 Agent 产出成品设计图，无需提示词工程或参数调节。风格按人像、儿童、合影海报、宠物、通用五类组织，每个条目给出调用名与适配照片建议。工具链 MIT、视觉内容非商业许可；提供在线试用站点与中英文档。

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

- 62 个独立可安装的视觉风格 Skill，按需下载单个目录
- 通过 $call-name 命令在 Codex 任务中调用，首次交互展示欢迎卡
- 按照片类型组织风格索引并给出适用照片建议
- 提供在线试用站点（style.abdc.online）

## 适用场景

- 把自拍或人像照片转成漫画/贴纸/海报风格作品
- 把宠物照片转成简笔画或蜡笔风格图
- 把合影、街拍转成电影质感或游戏封面海报
- 为 Agent 按需安装特定视觉风格能力

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L20: > **For AI Agents**: This repository provides modular, production-ready visual style Skills for OpenAI Codex. The u
> L5:  Pick a style, send a photo, get a finished artwork. No prompt engineering, no parameter tuning.

## 星数曲线

```mermaid
xychart-beta
    title "Vieeeeeee/wibi-style 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-13", "2026-11-21", "2026-11-22", "2026-11-29", "2026-12-09"]
    y-axis "stars" 185 --> 190
    line [186, 187, 188, 189, 188, 189, 189]
```

2026-11-10 186 → 2026-12-09 189（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `dd172d6ab989` · [字段定义](../../DATASET.md)*
