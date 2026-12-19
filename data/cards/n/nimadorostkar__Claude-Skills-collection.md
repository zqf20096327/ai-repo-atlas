# nimadorostkar/Claude-Skills-collection

⭐ 44 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nimadorostkar/Claude-Skills-collection) · [官网](https://github.com/nimadorostkar/Claude-Skills-collection) · 个人维护

**面向 Claude 等 AI 编码 agent 的 137 个技能库（17 类）**

以短 Markdown 简报形式组织的技能集合：agent 在任务需要时按描述自动加载对应技能，无需显式调用。共 137 个技能、17 个类别，覆盖语言惯用法、开发流程、前后端框架、DevOps、数据、安全、测试、AI/LLM、agent 工具、金融与文档处理。在 Claude Code 中按类别以插件形式安装，其他 agent 可通过 git clone 将技能文件夹放入对应目录；团队可在仓库内共享技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 137 个技能按 17 个类别组织，每类对应一条插件安装命令
- 技能按描述自动加载，无需显式调用
- 支持 git clone 后复制/软链技能文件夹供其他 agent 使用
- 强调按需安装以控制上下文占用

## 适用场景

- 为 Claude Code 按工作领域安装后端、测试、安全等技能包
- 把通用工程实践（代码评审、调试、TDD）技能带入 agent 工作流
- 团队通过仓库共享统一的 agent 技能配置
- 为 LLM/agent 相关开发查找 prompt、RAG、评测等技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: A skill is a short Markdown briefing that your agent loads when the task calls for it. You never invoke one. You des
> L53: **137 skills in 17 categories.** Open one to see its skills and its install line.

## 星数曲线

```mermaid
xychart-beta
    title "nimadorostkar/Claude-Skills-collection 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-19"]
    y-axis "stars" 37 --> 45
    line [38, 39, 40, 41, 42, 43, 44, 44]
```

2026-11-20 38 → 2026-12-19 44（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d4f4bcaf3115` · [字段定义](../../DATASET.md)*
