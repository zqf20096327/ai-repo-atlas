# akustikrausch/amigent

⭐ 23 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/akustikrausch/amigent) · 个人维护

**为 Amiga 提供远程桌面与 MCP 服务器，供 AI 代管操作**

Amigent 通过家庭网络连接 PC/Mac 与真实 Amiga 机器，提供两种访问方式：一是作为 MCP 服务器向 AI agent（如 Claude Code、Codex）提供工具，让 agent 安装软件、复制文件、修改设置、点击程序；二是作为类似 TeamViewer/VNC 的远程桌面，包含实时画面、键鼠控制、文件传输与共享剪贴板。针对低速 Amiga 与慢网络优化，支持 AmigaOS 2.04 起的任意 68000 CPU，PC 端支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器向 AI agent 提供 Amiga 操作工具
- 类似 TeamViewer 的远程桌面（画面、键鼠、文件传输、共享剪贴板）
- 针对慢机器与慢网络的传输优化（bitplane/差分 tile、按需截图、自适应压缩）
- 多机管理与多 agent 排队机制，用户可随时接管

## 适用场景

- 让 AI agent 帮我给 Amiga 装软件、改设置、拷文件
- 在 PC 上用窗口直接操作真实 Amiga 的桌面
- 用 agent 排查 Amiga 死机、卡顿、性能问题并做基准测试
- 备份 Amiga 磁盘镜像到 PC 并增量更新

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L63:         agent["AI agent<br/>(Claude Code, Codex, ...)"] -- MCP --> server["amigent-server"]
> L69: `amigent-server` gives an AI agent its tools, and the remote desktop shows the

## 星数曲线

```mermaid
xychart-beta
    title "akustikrausch/amigent 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-12-20"]
    y-axis "stars" 19 --> 24
    line [20, 21, 23, 23]
```

2026-11-21 20 → 2026-12-20 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dbdb4352bc7e` · [字段定义](../../DATASET.md)*
