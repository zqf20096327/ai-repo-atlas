# BlockNotes-4515/DeepScope

⭐ 3 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/BlockNotes-4515/DeepScope) · [官网](https://blocknotes-4515-deepscope-app-fke2lg.streamlit.app/) · 个人维护

**用 LangChain 编排多智能体，把研究问题自动转成结构化报告**

DEEPSCOPE 是一个基于 Python 与 LangChain 的多智能体研究自动化系统，将流程拆为四个阶段：Search Agent 用 Tavily 检索网络来源，Reader Agent 用 Requests/BeautifulSoup 抓取并提取网页内容，Writer Chain 以 LLM 生成结构化报告，Critic Chain 对报告质量做评估反馈。各阶段通过共享 pipeline state 串联，模块可独立维护。安装需克隆仓库、配置 GOOGLE_API_KEY 与 TAVILY_API_KEY 后运行 pipeline.py。README 自述为教程参考性质的实践项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段流水线：搜索→网页读取→报告生成→自动评审
- Tavily 网络检索 + BeautifulSoup 网页内容提取
- 基于 LangChain LCEL 的可组合处理链与共享状态管理
- 通过 .env 配置 Google Gemini 与 Tavily API key

## 适用场景

- 输入一个研究主题，自动生成结构化调研报告
- 学习 LangChain 多智能体编排与 LCEL 链式开发
- 把网络搜索、网页抓取与 LLM 生成串成自动化流程

## 场景标签

`多智能体` `网页抓取` `教程课程` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L17: **DEEPSCOPE** is a multi-agent research automation system built with Python and LangChain. It uses specialized AI a
> L21: Powered by **Google Gemini**, **Tavily Search**, and web-content extraction tools, NEXUS AI brings multiple AI capa

## 星数曲线

```mermaid
xychart-beta
    title "BlockNotes-4515/DeepScope 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1625a98a9962` · [字段定义](../../DATASET.md)*
