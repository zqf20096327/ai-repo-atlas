# hcji/LiteratureX

⭐ 3 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hcji/LiteratureX) · [官网](https://hcji.github.io/LiteratureX/) · 个人维护 · 中文 README

**面向科研人员的本地优先 AI 文献工作台：RSS 发现+文献库+PDF 阅读+LLM 分类**

Electron 桌面应用，将期刊 RSS 订阅发现、文献库管理（BibTeX/RIS 导入、SHA-256 去重、元数据补全）、内置 PDF 阅读器、用户自定义层级分类树与 LLM 多标签分类整合于一体。AI 部分包括结构化 JSON 分类输出、置信度审核队列、LLM 自动整理与建类、AI 助手问答与研究兴趣画像。通过 OpenAI 兼容 API 接入模型，未配置 API Key 时回退本地分类器与抽取式摘要，分类画像默认本地离线计算。附 WPS/Word 引用插件与浏览器扩展。仅构建/验证 Windows 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 多标签分类，输出分类/置信度/证据/摘要的结构化 JSON
- 无 API Key 时回退本地启发式分类器与抽取式摘要，不编造内容
- WPS/Word 引用插件可接管 Zotero/EndNote/Mendeley 已有引用字段
- 分类默认只发送标题摘要关键词，PDF 全文发送默认关闭

## 适用场景

- 订阅期刊 RSS 并按自定义分类体系自动整理新文章
- 集中管理本地 PDF 并在内置阅读器中阅读检索
- 在 WPS/Word 中搜索本地文献库并插入引用与参考文献表
- 用浏览器扩展一键保存论文页面元数据与 PDF

## 场景标签

`科研工具` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: LiteratureX 是一个**本地优先的 AI 文献工作台**，把期刊 RSS 发现、Zotero 式文献库、PDF 管理、用户自定义层级分类体系与 AI 多标签分类整合在一个桌面应用中。
> L150: 1. 打开 **设置 → AI 模型**，填入 OpenAI 兼容地址、模型与 API Key，保存并测试连接。未配置时仍可使用本地分类器。
> L200: - **自动**：有 API Key 用远程模型，否则本地分类器；**仅 OpenAI 兼容 API**：强制远程；**仅本地启发式**：完全离线。

## 星数曲线

```mermaid
xychart-beta
    title "hcji/LiteratureX 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `515c8860afb0` · [字段定义](../../DATASET.md)*
