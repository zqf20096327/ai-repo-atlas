# suwuee/atlas

⭐ 5 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/suwuee/atlas) · 个人维护 · 中文 README

**为开发者与 AI agent 提供架构文档编写与同步的技能包**

Atlas 以 SKILL.md 形式分发的 agent 技能，帮助开发者与 AI agent 生成并持续同步软件架构文档。信息按 L1 系统总览、L2 包边界、L3 模块架构、L4 接口契约四个层级组织，模板引用 ISO/IEC/IEEE 42010、29148、25010 标准术语。支持引导建档、迁移既有文档、按 PR 同步变更到受影响的视图、以及双向漂移检查与只读评审；重复运行相同输入应保持文件不变。通过 Claude 插件市场、OpenAI Codex 插件、DeepSeek Harness（DSH）bundle 及手动拷贝四种方式分发，安装后不创建文件监听或 CI 钩子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- L1–L4 四级架构文档范围与可按读者组合/嵌入/省略的章节结构
- 按 PR 将变更事实追溯到受影响视图并同步更新，幂等重复运行
- 双向漂移检查与合并前只读评审工作流
- 同时分发为 Claude 插件、Codex 插件、DSH bundle 与可手动拷贝的技能目录

## 适用场景

- 为仓库从零引导架构文档并划分公开承诺与实现证据
- 代码合并前让 agent 检查文档与代码是否漂移
- 在引入 Atlas 时保留既有文档入口并合并重复描述
- 评审 PR 的兼容性与质量风险并给出验证建议

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Atlas helps developers and AI agents document how a system works and keep that description accurate as code evolves.
> L9: Start with SKILL.md. Consult the baseline and synchronization guide, examples, adoption guide, or drift checks and a
> L26: Developers and AI agents use Atlas to create and synchronize architecture documentation. Maintainers edit the instr

## 星数曲线

```mermaid
xychart-beta
    title "suwuee/atlas 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-17 3 → 2026-12-21 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6f62739a9d98` · [字段定义](../../DATASET.md)*
