# nicremo/dsh-cli

⭐ 51 · JavaScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/nicremo/dsh-cli) · [官网](https://deepseekharnesscli.nicremo.de) · 个人维护

**让编码 Agent 并行调度 DeepSeek Harness 会话的 CLI**

dsh-cli 是一个非官方社区 CLI 工具，作为 Claude Code、Codex、OpenCode、Pi 等 Agent 与 DeepSeek Harness（dsh）之间的驱动层：通过 `dsho research`/`dsho materials` 为每个任务启动一个 worker 并行执行，结果汇总为 INDEX.md；每个命令非交互、立即返回、支持 --json 与稳定退出码，并附带教导 Agent 何时委派任务的 Agent Skill。运行依赖 Node.js ≥22.19 与已安装并登录的 DeepSeek Harness，可选 Python+Playwright 与 ffmpeg 用于截图/滚动视频捕获。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行研究批次：每问题一个 worker，collect 合并为 INDEX.md
- 每个命令非交互、支持 --json 与稳定退出码（0-5），agent-first 设计
- 双后端：DSH web UI 会话（HTTP API）或 headless dsh 进程自动回退
- 自带 Agent Skill，经 dsho setup 安装到 ~/.agents/skills

## 适用场景

- 让编码 Agent 把 10 个研究问题并行分发给 DeepSeek Harness 并汇总结果
- 批量采集文章截图、滚动视频、新闻素材并记录来源与许可
- 通过 web UI 实时查看或接管并行运行的 dsh 会话

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: dsh-cli is **agent first**. Every command is non-interactive, returns at once, prints compact text or `--json`, and
> L45: 3. The runner either creates a session in the running DSH web UI (through its HTTP API) or starts `dsh --profile or

## 星数曲线

```mermaid
xychart-beta
    title "nicremo/dsh-cli 星数(近 13 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-20", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02"]
    y-axis "stars" 16 --> 54
    line [20, 21, 30, 33, 19, 44, 45, 46, 48, 49, 50, 51, 51]
```

2026-10-30 20 → 2026-12-02 51（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `2691492c5607` · [字段定义](../../DATASET.md)*
