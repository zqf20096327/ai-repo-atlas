# e2b-dev/e2b-cookbook

⭐ 1,434 · TypeScript · 推送 2026-12-07 · [GitHub](https://github.com/e2b-dev/e2b-cookbook) · [官网](https://docs.e2b.dev/?utm_source=github&utm_medium=referral&utm_campaign=repo_website&utm_content=e2b-cookbook) · 组织维护

**E2B SDK 的示例与指南集合，面向 agent 开发者**

E2B 官方示例库，收录使用 E2B SDK 构建的示例代码与指南：覆盖 OpenAI、Anthropic、Google、Mistral、Groq、Together 等多家 LLM 提供商的 code interpreter 与 agent 运行示例，以及 LangChain、LangGraph、CrewAI、Vercel AI SDK 等框架集成、MCP 示例和强化学习场景。所有示例通过 tests/run-examples.ts 在 nightly 中对线上 E2B 运行，需 E2B_API_KEY 及对应提供商密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按提供商、框架集成、MCP、远程执行、强化学习分类组织的示例目录
- 示例含 Python 与 TypeScript 两种实现
- nightly 测试套件将每个示例上传到全新沙箱运行验证
- MCP Groq Exa 示例已标注 deprecated

## 适用场景

- 查找在 E2B 沙箱中运行代码解释器的参考实现
- 了解不同 LLM 提供商接入 E2B 的方式
- 为 agent 框架（LangChain/CrewAI 等）查找沙箱执行集成示例
- 在本地以测试套件方式运行全部示例

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6: Example code and guides for building with E2B SDK.
> L10: ## Examples
> L348: Every example is exercised nightly against live E2B by `tests/run-examples.ts`: each

## 星数曲线

```mermaid
xychart-beta
    title "e2b-dev/e2b-cookbook 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1419 --> 1435
    line [1420, 1421, 1422, 1423, 1425, 1426, 1428, 1429, 1428, 1427, 1428, 1429, 1430, 1431, 1432, 1433, 1434, 1434]
```

2026-11-08 1,420 → 2026-12-08 1,434（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7de5f88480c2` · [字段定义](../../DATASET.md)*
