# robert-mcdermott/astrum

⭐ 3 · Rust · Apache-2.0 · 推送 2026-11-18 · [GitHub](https://github.com/robert-mcdermott/astrum) · [官网](https://robert-mcdermott.github.io/astrum/) · 个人维护

**持久化终端（标签/分屏/鼠标），内置可操作 shell 的 AI agent**

以单个自包含二进制运行的持久化终端：会话在关闭窗口、重启或崩溃后可恢复，支持标签、分屏、鼠标操作、回滚搜索、图片显示与 git 状态展示，可在本地或通过 SSH 在远程机器上使用。内置 AI agent 读取屏幕内容、在用户真实 shell 会话中提议并执行命令，用户可设定其自主程度；模型可通过 /model 切换。提供 macOS（Apple silicon）与 Linux（x86-64/ARM64）构建，无 Windows 构建（README 称可在 WSL2 运行但未经测试）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话持久化：重启或崩溃后恢复标签、分屏、目录与回滚
- 内置 agent 在真实 shell 会话中读取屏幕、提议并运行命令
- SSH 远程标签，断线不丢失远程 shell，agent 及其工具可用
- 完整鼠标支持、21 个内置主题、iTerm2/kitty/sixel 三种图片协议

## 适用场景

- 在服务器上通过 SSH 工作时保持会话与 agent 不中断
- 用自然语言让 agent 解释或修复失败的命令
- 需要多标签分屏、图片显示与 git 状态的开发终端环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A persistent terminal with tabs, mouse support and a built-in AI agent. It runs
> L27: - **An agent that shares your shell.** Press `Ctrl+Space` and ask. It reads what
> L30: - **Any model.** Ollama and every OpenAI-compatible endpoint, Anthropic, and

## 星数曲线

```mermaid
xychart-beta
    title "robert-mcdermott/astrum 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-11-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-11-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `876b72075af0` · [字段定义](../../DATASET.md)*
