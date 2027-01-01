# juanhuttemann/deep-research

⭐ 11 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/juanhuttemann/deep-research) · [官网](https://drsh.app) · 个人维护

**终端与浏览器中的深度研究 CLI：生成可核查的引用报告**

用 Go 编写的命令行/浏览器研究代理：将问题规划为子主题并行检索网页，对每条声明与已读页面文本核对（supported/partial/contradicted），仅让 supported 声明进入报告 Answer 部分，输出 Markdown/PDF/JSON 报告并可审计每条引用。支持 OpenRouter 免费模型开箱即用，也可接入付费 API 或本地模型服务器；历史运行保存为可离线检索的知识库。限制包括引用摘录外的证据无法核验、免费额度约每日 2-3 次运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实核查机制：每条声明标注 verdict，被否决结论不出现在 Answer
- 报告标注 snippet only / never fetched 的未读来源
- 知识库 drsh kb search/check 离线检索历史运行，无需 key
- 多后端：OpenRouter/NVIDIA NIM/Google AI Studio/Ollama/vLLM 等

## 适用场景

- 终端里提问并获得带引用、可逐条审计的研究报告
- 自托管 SearXNG 做隐私可控的检索后端
- 用本地模型跑深度研究流程
- 检索之前保存的运行来源与页面文本

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: drsh is a free, open-source deep research CLI for people who need answers they
> L31: How a run works: the question is planned into sub-topics, which you can refine, each a thread of pages read in para
> L138: The same configured model writes the analysis, checks claims against bounded

## 星数曲线

```mermaid
xychart-beta
    title "juanhuttemann/deep-research 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-30 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `56cbf0a372a7` · [字段定义](../../DATASET.md)*
