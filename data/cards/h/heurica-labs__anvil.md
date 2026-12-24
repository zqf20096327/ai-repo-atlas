# heurica-labs/anvil

⭐ 58 · Swift · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/heurica-labs/anvil) · [官网](https://heurica.dev) · 组织维护

**给 macOS 开发者的本地编码 Agent：探索仓库、改码、跑测试直至完成**

Anvil 是用 SwiftUI 构建的原生 macOS 编码 Agent 应用，另附跨平台终端 CLI。用户描述改动后，Agent 读取仓库、编辑文件、运行命令与测试并修复失败项。核心机制是不依赖模型原生 tool-calling 的纯文本协议：一次回复可批量执行多个动作，读操作并行，因此可在任意 OpenAI 兼容聊天模型上运行。每次编辑以 diff 呈现待审，四种权限模式控制执行边界；测试通过才接受完成，另有一次二次审查调用。应用需从源码构建（macOS 15+、Xcode 26+），CLI 提供安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义纯文本协议，单回复批量/并行执行动作，无需原生 tool-calling
- 任意 OpenAI 兼容 API、ChatGPT/Gemini 网页账号均可作为模型来源
- 每次编辑先出 diff、按请求设 checkpoint 可撤销，四种权限模式
- 子会话在独立 git worktree 中并行，合并时做冲突检查

## 适用场景

- 让 Agent 修一个 failing test 并补上回归测试
- 把功能拆成子会话在多个 worktree 里并行开发
- 用小快模型降低编码任务的耗时与开销
- 通过 headless CLI 把 Agent 接入脚本与评测流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Anvil is a native Mac coding agent in the spirit of Claude Code and Codex, built with SwiftUI. Describe a change an
> L40: - **Bring your own model.** Any OpenAI-compatible API in one JSON file, community provider plugins installed from a
> L91: - Headless CLI mode for scripts and evals

## 星数曲线

```mermaid
xychart-beta
    title "heurica-labs/anvil 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 48 --> 59
    line [49, 50, 51, 53, 55, 56, 57, 56, 57, 58, 58]
```

2026-11-28 49 → 2026-12-24 58（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `66da717d291d` · [字段定义](../../DATASET.md)*
