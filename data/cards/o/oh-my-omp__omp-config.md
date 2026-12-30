# oh-my-omp/omp-config

⭐ 18 · TypeScript · 推送 2026-12-29 · [GitHub](https://github.com/oh-my-omp/omp-config) · 个人维护 · 中文 README

**给 OMP 编码代理的版本化配置与插件清单仓库**

为 Oh My Pi (OMP) 代理运行环境提供版本化管理的配置与插件集合：包含机器级 harness 配置（按次模型审批、worktree 隔离、压缩方法顺序、bash 命令拦截）、system prompt 模板与个性化文本，以及多个扩展——工具描述改写与 help 主题注入、system prompt 规则替换、条件 prompt 片段追加、仓库规则文件（AGENTS.md/CLAUDE.md 等）投递、删除命令拦截与受控 delete 工具、非 PTY 命令拒绝。另提供基于 Bun 的 omp-light 轻量启动模式。面向使用 OMP 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 版本化 harness 配置：按次模型审批、worktree 隔离、压缩方法顺序
- prompt 层定制：模板、人格槽位、条件追加片段（按 model/provider/mode 等条件匹配）
- 删除安全边界：拦截 rm/rmtree 等删除命令，仅允许字面路径的受控 delete 工具
- repo-rules 扩展投递 AGENTS.md/CLAUDE.md 与路径作用域规则文件

## 适用场景

- 为 OMP 代理定制系统提示词、工具描述与规则文件投递方式
- 阻止代理通过 shell 执行删除类命令并走受控删除流程
- 以轻量模式（omp-light）运行精简扩展集的 OMP 会话

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: - **Harness configuration**
> L6:  - `agent/config.yml` — Does: the machine harness config applied to `~/.omp/agent`: per-call model approval (`task.p
> L26: - **Subagent setup (`agent/config.yml` `task.*`; external swarm orchestration ships with omp-subagent-ng)**

## 星数曲线

```mermaid
xychart-beta
    title "oh-my-omp/omp-config 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-14", "2026-12-30"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-01 17 → 2026-12-30 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `0c36161bb0a2` · [字段定义](../../DATASET.md)*
