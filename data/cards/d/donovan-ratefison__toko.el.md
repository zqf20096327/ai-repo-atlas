# donovan-ratefison/toko.el

⭐ 7 · Emacs Lisp · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/donovan-ratefison/toko.el) · [官网](https://donovan-ratefison.github.io/toko/#toko-el) · 个人维护

**Emacs 中的编码 Agent 提示板：卡片发任务、答案回板**

toko.el 是桌面应用 Toko 的 Emacs 移植版：用户以卡片形式编写提示词，发送给 Claude Code、pi 或任意命令行编码 agent，回答以卡片形式返回同一看板，可继续对话并按线程阅读。支持发送队列、定时发送、权限控制、Org/Markdown 卡片、标签样式、diff 查看改动文件，以及 toko-recall/toko-machines 等技能扩展。基于 rary 画布引擎，README 标注状态为 experimental；安装需构建 Emacs 32（约 20 分钟）并要求 Rust 1.92+，agent 需在 PATH 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以卡片看板方式向 CLI 编码 agent 发送提示并接收流式回答
- 发送队列（重启 Emacs 后保留）与 Org agenda 定时发送
- 回答卡片显示改动文件数并可查看 diff
- 卡片可导出为只读 Org outline，支持 isearch 与屏幕阅读器

## 适用场景

- 在 Emacs 内与 Claude Code 等编码 agent 进行多轮对话协作
- 把开发任务拆成多张卡片组成计划并批量发送
- 用 Org agenda 安排在指定时间发送提示词

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A prompt board for coding agents, in Emacs.
> L120: - **Your agents, on a board.** toko.el runs `claude -p`, `pi -p` or another program, with your login. It needs no 
> L130: toko.el is a client of rary,

## 星数曲线

```mermaid
xychart-beta
    title "donovan-ratefison/toko.el 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-25"]
    y-axis "stars" 2 --> 8
    line [3, 4, 6, 7, 7]
```

2026-12-13 3 → 2026-12-25 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `109300fec8cb` · [字段定义](../../DATASET.md)*
