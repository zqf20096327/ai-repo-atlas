# seuros/skipper

⭐ 26 · Rust · BSD-2-Clause · 推送 2026-12-18 · [GitHub](https://github.com/seuros/skipper) · 个人维护

**面向 git 仓库的 MCP server：统一本地 git 与 GitHub/GitLab/Gitea/Forgejo 操作**

用 Rust 编写的 MCP server，通过 stdio 提供 20 个工具，覆盖本地 git 操作（经 gitoxide 进程内执行）与 GitHub、GitLab、Gitea、Forgejo 的查询与监听。按仓库 remote 动态决定工具可见性，默认全部工具只读，写操作（merge/push/pull/fetch）需全局配置开启并经 MCP elicitation 逐次确认。凭据复用 gh/glab/tea 等 CLI 的既有登录态，自身不存储 token。提供安装脚本与 cargo install 两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注册 20 个工具，并按仓库 remote 与 CLI 可用性动态显示
- 默认只读：写操作仅在全局配置开启且经确认后执行
- 本地 git 经 gitoxide 进程内运行，无需 git 二进制
- 复用 gh/glab/tea CLI 的凭据，自身不存储 token

## 适用场景

- 让 AI agent 在本地仓库读取状态、提交与 blame 信息
- 在 agent 工作流中监听 PR 与 CI 状态变化
- 为自托管 Forgejo/Gitea 实例提供受控的 MCP 接入

## 场景标签

 · 领域:开发工具/模型接入

## 证据(README 行号)

> L3: MCP server for working in a git repository: local git in-process, and
> L19: this repository is, whether the build passed, and what broke. Skipper exposes
> L157: Skipper speaks MCP over stdio. Add it to your client config:

## 星数曲线

```mermaid
xychart-beta
    title "seuros/skipper 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-09", "2026-12-23"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-24 24 → 2026-12-23 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dbdef41bf75f` · [字段定义](../../DATASET.md)*
