# github/spec-kit-copilot

⭐ 31 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/github/spec-kit-copilot) · [官网](https://github.com/github/spec-kit) · 组织维护

**为 Copilot CLI/App/VS Code 提供 Spec Kit 规范驱动开发集成插件**

托管 Spec Kit 在 GitHub Copilot 生态中的专属集成：一个核心技能插件（每个 specify 命令组对应一个 SKILL.md，使 Copilot agent 能自动选择并执行 specify 子命令），四个 Copilot App 画布插件（assess 漏斗、bug 修复管线、SDD 工作流、向导），以及由 specify CLI 消费的五个预设。插件可独立安装、独立版本化，通过 marketplace 清单注册安装，或以 --plugin-dir 本地加载。依赖 Copilot CLI 与 PATH 上的 specify CLI；画布基于实验性 canvas SDK，其中 Designer shell 明示未完成不可用。由 GitHub staff 维护，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 核心插件含 10 个 SKILL.md 技能，覆盖 specify 的安装/初始化/扩展/预设/工件/包/工作流等命令组
- 4 个 Copilot App 画布插件以侧边面板渲染 SDD/评估/修复/向导仪表板
- 5 个由 specify CLI 消费的 Copilot 预设（lean/full SDD 基线、子代理、交互问答、扩展钩子）
- 插件独立版本化，不固定绑定 specify CLI 版本

## 适用场景

- 在 Copilot CLI 中用自然语言驱动 spec-kit 项目的初始化与工作流
- 在 Copilot App 侧面板可视化查看 SDD 生命周期各阶段仪表板
- 通过 assess 扩展把原始 GitHub issue 转为打分的 go/no-go 决策再进入实现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Spec Kit remains agent-agnostic; this companion repository provides the first-class
> L76: `spec-kit-copilot` gives Copilot focused skills—one per `specify` command group—so
> L195: Just talk to Copilot in natural language; it selects the matching skill and runs the

## 星数曲线

```mermaid
xychart-beta
    title "github/spec-kit-copilot 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-19", "2026-11-29", "2026-12-09", "2026-12-10"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31, 31]
```

2026-11-11 27 → 2026-12-10 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `078db580672b` · [字段定义](../../DATASET.md)*
