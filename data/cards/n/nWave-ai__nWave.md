# nWave-ai/nWave

⭐ 645 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/nWave-ai/nWave) · [官网](https://nwave.ai) · 组织维护

**为软件团队提供专家角色与交付工作流的 AI 编码代理框架**

nWave 为软件团队提供专家角色定义与宿主主导的交付流程：nwdes 命令为每个功能构建单一权威交接记录（JSON），并据此渲染简报、角色提示词、输出模式与评审包；编码宿主（Claude Code、Codex、OpenCode、Cursor 等）调用角色并运行模型，根助手负责验证与决策。工作流基于 ATDD/BDD：先编写可执行公开 oracle（RED），实现至通过（GREEN），再经独立评审与源盲检验。支持 Git worktree 并行 lane、按角色选择模型、安装备份与恢复。需 Python 3.11+，支持 Linux/macOS/WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- nwdes 为每个功能生成单一 canonical handoff JSON 并渲染全部交付物
- 支持 7 种编码宿主的安装部署（claude-code/codex/cursor/copilot/omp/devin/opencode）
- DISTILL/DELIVER 双波次工作流：可执行 oracle 先行审批、独立评审、源盲 EXAMINE
- Git worktree lane 支持单机并行功能开发与一键集成

## 适用场景

- 在 AI 编码助手中执行带门禁与独立评审的功能交付流程
- 团队需要每个功能留下结构化交接记录以便恢复与协作
- 同一机器上并行推进多个独立功能分支

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: nWave supplies specialist roles and a host-led delivery workflow for software teams. Its `nwdes` command builds one 
> L37: `--platform` accepts exactly: `auto`, `claude-code`, `opencode`, `codex`, `cursor`, `copilot`, `omp`, `devin`, `all
> L49: Verification depth differs per host, as the table states: container end-to-end install tests exercise a full instal

## 星数曲线

```mermaid
xychart-beta
    title "nWave-ai/nWave 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 635 --> 646
    line [636, 637, 636, 637, 638, 639, 638, 639, 640, 641, 642, 643, 644, 645]
```

2026-11-26 636 → 2026-12-25 645（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c791b20df683` · [字段定义](../../DATASET.md)*
