# oranmcclintock/quotanap

⭐ 4 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/oranmcclintock/quotanap) · 个人维护

**为 Antigravity 用户节省配额的 Rust 后台守护工具**

quotanap 是一个面向 Antigravity（agy/IDE/App）用户的单二进制 Rust 监督器与 TUI。它通过 hook 机制在长构建期间保持 5 分钟提示缓存（KV-cache）活跃、以本地 JSONL 记录周配额消耗并按 AHEAD/ON_TRACK/OVER_BUDGET 控制会话上限，在配额耗尽前将工作写入 .quotanap/handoff.json 并提交 WIP 分支、通过系统定时器在重置后唤醒。以静态二进制分发，无运行时依赖，提供预编译包与 Homebrew/AUR/Cargo 安装方式。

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

- 保持提示缓存活跃（--keep-cache-warm）与 0-token /compact 提示
- 本地 JSONL 学习周消耗节奏并缩放每会话上限
- 0% 配额前保存 handoff.json 与 WIP 分支，定时唤醒续接
- 单静态二进制，6 个平台目标预编译发布

## 适用场景

- 长构建/测试期间避免配额因缓存冷却而额外消耗
- 按周控制 Antigravity 配额消耗节奏
- 配额耗尽前干净交接会话状态并在重置后恢复

## 场景标签

 · 领域:开发者工具/LLM 配额管理

## 证据(README 行号)

> L5: **Most of your Antigravity quota isn't burned by writing code. It's burned by letting the 5-minute prompt cache go c
> L55: `quotanap` polls `agy -p "/usage" --output-format json` on a 5s floor with exponential backoff and makes zero extra
> L43: For scripts or agents that need live spend without manual math, `quotanap quota --json` prints `session_weekly_spen

## 星数曲线

```mermaid
xychart-beta
    title "oranmcclintock/quotanap 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-26 4 → 2026-12-29 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `59c1a6fff3d0` · [字段定义](../../DATASET.md)*
