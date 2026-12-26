# gmidave/ai-motion-studio

⭐ 590 · Shell · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/gmidave/ai-motion-studio) · [官网](https://x.com/GMIDave) · 个人维护

**为编程 Agent 提供 38 个开源动效/3D/音频工具的统一控制面**

该仓库本身不内置引擎，而是为 Codex、Claude Code、Cursor 等编程 Agent 提供一套管理 38 个开源工具的配置层：包含 AGENTS.md/CLAUDE.md 路由规则、6 个技能包、模块化安装器（8 个 profile，可从 3 个核心工具起步）、入门模板与后期流水线脚本。上游工具均从官方源安装而非打包进仓库。仓库自身 MIT 许可，但多个上游工具带非商业或地区限制条款，README 单列商业使用警告。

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

- AGENTS.md/CLAUDE.md Agent 路由规则，按镜头选择引擎
- 模块化安装器提供 8 个 profile，核心 3 件起步
- 覆盖动效、3D/CAD、AI 视频、高斯泼溅、剪辑与语音音频 38 个工具
- Blender MCP 配置支持提示词驱动的建模与渲染

## 适用场景

- 让编程 Agent 按项目需求自动挑选合适的视频/3D/音频引擎
- 从少量核心工具起步逐步搭建动效制作流水线
- 集中查看 38 个工具的许可证与商业使用限制

## 场景标签

`编码 Agent` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L9: Instead of vendoring 38 conflicting, multi-gigabyte repositories (Node, Python, C/C++, Rust, Electron, CUDA, and mix
> L11: - **Agent routing rules** (`AGENTS.md` + `CLAUDE.md`) so your agent picks the right engine for every shot.
> L12: - **6 standalone skills** (`skills/`) covering motion graphics, 3D/CAD, AI video & Gaussian splatting, editing/expo

## 星数曲线

```mermaid
xychart-beta
    title "gmidave/ai-motion-studio 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 644
    line [48, 170, 214, 388, 434, 485, 547, 590]
```

2026-12-19 48 → 2026-12-26 590（+542）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `026dd67a4bb9` · [字段定义](../../DATASET.md)*
