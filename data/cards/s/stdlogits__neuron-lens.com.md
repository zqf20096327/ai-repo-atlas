# stdlogits/neuron-lens.com

⭐ 26 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/stdlogits/neuron-lens.com) · [官网](https://neuron-lens.com) · 个人维护

**探索 Qwen3/Gemma 等开源模型中每个神经元与注意力头的激活解释**

一个静态单页站点（Vite/Svelte/TypeScript），展示 neuron-lens 分析生成的预构建目录：权重透镜、最高激活样例与转向检查结果，覆盖 Qwen3/Qwen3.5/Gemma 4/OLMo/Pythia 等模型家族的 MLP 神经元、注意力头、OV/QK 神经元与专家单元，每个单元有地址且可寻址访问。数据托管在 Cloudflare R2，数 GB 不入库，从 Hugging Face 数据集构建。同时面向人类提供使用指南，面向 AI agent 提供 /llms.txt、MCP 服务器与 WebMCP 页面内工具。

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

- 每个神经元/注意力头有可寻址地址（如 /qwen3-8b/L8/mlp344），可链接分享
- MCP 服务器提供 list_models/search_units/get_unit/get_layer 四个工具，无需登录
- 所有地址支持纯 HTML 无脚本阅读
- 目录由 scripts/neurons/ 从 Hugging Face 数据集构建，可自建部署到 Cloudflare Pages

## 适用场景

- 研究中查找某模型中响应特定词或概念的神经元单元
- 让 AI agent 通过 MCP 检索单元激活数据
- 自托管或部署该浏览器站点并管理目录数据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L40: The explorer reads a prebuilt catalog of static JSON (and, for Gemma 4, packs of images and sounds):
> L17: For people: the Guide shows how to use it in research. For AI agents:

## 星数曲线

```mermaid
xychart-beta
    title "stdlogits/neuron-lens.com 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-24"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 26]
```

2026-11-25 26 → 2026-12-24 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `0bd03e722b74` · [字段定义](../../DATASET.md)*
