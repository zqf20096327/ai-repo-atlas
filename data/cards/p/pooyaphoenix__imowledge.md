# pooyaphoenix/imowledge

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/pooyaphoenix/imowledge) · [官网](https://pypi.org/project/imowledge/) · 个人维护

**用本地或云端视觉模型把图片转成可检索知识图谱的 CLI/Web 工具**

面向需要从图表、幻灯片、表格、文档或照片中提取结构化信息的用户：调用视觉语言模型抽取实体与关系，构建跨图连通的知识图谱，支持波斯语感知的关键词检索与可选语义检索，提供离线 2D/3D 仪表盘（上传、编辑、删除、报告）。数据存于单文件夹 SQLite，无需数据库服务器；可导出 JSON/CSV/GraphML/Cypher 等多种格式；支持自定义 Pydantic schema 与可逆的更正规则。Web 服务无鉴权，需保持 localhost。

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

- 支持 Ollama、LM Studio、vLLM 本地运行及 OpenAI/Anthropic/Gemini 等 OpenAI 兼容 API
- 实体按名称跨图归并为单节点，波斯/阿拉伯字母变体归一
- 导出 JSON、JSONL、CSV、Markdown、GraphML、Cypher、HTML 多种格式
- 按模型输出成功率、p95 时延、token 用量等处理指标

## 适用场景

- 把幻灯片和文档整理成可搜索的知识库
- 用本地 Ollama 模型离线处理隐私敏感的图片
- 从大量图表照片中提取实体关系并导出为图数据库格式

## 场景标签

`知识图谱` `多模态` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: **Image → knowledge.** Point it at diagrams, slides, tables, documents or photos and get a
> L15: - Works with local Ollama models or any OpenAI-compatible API
> L25: Needs Python 3.11+ and a vision model. With Ollama:

## 星数曲线

```mermaid
xychart-beta
    title "pooyaphoenix/imowledge 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-28 6 → 2027-01-02 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fd1e22d53368` · [字段定义](../../DATASET.md)*
