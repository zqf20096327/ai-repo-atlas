# daonhan/ralph

⭐ 23 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/daonhan/ralph) · [官网](https://www.npmjs.com/package/@daonhan/ralph) · 个人维护

**在 Docker 沙箱中循环运行 Claude Code/Codex 直至计划或 issue 完成**

以 npm CLI（ralph-afk / ralph-ghafk）与 Node 库（ralph-core）形式发布的自主编码代理循环编排器：在自定义 Docker 镜像沙箱内按 implementer→reviewer 阶段链迭代，直到代理输出哨兵标记或完成 GitHub issues；支持 --detach 后台运行、重试、stderr 打印每次尝试的配置行、模型与 reasoning effort 的多级环境变量优先级。默认驱动 Claude Code，可用 --agent codex 切换。默认 bind-mount 主机 Docker socket，README 明确要求只指向可信仓库并给出关闭方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- plan/PRD 驱动（ralph-afk）与 GitHub issue 驱动（ralph-ghafk）两种循环入口
- implementer→reviewer 阶段链与哨兵标记退出机制
- 六种标签形式的 prompt 模板渲染（@include/@spill/!cmd 等）
- 按代理独立的模型与 effort 配置优先级（flag→环境变量→默认）

## 适用场景

- 把一份计划或 PRD 交给代理循环实现，离开键盘等待完成通知
- 让代理循环逐个消化仓库的开放 GitHub issues
- 在 Docker 沙箱中隔离运行不可交互审批的编码代理

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: Ralph drives Claude Code by default, or Codex when selected with
> L16: - **`@daonhan/ralph-core`** — library: iteration loop, docker runner, template renderer, stage registry. Importable
> L54: - **Docker** — Docker Desktop (Windows/macOS) or Docker Engine (Linux). The orchestrator shells out to `docker buil

## 星数曲线

```mermaid
xychart-beta
    title "daonhan/ralph 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-04 23 → 2027-01-02 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `13261a684d4e` · [字段定义](../../DATASET.md)*
