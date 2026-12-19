# stdlogits/neuron-lens.com

⭐ 26 · Svelte · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/stdlogits/neuron-lens.com) · [官网](https://neuron-lens.com) · 组织维护

**开放语言模型神经元与注意力头激活解释的可视化网站**

静态单页应用（Vite + Svelte 5 + TypeScript），展示多个开源模型（Qwen3/Qwen3.5/Gemma 4/OLMo/Pythia 等）中每个神经元与注意力头响应什么、激活最强的样本及 steering 效果。数据来自 neuron-lens 分析（weight lenses、top firings、steering checks），标签由 Claude Haiku 生成。面向研究者提供 Guide，面向 AI agent 提供 /llms.txt、MCP 服务器与 WebMCP 页面工具。目录数据（数 GB）托管于 Cloudflare R2，不入仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个神经元/注意力头有可寻址路径（如 /qwen3-8b/L8/n344）
- 提供 MCP 服务器（list_models/search_units/get_unit/get_layer，免登录）
- 目录数据托管在 Cloudflare R2，构建脚本从 Hugging Face 数据集生成
- 纯静态 HTML 输出，无需脚本即可阅读

## 适用场景

- 研究语言模型内部单元的激活模式
- 让 AI agent 通过 MCP 查询模型内部单元信息
- 本地开发或部署该解释目录站点

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: neuron-lens.com shows what each neuron and attention head inside open
> L13: For people: the Guide shows how to use it in research. For AI agents:
> L36: The explorer reads a prebuilt catalog of static JSON (and, for Gemma 4, packs of images and sounds):

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens.com 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-12-19"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 26]
```

2026-11-20 26 → 2026-12-19 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a466aa625b9b` · [字段定义](../../DATASET.md)*
