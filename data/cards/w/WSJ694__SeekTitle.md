# WSJ694/SeekTitle

⭐ 3 · 推送 2026-12-13 · [GitHub](https://github.com/WSJ694/SeekTitle) · [官网](https://github.com/WSJ694/SeekTitle/releases/latest) · 个人维护 · 中文 README

**抖音创作者的搜索词挖掘与 AI 标题生成桌面工具**

面向抖音内容创作者的 Windows 桌面工具：输入主题关键词后，软件采集同主题作品、评论区需求、搜索联想与相关搜索等线索，用 AI 分析用户需求，结合项目固定话题与禁用词生成标题并编排五个话题，支持批量复制与 TXT/CSV 导出。为闭源成品，仓库仅提供 Windows ZIP 下载与文档；用户需自备 AI 服务 API Key（预设 DeepSeek、OpenAI，兼容 OpenAI Chat Completions 接口），采集需在内置浏览器登录抖音。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多关键词依次采集、分析与生成，单轮最多 20 个关键词
- 预设 DeepSeek/OpenAI，支持任意 OpenAI Chat Completions 兼容接口
- 标题与五话题编排，固定话题保序、其余话题补足轮换
- 来源标注区分原始读取、AI 扩展与未核验表达

## 适用场景

- 为抖音作品批量生成带话题的标题
- 挖掘某主题下的搜索相关词与评论需求
- 按项目维护固定话题与禁用词并复用研究结果

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L20: **SeekTitle（搜索标题生成器）是一款面向抖音内容创作者的 Windows 桌面工具。** 输入你要创作的主题关键词，它会采集同主题作品、评论需求和搜索相关词，整理有依据的搜索表达，再结合你设置的固定话题与禁用词生成标题，
> L54: |AI 需求分析|从作品和评论材料中分析用户想找什么，扩展与主题相关的搜索表达|
> L59: |AI 服务配置|预设 DeepSeek、OpenAI；其他 OpenAI Chat Completions 兼容服务可填写接口地址和模型名称|

## 星数曲线

```mermaid
xychart-beta
    title "WSJ694/SeekTitle 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b118fd363338` · [字段定义](../../DATASET.md)*
