# mtvtopcom/k12-question-bank

⭐ 13 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mtvtopcom/k12-question-bank) · [官网](https://github.com/mtvtopcom/k12-question-bank/releases/latest) · 个人维护 · 中文 README

**给老师/家长的 K12 课标知识点库与大模型批量出题工具**

项目分两层：依据 2022 版课标梳理的 K12 知识点地图（幼儿园至初中语数英 63 册、1225 个知识点，每条含 15 个字段），以及读取该地图的出题管道——规则类科目走本地模板引擎，语义类走 LLM。生成结果经结构校验、答案一致性、n-gram 语义去重、难度校准等质量门禁后入库，导出 JSON/CSV/Excel/TXT。附 macOS 原生桌面管理台（Python 标准库 + Tcl/Tk），支持填自己的 API Key 直连出题、断点续跑、任务管理与导入排重。LLM key 从环境变量或本地配置读取，不出题场景完全离线可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63 册 / 1225 个知识点地图，每条含课标领域、认知层级、前置关系等 15 个字段
- 双引擎出题：模板引擎零成本，LLM 引擎生成母题并程序化扩展 1→8 降低 API 调用
- 质量门禁：结构校验、答案一致性、字符 n-gram 语义去重、难度校准、抽检
- 确定性 ID（sha256）重跑幂等，断点续传不重复扣费

## 适用场景

- 按册次查知识点，生成提示词粘贴到 DeepSeek/元宝/ChatGPT 出同步练习
- 填自己的 API Key 在桌面端批量出题入库，按任务筛选导出
- 直接消费 63 册结构化知识点 JSON/CSV，接入组卷、测评、错题本产品
- 基于课标领域与认知层级数据做知识图谱、学习路径研究

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: > **Open-source K12 knowledge map & AI question generator** — 63 volumes, 1,225 curriculum-aligned knowledge points 
> L24: 1. **知识点地图（`knowledge-map/`）**：覆盖幼儿园 / 小学 / 初中 × 语文 / 数学 / 英语，共 63 册，每条知识点带课标领域、学习目标、难度、认知层级、前置关系、易错点、权威来源等 15 个字段。
> L212: - **三种协议**：OpenAI 兼容（DeepSeek / 通义千问 / Kimi / 智谱 / 豆包 / OpenAI / Ollama）、Anthropic Claude、Google Gemini。选预设自动填 Bas

## 星数曲线

```mermaid
xychart-beta
    title "mtvtopcom/k12-question-bank 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 14
    line [3, 4, 5, 6, 8, 9, 10, 12, 13, 13]
```

2026-12-03 3 → 2026-12-24 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `424586d63df3` · [字段定义](../../DATASET.md)*
