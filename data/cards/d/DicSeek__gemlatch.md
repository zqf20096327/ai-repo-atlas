# DicSeek/gemlatch

⭐ 293 · Rust · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/DicSeek/gemlatch) · 个人维护 · 中文 README

**把 Gemini 网页端接入为本地编码代理或零等待子代理的 MCP 网关**

单个 Rust 二进制实现的 MCP 网关：通过 Google 官方 Custom MCP Apps / Gemini Developer Mode，把本地代码仓库暴露给 Gemini Web（Streamable HTTP），提供默认 8 个沙箱化工具（safe_patch、scoped_exec、rollback_last 等）及可选的读取图像、shell 执行、委托工具。支持两种模式：直接与 Gemini Web 对话操作本地仓库；或从 Claude Code/Cursor/Antigravity 发起委托任务，宿主代理零 token 等待，返回最多 3 KiB JSON 报告。要求美国区个人 Google 账号、英文界面及公共 HTTPS 隧道（ngrok/cloudflared）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认 8 个沙箱化工具：safe_patch 写围栏、scoped_exec 白名单命令、rollback_last 快照回滚
- 子代理委托模式：宿主代理 0 token 等待，Chrome CDP 回传最多 3 KiB JSON 报告
- 协议级密钥脱敏默认启用，拒绝读取 .env/.pem/id_rsa 等敏感文件
- 支持 worktree 隔离、--detach 后台执行与 git worktree 补丁导出

## 适用场景

- 让 Gemini Web 直接读写和分析我的本地代码仓库
- 把耗时的仓库级任务从 Claude Code/Cursor 委托出去，省下宿主 token
- 在额度受限时用 Gemini Web 作为补充的编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Let Claude Code, Cursor, or Antigravity delegate heavy repo work to Gemini Web while spending `0` host tokens waitin
> L56: Chat with Gemini Web about your local repo over official Streamable HTTP MCP with zero browser automation. The defa
> L66: This mode adds `get_pending_task`, `report_task_done`, and loopback Chrome CDP for single-command delegation from C

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/gemlatch 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 321
    line [13, 26, 42, 49, 59, 74, 87, 144, 253, 293]
```

2026-12-02 13 → 2026-12-13 293（+280）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `7ac87e757e73` · [字段定义](../../DATASET.md)*
