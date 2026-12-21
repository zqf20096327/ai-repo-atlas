# AstrowareAI/taskreceipt

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/AstrowareAI/taskreceipt) · 个人维护

**从本地日志计算 Claude Code 任务在 API 牌价下的花费**

单文件 Python 脚本，读取本地 Claude Code（~/.claude/projects）与 Codex（~/.codex/sessions）日志，按内置的 API 牌价统计任务与轮次花费，输出总额与小票图片（Pillow 存在时出 PNG，否则 SVG）。支持时间窗口、抽样核查重复调用、自定义 Codex 定价等选项；只打印总额，不输出提示词、路径或项目名，脚本不改日志且不联网。内置价格为 2026-12-08 快照，日志格式随上游更新可能变化，仅在 macOS 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件脚本，curl 下载即运行，无需安装且不联网
- 读取本地 Claude Code 与 Codex 日志并按 API 牌价计费
- 统计重复只读检查、任意重复调用、缓存重读/写入占比
- 只输出总额，不泄露提示词、文件路径或项目名

## 适用场景

- 查看自己两个月 Claude Code 用量折算 API 牌价的总花费
- 定位重复调用与缓存重写等花费来源
- 抽样打印重复调用形状做人工核查

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: What your Claude Code tasks cost at API list price, from your own local logs. Reads Codex logs too, in tokens.
> L33: - It reads `~/.claude/projects` (plus `$CLAUDE_CONFIG_DIR/projects`) and `~/.codex/sessions`. Python 3.9+.
> L51: - Claude Code's own cost counter can show a higher figure: it can carry a running total over from before a chat sta

## 星数曲线

```mermaid
xychart-beta
    title "AstrowareAI/taskreceipt 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-19 6 → 2026-12-21 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `433f90c72562` · [字段定义](../../DATASET.md)*
