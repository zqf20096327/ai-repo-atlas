# mia03ther/agent-savepoint

⭐ 4 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mia03ther/agent-savepoint) · [官网](https://linux.do/t/topic/3322666) · 个人维护 · 中文 README

**长任务 Agent 的自动存档读档 CLI：崩溃/限流后可续跑**

一个 Python CLI 工具，在 Agent 长任务的每轮结束、崩溃或限流时自动生成快照，记录目标、计划、涉及文件、决策与未决问题；通过 savepoint verify 对照 git status 与文件系统校验存档是否过期，再以提取式压缩（无 LLM 调用、固定 token 预算）生成 HANDOFF.md 与 handoff.json 两个可提交的便携文件，任何 Agent 可读取并续跑。仅依赖标准库，无服务器、无账号、无厂商 API。面向使用 Claude Code / Codex 等编码 Agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮结束/崩溃/限流时经 hook 或 --auto 自动快照，无需 Agent 主动保存
- savepoint verify 对照 git 与文件系统标记过期声明
- 固定预算提取式压缩，报告丢弃内容与保真度分数
- 输出 HANDOFF.md + handoff.json 便携格式，无服务器无厂商 API

## 适用场景

- 长任务 Agent 崩溃或限流后从存档点继续
- 把任务从 Claude Code 交接给另一个 Agent 续跑
- 将存档文件提交进仓库做任务状态留痕

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L45: - **Auto-snapshots**: a hook (or `--auto`) records goal, plan, files
> L52:  Any agent can read it; no server, no account, no vendor API.
> L80: savepoint/            # the CLI package (stdlib only, no vendor API calls)

## 星数曲线

```mermaid
xychart-beta
    title "mia03ther/agent-savepoint 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0ab82c316fdd` · [字段定义](../../DATASET.md)*
