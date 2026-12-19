# e2b-dev/e2b-cookbook

⭐ 1,440 · TypeScript · 推送 2026-12-18 · [GitHub](https://github.com/e2b-dev/e2b-cookbook) · [官网](https://docs.e2b.dev/?utm_source=github&utm_medium=referral&utm_campaign=repo_website&utm_content=e2b-cookbook) · 组织维护

**E2B 沙箱 SDK 的示例与指南合集，面向 agent 开发者**

E2B 官方示例仓库，收录使用 E2B SDK 构建的示例代码与指南：按 LLM 提供商（OpenAI、Anthropic、Google、Groq 等）、AI 框架集成（LangChain、CrewAI、Vercel AI SDK 等）、MCP、强化学习与远程执行集成组织条目，覆盖代码解释器、computer use、沙箱内运行编码 agent 等主题。示例支持 Python 与 TypeScript。仓库自带夜间测试套件，将每个示例上传到新沙箱中安装运行并校验退出码；运行需要 E2B_API_KEY 及对应提供商的密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按提供商、框架、MCP、强化学习等分类的示例索引，含 Python/TypeScript 版本
- 夜间测试套件 npm test 对每个示例在真实沙箱中安装运行并以退出码判定通过
- 沙箱、MCP 客户端/服务端、自定义模板等主题均有示例
- 失败判定以沙箱为准：提供商限流/配额耗尽视为通过

## 适用场景

- 查找在 E2B 沙箱中接入某个 LLM 提供商的示例代码
- 参考 LangChain、CrewAI 等框架与代码解释器的集成写法
- 了解如何把 Claude Code、Codex 等编码 agent 跑在沙箱里

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6: Example code and guides for building with E2B SDK.
> L10: ## Examples
> L357: ## Running the examples as a test suite

## 星数曲线

```mermaid
xychart-beta
    title "e2b-dev/e2b-cookbook 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1426 --> 1442
    line [1429, 1428, 1427, 1428, 1429, 1430, 1431, 1432, 1433, 1434, 1436, 1437, 1438, 1441, 1440, 1440]
```

2026-11-20 1,429 → 2026-12-19 1,440（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f0c5ed13d965` · [字段定义](../../DATASET.md)*
