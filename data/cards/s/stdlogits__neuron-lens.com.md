# stdlogits/neuron-lens.com

⭐ 26 · Svelte · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/stdlogits/neuron-lens.com) · [官网](https://neuron-lens.com) · 组织维护

**开源语言模型神经元与注意力头响应的可视化浏览站点**

一个静态单页应用（Vite + Svelte 5 + TypeScript），读取预构建的静态 JSON 目录，展示 Qwen3/Qwen3.5/Gemma 4/OLMo/Pythia 等开源模型中每个 MLP 神经元、注意力头、OV/QK 神经元等单元的触发词、最强激活示例与转向实验结果。数据来自 neuron-lens 分析（权重透镜、top firings、steering checks），标签由 Claude Haiku 生成。同时提供 MCP 服务器（4 个工具、无需登录）、/llms.txt 与 WebMCP 页内工具供 AI agent 使用。目录数据体积为数 GB，托管于 Cloudflare R2，不在仓库内。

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

- 每个单元有可寻址 URL（如 /qwen3-8b/L8/mlp344），共享链接展示该单元的词汇与图片
- 面向 AI agent 提供 MCP 服务器（list_models/search_units/get_unit/get_layer）与 /llms.txt
- 覆盖多个模型家族及 OLMo 3 七个训练阶段、Pythia 14M–6.9B 等不同规模
- 无脚本环境可用：每个地址以纯 HTML 返回

## 适用场景

- 在机制可解释性研究中查找特定神经元/注意力头的激活模式
- 通过 MCP 让 AI agent 程序化查询模型单元信息
- 本地部署开发服务器浏览或构建目录数据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: neuron-lens.com shows what each neuron and attention head inside open
> L14: The readings come from the neuron-lens analysis (weight lenses, top firings, steering checks), with
> L17: For people: the Guide shows how to use it in research. For AI agents:

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens.com 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-12-20"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 26]
```

2026-11-21 26 → 2026-12-20 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1a39245a4703` · [字段定义](../../DATASET.md)*
