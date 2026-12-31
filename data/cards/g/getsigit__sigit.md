# getsigit/sigit

⭐ 71 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/getsigit/sigit) · [官网](https://sigitcode.com/) · 组织维护

**在本机运行推理的模块化编码 agent**

siGit Code 是一个运行在用户机器上的编码 agent，默认通过 Onde Inference 端侧推理 SDK 在本机执行推理，也可选择使用 siGit Code Cloud。启动无需 API key，支持任何实现 Agent Client Protocol 的编辑器接入（sigit --acp），也可在终端以全屏聊天 UI 运行，或在脚本/CI 中以 headless 模式输出 JSONL 事件与退出码。核心 agent 以 Apache-2.0 发布，Cloud 与 siGit Factory 为付费托管侧。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认端侧推理，启动无需 API key
- 兼容 Agent Client Protocol 的编辑器（Zed、VS Code、JetBrains 等）
- terminal 聊天 UI 与 headless JSONL 模式
- 多渠道分发：cargo/brew/npm/PyPI/NuGet/winget/Scoop/deb/rpm 及桌面与移动应用

## 适用场景

- 在本地代码库中运行编码 agent 而不依赖 API key
- 在 Zed/VS Code/JetBrains 等编辑器中接入 ACP agent
- 在 CI 脚本中非交互式运行 agent 并解析 JSONL 事件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: siGit Code runs on your machine and works in any codebase. Inference runs on-device by default through the Onde Inf
> L64: - **In your editor.** Any ACP client starts `sigit --acp`. See ACP support.
> L65: - **In the terminal.** Run `sigit` for a full-screen chat UI. See terminal mode.

## 星数曲线

```mermaid
xychart-beta
    title "getsigit/sigit 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-23", "2026-12-31"]
    y-axis "stars" 63 --> 72
    line [65, 64, 67, 68, 69, 71]
```

2026-12-01 65 → 2026-12-31 71（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9aa51b4653a0` · [字段定义](../../DATASET.md)*
