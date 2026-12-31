# zhixiangli/gomoku-battle

⭐ 22 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/zhixiangli/gomoku-battle) · 个人维护

**跨语言五子棋 AI 对战平台：接入任意语言 bot 参赛**

以 JavaFX 桌面界面与无头 Elo 锦标赛 CLI 两种形式运行 15×15 自由规则五子棋对局：任何语言的 bot 通过 stdio NDJSON 协议接入，内置 Java Alpha-Beta 搜索、zhixiangli/alphazero-board-games 的 AlphaZero 适配器（含预训练 15×15 权重）、OpenAI 兼容 BYOK LLM 模板 bot、协议校验脚本与静态浏览器回放查看器。规则限制为自由规则（无禁手、无 Swap2），锦标赛 CLI 仅支持两方对决。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意语言 bot 经 stdio NDJSON 协议接入（附约 33 行 Python 示例 bot）
- 内置 Alpha-Beta 搜索引擎与 AlphaZero 适配器（预训练 15×15 checkpoint）
- 无头锦标赛 CLI 输出 Elo 计分（初始 1500、K=32）与 JSONL/SGF 对局日志
- 协议校验脚本 verify_agent.py 与无依赖静态浏览器回放查看器

## 适用场景

- 让不同语言实现的五子棋 AI 在同一规则裁判下对战
- 批量跑 Alpha-Beta 与 AlphaZero 的对局并统计 Elo 分数
- 用 LLM bot 模板尝试接入自有 API key 的模型下棋
- 回看 JSONL 对局记录复盘每步走子

## 场景标签

 · 领域:游戏/游戏 AI

## 证据(README 行号)

> L10: Gomoku Battle is a cross-platform (Linux, macOS, Windows), Apache-2.0 Gomoku (15×15 freestyle, 5 or more in a row) 
> L19: |**`gomoku-battle`** (this repo)|Apache-2.0|Linux, macOS, Windows (Java 25 + JavaFX 25; optional Python 3.12 via `u
> L132: |`gomoku-battle-console`|Match runner (`ConsoleMaster`), headless tournament CLI (`ConsoleBootstrap`), Elo scorebo

## 星数曲线

```mermaid
xychart-beta
    title "zhixiangli/gomoku-battle 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-26", "2026-12-31"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-02 21 → 2026-12-31 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `20014fd65a8b` · [字段定义](../../DATASET.md)*
