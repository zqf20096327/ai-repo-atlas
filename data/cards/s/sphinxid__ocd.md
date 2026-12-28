# sphinxid/ocd

⭐ 31 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/sphinxid/ocd) · 个人维护

**终端 AI 编程代理 opencode v2 的 Rust 重写替代品**

以 Rust 重写的 opencode v2：提供与上游一致的 CLI、TUI、HTTP API、配置与数据目录，可作为 drop-in 替换直接读取 opencode.json、会话、凭证与插件。打包为单个自包含二进制（含 TUI、服务器与 web UI），支持自升级。与上游 2.6.4 做并排对比，569/596 场景输出一致；安装脚本提供 Linux/macOS/Windows 发布包，也可从源码构建（Rust 1.88+）。限制：部分实验性功能尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 与 opencode v2 同构的 CLI/TUI/HTTP API/配置，drop-in 替换
- 单个自包含二进制，含 TUI、服务器与 web UI，支持 ocd upgrade 自升级
- 并排对比：569/596 场景输出与 opencode 2.6.4 一致
- 支持 MCP 服务器、编辑器集成（ACP）与多种登录方式

## 适用场景

- 在终端中用 AI 代理阅读和修改代码库
- 复用现有 opencode 配置、会话与凭证而不迁移
- 以更低内存占用运行后台编程代理服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **ocd is opencode v2, the terminal AI coding agent, rewritten in Rust.**
> L4: It has the same CLI, TUI, HTTP API, config files and data folders, and it starts faster and uses far less memory.
> L68: |✅ **Same as upstream**|Sessions and history, the agent loop, permissions, built-in tools, Code Mode, agents/comman

## 星数曲线

```mermaid
xychart-beta
    title "sphinxid/ocd 星数(近 15 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 8 --> 33
    line [10, 11, 12, 13, 14, 15, 17, 20, 23, 24, 26, 27, 30, 31, 31]
```

2026-11-29 10 → 2026-12-28 31（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8472b34e6e07` · [字段定义](../../DATASET.md)*
