# choonkeat/swe-swe

⭐ 10 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/choonkeat/swe-swe) · [官网](https://swe-swe.netlify.app/) · 个人维护

**给开发者的容器化 AI 编码代理运行环境，多会话并行**

为 AI 编码代理提供会话运行环境：每个会话在独立容器中运行，内置 Playwright MCP 浏览器用于代理式测试，会话各自隔离在 git worktree 上，可并行运行。首页提供单一助手聊天入口，按需求查找或启动对应会话；支持团队门户查看他人共享会话、会话录制回放、tunnel 模式公网访问、Procfile 管理多服务应用。默认依赖 Docker Compose，也提供 --runtime=host 的无 Docker 模式（macOS 为实验性）。通过 npx 或 curl 安装脚本使用。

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

- 每会话独立容器 + Playwright MCP 浏览器用于代理式测试
- 多会话并行，各自隔离在 git worktree 上
- 团队门户可查看并操作队友共享的会话
- 支持 dockerless 模式，宿主机直接运行预编译二进制

## 适用场景

- 并行运行多个编码代理处理不同任务
- 团队成员共享和查看彼此的代理会话
- 让代理在自带浏览器的容器中做前端验证
- 通过隧道从公网访问远程容器会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Your agent:** containerized with its own browser for agentic testing.
> L14: - **Containerized agent + browser**: each session runs in its own container with a browser for agentic testing (Pla
> L69: - Docker & Docker Compose installed -- or none at all, if you use dockerless mode

## 星数曲线

```mermaid
xychart-beta
    title "choonkeat/swe-swe 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8cc5a6e33e73` · [字段定义](../../DATASET.md)*
