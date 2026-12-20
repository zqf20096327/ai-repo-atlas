# zjunlp/SkillNet

⭐ 1,489 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/zjunlp/SkillNet) · [官网](http://skillnet.openkg.cn/) · 组织维护 · 中文 README

**50万+ agent 技能开放目录，附 Python SDK 与 CLI 管理工具**

SkillNet 提供一个收录 50 万+ GitHub agent 技能的公开目录，技能以含 SKILL.md 的文件夹组织。通过 pip 安装的 SDK/CLI 支持 search、download、create、evaluate、analyze、route 六种操作：可从目录检索下载技能、把提示词/文档/仓库转化为技能、给出五维质量评分、构建本地索引与技能关系图并按任务推荐本地技能。搜索与本地浏览无需模型 API key；创建、评估、分析、路由需配置 OpenAI 兼容端点及嵌入端点等后端。提供本地 UI、REST API，并集成到 Claude Code、OpenClaw 等 agent 宿主。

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

- 公开目录收录 500,000+ GitHub 技能，含检索、下载与许可证/依赖说明
- create 将提示词、文档、仓库或任务历史转化为技能，evaluate 输出五维评分与理由
- analyze 构建本地索引与技能关系图，route 返回匹配技能、路径与推荐原因
- 提供本地 UI、REST API，及面向 Claude Code/OpenClaw/MCP 客户端的集成途径

## 适用场景

- 为 agent 项目检索并安装可复用的技能文件夹
- 把已有工作流或仓库沉淀为标准 SKILL.md 格式的技能
- 在本地技能库中按任务自动路由合适的技能组合

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open catalog of 500,000+ agent skills with a Python SDK and CLI.
> L99: The Python SDK and CLI support all six operations. Start with `analyze` if your skills are already on disk. Each co

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/SkillNet 星数(近 17 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1453 --> 1492
    line [1456, 1457, 1458, 1466, 1472, 1473, 1474, 1473, 1474, 1475, 1480, 1482, 1485, 1487, 1488, 1489, 1489]
```

2026-11-21 1,456 → 2026-12-20 1,489（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5030dd4bba6d` · [字段定义](../../DATASET.md)*
