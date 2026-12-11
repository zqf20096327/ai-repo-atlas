# xanstomper/muse-linux

⭐ 3 · Rust · MIT · 推送 2026-10-26 · [GitHub](https://github.com/xanstomper/muse-linux) · [官网](https://muse.ai) · 个人维护

**Meta Muse 的原生 Linux 客户端：策略门控的 agent 系统工具层**

为 Meta Muse 提供非官方的原生 Linux 桌面客户端，基于 Tauri/WebKitGTK 封装官方 web 体验，并附带 muse-daemon 守护进程为 agent 提供 20 个系统工具（持久 shell、文件操作、窗口控制、截屏、剪贴板、通知）。安全机制包括 policy.json 逐能力权限控制（off/read/read-write/ask）、默认拒绝、路径白名单、审计日志与进程组级超时清理。需 Meta Muse 账号，客户端不绕过官方认证。提供 deb/rpm/AppImage 包，可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- muse-daemon 提供 20 个系统工具，经 policy.json 策略门控
- 每次调用写入含工具、状态与脱敏参数的审计日志
- Tailscale 绑定支持从 tailnet 内其他设备远程驱动桌面工具
- 提供 deb/rpm/AppImage 三种安装包

## 适用场景

- 在 Linux 桌面上以原生窗口使用 Muse，摆脱浏览器标签页
- 通过策略配置安全地让 agent 执行 shell 与文件操作
- 经 Tailscale 从笔记本远程控制台式机上的 agent 工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L40: - 🤖 **Companion daemon** (`muse-daemon`) — 20 tools: persistent shell sessions,
> L42: - 🔐 **Policy-gated by design** — every tool runs through `policy.json`:
> L26: Meta ships Muse for Mac and the web. This project is what the Linux client

## 星数曲线

```mermaid
xychart-beta
    title "xanstomper/muse-linux 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `49ec8a9770c8` · [字段定义](../../DATASET.md)*
