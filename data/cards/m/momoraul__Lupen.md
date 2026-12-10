# momoraul/Lupen

⭐ 32 · Swift · MIT · 推送 2026-11-19 · [GitHub](https://github.com/momoraul/Lupen) · 个人维护

**本地逐轮核算 Claude Code 与 Codex 会话成本的 macOS 工具**

Lupen 是一款 macOS 菜单栏应用，直接读取本机的 Claude Code 与 Codex 会话日志，按 provider、session、turn、step、sub-agent 维度重新计算成本，并与报告总额比对以标出差异（cost drift verification）。支持全文搜索并可在 Terminal 中恢复会话（claude --resume / codex resume）、追踪附件进入上下文的来源、估算 5 小时限额消耗。同一二进制可作 lupen CLI，输出 table/JSON/CSV，并提供 verify/budget 退出码门禁用于 CI。零网络请求、无需 API key；要求 macOS 26+ 与 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从原始 token 与公开价格表重算每笔成本并 diff 核验
- 按 turn/step/skill group/sub-agent 细分且子代理成本可归因
- 全文搜索会话并可一键 resume 到原 CLI
- 同一二进制提供 lupen CLI，支持 --json/--csv 与 CI 退出码门禁

## 适用场景

- 查清当日 AI 编码花费具体来自哪个会话、哪一轮、哪个子代理
- 在 CI 或 commit hook 中用 verify/budget 校验成本漂移与预算
- 本地索引历史编码会话并按 prompt 内容检索续接

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Lupen recomputes your spend straight from the raw Claude Code and Codex logs — broken down by turn, step, and sub-a
> L45: - **Provider mode** — Choose Claude Code or Codex. Lupen shows only that provider's sessions, conversations, dropdo
> L53: - **Scriptable `lupen` CLI** — The same app binary is a command line over the same local index: every report as a t

## 星数曲线

```mermaid
xychart-beta
    title "momoraul/Lupen 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-23", "2026-12-10"]
    y-axis "stars" 31 --> 34
    line [33, 32, 32]
```

2026-11-11 33 → 2026-12-10 32（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `74d6634136c9` · [字段定义](../../DATASET.md)*
