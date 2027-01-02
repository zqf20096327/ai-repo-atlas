# b3yotch/Marketing-Automation

⭐ 10 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/b3yotch/Marketing-Automation) · 个人维护

**给电商品牌：从产品 URL 自动生成广告图与视频的多代理流水线**

基于 LangGraph 的多代理流水线，输入产品 URL 或 CSV，依次执行：抓取产品页并做研究、生成广告策略与提示词、在 ComfyUI 中生成候选图像、按主题自动选帧，并可选用经批准的帧生成短视频。研究阶段使用本地 Ollama 模型与 Playwright，内容合规用 Llama Guard 3 检查，代理 2/3 需要 Groq API key。提供图像人工审核脚本、阶段 checkpoint 输出、可选 Langfuse 可观测性栈与 GPU 内存档位配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 多代理流水线：URL→研究→策略→提示词→图像→选帧→视频
- 研究阶段使用本地 Ollama 模型（qwen3.5:4b、llama-guard3:1b）
- 提供逐帧人工审核脚本（approve/replace/skip/view）与 SQLite checkpoint
- 可选 Langfuse 可观测性栈与 GPU 内存档位配置（laptop_6gb/co_resident）

## 适用场景

- 批量输入产品 URL 批量生成各主题的电商广告图
- 审核 AI 选出的图像后再进入视频生成环节
- 在 6 GB 显存的笔记本 GPU 上本地运行业务流程

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A multi-agent LangGraph pipeline for ecommerce brands: give it a product URL (or a CSV of URLs) and it scrapes the p
> L11:   -> Agent 1: Research (Playwright + Ollama + reference photo)
> L45: - **Agent 4 (images):** ComfyUI running with `juggernautXL_ragnarok.safetensors` (core nodes only).

## 星数曲线

```mermaid
xychart-beta
    title "b3yotch/Marketing-Automation 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `52ad7c360d4f` · [字段定义](../../DATASET.md)*
