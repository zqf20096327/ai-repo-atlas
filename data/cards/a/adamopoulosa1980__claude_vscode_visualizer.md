# adamopoulosa1980/claude_vscode_visualizer

⭐ 3 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/adamopoulosa1980/claude_vscode_visualizer) · [官网](https://assert.gr) · 个人维护

**在 VS Code 面板实时可视化 Claude Code 会话的社区扩展**

VS Code 扩展，读取 Claude Code 写入本地的会话日志（~/.claude/projects 下的 jsonl），以 WebGL 神经图谱、时间线与事件流实时展示每步操作、工具调用、子代理、推理时长与 token 计数。因 Claude Code 无事件 API，扩展通过 fs.watch 跟踪日志文件实现。可将一次运行提炼为 Markdown 摘要（固定规则、无 LLM），并经用户确认后调用 LLM 泛化为可复用计划，保存为 Claude Code 技能。默认除泛化外不发起网络请求。为独立社区扩展，非 Anthropic 官方产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时读取本地会话日志绘制神经图谱/时间线/事件流
- 支持子代理、技能与 MCP 工具的独立展示与配色
- Distill 固定规则本地提炼运行摘要（脱敏后可分享）
- 泛化步骤可选 Claude CLI 或 OpenAI 兼容端点（Ollama/LM Studio/vLLM）

## 适用场景

- 调试编码代理会话：定位耗时步骤、失败调用与重复读文件
- 对比两个模型在同一提示词下的步骤数与工具选择
- 把成功的运行提炼成可复用的计划与 Claude Code 技能

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: **A live view of what Claude Code is doing**: steps, tool calls, subagents,
> L68: Claude Code has no event API that other extensions can use, so the extension
> L69: follows the session logs Claude Code writes to disk. The CLI, the VS Code

## 星数曲线

```mermaid
xychart-beta
    title "adamopoulosa1980/claude_vscode_visualizer 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `23ac069d8960` · [字段定义](../../DATASET.md)*
