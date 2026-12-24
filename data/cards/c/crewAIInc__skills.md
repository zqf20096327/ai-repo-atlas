# crewAIInc/skills

⭐ 54 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/crewAIInc/skills) · 组织维护

**为 AI 编码 agent 提供 CrewAI 最佳实践技能集**

面向 AI 编码 agent 的 CrewAI 技能集合，遵循 Agent Skills 格式，共 15 个技能，覆盖项目脚手架、agent/task 设计、Flow 编写、文档问答、API 版本差异对照、工具与 MCP 接入、pytest 离线测试、部署到 CrewAI AMP、HTTP 调用已部署 crew、AG-UI 聊天前端、agent 行为治理、评测与组织内发布等环节。README 给出每个技能的触发场景说明与示例提示词，技能按请求描述自动加载；1.3.0 新增的四个技能标注尚未经过触发验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个 Agent Skills 格式技能，覆盖 CrewAI 开发全周期
- check-crewai-api 提供 0.x 与 1.15.x API 差异对照表，逐行核验并附来源引用
- test-crewai-project 提供离线 stub BaseLLM，无需 API key 即可测试
- govern-agent-actions 提供模型运行前的安全门与基于角色的工具拦截

## 适用场景

- 让编码 agent 在新建 CrewAI 项目时加载脚手架与配置规范
- 排查 agent 代码中因版本记忆错误导致的 API 用法问题
- 为 crew/flow 编写离线 pytest 测试并接入 CI
- 在部署前对 agent 应用做评测与安全治理审查

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A collection of skills for AI coding agents that teach best practices for building with CrewAI. Skills follow the Ag
> L157: Each skill loads on its own when a request matches its description. These prompts each triggered the intended skil

## 星数曲线

```mermaid
xychart-beta
    title "crewAIInc/skills 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-24"]
    y-axis "stars" 48 --> 56
    line [49, 50, 51, 52, 53, 54, 55, 54, 54]
```

2026-11-25 49 → 2026-12-24 54（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `39086204de26` · [字段定义](../../DATASET.md)*
