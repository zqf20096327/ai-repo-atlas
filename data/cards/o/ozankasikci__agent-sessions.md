# ozankasikci/agent-sessions

⭐ 82 · Rust · 推送 2026-11-23 · [GitHub](https://github.com/ozankasikci/agent-sessions) · [官网](https://ozankasikci.github.io/agent-sessions/) · 个人维护

**macOS 桌面应用：集中监控多个 AI 编码 agent 会话**

用 Rust 与 Tauri 编写的 macOS 桌面应用，从各 agent 的本地日志目录（如 ~/.claude/projects/）读取会话，实时展示所有活跃编码 agent 会话的状态（Thinking/Processing/Waiting/Idle），支持全局热键切换可见性、点击聚焦对应终端、自定义会话名称与快捷 URL。数据仅本地读取，不上传；当前仅支持 iTerm2 与 Terminal 终端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从本地日志读取会话，数据不外发
- 实时检测会话状态（Thinking/Processing/Waiting/Idle）
- 全局热键切换可见性（默认 Ctrl+Space，可配置）
- 支持 Claude Code、Codex、Antigravity、OpenCode 四种 agent

## 适用场景

- 在多个终端里并行运行编码 agent 时统一监控
- 快速查看各 agent 是否在等待输入或空闲
- 从会话列表一键聚焦到对应终端窗口

## 场景标签

 · 领域:开发者工具/ productivity

## 证据(README 行号)

> L8: A macOS desktop app to monitor your AI coding agents in real-time.
> L21: Sessions are read locally from each agent's own logs (nothing is sent anywhere):
> L39: > **Note:** Currently supports macOS only with iTerm2 and Terminal. Support for other terminals coming soon.

## 星数曲线

```mermaid
xychart-beta
    title "ozankasikci/agent-sessions 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 80 --> 83
    line [81, 82, 81, 82, 82]
```

2026-12-04 81 → 2027-01-02 82（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e85eb59dc2e0` · [字段定义](../../DATASET.md)*
