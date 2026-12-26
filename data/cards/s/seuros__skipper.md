# seuros/skipper

⭐ 26 · Rust · BSD-2-Clause · 推送 2026-12-24 · [GitHub](https://github.com/seuros/skipper) · 个人维护

**给 AI agent 用的 git/代码托管 MCP server，统一 20 个工具**

一个 Rust 编写的 MCP server，让 agent 在 git 仓库中工作：本地 git 通过 gitoxide 进程内执行，GitHub/GitLab/Gitea/Forgejo 通过各自 CLI 或 REST/GraphQL API 提供统一工具集。注册 20 个工具并按仓库 remote 动态只暴露可用部分。默认所有工具对托管平台只读，合并与推送需在全局配置中显式开启并逐次确认。凭证复用 gh/glab/tea CLI 已登录的 token，自身不存储。提供安装脚本与 cargo 安装两种途径，预编译覆盖 Linux/macOS x86_64/arm64。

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

- 20 个统一工具替代多个 forge server 的 API 级工具暴露，按仓库动态可见
- 默认只读：无 create/delete/close/fork，merge/push 需全局配置开启且逐次确认
- 本地 git 经 gitoxide 进程内运行，无需 git 二进制；凭证复用 gh/glab/tea
- 工具可见性随 remote 变化实时重估，无需重启

## 适用场景

- 让 AI agent 在仓库中查询状态、读 diff、提交代码
- agent 监听 CI/PR 状态并等待构建完成
- 跨 GitHub/GitLab/Gitea/Forgejo 用同一套工具操作 issue 与 PR

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: MCP server for working in a git repository: local git in-process, and
> L13: Skipper registers 20, and shows fewer than that: only the ones this
> L158: Skipper speaks MCP over stdio. Add it to your client config:

## 星数曲线

```mermaid
xychart-beta
    title "seuros/skipper 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-27 25 → 2026-12-26 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ccbc1fe53ec4` · [字段定义](../../DATASET.md)*
