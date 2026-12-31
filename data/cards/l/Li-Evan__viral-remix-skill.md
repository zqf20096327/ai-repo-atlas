# Li-Evan/viral-remix-skill

⭐ 27 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Li-Evan/viral-remix-skill) · 个人维护 · 中文 README

**给内容创作者的爆款发现与代码复刻 Agent Skills 套件**

包含 viral-finder 与 viral-remix 两个 Skill：上游从跨池检索式中发现候选内容，用滚动中位数先验与藏赞比指标过滤样本，输出标准 remix_brief.json；下游将该交接单或参考图/视频编译为 HTML 模板 + JSON 数据工程或 window.renderAt(t) 确定性帧渲染工程，导出高清 PNG 与 1080p MP4，并附带 DOM 越界体检与抽帧自检返工流程。全部脚本在本机运行，依赖 Python、Playwright/Chromium 与 FFmpeg，需配合 Codex、Claude Code、Cursor 等支持 Agent Skills 的工具驱动。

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

- viral-finder 提供量化筛选（R≥5、藏赞比≥1.5）与三问脱皮，输出 remix_brief.json
- viral-remix 将多页知识卡编译为 HTML 模板 + JSON 数据，改数据即可批量重导出
- UI 动效短片走确定性逐帧渲染，导出 1080p MP4 并强制 ffprobe 验帧
- 100% 本地运行，渲染期阻断非本地外网请求，导出时剥离元数据

## 适用场景

- 给自己的账号批量复刻高收藏知识卡并快速改版配色文案
- 把参考 UI 演示片换成中文产品演示逐帧重制
- 攒某个领域的爆款选题库并过滤假爆款

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: > 开源爆款发现与纯代码复刻 Agent Skills 套件：覆盖「跨池找真爆款 → 量化踢掉假样板 → 三问脱皮 → 纯代码复刻多页图文与 UI 动效短片 → 自动体检返工」全流程。
> L22: - **上游 `viral-finder`** 负责找料、用无未来泄露滚动中位数算 `R ≥ 5` 与 `藏赞比 ≥ 1.5` 踢掉假爆款，过完三问脱皮输出标准 `remix_brief.json`。
> L23: - **下游 `viral-remix`** 接手 `remix_brief.json`（或直接吃参考图/视频），把多页知识卡编译成 HTML 模板 + JSON 数据，把 UI 演示片编译成 `window.renderAt(t

## 星数曲线

```mermaid
xychart-beta
    title "Li-Evan/viral-remix-skill 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 28
    line [10, 24, 25, 26, 27, 27]
```

2026-12-23 10 → 2026-12-31 27（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `c8b04c8e1b06` · [字段定义](../../DATASET.md)*
