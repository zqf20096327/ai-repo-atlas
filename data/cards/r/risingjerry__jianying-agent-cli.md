# risingjerry/jianying-agent-cli

⭐ 6 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/risingjerry/jianying-agent-cli) · 个人维护 · 中文 README

**让 Claude Code/Codex 等 agent 无 GUI 驱动剪映剪辑视频的 CLI**

一个 Python 3.9+ 的命令行工具（`jy`），提供 39 条命令覆盖剪切、拼接、字幕、转场、滤镜、抠像、混音、批量导出等视频剪辑操作；每条命令输出单个 `jy.v1` JSON 对象，便于 agent 按 `ok`/`error.code` 分支处理。含双渲染引擎：local 引擎走 ffmpeg 离线确定性处理，jianying 引擎生成草稿后经本地桥接交给运行中的剪映专业版导出（macOS，剪映需登录）。另可按名称搜索并下载剪映素材、通过 SKILL.md/AGENTS.md 让 agent 学会调用。剪映引擎仅限 macOS，未测 Windows/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 条命令（56 个含子命令），stdout 恒为一个 jy.v1 JSON 对象
- 双引擎：ffmpeg 本地离线渲染 + 剪映原生引擎导出（经 127.0.0.1 本地桥接，非 UI 自动化）
- 可搜索并按名下载剪映素材目录，草稿用中文素材名解析并报告保真度等级
- 自带 Agent Skill（~/.claude/skills 等）与工具无关的 AGENTS.md，零 Python 依赖

## 适用场景

- 让 Claude Code 按自然语言描述完成剪辑并出片
- 无人值守机器上批量处理/导出视频
- 在 Mac 上写草稿，通过 ssh 在局域网 Windows 剪映上渲染
- 本地 ASR 生成字幕、混合剪映缓存音效

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Let AI agents edit videos with 剪映专业版 (JianyingPro / CapCut China desktop) — the agent writes the draft, 剪映's own e
> L22: - **Headless** — no window, no clicks, no mouse. Runs on a machine nobody is watching.
> L26: - **Two engines** — **jianying** renders drafts through the 剪映 app you already have installed, with its real transi
> L62: The repo ships an Agent Skill (rules, the `jy.v1` envelope, recipes, limits) plus a tool-agnostic AGENTS.md.

## 星数曲线

```mermaid
xychart-beta
    title "risingjerry/jianying-agent-cli 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-03 3 → 2026-12-08 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d4f6c0b201a9` · [字段定义](../../DATASET.md)*
