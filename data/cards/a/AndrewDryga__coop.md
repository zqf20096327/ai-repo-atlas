# AndrewDryga/coop

⭐ 101 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/AndrewDryga/coop) · [官网](https://coop.dryga.com/) · 个人维护

**在受限沙箱容器中运行编码 agent 的 CLI，隐藏密钥并管理任务队列**

co:op 是一个静态二进制 CLI，把 Claude Code、Codex CLI、Antigravity CLI、Grok CLI 等编码 agent 放进容器沙箱运行：容器只挂载当前项目，隐藏 home 目录、SSH 密钥、.env、云登录与 Git 凭据，网络默认过滤为仅可达 AI 提供商和已批准域名。在此边界内 agent 以跳过权限确认的方式自主工作。另提供 .agent/tasks 任务队列（coop loop 无人值守逐任务执行）、临时 fork 隔离改动、多账号/模型 preset 切换、用量统计与模型评测，支持 Docker 与 Apple Container 两种运行时，覆盖 macOS 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 容器沙箱隔离：仅挂载项目目录，隐藏密钥文件与 Git 凭据
- 默认过滤网络：仅可达 AI 提供商与已批准域名
- 任务队列 coop loop 无人值守逐任务执行，每任务新开 agent
- coop doctor 验证密钥隐藏、网络过滤与凭据隔离

## 适用场景

- 让编码 agent 通宵自主处理任务队列而不接触本机密钥
- 大型重构先用 fork 隔离，审阅后再合并
- 防止 prompt 注入导致 agent 外传 SSH 密钥或 .env
- 多账号/多模型 preset 与评测对比 agent 表现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: co:op runs the agent in a box: a container with your project mounted inside and nothing else of
> L3: Run Claude Code, Codex, Antigravity CLI and Grok in a sandbox where they can't read your secrets, API keys or other 
> L52: co:op runs on macOS and Linux with Docker, or on Apple silicon with Apple Container. `coop` is one static binary. T

## 星数曲线

```mermaid
xychart-beta
    title "AndrewDryga/coop 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-22", "2026-12-29"]
    y-axis "stars" 99 --> 102
    line [101, 100, 101, 101]
```

2026-11-30 101 → 2026-12-29 101（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `6034151348c2` · [字段定义](../../DATASET.md)*
