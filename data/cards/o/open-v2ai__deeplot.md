# open-v2ai/deeplot

⭐ 20 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/open-v2ai/deeplot) · 个人维护 · 中文 README

**对话式图表生成工具：聊天描述即出图**

基于 Gradio 与 Agents 构建的 Web 应用：用户在输入框用自然语言描述想创建的图表，应用调用 OpenAI API 生成 Python 绘图代码，在右侧展示图表与对应代码，可修改代码后重新执行、继续对话迭代调整。支持 Matplotlib、Seaborn 等绘图库与图像下载。要求 Python 3.11+，提供本地部署与 Docker 部署两种方式。中文字体适配与代码安全（Graudrail）两项功能尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述生成图表及对应 Python 代码
- 支持 Matplotlib、Seaborn 等绘图库
- 支持修改代码重新执行与对话迭代修改图表
- 支持图像下载

## 适用场景

- 用中文描述快速生成折线图、饼图、热力图等图表
- 通过对话反复调整图表颜色、图例、网格线等细节
- 查看并修改生成的绘图代码后重新执行

## 场景标签

`数据分析` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Deeplot** 是一个基于 Gradio 和 Agents 的打造的对话生成图表工具！
> L73: 1. 在输入框中描述您想要创建的图表
> L75: 3. 在右侧查看生成的图表和对应的 Python 代码

## 星数曲线

```mermaid
xychart-beta
    title "open-v2ai/deeplot 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-30 20 → 2026-12-31 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `9cdbdc2c4dfb` · [字段定义](../../DATASET.md)*
