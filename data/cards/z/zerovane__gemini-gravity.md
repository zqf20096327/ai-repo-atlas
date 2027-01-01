# zerovane/gemini-gravity

⭐ 3 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zerovane/gemini-gravity) · [官网](https://zerovane.github.io/gemini-gravity/) · 个人维护 · 中文 README

**为 macOS 版 Gemini 提供本地 MCP 工具层的 Go 单二进制**

一个零依赖的 Go 单二进制（约 7 MB），通过本地 stdio MCP 接入 macOS 版 Gemini 桌面应用，提供 12 个扁平工具：目录/文件读取、Ripgrep 搜索、SHA-256 校验的原子补丁与快照回滚、受 Seatbelt 保护的 PTY 命令执行（18 秒同步窗口、超时自动转持久会话），以及本地 stdio 与远程 HTTP/SSE MCP 工具的聚合 Hub（磁盘缓存实现 <1ms 工具检索）。配合 launchd 守护进程、本地控制台与 SKILL.md 工作流导入。面向使用 macOS 版 Gemini 做编码的开发者，需自行配置 Gemini Connectors。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个扁平 MCP 工具，hub_list/hub_call 路由本地 stdio 与远程 HTTP/SSE 下游 MCP 工具
- PTY 会话突破 25 秒工具超时，长任务转为持久后台会话
- SHA-256 file_hash 校验的原子多块补丁与 snapshot_id 一步回滚
- 沙箱安全 shim 桥接 launchd 守护进程，含敏感凭据屏蔽与破坏性命令拦截

## 适用场景

- 让 macOS 版 Gemini 代理执行 go test/npm build 等超过 25 秒的构建任务
- 复用 Claude Code/Cursor 已配置的 ~/.claude.json 中的 MCP 服务器
- 在 Gemini 会话中做多文件原子编辑并可即时撤销
- 在 Apple Silicon Mac 上以单二进制聚合本地与远程 MCP 工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: > **Give Gemini for macOS real local gravity** — hash-verified atomic file patching, persistent PTY sessions past th
> L11: **`gemini-gravity`** solves all five with one lightweight binary and a user-level `launchd` host-bridge daemon — no
> L37: 1. **Gemini Settings → Connectors → Custom Apps → Local MCP**

## 星数曲线

```mermaid
xychart-beta
    title "zerovane/gemini-gravity 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `eb7eb4b1bb98` · [字段定义](../../DATASET.md)*
