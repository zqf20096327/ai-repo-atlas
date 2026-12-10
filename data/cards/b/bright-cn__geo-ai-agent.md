# bright-cn/geo-ai-agent

⭐ 10 · Python · 推送 2026-11-03 · [GitHub](https://github.com/bright-cn/geo-ai-agent) · [官网](https://www.bright.cn/) · 组织维护 · 中文 README

**面向营销/站长的 GEO 页面优化建议生成工具**

基于 CrewAI 的多智能体应用：输入 URL 后由六个智能体协作，抓取网页并提取标题、用搭载 Google 搜索工具的 Gemini 生成并总结相关查询、通过 Bright Data 搜索引擎 API 获取 Google AI 概览并比较结果，最终在 Markdown 文件中输出页面级优化建议。以 Python 项目形式提供，使用 uv 管理依赖，需配置四个环境变量（Gemini 与 Bright Data 的密钥/模型/区域），运行 crewai run 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个智能体协作，任务与角色由 agents.yaml/tasks.yaml 配置
- 通过 Bright Data 搜索引擎 API 获取 Google AI 概览并比较结果
- 输出 output/report.md 及中间结果的 Markdown 文件
- 支持通过环境变量更换 Gemini 模型并自定义智能体与任务

## 适用场景

- 对单个页面生成 GEO/SEO 优化建议报告
- 比较页面内容与 Google AI 概览的差异以调整文案
- 修改智能体与任务配置以定制内容审查流程

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: GEO 智能体团队使用 CrewAI 自动执行 AI 驱动的网页内容审核。输入一个 URL，系统即可访问网页、提取标题、使用搭载 Google 搜索工具的 Gemini 生成并总结相关查询、通过 Bright Data 搜索引擎 A
> L11: `ai-content-optimization-agent` 团队由六个 AI 智能体组成，每个智能体都有独特的角色、目标和工具。这些智能体协同完成 `config/tasks.yaml` 中定义的一系列任务，利用各自的综合能力

## 星数曲线

```mermaid
xychart-beta
    title "bright-cn/geo-ai-agent 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `aae29a4cb280` · [字段定义](../../DATASET.md)*
