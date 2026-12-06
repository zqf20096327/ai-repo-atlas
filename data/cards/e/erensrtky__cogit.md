# erensrtky/cogit

⭐ 224 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/erensrtky/cogit) · [官网](https://www.npmjs.com/package/@cogit/cli) · 个人维护

**为 AI 编码代理的每次决策留存意图记录并关联到代码提交**

以插件形式运行在 Claude Code / Codex CLI 中，通过 hooks 在编码过程中记录用户与代理的每条消息为 thought commit，含问题、结果、决策理由与被否选项；代码提交通过 Thought trailer 指回对应记录，提供 cogit why/show/blame 溯源命令、会话 git 图地图、Intent/Shape/Code 视图、任务捕获与带决策的 PR 描述生成。本地运行无需服务器，记录可经 git 与团队共享；小模型后台记录，精确模式在会话结束后由原模型校正。需 Node 22.13+、git 仓库与指定版本的宿主代理。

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

- 每条消息记录为 thought commit，提交通过 Thought trailer 指回原因
- cogit why/show/blame 从任意代码行追溯到决策记录
- 会话 git 图地图与 Intent/Shape/Code 消息视图
- cogit pr 生成含决策与被否选项的 PR 描述，支持 GitHub Action

## 适用场景

- 回溯某行代码当初为什么被这样写
- 同时跑多个代理跨多项目时找回各会话上下文
- 代码评审时向评审者说明变更背后的决策
- 团队经 git 共享代理会话记录

## 场景标签

 · 领域:开发者工具/AI 编码代理配套

## 证据(README 行号)

> L10:  Works with Claude Code
> L21: It runs as a plugin in your coding agent and works through its hooks, so the record is written
> L111:  the agent can look up what was decided and rejected with `cogit why`. It works alongside

## 星数曲线

```mermaid
xychart-beta
    title "erensrtky/cogit 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-06"]
    y-axis "stars" 0 --> 246
    line [3, 4, 95, 109, 115, 154, 169, 178, 184, 193, 200, 205, 208, 213, 214, 216, 221, 222, 223, 224, 224]
```

2026-11-01 3 → 2026-12-06 224（+221）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `68ea21796572` · [字段定义](../../DATASET.md)*
