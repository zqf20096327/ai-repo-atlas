# doveide/dove

⭐ 24 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/doveide/dove) · [官网](https://doveide.com/) · 组织维护

**内置多 Agent 团队的原生桌面代码编辑器**

dove 是用 Rust 编写、GPU 渲染的原生桌面 IDE，提供 Code/Agents/Changes/Run 四个视图，覆盖编辑、构建、测试与调试。内置 Flock 多 Agent 系统：主控拆解任务、并行分派给不同角色的 worker，在 Agents 看板跟踪任务状态；可通过可视化 Flows 编辑器编排团队工作流。每次修改以 PR 式 diff 逐 hunk 审查。支持 95+ AI 提供商接入（API key、账号登录或本地服务），无需注册 dove 账号。Windows/macOS/Linux 提供预编译包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Flock 多 Agent 编排：任务拆分、并行 worker、看板跟踪与 Guards 异常监控
- Flows 可视化编排多 Agent 工作流，flow 以 .dove/flows 存入仓库共享
- 三列 Changes 视图按 hunk/行审查 Agent 修改，支持行内评论回修
- 95+ AI 提供商接入，凭据本地加密，可屏蔽敏感文件

## 适用场景

- 让 Agent 团队并行完成一个功能开发任务
- 以 PR 式 diff 逐块审查并保留/撤销 AI 修改
- 在单一窗口内统一运行构建、测试与 DAP 调试
- 通过 SSH/WSL 在一个窗口管理多个远程项目

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L28: **dove** is a native desktop IDE written in Rust and rendered on the GPU. Four focused views — **Code**, **Agents**
> L114: Under the hood, dove is an editor first: Tree-sitter syntax highlighting, language servers for Rust, C/C++, Go, Ty
> L30: Its built-in agent system, **Flock**, plans a task, splits parallel work across specialist workers, runs your build

## 星数曲线

```mermaid
xychart-beta
    title "doveide/dove 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 26
    line [4, 8, 10, 11, 13, 15, 18, 19, 21, 23, 24, 24]
```

2026-12-03 4 → 2026-12-26 24（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `796f02da91bd` · [字段定义](../../DATASET.md)*
