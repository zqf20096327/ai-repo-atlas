# poisonxa16/pxa

⭐ 153 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/poisonxa16/pxa) · [官网](https://pxanetwork.com) · 个人维护

**在自有 NVIDIA 显卡上本地运行大模型的免费推理引擎**

PXA 是一个本地 LLM 推理引擎，面向拥有 Tesla P100/V100、GTX 10、RTX 20–40 等 NVIDIA 显卡的用户，支持从 Hugging Face 下载 GGUF 及自研模型文件，自动为显卡选择量化文件与设置，模型超出显存部分驻留 PC 内存。以桌面应用形式提供浏览器聊天页、文件读取、模型下载，并暴露 OpenAI 与 Anthropic 形式的接口供外部工具接入。支持 Linux、Windows 与 Docker，通过 Discord 提供帮助。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Tesla P100/V100、GTX 10、RTX 20–40 系列显卡，单卡或多卡运行
- 根据显卡自动选择模型文件与设置，并解释原因
- 提供 OpenAI 与 Anthropic 形式的本地接口
- 支持 Linux、Windows 和 Docker 运行

## 适用场景

- 在旧款 NVIDIA 显卡上本地运行 35B 级别模型
- 为本地编码工具提供 OpenAI 兼容接口
- 在离线环境中处理长文档聊天

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **One free program for almost everything you want to run on your own NVIDIA card.** Pick a model, press Start. It ru
> L10: - **In one window:** chat in your browser, pictures, your own files, model downloads, ready settings for coding too
> L79: |NVIDIA cards|P100, V100, GTX 10, RTX 20, 30, 40. RTX 50 not yet|CUDA cards|GTX 9xx and up, P100 and RTX 50 (driver

## 星数曲线

```mermaid
xychart-beta
    title "poisonxa16/pxa 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 143 --> 152
    line [144, 146, 149, 151, 151]
```

2026-12-28 144 → 2027-01-02 151（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `70ff966433b9` · [字段定义](../../DATASET.md)*
