# azorng/goose.nvim

⭐ 317 · Lua · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/azorng/goose.nvim) · 个人维护

**Neovim 用户的 goose AI agent 集成插件**

作为 Neovim 插件连接 goose AI agent，在编辑器内提供聊天界面，并自动捕获当前文件、选中文本、诊断等编辑器上下文加入对话；会话按工作区持久化，支持会话选择/重命名/JSON 查看，提供 diff 查看、逐文件或全量回滚等代码变更操作，支持 chat/auto/approve 等运行模式切换、文件 @ 提及、slash 命令与 skills 补全。前提是本机安装 Goose CLI 1.53.0 及以上版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Neovim 内提供 goose agent 聊天界面与 Lua API
- 自动捕获当前文件、选中文本与诊断作为上下文
- 会话持久化管理与代码 diff 查看/回滚
- 支持文件提及、slash 命令与 skills 补全

## 适用场景

- 在 Neovim 中与 AI agent 对话完成编码任务
- 查看并回滚 agent 产生的文件改动
- 通过 @ 提及为对话添加项目文件上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: This plugin provides a bridge between neovim and the goose AI agent, creating a chat interface while capturing edit
> L21: - Goose CLI 1.53.0 or newer (see Setting up goose below)

## 星数曲线

```mermaid
xychart-beta
    title "azorng/goose.nvim 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-15", "2026-11-21", "2026-12-06"]
    y-axis "stars" 312 --> 318
    line [313, 315, 316, 317, 317]
```

2026-11-06 313 → 2026-12-06 317（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `26cb395a974f` · [字段定义](../../DATASET.md)*
