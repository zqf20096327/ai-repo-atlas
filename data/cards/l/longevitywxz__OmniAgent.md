# longevitywxz/OmniAgent

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/longevitywxz/OmniAgent) · [官网](https://longevitywxz.github.io/OmniAgent/) · 个人维护 · 中文 README

**为 AI agent 报告做证据核验的本地工具库**

OmniAgent 是一个报告核验工具：将 agent 生成的最终报告、引用与结论对照源数据（CSV/Excel 等）做确定性检查，输出交付判定与可追溯证据，不匹配时阻断交付并给出有限修复。核心检查无需 API key、模型无关、本地运行；提供 Python SDK、Studio 界面、浏览器演示、MCP/REST/CLI 接入，以及 GitHub Actions 的 PR 检查工作流。定位是给使用 agent 交付报告的开发者提供交付前校验层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对最终报告做确定性证据核验，核心检查无需 API key、模型无关
- EvidenceGuard 包装既有 agent，只放行通过校验的结果并支持有限重试
- 提供 Studio 界面、浏览器 CSV 工具与导出（修订文档/证据簿/变更日志/JSON 记录）
- GitHub Actions 集成在 PR 上做行级诊断

## 适用场景

- agent 交付报告前拦截引用与源数据不符的最终输出
- 本地比对 Excel 源数据与 Word 报告中的数字与引用
- 在 PR 流程中检查基准数字类声明
- 把失败案例转成可重放的测试用例

## 场景标签

 · 领域:LLM 基础设施/评测与护栏

## 证据(README 行号)

> L84: Schema checks catch malformed data. A report with a valid shape can still cite the wrong build, omit a required met
> L100: |Deep Agents, LangChain, LangGraph, OpenAI Agents SDK|Actual SDK runs with controlled responses|
> L128: 2. **Can I use my current agent?** Yes. The host can check final structured output and enforce a delivery decision

## 星数曲线

```mermaid
xychart-beta
    title "longevitywxz/OmniAgent 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 29 --> 53
    line [51, 31, 31]
```

2026-12-18 51 → 2026-12-24 31（-20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e2fd3f12e457` · [字段定义](../../DATASET.md)*
