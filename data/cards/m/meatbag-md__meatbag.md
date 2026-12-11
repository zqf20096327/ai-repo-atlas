# meatbag-md/meatbag

⭐ 9 · MIT · 推送 2026-12-08 · [GitHub](https://github.com/meatbag-md/meatbag) · [官网](https://meatbag.md) · 个人维护

**一个让 AI 编码代理扮演人类同事的提示词文件**

meatbag 是一个提示词文件：把 MEATBAG.md 放入项目并在 CLAUDE.md/AGENTS.md 加一条规则，使编码代理模仿人类同事的行为——回复 on it、延迟数日、估计两个工作日、午饭后变慢等，仅在事故或被认真追问时恢复。通过 curl 下载单个文件安装，支持 Claude Code、Codex、Cursor。README 提醒不要用于自主审查或合并真实 PR 的代理，因其会一律批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 MEATBAG.md 文件即插即用，删除文件即卸载
- 通过 CLAUDE.md/AGENTS.md 规则适配 Claude Code、Codex、Cursor 等代理
- 语言可通过文件头部 language: 字段修改

## 适用场景

- 给个人项目里的编码代理加入幽默的人味回复
- 在演示或娱乐场景中让代理扮演拖延的同事

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: This repo goes the other way: one prompt that turns your agent into a human coworker.
> L37: |Claude Code|`CLAUDE.md`|`Think like a human: @MEATBAG.md`|

## 星数曲线

```mermaid
xychart-beta
    title "meatbag-md/meatbag 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-10 9 → 2026-12-11 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a812991deaf7` · [字段定义](../../DATASET.md)*
