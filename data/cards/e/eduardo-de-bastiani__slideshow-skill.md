# eduardo-de-bastiani/slideshow-skill

⭐ 76 · HTML · MIT · 推送 2026-12-21 · [GitHub](https://github.com/eduardo-de-bastiani/slideshow-skill) · 个人维护

**为 AI agent 生成单文件 HTML 幻灯片的技能包**

以 agent skill 形式提供的幻灯片构建工具：用户把笔记、大纲或数据交给已安装该技能的 agent（Claude Code、Codex、Antigravity CLI 等），由 agent 生成可在浏览器离线播放的单文件 HTML 演示文稿。支持键盘/鼠标/翻页器逐步播放的 slide builds、reduced-motion 动效、适配投影仪与宽屏的布局，以及保留手工改动的定向编辑；可选 patch helper 依赖 Python 3.8+。通过 npx skills 命令安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成单文件 HTML 幻灯片，可离线播放
- 支持键盘、鼠标、翻页器逐步播放的 slide builds
- 定向编辑保留用户手工改动，可选 patch helper（Python 3.8+）
- 通过 npx skills 命令安装到 agent

## 适用场景

- 让学生把课程笔记转成课堂演示文稿
- 把季度数据整理成汇报用幻灯片
- 无网络环境下离线演示

## 场景标签

 · 领域:办公/演示工具

## 证据(README 行号)

> L5:  An agent skill for building and editing standalone HTML slide decks. Read the skill
> L11: Install for Claude Code, Codex, Antigravity CLI, or another supported agent.
> L19: Pretty simple. Ask your agent to use Slideshow. If your agent supports skill slash commands, type `/slideshow`.

## 星数曲线

```mermaid
xychart-beta
    title "eduardo-de-bastiani/slideshow-skill 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-25"]
    y-axis "stars" 14 --> 81
    line [19, 38, 43, 51, 59, 65, 74, 75, 76, 76]
```

2026-12-06 19 → 2026-12-25 76（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d68ee6f173ae` · [字段定义](../../DATASET.md)*
