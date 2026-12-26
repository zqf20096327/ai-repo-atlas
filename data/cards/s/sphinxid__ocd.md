# sphinxid/ocd

⭐ 31 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sphinxid/ocd) · 个人维护

**终端 AI 编码 agent opencode 的 Rust 重写替代品**

opencode v2 的 Rust 重写版：提供相同 CLI、TUI、HTTP API（217 个端点）、配置文件与数据目录，兼容读取 opencode.json、会话、凭据、插件及 OPENCODE_* 变量，可作为 drop-in 替换。全部功能打包为单个自包含二进制（含 TUI、server 与 web UI），支持自升级与后台服务管理。跟踪上游 opencode 2.6.4，596 个并排场景中 569 个输出一致；TUI 插件、语音端点等部分功能尚未实现。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单自包含二进制包含 TUI、server 与 web UI，支持 ocd upgrade 自升级
- 读取 opencode 的配置、会话、凭据与插件，drop-in 兼容
- 569/596 并排场景与上游 opencode 2.6.4 输出一致
- macOS/Windows/Linux 提供 CI 全测试套件

## 适用场景

- 在终端以 TUI 或命令行方式运行 AI 编码 agent 操作本地项目
- 需要更低内存与更快启动的 opencode 兼容运行环境
- 通过 ocd serve 提供 HTTP API 与 web UI 接入

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **ocd is opencode v2, the terminal AI coding agent, rewritten in Rust.**
> L68: |✅ **Same as upstream**|Sessions and history, the agent loop, permissions, built-in tools, Code Mode, agents/comman

## 星数曲线

```mermaid
xychart-beta
    title "sphinxid/ocd 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 33
    line [10, 11, 12, 13, 14, 15, 17, 20, 23, 24, 26, 27, 30, 31, 31]
```

2026-11-27 10 → 2026-12-26 31（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `41b5bc3cc1d3` · [字段定义](../../DATASET.md)*
