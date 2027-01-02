# phankieuphu/RunFoundry

⭐ 14 · Go · 推送 2026-12-28 · [GitHub](https://github.com/phankieuphu/RunFoundry) · 个人维护

**自托管工作流编排器：串接本地已登录的 AI CLI**

用 Go 与 Vue 3 构建的单二进制自托管平台，通过声明式 YAML 定义工作流，串行或 DAG 并行调用本地已登录的 Claude Code、Codex、Antigravity CLI，可附加本地文件作为提示，集成 GitHub、Jira、Signal 步骤，并在 Web 控制台查看实时 DAG、流式日志与可下载产物。默认后台启动为 full access（agent 可编辑文件、执行命令），可用 --no-full-access 转为只读。需本地 PostgreSQL 15+，仅支持 macOS 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制内嵌 UI 与工作流，Homebrew 一条命令安装
- 声明式 YAML 工作流，支持 DAG 并行步骤与嵌套工作流
- 复用本地已登录的 Claude Code / Codex / Antigravity CLI，无需 API key 配置
- systemd/launchd 原生服务安装，默认受限访问

## 适用场景

- 将一个 RFC 文件作为提示，跨多个 AI CLI 执行多阶段并行任务
- 编排包含 GitHub、Jira、Signal 步骤的自动化流程
- 在本地机器上以只读沙箱模式运行 agent 流水线

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: A lightweight, self-hosted AI automation and orchestration platform built with Go, Vue 3, and PostgreSQL. Define de
> L26: > **Status (`v1.0.0`).** Shipped today: one-command Homebrew install (`brew install phankieuphu/tap/runfoundry`) an

## 星数曲线

```mermaid
xychart-beta
    title "phankieuphu/RunFoundry 星数(近 2 点)"
    x-axis ["2026-12-18", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-18 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ccae1dd221c9` · [字段定义](../../DATASET.md)*
