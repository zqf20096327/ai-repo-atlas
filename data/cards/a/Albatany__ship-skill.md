# Albatany/ship-skill

⭐ 15 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Albatany/ship-skill) · 个人维护

**帮开发者把 agent skill 校验并一键发布成 GitHub 仓库**

以 SKILL 形式和纯标准库 Python 脚本双形态提供：check 按 Agent Skills 规范校验 skill（命名、description、compatibility、许可证、仅属单个 agent 的工具名等），并按 frontmatter 兼容性表标出各 agent 会忽略的部分；build 生成待推送的仓库、README（含 21 个 agent 的安装步骤）、zip 与 .skill 文件。无 Python 依赖、无网络调用；skill 形态需 Node.js 22.20+，或直接复制到 agent skills 目录。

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

- check 按 Agent Skills 规范输出 ERROR/WARN 分级问题
- 按 agent 兼容表标记 frontmatter 字段被哪些 agent 忽略
- build 生成仓库、README、zip 与 .skill 文件
- 纯标准库实现，无依赖、无网络调用，输出字节级可复现

## 适用场景

- 把自己写好的 skill 规范化并发布到 GitHub
- 发布前检查 skill 在不同 agent 间的兼容性
- 批量生成含 21 个 agent 安装步骤的 README

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: `ship-skill` does that step. It is a **skill** (your agent runs the workflow and writes the README text) and a **pla
> L52: |ERROR|Anything that breaks the Agent Skills spec: a `name` that is not lowercase letters, numbers and single hyphe
> L73: The README includes install steps for 21 agents. Zips keep script permissions, hold only paths inside one top-level

## 星数曲线

```mermaid
xychart-beta
    title "Albatany/ship-skill 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 16
    line [6, 7, 10, 15, 15]
```

2026-12-04 6 → 2027-01-02 15（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `85517873c9e7` · [字段定义](../../DATASET.md)*
