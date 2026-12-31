# luongnv89/asm

⭐ 983 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/luongnv89/asm) · [官网](https://luongnv.com/asm) · 个人维护

**为 AI coding agent 统一安装与管理技能的 CLI**

面向 AI agent 与自动化的命令行技能管理器，跨 Claude Code、Codex、Cursor 等 21 个 provider 安装、搜索、审计与组织 skill。所有命令支持 --json 与 --yes 供非交互调用；提供驻留上下文 token 统计、重复与语义重叠审计、安装前安全扫描、暂存参考（asm get 不落地安装）及降级处置建议。依赖 Node.js 22+ 与 git 2.20+，经 npm 或 curl 脚本安装，可选 TUI 浏览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 21 个 provider 的统一技能清单（asm list --json）
- 驻留上下文 token 统计与 residency 审计降级建议
- 安装前安全扫描（shell 执行、网络访问、凭据暴露）
- asm get 无驻留读取技能正文，支持四层解析阶梯

## 适用场景

- 管理散落在多个 agent 工具中的已装技能与版本重复
- 统计并降低技能对 agent 上下文窗口的常驻占用
- 让 agent 通过 --json/--yes 非交互调用完成技能安装与审计
- 安装前扫描技能的安全风险

## 场景标签

 · 领域:AI 开发工具/agent 生态

## 证据(README 行号)

> L10: # CLI to install and manage agent skills
> L12: **agent-skill-manager** (`asm`) is a scriptable CLI built for AI agents and automation — install, search, audit, an
> L34: |**Agent-ready CLI**|`--json`, `--yes`, `--machine` on list, search, install, audit, eval|

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/asm 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 975 --> 985
    line [976, 977, 978, 979, 980, 981, 984, 983]
```

2026-12-02 976 → 2026-12-31 983（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `75fe6ae41969` · [字段定义](../../DATASET.md)*
