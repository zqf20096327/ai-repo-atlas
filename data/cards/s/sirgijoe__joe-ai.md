# sirgijoe/joe-ai

⭐ 14 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/sirgijoe/joe-ai) · [官网](https://sirgijoe.com/joe/) · 个人维护

**本地运行的 AI agent：夜间在你 PC 上完成写作/图片/视频/语音任务**

免费开源的本地桌面 AI agent，面向想在自有电脑上离线批量产出内容的用户。睡前提交任务清单，软件用 Ollama 运行的本地 LLM 生成写作（分段长文、CSV 表格、代码草稿）并通过 ComfyUI 生成图片与短视频，附带 58 个工具（转录、朗读、校对、摘要、改写、批处理图片）与夜间定时队列、监视文件夹。AiGent 模式可自主规划并分步执行任务，代码运行于隔离沙盒且高风险能力默认关闭。设置需联网下载模型，夜间任务本身不外发数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 写作分段执行并自检，不确定内容标记 [CHECK]
- 通过 ComfyUI 生成图片：21 种风格、每图 4 个版本、支持导入自有 workflow
- AiGent agent：自主规划任务、代码先写测试并在无网络沙盒运行
- MCP 连接器：Claude Desktop、ChatGPT desktop、Cursor、LM Studio 等可调用其工具

## 适用场景

- 睡前排好商品描述、社交帖子等批量写作任务，早上取草稿
- 本地批量生成产品图、漫画、涂色页等图片素材
- 把录音转成字幕与要点笔记、把文档转成 MP3 朗读
- 通过监视文件夹自动处理放入的音频或文件

## 场景标签

`AI 写作` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L13: Joe does the grunt work on your own computer while you sleep. You hand him a list of jobs
> L47: **Pictures and short videos** (with ComfyUI, a free image program)
> L84: **Joe-AiGent, the agent** (Tools **F3** > OPEN JOE-AIGENT)

## 星数曲线

```mermaid
xychart-beta
    title "sirgijoe/joe-ai 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-09 14 → 2026-12-11 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `6105327c1b3b` · [字段定义](../../DATASET.md)*
