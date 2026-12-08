# martian56/rook

⭐ 34 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/martian56/rook) · 个人维护

**终端内运行的编程 agent：读写文件、跑命令，多 LLM 接入**

以 Raven 语言编写的终端编程 agent，基于 plumage TUI 框架与 aviary 模型网关构建。模型可流式回复并读取、搜索、编辑文件和运行命令，所有改动需用户按 diff 逐项批准。提供工具调用（读写、grep、multi_edit、后台 shell）、plan 只读模式、todo 清单、会话保存与续聊、长对话自动压缩、技能/子代理/MCP/插件/钩子机制。模型选择支持 provider/model 字符串与 OpenAI 兼容 base_url，默认走 OpenRouter。提供 Windows/Linux 安装脚本与多种安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 改动需用户批准，审批内联展示 diff（删除红/新增绿）
- run_background 后台 shell 管理（list_shells/read_shell/kill_shell，默认上限 5 个）
- 长对话自动压缩：旧回合摘要、近回合保留原文
- 接入 OpenRouter 及 20 个直连 provider，支持自定义 OpenAI 兼容端点

## 适用场景

- 在终端里让模型代为修改代码并逐 diff 审批
- 用 plan 模式让模型只读分析并给出执行计划
- 通过 OpenRouter 一个 key 使用多家模型
- 指向本地/自托管 OpenAI 兼容端点运行编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: rook streams a real model's reply token by token, and the model can read,
> L16: OpenAI, Anthropic, Gemini, and a dozen more providers behind one API.
> L178: - `read_file`, `list_dir`, `file_tree`, `grep` (read-only, run

## 星数曲线

```mermaid
xychart-beta
    title "martian56/rook 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-08"]
    y-axis "stars" 18 --> 35
    line [19, 20, 25, 27, 28, 31, 32, 33, 34, 34]
```

2026-11-08 19 → 2026-12-08 34（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `58add0e73880` · [字段定义](../../DATASET.md)*
