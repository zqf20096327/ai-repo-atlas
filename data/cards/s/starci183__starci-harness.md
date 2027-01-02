# starci183/starci-harness

⭐ 19 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/starci183/starci-harness) · 个人维护

**为 AI 编码代理提供隔离工作树、质量门与发布流程的 CLI 脚手架**

StarCi harness 是一个 npm 分发的 CLI（starci-harness），用于在隔离的 Git worktree 中编辑与检查应用、管理主机并发布发布件。任务被切成阶段，阶段由 flows/ 描述步骤与命令，hooks/ 在改动文件时为变更开出独立 worktree 并在合入 dev 前做检查；contexts/ 存放编码与 UI 约定并指明每类任务应读什么。每个命令默认 dry，需 --execute 才生效；支持 npx 单次运行或全局安装，也可从源码构建。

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

- 每个文件变更在独立 Git worktree 中打开并在合入前被检查
- flows/hooks/contexts/skills 目录化的任务流程与约定组织
- 所有命令默认 dry-run，--execute 才实际生效
- explain 命令列出命令及 flags、效果与 JSON schema（--json 供机器读取）

## 适用场景

- 让 AI 编码代理在隔离 worktree 中完成改动并通过检查合入
- 为代理任务组织阶段化的流程、命令与阅读上下文
- 管理主机环境并走统一流程发布 release

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: StarCi provides a CLI for editing and checking apps in isolated Git worktrees, operating hosts and publishing relea
> L41: An agent starts at AGENTS.md. A task is cut into stages; a stage has its flows, and a hook round them when it chang
> L44: - hooks/ say how a stage that changes files is opened and closed: a change gets a worktree of its own, a small one 

## 星数曲线

```mermaid
xychart-beta
    title "starci183/starci-harness 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 16 --> 20
    line [17, 19, 19]
```

2026-12-04 17 → 2027-01-02 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `cb064d95cc1b` · [字段定义](../../DATASET.md)*
