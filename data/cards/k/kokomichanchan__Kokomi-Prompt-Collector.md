# kokomichanchan/Kokomi-Prompt-Collector

⭐ 4 · C# · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/kokomichanchan/Kokomi-Prompt-Collector) · 个人维护 · 中文 README

**QQ 群 AI 绘画提示词的本地自动收集与整理工具**

面向 QQ 群聊场景的 Windows 桌面工具：通过系统无障碍接口读取 QQNT 聊天窗口中的 AI 绘画提示词，不改 QQ、不注入、不截图；自动沿引用链匹配群友原图并识别 NAI 隐写、ComfyUI、WebUI 等生图元数据。默认纯离线规则收词，可选接入多家模型自动写中文标题、概括与关键词。提供权重高亮、检索筛选、收藏备注、txt/xlsx/zip 导出，单文件免安装运行，数据仅存本地 data/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Windows 无障碍接口读取 QQNT 9.9+ 聊天窗口收词，不注入不截图
- 识别 NAI 隐写、ComfyUI、WebUI 生图元数据并顺引用链配对原图
- 支持 NAI V3～V5、SD、ComfyUI、Midjourney 提示词格式解析
- 主模型/补位模型自动切换，支持 Claude Code、Codex、DeepSeek、Google AI Studio、Ollama

## 适用场景

- 自动收集 QQ 群里群友分享的 AI 绘画提示词并建库
- 从群聊图片反查生成参数并配对原图
- 按标签、群、时间、QQ 号检索和管理提示词收藏
- 导出提示词为 txt/xlsx 或迁移包分享

## 场景标签

`提示工程` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3:  自动收集 QQ 群友分享的 AI 绘画提示词的本地工具
> L22: - 🧠 **离线开箱可用，也支持多模型 AI**：默认纯离线规则即可准确收词（支持 NAI V3～V5、SD、ComfyUI、Midjourney）；也可按需接入 Claude Code、Codex、Antigravity、Dee
> L46: 2. 双击 **`扣扣米提示词收集器.exe`** 即可使用——单文件零依赖，无需安装 Python 或任何运行库、不弹黑框，程序在右下角托盘运行并自动打开浏览器页面（默认 `http://127.0.0.1:8765/`）。

## 星数曲线

```mermaid
xychart-beta
    title "kokomichanchan/Kokomi-Prompt-Collector 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b978a2f27cf9` · [字段定义](../../DATASET.md)*
