# trueoriginlabs/vibatchium

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/trueoriginlabs/vibatchium) · [官网](https://pypi.org/project/vibatchium/) · 组织维护

**给 AI agent 用的无人值守隐身浏览器自动化层**

单守护进程管理 N 个持久登录的 Chrome 会话，提供 vb CLI 与 MCP server 两种接入方式。每个会话独立 profile、代理与时区，支持崩溃自愈、会话租约、预算控制；凭据保险库让 agent 能使用密码与 TOTP 但读不到明文；页面文本默认做提示注入扫描。真实 Chrome 驱动，CDP 级 Patchright 隐身层，自托管，Apache-2.0。状态为 alpha，仅在 Linux 上获得官方支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个守护进程并行维持 N 个持久登录 Chrome 会话
- 凭据保险库：agent 可用密码/TOTP 但不可读取，仅限绑定站点填充
- 页面文本提示注入扫描，wrap/redact 隔离或删除注入指令
- vb fetch 复用会话 cookie 与 Chrome TLS 指纹的无浏览器 HTTP 通道

## 适用场景

- 让 agent 在已登录账号上执行无人值守的网页操作
- 一台机器上管理多个账号身份并行运行
- 向 MCP 客户端（如 Claude Code）暴露受控浏览器工具

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: One daemon, N persistent Chrome sessions, a `vb` CLI and an MCP server.
> L15: vb setup                     # register the MCP server + agent skill (Claude Code, Codex, Cursor)
> L31: crash recovery, credentials — for you to build. vibatchium is that fleet layer.

## 星数曲线

```mermaid
xychart-beta
    title "trueoriginlabs/vibatchium 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2026-12-31 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `53d4c1ce77de` · [字段定义](../../DATASET.md)*
