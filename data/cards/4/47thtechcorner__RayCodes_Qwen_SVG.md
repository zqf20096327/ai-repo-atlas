# 47thtechcorner/RayCodes_Qwen_SVG

⭐ 8 · HTML · 推送 2026-12-11 · [GitHub](https://github.com/47thtechcorner/RayCodes_Qwen_SVG) · [官网](https://youtu.be/hKupHv8Cj2Y) · 个人维护

**本地用 Qwen 模型生成含动画与声音的单文件 SVG 图形**

受阿里巴巴 Qwen-SVG 研究启发的本地多模态实验项目：通过 Ollama 运行 qwen2.5-coder 模型，从自然语言请求生成单文件 SVG，整合可编辑矢量图形、CSS 关键帧动画、实时排版与纯代码浏览器音频合成。README 提供三个生产测试工作流（纯代码声音生成、单文件动画故事、实时声音与图形编辑器），Windows PowerShell 环境下以 venv + pip 安装依赖并注册自定义模型运行时。仅提供 Windows 安装说明，且官方 Qwen-SVG 权重尚未发布，当前依赖 Coder 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama 本地运行 qwen2.5-coder:3b 生成 SVG 代码
- 单文件 SVG 内整合矢量图形、CSS 动画、文字与纯代码音频
- 生成矢量场景保留分组图层，便于局部编辑重配色
- 音频以 Web Audio 合成方式嵌入，无需外部音频文件

## 适用场景

- 从文字描述生成可在浏览器直接播放的动画图形卡片
- 为网页嵌入无外部资源依赖的提示音与音效
- 制作单文件、可移植的动画说明图

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L13: > **A local, browser-playable multimodal lab inspired by Alibaba's Qwen-SVG research—unifying editable vector graph
> L32: ollama pull qwen2.5-coder:3b

## 星数曲线

```mermaid
xychart-beta
    title "47thtechcorner/RayCodes_Qwen_SVG 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-21"]
    y-axis "stars" 4 --> 9
    line [5, 8, 8]
```

2026-12-14 5 → 2026-12-21 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `54bd1d7bcc1a` · [字段定义](../../DATASET.md)*
