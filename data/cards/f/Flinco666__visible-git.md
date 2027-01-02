# Flinco666/visible-git

⭐ 5 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Flinco666/visible-git) · 个人维护 · 中文 README

**DSH 插件：把自然语言需求拆成 Git 分支路线图并行开发**

DeepSeek Harness（DSH）的 AI 开发路线图与 Git 分支协作插件：将自然语言需求经宿主模型规划为可验收的分支，在独立 Git worktree 中并行开发，分支阶段汇报到主对话，经用户验收和人工合并审批后按依赖关系推进。提供只读文件树、差异与历史审计、测试证据区分（本机执行/人工记录/Agent 自报）、Token 用量统计及 Markdown/HTML/JSON 验收报告导出。以 DSH 第三方插件形式安装，需 DSH 0.4.0-rc.1、Node.js 24+ 与 Git，当前为 Alpha 候选版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 需求→AI 规划→并行分支开发→阶段汇报→用户验收→确认合并的流程
- 独立 Git worktree 开发与按依赖分列的路线图视图（支持布局保存恢复）
- 测试证据区分本机执行、人工记录与 Agent 自报，合并需人工审批
- 导出 Markdown/HTML/JSON 验收报告，记录调用耗时与 usage

## 适用场景

- 在 DSH 宿主中把一个大需求拆成多个可验收分支推进开发
- 需要审计 AI 开发过程中的文件范围、测试证据与合并现场
- 并行开发多个分支并按依赖关系管理合并顺序

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: DeepSeek Harness（DSH）的 AI 开发路线图与 Git 分支协作插件。将自然语言需求拆解为可验收的分支，通过独立 worktree 开发，在主对话接收阶段成果，经用户确认后逐步合并。
> L37: 1. 使用 DSH 0.4.0-rc.1、Node.js 24 或以上及 Git。本版在 Windows Web 宿主中进行实机验证，清单保留 0.3.0-rc.3 兼容声明，旧宿主与其他平台仍需独立实机验证。

## 星数曲线

```mermaid
xychart-beta
    title "Flinco666/visible-git 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `2762bad2cd14` · [字段定义](../../DATASET.md)*
