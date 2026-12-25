# sphinxid/ocd

⭐ 31 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sphinxid/ocd) · 个人维护

**用 Rust 重写的 opencode v2 终端 AI 编码 agent，可直接替换**

将 opencode v2（终端 AI 编码 agent）以 Rust 重写为单个自包含二进制，包含 TUI、HTTP 服务器与 Web UI；保持相同的 CLI、TUI、HTTP API（217 个端点）、配置文件与数据目录，可读取既有 opencode.json、会话、凭据与插件。README 记录与上游 2.6.4 的逐项兼容对照（596 个场景中 569 个输出一致）、启动与内存对比数据，并自带 ocd upgrade 自升级与沙箱模式。MIT 许可，是 opencode 的衍生作品。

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

- 单个自包含二进制：TUI、server 与 web UI 一体，ocd upgrade 自升级
- 兼容 opencode 的 CLI、TUI、HTTP API、配置、数据目录与 OPENCODE_* 变量
- 569/596 个并排对照场景与 opencode 2.6.4 输出一致
- 安装脚本校验 release checksum，无需 root

## 适用场景

- 在终端中用 AI agent 阅读、解释与修改代码仓库
- 沿用现有 opencode 配置与会话数据切换到该二进制
- 在资源受限环境下运行低内存占用的编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **ocd is opencode v2, the terminal AI coding agent, rewritten in Rust.**
> L6: - **Drop-in:** it reads your `opencode.json`, `.opencode/`, `~/.config/opencode`, sessions, credentials, plugins
> L68: |✅ **Same as upstream**|Sessions and history, the agent loop, permissions, built-in tools, Code Mode, agents/comman

## 星数曲线

```mermaid
xychart-beta
    title "sphinxid/ocd 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 7 --> 33
    line [9, 10, 11, 12, 13, 14, 15, 17, 20, 23, 24, 26, 27, 30, 31]
```

2026-11-26 9 → 2026-12-25 31（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `01fcd75543c0` · [字段定义](../../DATASET.md)*
