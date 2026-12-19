# jolovicdev/shandu

⭐ 27 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/jolovicdev/shandu) · [官网](https://shandu.app) · 个人维护

**本地运行的深度研究 agent：多源检索并审计每条引用**

面向终端用户的深度研究工具，提供 CLI 与 Gradio Web GUI 两种入口。输入问题后拆解为 3-8 个子问题，并行检索网页、arXiv、OpenAlex、PubMed，整页读取页面与 PDF，按可信度分级打分并去重文献；写作后由审计环节逐句核验引用是否被原文支持并剔除不支持的标记。通过 LiteLLM 接入任意模型，运行记录持久化到本地并可恢复、换模型重写报告。需要 Python 3.12+ 与模型 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规划、检索、验证、写作、审计五阶段流水线，引用审计以确定性代码执行
- 支持 arXiv、OpenAlex、PubMed 学术源与 PDF/DOCX/XLSX 等格式解析
- 通过 LiteLLM 支持任意模型，可按角色（规划/写作/审计等）分别配置模型
- 运行记录持久化存储，支持恢复中断运行与基于已有证据重写报告

## 适用场景

- 对技术或临床问题生成带引用审计的研究报告
- 跨网页与学术索引做并行文献调研
- 控制成本上限（--max-cost）运行多轮深度研究

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L7: Local deep research agent for the terminal and browser. Give it a question and it breaks it into sub-questions, sear
> L9: Runs locally on BlackGeorge with any model LiteLLM supports.

## 星数曲线

```mermaid
xychart-beta
    title "jolovicdev/shandu 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-19"]
    y-axis "stars" 11 --> 28
    line [12, 13, 15, 22, 26, 27, 27]
```

2026-11-20 12 → 2026-12-19 27（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c46ec3421e7f` · [字段定义](../../DATASET.md)*
