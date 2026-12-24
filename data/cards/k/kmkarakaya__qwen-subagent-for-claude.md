# kmkarakaya/qwen-subagent-for-claude

⭐ 20 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/kmkarakaya/qwen-subagent-for-claude) · 个人维护

**让本地 Qwen 模型写代码、Claude 负责规划与检查的子代理配置**

一套安装进用户仓库的配置：Claude Code 作为规划/编排者把任务写成简报，Qwen Code 指向本地模型在独立分支上实现并提交，检查代理（Sonnet）逐条核对报告声明。所有数字（测试数、评分、报告准确度）由 Node 脚本计算并拒绝与测量矛盾的字面判断。要求 Claude Code、Qwen Code、OpenAI 兼容端点模型、Node.js、git，Windows 需 Git Bash。重负载运行在本地无云账单，云模型仅承担规划与检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规划（Claude）—实现（本地 Qwen Code）—检查（Sonnet）—裁决（脚本）四角色分工
- 脚本产出所有数字，拒绝与测试测量结果矛盾的字面判断
- README 提示 Qwen 以 yolo 模式运行有越界写入风险，并给出各平台沙箱配置方式
- 支持一键 prompt 安装与手动 git clone 三步安装

## 适用场景

- 在个人仓库里让本地免费模型承担编码量、节省云模型 token 开销
- 完成贡献者 PR 合并前的整理、审查与致谢流程
- 为每个任务获得带评分细则与证据的评估报告

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: A setup that lets a **local, free model write real code in your repository** while expensive models do
> L30: Claude plans each task and writes a short brief. Qwen Code, running against a model on your own machine,
> L82: |Planner / orchestrator|Claude (Claude Code)|Opens the task, writes a short English brief (checklist items `C1`, `C

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/qwen-subagent-for-claude 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 9 --> 21
    line [10, 15, 18, 19, 20, 20]
```

2026-12-14 10 → 2026-12-24 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `739b09756386` · [字段定义](../../DATASET.md)*
