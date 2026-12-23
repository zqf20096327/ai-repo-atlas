# strickvl/hinbox

⭐ 18 · Python · 推送 2026-12-21 · [GitHub](https://github.com/strickvl/hinbox) · 个人维护

**面向历史与科研人员的可配置实体抽取系统**

从历史文献、学术论文、新闻和书籍章节中抽取人物、组织、地点与事件等结构化信息，最初用于关塔那摩媒体报道分析，现通过配置文件支持任意研究领域。流水线包含 RapidFuzz 加嵌入相似度的实体去重、二阶段 LLM 仲裁合并、五层规范名选择、画像版本化与引用溯源的 grounded 校验；支持云模型与 Ollama 本地模型，带 --local 隐私模式、抽取缓存与 OpenTelemetry 调用追踪。安装依赖 Python 3.12、uv 与 just。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 config.yaml/prompts/categories 配置新研究领域，无需编写 Python
- RapidFuzz 分块 + 嵌入相似度去重与 LLM 合并仲裁
- 画像引用溯源校验，网页端标注被质疑句子并支持人工修正
- --local 隐私模式强制本地嵌入并关闭 LLM 遥测

## 适用场景

- 对历史文献语料批量抽取人物/组织/地点/事件结构化档案
- 分析特定历史时期的媒体报道覆盖情况
- 在离线环境下用本地模型处理涉密或私有语料
- 导出静态 HTML 站点与他人分享抽取结果

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: `hinbox` is a flexible, domain-configurable entity extraction system designed
> L17: - **Entity Extraction**: Automatically extract people, organizations, locations, and events

## 星数曲线

```mermaid
xychart-beta
    title "strickvl/hinbox 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `43887b70db6c` · [字段定义](../../DATASET.md)*
