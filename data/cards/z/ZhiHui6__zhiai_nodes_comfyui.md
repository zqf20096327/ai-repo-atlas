# ZhiHui6/zhiai_nodes_comfyui

⭐ 187 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/ZhiHui6/zhiai_nodes_comfyui) · 个人维护 · 中文 README

**为 ComfyUI 用户提供提示词、翻译、视觉理解等56个自定义节点**

面向 ComfyUI 用户的自定义节点合集，含56个节点，分为文本处理、提示词处理、图像处理、电影后期、视频、音乐、潜空间与加载器八类。其中 AI 相关节点包括：连接本地 LM Studio 的图像理解节点、通过 OpenAI 兼容在线接口的图像理解在线版、内置 AI 扩写的标签选择器，以及集成百度/阿里云/有道/智谱AI/谷歌等六种翻译引擎的多平台翻译节点；图像缩放、文本合并等大量节点不依赖 AI 模型。安装方式为将仓库放入 ComfyUI 节点目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 56个节点覆盖文本、提示词、图像、视频、音频处理等八类
- 多平台翻译节点集成6种引擎，含免密钥免费翻译回退链
- LM Studio 本地视觉理解与 OpenAI 兼容在线多模态接口两种图像理解路径
- 内置中英双语词典，随 ComfyUI 语言设置自动切换

## 适用场景

- 在 ComfyUI 工作流中生成和扩写 AI 绘画提示词
- 通过本地 LM Studio 或在线接口在工作流里做图像理解
- 工作流内的中英提示词翻译与批量图像格式转换

## 场景标签

`提示工程` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L9: 这是一个由 **Binity** 精心创建的 ComfyUI 自定义节点工具合集，旨在为用户提供一系列实用、高效的节点，以增强和扩展 ComfyUI 的功能。本节点集包含56个功能节点，涵盖文本处理、提示词优化、图像处理、翻译工具、
> L44:  LM Studio节点 <code>LMStudioNode</code>
> L48:  图像理解在线版 <code>ImageUnderstandingOnline</code>

## 星数曲线

```mermaid
xychart-beta
    title "ZhiHui6/zhiai_nodes_comfyui 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 183 --> 188
    line [184, 185, 186, 187, 187]
```

2026-11-27 184 → 2026-12-26 187（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f650b17da57f` · [字段定义](../../DATASET.md)*
