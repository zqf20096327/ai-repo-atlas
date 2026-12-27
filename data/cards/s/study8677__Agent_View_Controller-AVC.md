# study8677/Agent_View_Controller-AVC

⭐ 70 · JavaScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/study8677/Agent_View_Controller-AVC) · [官网](https://github.com/study8677/Agent_View_Controller-AVC/releases/latest) · 个人维护 · 中文 README

**为 CLI 编码 agent 提供计划的可视化人工审阅层**

AVC 是一个命令行管道工具：从 stdin 读取 agent 输出的 JSON（执行计划或依赖图），弹出原生 WebView 窗口供人工拖拽排序、编辑、跳过步骤，确认后把修改后的 JSON 写回 stdout；自身不执行任何步骤。内置 token 阈值过滤（默认 3000，超过才弹窗），支持 7 种 UI 语言，提供 SKILL.md 安装到 ~/.claude/~/.codex 等 agent 技能目录，也可作为普通 Unix 管道工具配合任意能读写 stdin/stdout 的 agent。Go 编写的单二进制，macOS 经 CI 验证，Linux/Windows 未测试。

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

- stdin JSON → 交互式审阅 → 编辑后 stdout，自身不执行步骤
- 默认 3000 token 阈值过滤，短内容直接透传；--no-threshold 强制人工确认
- avc install-skill 自动检测并安装到 Codex/Claude/Gemini/Copilot 技能目录
- plan 与 graph 两种视图可用，diff/table 等标注为 Planned

## 适用场景

- agent 执行多步计划前人工拖拽排序、跳过或修改步骤
- 审阅并编辑 agent 生成的微服务依赖拓扑图
- 在管道中过滤短输出，只对长计划弹出人工确认

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Review an agent’s plan before it runs
> L267: |**Agent is CPU, AVC is Display**|Agents do the thinking. AVC does the showing.|

## 星数曲线

```mermaid
xychart-beta
    title "study8677/Agent_View_Controller-AVC 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-24", "2026-12-27"]
    y-axis "stars" 68 --> 71
    line [69, 70, 70]
```

2026-11-28 69 → 2026-12-27 70（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1a07c6f08a6a` · [字段定义](../../DATASET.md)*
