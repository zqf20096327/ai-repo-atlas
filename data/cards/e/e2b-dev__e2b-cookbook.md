# e2b-dev/e2b-cookbook

⭐ 1,442 · TypeScript · 推送 2026-12-22 · [GitHub](https://github.com/e2b-dev/e2b-cookbook) · [官网](https://docs.e2b.dev/?utm_source=github&utm_medium=referral&utm_campaign=repo_website&utm_content=e2b-cookbook) · 组织维护

**为使用 E2B SDK 构建的开发者提供示例代码与指南**

E2B 官方示例集：按 LLM 提供商、AI 框架集成、强化学习、远程执行集成、MCP 与具体用例分类，收录大量以 Python/TypeScript 提供的示例工程，覆盖代码解释器、桌面/浏览器操作、Agent 运行等场景。仓库自带测试套件 tests/run-examples.ts，每晚将示例上传到 E2B 沙箱用各自工具链（npm、uv、Poetry、nbconvert）实际运行并判定退出码。运行示例需 E2B_API_KEY 及所用提供商的 API key。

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

- 按 LLM 提供商/框架/MCP/用例多维度组织的示例目录
- 夜间测试套件在真实 E2B 沙箱中运行全部示例并判定退出码
- 每个示例提供 Python 与/或 TypeScript 两种实现
- 失败判定只检查沙箱本身，模型限额或非确定性行为不算失败

## 适用场景

- 查找在自己的 LLM 提供商上运行 E2B 沙箱的示例代码
- 参考 LangChain/CrewAI 等框架与 E2B 的集成写法
- 学习在沙箱内运行 Claude Code/Codex 等 coding agent
- 按用例（数据分析、网页抓取、测试运行）找可运行起点

## 场景标签

`Agent 框架` `编码 Agent` `数据分析` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L6: Example code and guides for building with E2B SDK.
> L10: ## Examples
> L360: Every example is exercised nightly against live E2B by `tests/run-examples.ts`: each

## 星数曲线

```mermaid
xychart-beta
    title "e2b-dev/e2b-cookbook 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-25"]
    y-axis "stars" 1426 --> 1443
    line [1427, 1428, 1429, 1430, 1431, 1432, 1433, 1434, 1436, 1437, 1438, 1441, 1440, 1441, 1442, 1442]
```

2026-11-26 1,427 → 2026-12-25 1,442（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cbd7ef9d977c` · [字段定义](../../DATASET.md)*
