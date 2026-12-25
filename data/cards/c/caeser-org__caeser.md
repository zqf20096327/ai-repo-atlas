# caeser-org/caeser

⭐ 46 · Go · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/caeser-org/caeser) · [官网](caeser.yaxh.tech) · 组织维护

**Go CI 失败调查引擎：连接日志与源码，产出可核查的 PR 报告**

面向 Go 项目的 CI 失败调查 CLI：将失败的 CI 日志与制品关联到失败版本，解析测试失败、panic 帧、编译诊断等信息，通过 AST/SSA 源码分析生成带证据 ID 的疑似函数排名与因果追踪，并在 PR 上发布报告。复现失败、版本对比、模型分析与修复为独立可选路径；报告区分观测与推断，可导出供开发者或其他助手继续调查。需 Go 1.26、Git 与 C 编译器构建，GitHub Actions 集成使用预构建二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将失败日志与制品关联到确切源码版本，输出疑似函数排名与证据 ID
- 区分观测证据与模型推断，记录未解决问题
- 支持复现失败、版本对比、冷路径实验等可选深入调查
- 通过 MCP 向 agent 客户端暴露调查工具

## 适用场景

- 排查 Go 项目 CI 失败的具体代码位置
- 在 PR 评论中直接获得结构化失败报告
- 将调查简报导出给其他 AI 助手继续分析

## 场景标签

 · 领域:开发者工具/软件测试

## 证据(README 行号)

> L9: run focused experiments, and use a configured model to help assess evidence or
> L51: investigation tools through MCP for an agent client. Model analysis is an
> L15: runs out. The default GitHub workflow is evidence-first. Reproduction,

## 星数曲线

```mermaid
xychart-beta
    title "caeser-org/caeser 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 27 --> 47
    line [28, 32, 38, 39, 40, 41, 42, 43, 44, 46, 46]
```

2026-11-26 28 → 2026-12-25 46（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3d2ec4bdaffc` · [字段定义](../../DATASET.md)*
