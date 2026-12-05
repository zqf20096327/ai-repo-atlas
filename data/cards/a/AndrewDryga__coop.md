# AndrewDryga/coop

⭐ 100 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/AndrewDryga/coop) · [官网](http://coop.dryga.com/) · 组织维护

**在沙箱中运行编码代理，隔离密钥、文件与网络**

co:op 是一个将 AI 编码代理放入沙箱（box）运行的命令行工具：代理只能看到项目文件夹，SSH 密钥、云登录凭证与其他仓库不进入沙箱，网络默认过滤（仅放行 AI 供应商与已批准域名），.env 等密钥文件按文件名隐藏。支持 Claude Code、Codex、Gemini CLI 与 Grok，并提供任务队列（coop loop 过夜执行）、fork 隔离与审查、多账号/模型轮换、预设团队、用量统计与评测功能。以静态 Go 二进制分发，依赖 Docker，运行于 macOS 与 Linux。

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

- 沙箱隔离：单文件夹挂载、密钥隐藏（check-secrets/.coopignore）、默认过滤网络
- 支持 Claude Code、Codex、Gemini CLI 与 Grok 四种编码代理
- 任务队列 coop loop 过夜自动执行，每个任务使用新代理并有最终复审
- fork 隔离工作分支，像 PR 一样审查代理改动

## 适用场景

- 让编码代理过夜处理任务队列而不暴露 API 密钥
- 限制代理的网络出口，只允许访问已批准域名
- 在隔离 fork 中执行大规模重构后再合并审查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: co:op runs the agent in a sandbox (aka box) so it sees one folder: your project. The folder
> L14: the box, and its network is restricted. co:op supports Claude Code, Codex, Gemini CLI and Grok.

## 星数曲线

```mermaid
xychart-beta
    title "AndrewDryga/coop 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05"]
    y-axis "stars" 21 --> 122
    line [29, 60, 54, 109, 114, 108, 105, 104, 101, 102, 101, 100, 100]
```

2026-11-02 29 → 2026-12-05 100（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `d3d5047d969f` · [字段定义](../../DATASET.md)*
