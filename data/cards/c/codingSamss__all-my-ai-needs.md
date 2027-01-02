# codingSamss/all-my-ai-needs

⭐ 15 · Python · 推送 2026-12-31 · [GitHub](https://github.com/codingSamss/all-my-ai-needs) · 个人维护 · 中文 README

**为 Claude Code、Antigravity、Codex 维护多平台 agent skill 真源仓库**

把分散在多个 agent 运行目录（~/.claude、~/.gemini/config、~/.codex）里的可复用 skill 收敛到一个仓库，按 platform-first 原则各平台独立维护真源，不做跨平台抽象去重。同步由 agent 执行：读取 runtime.yaml 与各平台 skills.meta.yaml，与运行目录做差异 diff，人负责审校与决策；skill 以 scope/profile 分层决定下发时机。另提供可选的 Claude Mods 点名安装器，带 SHA-256 校验与离线组装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- platform-first：各平台独立持有 skills/ 真源，同名 skill 允许并存
- agent 写入·人审校：同步/提交/推送由 agent 执行，差异清单交人审批
- scope（core/project/manual-only）与 profile 分层决定 skill 下发
- 可选 Claude Mods 安装器校验 SHA-256 并离线组装插件

## 适用场景

- 多台机器上保持 Claude Code 等 agent 配置与 skill 一致
- 灾备或新机初始化时把全部 skill 重新铺到运行目录
- 集中管理并审阅个人跨平台 agent 技能集

## 场景标签

 · 领域:开发者工具/Agent 配置管理

## 证据(README 行号)

> L3: > 跨 Claude Code、Antigravity 与 Codex 的多平台 skill 真源，以及点名安装的 Claude Mods 来源与迁移约定。写入由 agent 执行，人只审校与决策。
> L5: 把 Claude Code、Antigravity 与 Codex（归档留存）的可复用能力收敛到一个仓库，按 `platform-first` 维护：每个平台独立持有自己的 `skills/` 与运行约定，同名 skill 允许在各
> L7: 仓库要解决的是多端 AI 配置的漂移——GitHub 仓库、本地工作区、本地运行目录（`~/.claude`、`~/.gemini/config`、`~/.codex`）保持一致。所有写入（同步、提交、推送）由 agent 执行：a

## 星数曲线

```mermaid
xychart-beta
    title "codingSamss/all-my-ai-needs 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-13", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c58abcde3fb8` · [字段定义](../../DATASET.md)*
