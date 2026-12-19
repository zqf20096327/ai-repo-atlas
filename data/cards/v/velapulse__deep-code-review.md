# velapulse/deep-code-review

⭐ 25 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/velapulse/deep-code-review) · [官网](https://github.com/Luo-root/deep-code-review) · 个人维护 · 中文 README

**给 AI Agent 用的证据驱动多维代码审查 skill**

一个以 SKILL.md 形式分发的代码审查 skill，可被支持 Agent Skills 目录布局的 Agent 加载。提供快模式（回归判定）与全量模式（设计体检）两档，外加无基线的模块体检形态；核心机制包括七维扫描、反驳一遍、规模扫描、证伪闸门与六级证据阶梯，并按改动类型（批处理、迁移、API、并发、配置）给出 playbook。输出遵循七段式可复核契约，每条结论标证据强度与 [本次引入]/[既有] 归属。安装方式是把仓库地址交给 Agent 自行装载；不收集代码、不上传数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七维扫描加扩展维度的审查框架，分快/全两档运行
- 证伪闸门：每条候选结论先自证，落到具体输入/行号/场景
- 六级证据阶梯与七段式可复核输出契约
- evals/ 提供两份样本仓库与评分表的可复现评测护栏

## 适用场景

- 让 Agent 按七维审查 PR 或提交，判断能否合并
- 对某个目录/模块做无基线的全量设计体检
- 按批处理、迁移、API 等改动类型跑对应 playbook 查高频缺陷
- 用 evals 样本仓库回归验证 skill 改动效果

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5:  证据驱动的多维代码审查 skill
> L110: 把仓库地址交给你的 Agent，让它自己装：
> L116: 装好之后直接用——`SKILL.md` 的 frontmatter 只有 `name` 与 `description`，按 Agent Skills 的目录布局都能加载。

## 星数曲线

```mermaid
xychart-beta
    title "velapulse/deep-code-review 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19"]
    y-axis "stars" 17 --> 28
    line [18, 22, 26, 27, 25, 25]
```

2026-12-05 18 → 2026-12-19 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5d4113a85de3` · [字段定义](../../DATASET.md)*
