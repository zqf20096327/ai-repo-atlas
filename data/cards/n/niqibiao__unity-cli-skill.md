# niqibiao/unity-cli-skill

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/niqibiao/unity-cli-skill) · 个人维护 · 中文 README

**让 AI agent 通过自然语言控制 Unity Editor 的技能包**

面向 skills 兼容 agent（如 Claude Code、Codex）的 Unity 技能包：通过 56 个按六个域组织的 authoring 命令与 6 个控制面命令，让 agent 创建对象、操作场景、截图、跑测试与 Profiler；结构化命令不适配时回退到 Roslyn C# REPL。服务运行在 Unity Editor 内，无额外进程；支持 --mode runtime 调试运行中的 player，支持 HybridCLR。安装范围是单个 Unity 项目；Unity 侧服务绑定全部网卡且无鉴权，要求可信内网环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 56 个 authoring 命令分属 editor/scene/objects/assets/prefabs/capture 六域，渐进式按需发现以控制 token 用量
- 无结构化命令匹配时回退到 Roslyn C# REPL 执行
- --mode runtime 寻址运行中的 player，支持截图、profiler 记录与 cs pull 取回文件
- 服务运行于 Unity Editor 进程内，无需 sidecar

## 适用场景

- 用自然语言让 agent 在 Unity 场景中批量创建和修改 GameObject
- 在 Unity 项目内自动化执行测试、截图与 Profiler 录制
- 调试运行中的 player 构建并从远端机器取回文件
- 维护项目本地可复用 C# 片段库并做使用审计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **AI coding agent skill for Unity Editor — works with any skills-compatible agent (Claude Code, Codex, …)**
> L13: Depends on **unity-csharpconsole** — a Roslyn-powered interactive C# REPL for Unity.
> L63: **Prerequisites:** a skills-compatible agent (for example Claude Code or Codex CLI), Node.js for `npx`, Unity 2022.

## 星数曲线

```mermaid
xychart-beta
    title "niqibiao/unity-cli-skill 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-18", "2026-12-25"]
    y-axis "stars" 47 --> 50
    line [49, 48, 49, 49]
```

2026-11-26 49 → 2026-12-25 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `45eeeda2ec2f` · [字段定义](../../DATASET.md)*
