# oil-oil/codex

⭐ 110 · PowerShell · 推送 2026-12-03 · [GitHub](https://github.com/oil-oil/codex) · 个人维护 · 中文 README

**让其他 Agent 把 Codex CLI 当作可持续会话的编码子 Agent**

一个 Skill 包装层：将 Codex CLI 封装为可被其他 Agent 调用的编码子 Agent，负责代码探索、功能实现、修复、评审与测试执行。核心机制包括通过包装脚本创建/续接持久化会话（session_id）、按任务生成独立产物目录（Markdown 结果、结构化运行状态、原始 JSONL 事件）、支持只读/沙箱/权限参数与图片附件。依赖已登录的 Codex CLI（macOS 可用内置 Codex 的 ChatGPT.app）与 jq。README 强调调用方需自行验收，脚本不做 git 提交类操作需在提示词中约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 session_id 续接同一 Codex 会话，无需重复传递背景
- 每次运行生成独立产物目录：output/result/events 三类文件
- 支持 --read-only、--sandbox、--full-auto 等权限与沙箱参数
- 提供 --output-schema 用 JSON Schema 约束最终结果

## 适用场景

- 让主 Agent 委派子 Agent 探索代码库、追踪调用链
- 在 Agent 工作流中派发边界清楚的修复或功能实现任务
- 让子 Agent 运行测试与构建并整理验证结果
- 续接已有 Codex 会话继续处理后续问题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: codex：让其他 Agent 把 Codex CLI 作为可持续对话的编码子 Agent
> L23: - 已安装并登录 Codex CLI，或在 macOS 上已安装并登录内置 Codex 的 `ChatGPT.app`（脚本在 macOS 上默认优先使用 `ChatGPT.app/Contents/Resources/codex
> L105: 包装脚本始终使用 Codex CLI 当前生效的默认配置，不会根据其他目录中的配置自动切换运行环境。模型和 Provider 由 Codex CLI 配置决定。常规调用不需要指定模型、Provider 或思考强度；默认思考强度为

## 星数曲线

```mermaid
xychart-beta
    title "oil-oil/codex 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-16", "2026-12-17"]
    y-axis "stars" 103 --> 112
    line [104, 105, 107, 108, 109, 111, 110, 110]
```

2026-11-18 104 → 2026-12-17 110（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `305a85d0e2a5` · [字段定义](../../DATASET.md)*
