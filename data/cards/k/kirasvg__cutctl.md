# kirasvg/cutctl

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/kirasvg/cutctl) · [官网](https://kirasvg.github.io/cutctl/) · 个人维护

**本地视频剪辑引擎兼 MCP server，让 AI agent 生成与渲染视频**

cutctl 在本地运行，agent 写入 JSON 时间线，cutctl 确定性渲染视频，无需打开剪辑软件或联网。因 agent 无法直接观看视频，cutctl 提供 shots、运动、响度、转录与 contact sheet 等测量数据；内置 critic 在交付前检查导出结果（闪烁、对比度、响度等），编辑支持修订检查与字节级撤销。需 Python 3.9+ 与 FFmpeg，部分人物抠像和语音识别功能仅限 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP server 形式提供 14 个核心工具，可扩展至 58 个
- guarded edits：每次修改校验修订并记录日志，undo 恢复精确字节
- critic 按 WCAG 2.3.1 等指标检查渲染结果
- 支持 OpenTimelineIO 交接至 DaVinci Resolve

## 适用场景

- 让 Claude Code 等 coding agent 执行本地视频剪辑
- 长视频批量切出竖屏 shorts
- 双机位播客自动同步剪辑
- 将 agent 生成的剪辑交接给 DaVinci Resolve 精修

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: cutctl is a local video editing engine and MCP server for AI agents. The agent writes the
> L23: claude mcp add cutctl -- uvx cutctl mcp --workspace ~/my-project
> L47: - **A small default tool list.** `cutctl mcp` lists 14 core tools, about 7 KB of schema.

## 星数曲线

```mermaid
xychart-beta
    title "kirasvg/cutctl 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-26"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-13 5 → 2026-12-26 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `632ce25e852b` · [字段定义](../../DATASET.md)*
