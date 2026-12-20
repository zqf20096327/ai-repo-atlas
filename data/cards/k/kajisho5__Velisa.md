# kajisho5/Velisa

⭐ 21 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kajisho5/Velisa) · 个人维护

**给 AI 视频制作技能生态的开放契约与共享执行基础设施层**

定位为 AI 原生视频制作的契约层而非视频生成器：提供能力契约 JSON Schema、参考 Capability registry（冲突检测与三级策略）、一致性检查与 Claude Code 插件市场，让独立 Skills、Providers 与 Agents 把制作意图转为可验证、可复现的项目产物变更。基于对 11 个真实仓库的审计；agent 编排器已实现但未接入 LLM（仅 NullProvider），大部分为架构与文档。安装脚本克隆全部仓库、pip 安装并链接到 Claude Code/Codex，要求 FFmpeg 6.1+ 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 能力契约 JSON Schema 与参考 registry（冲突检测、三级冲突策略）
- 安装脚本一键克隆并 pip 安装 agent 与全部 Skills，链接到 ~/.claude/skills 与 ~/.agents/skills
- 11 个仓库直接源码审计为证据基础，状态表逐项标注 CURRENT/FUTURE
- transcription-skill 使用本地 faster-whisper，无云路径

## 适用场景

- 为独立视频制作 Skills 提供统一契约与能力发现
- 检测生态内重复实现的测量逻辑等结构性问题
- 用 Claude Code/Codex 加载生态技能做视频剪辑、调色、QC 等任务

## 场景标签

 · 领域:视频制作/AI agent 基础设施

## 证据(README 行号)

> L7: An open foundation for AI-native video production — not another AI video generator.
> L24: A set of open contracts and shared execution infrastructure that let independent
> L117: |Capability Contract format|**Implemented** — JSON Schema `registry/capability_contract.schema.json`, read by `reg

## 星数曲线

```mermaid
xychart-beta
    title "kajisho5/Velisa 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 9 --> 22
    line [10, 11, 12, 14, 15, 16, 17, 18, 20, 21, 21]
```

2026-11-21 10 → 2026-12-20 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `274250bd18ba` · [字段定义](../../DATASET.md)*
