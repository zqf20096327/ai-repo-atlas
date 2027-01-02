# SyntaxDiffusion/ComfySwarm

⭐ 83 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/SyntaxDiffusion/ComfySwarm) · 个人维护

**给 ComfyUI 用户的画布内 Claude agent 群，实时搭建工作流**

以 ComfyUI custom node 形式安装的聊天面板：一个 lead agent 与多个并行 builder agent 在 LiteGraph 画布上构建、运行并迭代工作流，每个 agent 在画布内绘制自己的光标。agent 仅运行 Claude 模型，通过 Claude Agent SDK 调用，需配置 Anthropic API key 或复用本机 Claude Code 登录。沙箱限制：agent 无 shell/文件/网络工具，只能操作画布图工具；builder 只能编辑自己创建的节点，只有 lead 可执行队列。面板路由无自身鉴权，需自行保证 ComfyUI 不暴露公网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个并行 builder agent 在画布上各带独立光标协同编辑
- 仅通过 Claude Agent SDK 运行 Opus/Sonnet/Haiku，可在面板中选择
- 沙箱化：无 shell/文件/网络工具，builder 仅限自建节点区域
- 提供 Re-runs 次数、光标速度、Stop/Revert 等运行控制

## 适用场景

- 用自然语言描述需求让 agent 直接在画布上搭出 ComfyUI 工作流
- 让 lead agent 自动重跑修复报错或改进生成结果
- 多 agent 分区并行搭建大图，观察各自光标协作过程

## 场景标签

`多智能体` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: A chat panel for ComfyUI. A lead Claude agent and parallel builder agents build, run and iterate on
> L18: The agents run on Claude models only (Opus, Sonnet or Haiku, picked in the panel), through the
> L38: Agents have no shell, file or web tools: only the ComfyUI graph tools in `claude_swarm/tools.py`.

## 星数曲线

```mermaid
xychart-beta
    title "SyntaxDiffusion/ComfySwarm 星数(近 12 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 91
    line [3, 56, 67, 74, 75, 77, 78, 80, 81, 82, 83, 83]
```

2026-12-07 3 → 2027-01-02 83（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4933f1de0fe0` · [字段定义](../../DATASET.md)*
