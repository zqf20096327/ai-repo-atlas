# dspv/caprock

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/dspv/caprock) · [官网](https://caprock.dev) · 组织维护

**本地桌面应用：并排运行多个编码 Agent 并追踪会话与成本**

Caprock 是 Apache-2.0 的开源桌面应用（macOS/Windows/Linux），在标签页中并排运行 Claude Code、Codex、OpenCode、Gemini CLI 等编码 Agent，聚合展示每个会话的等待/卡住状态、权限审批、按仓库统计的 API 列价成本估算与套餐额度余量，并把 PR 从 Agent 到发布的 CI 状态集中呈现。本地运行：数据存于一个 SQLite 文件、仅回环访问，无账号、无遥测；支持 QR 配对的手机远程审批，以及 `caprock mcp` 只读接口与 Claude Code 插件。安装提供 Homebrew cask/formula、各平台安装包、Go 安装与 shell 脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在一个窗口中运行并追踪 Claude Code、Codex、OpenCode、Gemini CLI 等多个 Agent 会话
- 按仓库以 API 列价估算成本，展示套餐额度余量与预警
- 权限审批可从卡片、通知、菜单栏或手机完成；手机经加密中继仅传输密文
- 本地 SQLite 存储，无账号与遥测；提供只读 MCP 接口与 Claude Code 插件

## 适用场景

- 同时开多个编码 Agent，集中查看谁在等待审批、谁卡住
- 追踪每个仓库的 Agent 花费，避免超出订阅套餐额度
- 从手机远程批准或拒绝 Agent 的命令请求
- 查看从 Agent 提交到发布的每个 PR 的 CI 状态与开销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Caprock is a free, open-source (Apache-2.0) desktop app for macOS, Windows and Linux that runs and tracks every
> L76: Claude Code, Codex, OpenCode and Gemini CLI in tabs and split panes, per
> L122: Caprock is a desktop app; under it runs a local daemon that also serves a

## 星数曲线

```mermaid
xychart-beta
    title "dspv/caprock 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 30 --> 66
    line [33, 41, 42, 44, 47, 49, 50, 51, 53, 54, 57, 56, 59, 63, 63]
```

2026-11-07 33 → 2026-12-07 63（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `3307f27299f1` · [字段定义](../../DATASET.md)*
