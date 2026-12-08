# wangzhengpengjay/AI-Health-Steward

⭐ 79 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/wangzhengpengjay/AI-Health-Steward) · [官网](https://wangzhengpengjay.github.io/AI-Health-Steward/) · 个人维护 · 中文 README

**自托管的家庭 AI 健康管家：解读报告并生成健康画像**

以 Docker 部署的自托管健康数据管理应用：多模态模型读取体检报告照片并自动结构化指标，按家庭成员构建健康画像，提供指标趋势图与危急值预警、基于画像数据的 AI 咨询、9 种风险自测量表、个性化体检方案生成、RAG 报告语义检索及飞书集成。数据存储在用户自有服务器，模型 API 由用户自选（OpenAI 兼容云端或 Ollama 本地）。前置要求 Docker 20.10+ 与模型 API Key，2 核 2GB 可运行。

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

- 拍照上传体检报告，AI 自动结构化提取指标
- 多成员数据隔离，一人一套健康画像
- OpenAI 兼容 API + Ollama，云端或本地均可接入
- Capacitor 打包移动端，配对码绑定访问

## 适用场景

- 把家里体检报告集中管理并追踪指标趋势
- 让 AI 基于家人实际健康数据做咨询与就诊准备
- 不把化验单上传第三方云的健康数据自托管

## 场景标签

`RAG` `多模态` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: |体检报告解读|手动录入指标|拍照上传，AI 自动结构化提取|
> L47: - 🤖 **AI 由你选择** — 接 GPT-4o / DeepSeek / Ollama，云端或本地都行
> L83: - **多模态报告导入** — 拍照上传体检报告/化验单，AI 自动结构化抽取关键指标

## 星数曲线

```mermaid
xychart-beta
    title "wangzhengpengjay/AI-Health-Steward 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-23", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-08"]
    y-axis "stars" 71 --> 80
    line [72, 74, 75, 76, 77, 78, 79, 79]
```

2026-11-08 72 → 2026-12-08 79（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6a1aca89a501` · [字段定义](../../DATASET.md)*
