# pliablepixels/gap-trap

⭐ 182 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/pliablepixels/gap-trap) · [官网](https://pliablepixels.github.io/gap-trap/) · 个人维护

**给 vibe coding 仓库装规则与门禁，约束 AI 代码质量**

gap-trap 是一个面向编码 agent 的技能（skill）：在仓库中运行一次 setup 后，它读取代码并生成适配该代码库的规则，为每条规则添加 gate（提交或 CI 失败的检查），包括 Contracts、Proven red CI 任务、Ratchets、Playbooks、Stop gate 与 Tamper gate 六类机制。安装为 Claude Code/Codex 读取的 skill，要求特定档位以上的模型才运行。支持任意语言，Node/Python 仓库 gate 进入测试套件，其余语言生成仅需 git/grep/awk 的 shell 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为每条生成规则添加 agent 无法跳过的 gate，提交或 CI 失败即拦截
- Tamper gate 阻止 agent 修改 gate/基线/指令文件或删测试断言
- build 模式从需求生成验收条目、失败测试、实现、双评审并开 PR
- refine 模式从提交历史与运行账本提炼重复问题为新 gate

## 适用场景

- 让 agent 大量写代码但不想逐行审 diff 时守住质量
- 在仓库中固化架构边界与编码规范并强制执行
- 用 agent 端到端构建功能并自动走评审与 PR 流程
- 定期从事故与提交历史沉淀新的检查规则

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: Run it once in a repository. It reads the code, writes the rules that
> L36: |**Stop gate**|A harness hook that runs the gates covering the change when the agent tries to end its turn, and sen
> L59: npx skills add pliablepixels/gap-trap

## 星数曲线

```mermaid
xychart-beta
    title "pliablepixels/gap-trap 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-11-27", "2026-12-17"]
    y-axis "stars" 179 --> 183
    line [180, 181, 182, 182]
```

2026-11-18 180 → 2026-12-17 182（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e12a21aedc14` · [字段定义](../../DATASET.md)*
