# Kerwin75631591/xray-zh.koplugin

⭐ 10 · Lua · MIT · 推送 2026-08-13 · [GitHub](https://github.com/Kerwin75631591/xray-zh.koplugin) · [官网](https://github.com/Kerwin75631591/xray-zh.koplugin/releases) · 个人维护 · 中文 README

**KOReader 中文 X-Ray 插件：AI 分析书中人物/时间线/主题**

基于 koreader-xray-plugin（MIT）的中文本地化分支，在 KOReader 阅读器内用大模型生成书籍辅助分析数据：全书人物、本章人物、时间线、历史人物、地点、主题与无剧透简介。内置 DeepSeek 支持，也可用 Gemini 或 ChatGPT；超长书籍可分段读取正文逐段分析后合并。数据按书缓存、首次获取后离线可用；提供诊断日志与称呼变体匹配。以 Lua 插件目录形式安装到 KOReader，运行需自备 API 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成人物/时间线/历史人物/地点/主题等结构化书籍分析
- 分段获取：读取正文逐段分析，覆盖几百上千章的超长书籍
- 无剧透模式按当前阅读进度生成数据；缓存后完全离线可用
- 默认简体中文界面与中文提示词，内置 DeepSeek 与 Gemini/ChatGPT 接入

## 适用场景

- 在 KOReader 里读长篇小说时查看人物表与时间线
- 读网文或冷门书时基于原文做全书人物提取
- 阅读到一半获取不剧透的后续内容导读

## 场景标签

 · 领域:阅读工具/电子书

## 证据(README 行号)

> L5: 像亚马逊 Kindle X-Ray 一样，用 AI 自动分析你正在读的书：**人物、本章人物、时间线、历史人物、地点、主题、内容简介、作者信息**，全程无剧透，数据缓存后离线可用。
> L8: - 🧠 **内置 DeepSeek 支持**（`deepseek-v4-flash` / `deepseek-v4-pro`，官方最新模型），对中文书籍分析效果出色
> L96: 菜单 → X-Ray → 获取 AI 数据

## 星数曲线

```mermaid
xychart-beta
    title "Kerwin75631591/xray-zh.koplugin 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4724e84dfef0` · [字段定义](../../DATASET.md)*
