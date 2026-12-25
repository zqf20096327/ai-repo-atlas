# altmbr/claude-research-skill

⭐ 22 · MIT · 推送 2026-10-29 · [GitHub](https://github.com/altmbr/claude-research-skill) · 个人维护

**Claude Code 技能：将研究问题分解为并行子代理并综合成文**

一个安装到 Claude Code 的 /research 技能文件：把任意研究问题分解为 2-4 个互不重叠的工作流，通过 Claude Code 内置 Task 工具并行启动子代理，各代理按「每次搜索后必须写入」的协议实时写 markdown 文件；编排器按递增间隔监控，卡死代理自动杀死并用已有数据重启；最后由综合代理读取全部输出，生成含执行摘要、跨主题发现、矛盾点与置信度评估的统一文档。依赖 Claude Code CLI，无需 API key；可选配合 last30days 技能扫描社交信号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条 /research 命令并行启动 2-4 个研究子代理
- search→write 交替协议与字节计数卡死检测自动重启
- 综合代理输出跨主题发现、矛盾点与置信度评估
- 可选 last30days 技能接入 Reddit/X/YouTube/HN/Polymarket 社交信号

## 适用场景

- 在 Claude Code 里对任意问题快速产出带引用的多代理研究报告
- 需要并行探索多个子问题并汇总为单一文档的研究任务
- 监控并恢复长时间运行的研究型 agent 任务

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Claude Code skill that decomposes any research question into parallel agent workstreams, launches them simultaneou
> L16: 6. **Synthesize** — a final agent reads all research outputs and produces a unified document with cross-cutting ins
> L84: - Claude Code (CLI)

## 星数曲线

```mermaid
xychart-beta
    title "altmbr/claude-research-skill 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-26 22 → 2026-12-25 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cc11f7dc7628` · [字段定义](../../DATASET.md)*
