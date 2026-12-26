# gpshead/cpython-skills

⭐ 21 · Shell · CC0-1.0 · 推送 2026-11-01 · [GitHub](https://github.com/gpshead/cpython-skills) · 个人维护

**为 CPython 仓库开发提供 Claude Code 技能插件市场**

一个 Claude Code 插件市场，托管面向 CPython 仓库开发的技能插件。包含一个插件、六个技能（dev/build/style/docs/backport/scan-triage），覆盖代码库结构、构建与测试流程、PEP 7/8 风格检查、文档与 NEWS 条目规范、回溯移植的 cherry-pick 约定，以及将扫描器发现转化为上游 issue 与 PR 的分诊流程。通过 /plugin 命令安装，需在 Claude Code 环境中使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个技能加一个协调加载的元技能
- backport 技能处理旧分支惯用法与冲突翻译，推送前先构建测试
- scan-triage 技能以沙箱运行不可信复现脚本并做内存上限控制
- /comments 命令按时效性审计 diff 中新增注释

## 适用场景

- 在 CPython 仓库中修复 bug 或添加功能时获得流程指引
- 将合并的改动回溯移植到 3.13/3.14 等维护分支
- 批量分诊自动化扫描器输出的发现并起草 issue/PR

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Claude Code marketplace providing specialized skills for working with the CPython repository - the reference imple
> L7: This marketplace hosts Claude Code plugins with AI-agent skills for CPython development. Includes one comprehensive 

## 星数曲线

```mermaid
xychart-beta
    title "gpshead/cpython-skills 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-26"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-27 19 → 2026-12-26 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `33787a1eb89f` · [字段定义](../../DATASET.md)*
