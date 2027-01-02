# seuros/skipper

⭐ 26 · Rust · BSD-2-Clause · 推送 2026-12-28 · [GitHub](https://github.com/seuros/skipper) · 个人维护

**为 MCP 客户端提供统一 git 与多代码托管平台操作的服务器**

一个 MCP 服务器，将本地 git（经 gitoxide 进程内实现）与 GitHub、GitLab、Gitea、Forgejo 的操作收敛到约 20 个工具。与按端点暴露 API 的其他 forge MCP 服务器不同，它按仓库远程自动显隐工具，默认禁止任何写远端的操作，merge/push 等写入需在全局配置开启并经 MCP elicitation 逐步确认。凭据复用 gh/glab/tea CLI 的已登录状态，自身不存储 token。通过安装脚本或 cargo 安装，以 stdio 方式接入 MCP 客户端。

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

- 注册 20 个工具，按仓库远程与 CLI 可用性动态显隐
- 默认只读：merge/push 等写入为全局配置 opt-in 且逐步确认
- 本地 git 经 gitoxide 进程内运行，无需 git 二进制
- 复用 gh/glab/tea 的已登录凭据，自身不存储 token

## 适用场景

- 让 MCP 客户端内的 agent 读取本地仓库状态、diff、blame 并提交
- 在 agent 工作流中等待 CI 结果与 PR 检查完成
- 在受控前提下允许 agent 合并 PR 或推送分支

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L3: MCP server for working in a git repository: local git in-process, and
> L22: **By default, no skipper tool can write to a forge.** There is no create,
> L158: Skipper speaks MCP over stdio. Add it to your client config:

## 星数曲线

```mermaid
xychart-beta
    title "seuros/skipper 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-02"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-03 25 → 2027-01-02 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `88636b5edb93` · [字段定义](../../DATASET.md)*
