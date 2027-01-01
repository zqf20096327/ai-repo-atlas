# Blacksujit/DataViz-AI

⭐ 14 · Jupyter Notebook · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Blacksujit/DataViz-AI) · [官网](https://dataviz.sujit.top) · 个人维护

**把销售 CSV/Excel 转成带旁白的视频的浏览器端工具**

读取销售 CSV/Excel，在浏览器内分析数据、生成故事线、绘制图表并导出带 AI 旁白与配乐的 9:16/1:1/16:9 视频及 PNG 信息图。核心机制是数据路径全部用确定性代码，只有旁白、AI 背景图等环节调用模型，且所有读取文件的代码均在浏览器运行、无上传端点。提供在线 demo、静态站点部署与 Docker 镜像；完整叙事要求数据含至少一个完整日历年且存在突出月份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代码绘制全部图表与数字，数据中不存在的数值会阻止导出
- 文件在浏览器本地处理，无上传端点
- Kokoro-82M 浏览器端语音旁白，配乐由数据序列生成
- 6 种视频风格预览，可编辑脚本、语音、音乐、logo 等

## 适用场景

- 小企业把年度销售表快速做成可发布的宣传视频
- 为销售数据生成信息图与社媒配文
- 在不上传数据的前提下本地生成数据叙事视频

## 场景标签

`视频生成` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Turn a sales export into a narrated video. Every number comes from your file.
> L45: - **Music made from your numbers**, plus an AI voice-over that runs in your browser.
> L90: The app is a static Next.js export served by nginx. Only the scene description leaves the browser, and only if you

## 星数曲线

```mermaid
xychart-beta
    title "Blacksujit/DataViz-AI 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-31 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9333d59af35e` · [字段定义](../../DATASET.md)*
