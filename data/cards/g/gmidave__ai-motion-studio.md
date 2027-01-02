# gmidave/ai-motion-studio

⭐ 759 · Shell · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/gmidave/ai-motion-studio) · [官网](https://x.com/GMIDave) · 个人维护

**为编码代理装配 38 个动效/3D/视频/音频开源工具的控制面板**

以配置与脚本形态存在的工具集：通过 AGENTS.md/CLAUDE.md 路由规则、6 个 skills、模块化安装脚本（8 个 profile，从 3 个核心工具到全量 38 个）、启动模板与流水线脚本，把动效、3D/CAD、AI 视频、Gaussian Splatting、剪辑、字幕、语音等开源工具接入 Codex/Claude Code/Cursor 等编码代理。本仓库脚本为 MIT 许可，上游 38 个工具从官方来源安装、不打包进仓库，README 提示其中多项含非商业或地区限制许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AGENTS.md/CLAUDE.md 代理路由规则按镜头选择引擎
- 模块化安装脚本含 8 个 profile（core/motion/3d/ai-3d/ai-video/editing/audio/all）
- 38 个上游工具从官方源安装，仓库不打包（never vendored）
- 含 Blender MCP 配置支持提示词驱动的 3D 建模与渲染

## 适用场景

- 让编码代理生成动效视频（Remotion/Manim/HyperFrames）
- 为代理接入本地 AI 视频与图像转 3D 生成工具链
- 搭建自动字幕、抠图、母带等视频后期流水线

## 场景标签

`编码 Agent` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L9: Instead of vendoring 38 conflicting, multi-gigabyte repositories (Node, Python, C/C++, Rust, Electron, CUDA, and mix
> L11: - **Agent routing rules** (`AGENTS.md` + `CLAUDE.md`) so your agent picks the right engine for every shot.
> L53: All 38 unique open-source repositories across motion graphics, 3D/CAD, AI video, splatting, editing, and audio. Ful

## 星数曲线

```mermaid
xychart-beta
    title "gmidave/ai-motion-studio 星数(近 14 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 810
    line [48, 170, 214, 388, 434, 485, 547, 590, 627, 660, 698, 715, 741, 741]
```

2026-12-19 48 → 2027-01-02 741（+693）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `246cdcb38046` · [字段定义](../../DATASET.md)*
