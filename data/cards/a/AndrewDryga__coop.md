# AndrewDryga/coop

⭐ 100 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/AndrewDryga/coop) · [官网](http://coop.dryga.com/) · 组织维护

**给编码 agent 提供受限沙盒与任务队列的开发者工具**

co:op 是一个静态二进制 CLI，将 Claude Code、Codex CLI、Antigravity CLI、Grok CLI 等编码 agent 运行在容器沙盒中：仅挂载当前项目，隐藏 SSH 密钥、.env 与云登录，默认过滤网络只放行 AI 供应商与批准域名。提供 coop secrets 占位符替换、coop doctor 自检、任务队列与无人值守循环（coop loop）、本地 fork 审查合并、多账户/预设切换、用量统计与模型评测。依赖 Docker 或 Apple Container 作为隔离运行时，支持 Zed 等 ACP 编辑器接入。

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

- 容器沙盒隔离：仅挂载项目目录，隐藏密钥文件与凭据，默认过滤网络
- 任务队列 coop loop 无人值守逐任务运行，每任务新 agent 避免上下文填满
- coop secrets add 以假值注入 API token，仅在批准的请求上替换真实值
- 评测模块：独立 verifier 给结果打分，支持 dry-run 不启动容器

## 适用场景

- 让编码 agent 过夜处理积压任务队列
- 在不受信代码库上运行 agent 而不暴露 SSH 密钥和环境变量
- 多账户/多模型间自动切换以规避用量限制
- 用同一组任务对比不同模型或预设的表现

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L14: co:op runs the agent in a box: a container with your project mounted inside and nothing else of
> L3: Run Claude Code, Codex, Antigravity CLI and Grok in a sandbox where they can't read your secrets, API keys or other 
> L136: approach it. `coop loop` works through the queue unattended, with a fresh agent for every task, so

## 星数曲线

```mermaid
xychart-beta
    title "AndrewDryga/coop 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-17"]
    y-axis "stars" 99 --> 115
    line [109, 114, 108, 105, 104, 101, 102, 101, 100, 100]
```

2026-11-18 109 → 2026-12-17 100（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `067303f6e18e` · [字段定义](../../DATASET.md)*
