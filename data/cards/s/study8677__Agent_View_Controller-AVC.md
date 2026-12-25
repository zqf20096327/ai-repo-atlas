# study8677/Agent_View_Controller-AVC

⭐ 70 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/study8677/Agent_View_Controller-AVC) · [官网](https://github.com/study8677/Agent_View_Controller-AVC/releases/latest) · 个人维护 · 中文 README

**给 CLI 编码 Agent 提供可视化人工审核层的管道工具**

AVC 是一个 Go 编写的命令行管道工具：读取 AI Agent 输出的 JSON（执行计划、依赖图），弹出原生 WebView 窗口让人工审核（拖拽排序、编辑标签、跳过步骤），确认后将修改后的 JSON 输出到 stdout，本身不执行任何步骤。内置 token 阈值过滤（默认 3000，短内容直通），提供 SKILL.md 一键安装到 codex/claude/gemini/copilot 的技能目录，UI 支持 7 种语言。macOS 提供 Homebrew 预编译包，也可用 Go 从源码构建；Linux/Windows 尚未经 CI 验证。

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

- stdin JSON 进、人工交互审核、stdout 修改后 JSON 出的 Unix 管道模式
- SKILL.md 安装方式自动探测已装 Agent（~/.claude、~/.codex 等）
- token 阈值智能过滤：短内容直通不弹窗
- 单二进制、零依赖，使用系统原生 WebView

## 适用场景

- 让 AI Agent 在执行数据库迁移等计划前先经人工确认
- 审核 Agent 生成的服务依赖图并调整拓扑
- CLI 工作流中替代纯文本阅读 JSON 计划

## 场景标签

 · 领域:开发者工具/AI Agent 工作流

## 证据(README 行号)

> L185: AVC is **agent-agnostic** — it works with any AI coding agent that can execute shell commands.
> L254: |**Agent is CPU, AVC is Display**|Agents do the thinking. AVC does the showing.|
> L256: |**Unix Philosophy**|stdin in, stdout out. Compose with any pipe|

## 星数曲线

```mermaid
xychart-beta
    title "study8677/Agent_View_Controller-AVC 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 68 --> 71
    line [69, 70, 70]
```

2026-11-26 69 → 2026-12-25 70（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `20cb30035827` · [字段定义](../../DATASET.md)*
