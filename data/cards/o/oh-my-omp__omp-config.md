# oh-my-omp/omp-config

⭐ 18 · TypeScript · 推送 2026-12-20 · [GitHub](https://github.com/oh-my-omp/omp-config) · 个人维护

**Oh My Pi 编码代理的版本化配置与插件清单仓库**

为 OMP（Oh My Pi）代理框架提供版本化管理的配置文件与扩展：包括机器级 harness 配置（模型角色标签、subagent 模型绑定、worktree 隔离、compaction 顺序、bash 拦截器）、轻量模式启动器与覆盖配置、系统提示模板/个性文件，以及一组扩展——工具主题文档注入、系统提示改写规则、条件提示片段、仓库规则投递、subagent 编排绑定、删除命令拦截与受控 delete 工具。面向已部署 OMP 的用户，通过更新器应用到 ~/.omp/agent 并在每次启动时读取。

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

- 配置 subagent 模型角色绑定与请求预算（task.agentModelOverrides / agentSoftRequestBudget）
- delete-guard 拦截 shell 删除命令并提供唯一的受控 delete 工具（trash/需确认的 permanent 模式）
- system-prompt-replace 与 append-system-model 支持按 target/cwd/model/provider/mode 条件改写或追加提示
- tool-topics 扩展提供 help:// 统一文档路由与工具结果后的主题注入

## 适用场景

- 为 OMP 会话统一管理模型角色与 subagent 花名册绑定
- 禁止代理执行 shell 删除命令并强制走受控 delete 工具
- 按条件向系统提示注入团队规则与 AGENTS.md/CLAUDE.md 等上下文文件
- 以轻量模式启动 OMP 减少交互式扩展

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: - **Harness configuration**
> L6:  - `agent/config.yml` — Does: the machine harness config applied to `~/.omp/agent`: model-role labels (`modelTags`),
> L26: - **Subagent setup (`agent/config.yml` `task.*`; the roster and its dispatch gates ship with omp-subagent-ng)**

## 星数曲线

```mermaid
xychart-beta
    title "oh-my-omp/omp-config 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-14", "2026-12-21"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-22 15 → 2026-12-21 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `ac86fca97ebe` · [字段定义](../../DATASET.md)*
