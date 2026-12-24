# qcri/cvscan

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/qcri/cvscan) · [官网](https://cvscan-2i75.onrender.com) · 组织维护

**自托管的简历筛选工具：LLM 抽取+透明评分生成候选名单**

自托管的简历筛选应用：把 PDF 简历解析为结构化记录，用可逐行核验的算术规则对教育、经历评分并按用户自定义职位规则生成候选名单；LLM 负责按 schema 抽取文本，不决定分数。提供 Web 应用、REST API 与 CLI 三种入口，数据存于本地 SQLite，简历文本仅发送给所配置的模型提供方。附带候选网络调研、模拟面试与对话问答功能，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 评分由纯 Python 算术完成，每项扣分逐条列出
- 支持任意 OpenAI 兼容端点及 Anthropic、Azure、Ollama、vLLM
- 数据自托管于单个 SQLite 文件，本地模型时文本不出机器
- 职位规则、阈值与排序由用户可编辑的 JSON 文件控制

## 适用场景

- 批量解析数百份 PDF 简历并按职位要求排序
- 按职位规则自动生成候选短名单并查看评分依据
- 对候选人做网络调研并运行模拟面试辅助核查

## 场景标签

`文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16: You have three hundred PDFs and one opening. cvscan reads every CV into a structured record,
> L25:  out. The language model reads the CV; it does not decide the score.
> L112: 1. **Extract.** A language model fills a strict schema from the CV's text: degrees, roles with

## 星数曲线

```mermaid
xychart-beta
    title "qcri/cvscan 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a5ca8bc15ea2` · [字段定义](../../DATASET.md)*
