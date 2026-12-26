# starci183/starci-harness

⭐ 19 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/starci183/starci-harness) · 个人维护

**为 AI 编码 agent 提供隔离 worktree 编辑与质量门禁的 CLI 脚手架**

StarCi harness 是一个 npm 分发的 TypeScript CLI，用于在隔离的 Git worktree 中编辑和检查应用、操作主机并发布版本。任务被切分为阶段（stages），阶段由 flows 定义步骤与命令，hooks 在改动文件时开启/关闭独立 worktree 并做双重检查，contexts 存放编码与 UI 约定而不含命令。命令默认 dry-run，需 --execute 才生效；仓库本身不跟踪密钥，CI 从 GitHub secrets 读取令牌。需要 Node 24 与 Git，CI 查询需 gh，浏览器测试需 Docker。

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

- 每个改动文件的任务在独立 Git worktree 中打开并检查
- flows/hooks/contexts/cli 四层结构：步骤、开关、规则、命令分离
- 命令默认 dry，显式 --execute 才产生实际效果
- 内置编码与 UI 约定，contexts/index/main.md 指明每类任务读什么

## 适用场景

- 让 AI 编码 agent 在隔离 worktree 中执行有质量门禁的改动
- 为 agent 任务建立阶段化的流程与约定上下文
- 管理主机部署与服务镜像发布流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: StarCi provides a CLI for editing and checking apps in isolated Git worktrees, operating hosts and publishing relea
> L41: An agent starts at AGENTS.md. A task is cut into stages; a stage has its flows, and a hook round them when it chang
> L52: |cli/|the `starci` command (npm `starci-harness`), one TypeScript source: core verbs, the harness verbs and the app

## 星数曲线

```mermaid
xychart-beta
    title "starci183/starci-harness 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 16 --> 20
    line [17, 19, 19]
```

2026-11-27 17 → 2026-12-26 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `7e02890d5dd2` · [字段定义](../../DATASET.md)*
