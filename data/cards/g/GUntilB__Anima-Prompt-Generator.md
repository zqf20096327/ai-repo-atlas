# GUntilB/Anima-Prompt-Generator

⭐ 15 · Python · GPL-3.0 · 推送 2026-11-24 · [GitHub](https://github.com/GUntilB/Anima-Prompt-Generator) · [官网](https://registry.comfy.org/nodes/anima-prompt-generator) · 个人维护 · 中文 README

**ComfyUI 节点：本地 LLM 把想法转成经校验的 Anima Danbooru 提示词**

一组 ComfyUI 自定义节点，含两个核心组件：LM Studio 节点把任意语言的想法发给本地 LLM 生成 Danbooru 标签与短描述；Prompt Builder 节点对照约 8 万条 Danbooru 标签与 1.7 万别名的字典检查每个标签，修正人名顺序、连字符、别名，删除不存在的标签与角色已有的发色瞳色，并按固定分组顺序拼装最终提示词。支持 sfw/nsfw/custom 三种配置、答案缓存、按需加载与卸载模型以释放显存，提供从 Danbooru 更新字典的节点与命令行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 80,000 标签与 17,000 别名字典自动校验与修正，输出变更报告
- 本地 LLM（LM Studio 服务器）生成提示词，支持缓存与按需加载/卸载释放显存
- sfw/nsfw/custom 三种提示词配置，系统提示词文件可随时编辑
- 内置 23 个 LLM 用例的模型基准表与 Danbooru 字典更新工具

## 适用场景

- 为 Anima 图像模型从一句话生成结构正确的 Danbooru 提示词
- 修正 LLM 写出的错误标签（人名顺序、别名、不存在的标签）
- 在 ComfyUI 工作流中按 sfw/nsfw 配置批量生成提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Write a short idea in any language. A local LLM turns it into Danbooru tags and a short description, and a builder c
> L19: 1. **Anima LM Studio (prompt LLM)** sends your idea and a system prompt to a local LM Studio server and gets back l
> L75: - LM Studio with its local server enabled. Only LM Studio has been tested. Servers that offer `/v1/models` and `/v1

## 星数曲线

```mermaid
xychart-beta
    title "GUntilB/Anima-Prompt-Generator 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-23", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `276d72a242d4` · [字段定义](../../DATASET.md)*
