# scitex-ai/emacs-claude-code

⭐ 19 · Emacs Lisp · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/scitex-ai/emacs-claude-code) · 个人维护

**Emacs 用户的 Claude Code/Codex CLI 接口：自动应答与会话管理**

为 Emacs 提供 Claude Code 与 Codex CLI 的 vterm 集成接口：按提示符模式自动检测 CLI 状态并自动应答 Y/N、Y/Y/N 等权限询问，检测到用户正在输入时暂停自动应答；提供缓冲区仪表盘、看门狗卡住重发、音频/TTS 通知、tab 状态高亮、剪贴板内容以文件形式粘贴等机制。通过 git clone 源码方式安装到 Emacs 配置中，附 258 个测试与附录的自定义工作流参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动应答 Claude Code 与 Codex 的 Y/N、Y/Y/N 权限提示
- 用户输入检测与累积防重队列保护
- 缓冲区仪表盘、看门狗卡住重发、音频/TTS 通知
- yank-as-file 支持远程主机

## 适用场景

- 在 Emacs 中长时间运行 Claude Code 会话并自动处理权限询问
- 集中查看多个 CLI 会话缓冲区的状态与调试日志
- 在远程主机上配合 vterm 使用 Claude Code

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Emacs interface for Claude Code and Codex CLI with intelligent auto-response and enhanced vterm integration.
> L11: - **Auto-Response** - Automatically responds to CLI prompts (Y/N, Y/Y/N, Waiting states) for both Claude Code and C

## 星数曲线

```mermaid
xychart-beta
    title "scitex-ai/emacs-claude-code 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-24 19 → 2026-12-23 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `81e5965af9b1` · [字段定义](../../DATASET.md)*
