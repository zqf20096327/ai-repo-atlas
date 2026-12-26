# VladLerkin/family-tree-editor

⭐ 25 · Kotlin · 推送 2026-12-17 · [GitHub](https://github.com/VladLerkin/family-tree-editor) · 个人维护

**跨平台家谱编辑器：可视化家谱管理与 AI 辅助家谱研究**

基于 Kotlin 与 Compose Multiplatform 的跨平台家谱编辑器，覆盖 macOS/Linux/Windows/Android/Android TV/iOS 六端。核心功能包括可平移缩放的家谱可视化、JSON 存取、GEDCOM/.rel 导入、导出为 GEDCOM/Markdown/SVG/PNG，以及人物与家庭详情编辑面板。AI 部分为可选配置：从口述或粘贴的家族故事中抽取人物关系、基于本地或云端模型与语音转写服务的离线/在线设置，以及依赖 Tavily 检索的自主研究代理。普通用户通过各平台安装包直接使用，开发者可用 JDK 25 与 Gradle 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六平台发行：macOS/Windows/Linux/Android/Android TV/iOS 安装包，无需编译
- 支持 GEDCOM (.ged) 与 .rel 格式导入，导出 GEDCOM/Markdown/SVG/PNG
- AI 文本导入与语音输入自动抽取人物与关系
- Autoresearch Agent 通过 Tavily 检索与 Pamyat Naroda/FamilySearch 会话做史料研究
- 支持本地离线模型（Ollama / 设备端 Gemma）与云端 API 双路径

## 适用场景

- 可视化创建与编辑家谱并跨设备保存
- 导入现有家谱软件的 GEDCOM 文件继续编辑
- 把口述或文字版家族故事自动转为家谱人物关系
- 借助 AI 代理在族谱网站与档案中检索扩展家族信息

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: - 📊 **Interactive Tree Visualization** - Pan, zoom, and navigate your family tree
> L17: - 🤖 **AI Genealogy Agent** - Autonomous research and expansion using professional protocols (Documentation)
> L62:  - *Local / Offline (free, no API key):* Pick **Ollama Gemma 4 E4B (local)** (requires a running local Ollama serve

## 星数曲线

```mermaid
xychart-beta
    title "VladLerkin/family-tree-editor 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 26
    line [22, 24, 25, 25]
```

2026-11-27 22 → 2026-12-26 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f353b79efb2d` · [字段定义](../../DATASET.md)*
