# pliablepixels/gap-trap

⭐ 182 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/pliablepixels/gap-trap) · [官网](https://pliablepixels.github.io/gap-trap/) · 个人维护

**给 AI 编码仓库装规则与门禁，保住代码质量**

一个面向编码 agent 的技能（skill），在仓库里一次性运行后读取代码库，生成适配该库的规则契约，并为每条规则配置门禁：门禁在 CI 或提交时检查违规并失败，包括防篡改门禁（阻止 agent 修改门禁/删测试）与停止门禁（agent 结束回合前跑门禁）。提供 setup/build/review/refine/update 等模式，支持 Claude Code 与 Codex 两类运行环境，要求其顶层编码模型运行。任何语言可用；Node/Python 门禁进测试套件，其他语言用 shell 版。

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

- 六类机制：Contracts、Proven red、Ratchets、Playbooks、Stop gate、Tamper gate
- /gap-trap build 将需求转为带 ID 的验收行并为每行写失败测试，再实现与跑门禁
- build/review 含独立 reviewer：写代码的 agent 不评审自己的代码
- update 命令同时更新技能副本与仓库门禁，通过 PR 合并且不覆盖用户设置

## 适用场景

- agent 大量写代码但不想逐行审 diff 的仓库
- 给 AI 生成的测试做 Proven red 校验，剔除恒真测试
- 用 build 模式从需求到 PR 端到端生成功能
- 对他人 PR 跑门禁并汇总评审意见

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L23: Run it once in a repository. It reads the code, writes the rules that
> L37: |**Stop gate**|A harness hook that runs the gates covering the change when the agent tries to end its turn, and sen
> L68: link it for Claude Code, which reads `~/.claude/skills`. The skills CLI

## 星数曲线

```mermaid
xychart-beta
    title "pliablepixels/gap-trap 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-27", "2026-12-19"]
    y-axis "stars" 179 --> 183
    line [180, 181, 182, 182]
```

2026-11-20 180 → 2026-12-19 182（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e2d5076b61ce` · [字段定义](../../DATASET.md)*
