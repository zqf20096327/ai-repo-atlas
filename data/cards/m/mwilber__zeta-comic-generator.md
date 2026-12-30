# mwilber/zeta-comic-generator

⭐ 14 · PHP · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/mwilber/zeta-comic-generator) · [官网](https://comicgenerator.greenzeta.com/) · 个人维护

**AI 生成三格漫画的实验项目，含 MCP 服务器**

用户输入一两句前提描述，GPT 等模型据此生成三格漫画的对话、背景描述与角色动作；背景文本送图像生成器产出背景图，角色动作从预绘制的 Alpha Zeta 角色素材中选取，最终合并为漫画。仓库提供远程 MCP 服务器（无需认证）供 AI 助手调用 generate_comic、save_comic 等 8 个工具，另有 JavaScript 的 ComicRenderer 模块可独立复用。代码定位为示例，不含 PHP/MySQL 服务器搭建说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 生成三格漫画脚本，图像生成器产出背景图，与预绘角色素材合成漫画
- 公开 MCP 服务器提供 8 个工具（生成/浏览/收藏/系列查询），支持 openai/xai/google 三种 workflow
- ComicRenderer、DialogBalloon、CharacterAction 类可独立复制到其他项目使用

## 适用场景

- 通过支持 MCP 的 AI 助手生成并保存三格漫画
- 参考各公共 AI API 的调用方式来构建自己的项目
- 复用 ComicRenderer 模块在网页中渲染漫画分镜

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: Write a sentence or two describing a premise for the comic strip. GPT, and variaous other AI models, take the premi
> L17: Create and browse Zeta comics from an AI assistant by adding a remote MCP (Model Context Protocol) server with the 

## 星数曲线

```mermaid
xychart-beta
    title "mwilber/zeta-comic-generator 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ef65b87b177f` · [字段定义](../../DATASET.md)*
