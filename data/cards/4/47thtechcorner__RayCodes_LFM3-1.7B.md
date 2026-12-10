# 47thtechcorner/RayCodes_LFM3-1.7B

⭐ 3 · Python · 推送 2026-10-28 · [GitHub](https://github.com/47thtechcorner/RayCodes_LFM3-1.7B) · [官网](https://youtu.be/9W65wLAiwEQ) · 个人维护

**面向边缘设备的 1.7B 本地 AI agent 模型仓库**

提供 LiquidAI LFM3-1.7B 边缘 agent 语言模型的本地部署材料：基于三混合架构（13 个门控短卷积、5 个滑窗注意力块、6 个全局注意力层），支持 256K 上下文窗口，4-bit 量化下约占 1.0 GB 内存。README 给出 Windows PowerShell 流程：创建虚拟环境、pip 安装依赖、下载 GGUF 并注册到 Ollama，随后运行 main.py 生产流水线。列出合同审计、电商浏览器操作、API 路由等用例，并附未来路线图（Playwright 集成、多模态、本地 RAG、LoRA 微调）。附 YouTube 教程链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1.73B 参数三混合架构，4-bit 量化约 1.0 GB RAM
- 支持 256K 上下文窗口
- WebArena Verified 38.42 分
- Ollama 注册 GGUF 的本地运行流程

## 适用场景

- 本地审计 250K token 的企业合同与政策文件
- 接入无头浏览器自动化多步结账流程
- 在笔记本/边缘设备上将客户消息转为 API 调度

## 场景标签

`浏览器自动化` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L12: > **LiquidAI/LFM3-1.7B** is a next-generation edge agent language model built on an automated hardware-in-the-loop 
> L18: |**Browser Action Sequencer**|Automated web shopping & checkout steps|E-commerce web store catalog HTML|Interactive

## 星数曲线

```mermaid
xychart-beta
    title "47thtechcorner/RayCodes_LFM3-1.7B 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d9c19f49681f` · [字段定义](../../DATASET.md)*
