# codersauce/red

⭐ 291 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 个人维护

**给 Vim 用户的 Rust 终端编辑器，可接入 coding agent**

Rust 编写的单二进制 Vim 风格终端编辑器，无需配置即可使用：提供 Vim 模式/动作/操作符、Tree-sitter 高亮、LSP 支持、Git 工作区、Lua 插件运行时、主题与会话管理，支持 macOS/Linux 的可分离会话。AI 部分为可选的 Agent 面板与内联辅助：Agent 通过编辑器工具读写文件并保留上下文，内联辅助可对选中代码做解释/重构，二者依赖外部安装的 Codex 或 Claude Code CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自包含 Rust 单二进制，默认配置即可运行
- Agent 面板支持 Codex 或 Claude Code，经编辑器事务保存修改
- 内置 Tree-sitter 高亮与多语言 LSP 默认配置
- 内嵌 Lua 5.5 运行时与文件树、Git、主题等插件

## 适用场景

- 在终端中用 Vim 键位进行代码编辑
- 让 coding agent 在编辑器内读写代码并保留上下文
- 在单一终端工作流中完成文件搜索、Git 操作与语言服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: > The Vim-style terminal editor where your coding agent works through your editor.
> L13: modern code intelligence in one self-contained Rust binary. Red works without
> L115: The Agent pane defaults to Codex CLI 0.144.1 or newer. Run `codex login` to

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 233 --> 296
    line [238, 286, 288, 289, 290, 289, 290, 291, 290, 291, 291]
```

2026-11-02 238 → 2026-12-05 291（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `694648dae917` · [字段定义](../../DATASET.md)*
