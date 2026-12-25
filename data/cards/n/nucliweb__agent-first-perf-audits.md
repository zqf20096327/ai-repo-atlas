# nucliweb/agent-first-perf-audits

⭐ 3 · JavaScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/nucliweb/agent-first-perf-audits) · [官网](https://agent-first-perf-audits.vercel.app/) · 组织维护

**面向 Web 性能工程师的教学实验库：用 agent 与本地 LLM 做 PR 性能门禁**

PerfReviews 的 workshop 仓库，构建一个针对 pull request 的性能门禁：子代理（Navigator/LCP/CLS/LoAF-INP）用 Playwright 与 Chrome DevTools MCP 测量基线与分支商店的 Core Web Vitals，WebPerf Snippets CLI 用 Mann-Whitney U 统计与阈值决定判定，本地 Ollama 模型（llama3.2:3b）仅基于已测数据生成 JSON 格式的归因解释，规则优先于模型输出。全部服务通过 Docker Compose 在笔记本离线运行，8 GB 机器可用 lite 档（无 LLM，判定不变，提供 handoff 文件）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则决定判定、LLM 仅作解释，规则与模型冲突时规则优先
- 多个子代理分工测量 LCP 分解、CLS 节点与 INP/LoAF 归因
- 完全离线的 Docker Compose 实验环境，含第三方脚本 mock
- lite 档无需本地 LLM，判定与归因结果保持一致

## 适用场景

- 在团队内部平台为 PR 设置 Core Web Vitals 回归门禁
- 学习多 agent 与 MCP 在性能审计中的编排方式
- 在本地离线复现性能回归的测量与归因流程

## 场景标签

`多智能体` `浏览器自动化` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9: The idea that runs through the workshop: **the rules decide, the LLM explains**. The verdict comes from the statisti
> L29: - 16 GB of RAM. With 8 GB, the `lite` profile, with no local LLM.
> L125: Without Ollama, `ci` gives the same verdict and the same attribution, and the report points to the handoff for the

## 星数曲线

```mermaid
xychart-beta
    title "nucliweb/agent-first-perf-audits 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9689d22a6ca6` · [字段定义](../../DATASET.md)*
