# dogukanerguner/vithree

⭐ 15 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/dogukanerguner/vithree) · [官网](https://dogukanerguner.github.io/vithree/) · 个人维护

**用 three.js 代码生成帧精确 3D 视频（mp4 带声音）的工具**

一个基于 three.js 的代码驱动 3D 视频引擎：合成物是从帧号到像素的纯函数，支持 JSON 剧本或纯代码两种写法，内置角色、口型同步、字幕、配乐与音效，通过 WebGL 渲染并用 ffmpeg 合成 mp4。提供 studio 时间轴预览与 CLI 渲染。核心是创意编码工具；AI 相关机制是剧本为纯 JSON 数据，编码 agent（如 Claude Code）可按 AGENTS.md 自写剧本、自查静帧并迭代修正，仓库含一个 agent 生成的示例影片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 合成物为帧号→像素的纯函数，支持任意 seek、多标签页并行渲染与可复现输出
- JSON 剧本描述角色/镜头/对白，内置口型同步、字幕与音效，输出带声音的 mp4
- 提供广告/社媒模板，支持 16:9、1:1、4:5、9:16 多格式重排
- 剧本为纯数据，编码 agent 可依 AGENTS.md 自写并自查渲染静帧

## 适用场景

- 用代码制作三维卡通短片与动态图形
- 从模板生成产品广告和社媒竖版视频
- 让编码 agent 根据文字描述生成并迭代渲染短片
- 程序化生成无资产的山景、城市场景视频

## 场景标签

`代码生成` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L3:  Write three.js. Get a film.
> L50: ## Ask your AI agent for a cartoon
> L86: The script is plain data, so it can be written by hand, generated, or produced by a language model.

## 星数曲线

```mermaid
xychart-beta
    title "dogukanerguner/vithree 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 6 --> 16
    line [7, 10, 13, 14, 15, 15]
```

2026-12-24 7 → 2026-12-29 15（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cac93a5e9e03` · [字段定义](../../DATASET.md)*
