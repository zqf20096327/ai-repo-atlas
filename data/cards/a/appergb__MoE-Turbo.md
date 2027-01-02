# appergb/MoE-Turbo

⭐ 110 · C++ · 推送 2026-12-26 · [GitHub](https://github.com/appergb/MoE-Turbo) · [官网](https://github.com/appergb/MoE-Turbo) · 个人维护 · 中文 README

**Windows 8GB 显卡本地运行 35B MoE 模型的推理引擎**

面向 Windows 的本地 MoE 推理引擎，目标是在 8GB 显存的笔记本上运行 Qwen4-35B-A3B 类稀疏模型。机制包括：热专家驻留 VRAM、冷专家与分层 KV 流转到内存和 NVMe、DFlash2 块级推测解码、预热取与 Windows 原生调度，宣称支持完整 1M 上下文。通过一键 CMD 脚本自动完成环境、引擎与模型资产配置，本地提供 OpenAI/Anthropic/Gemini 三种原生 API 端点与只读监控面板，另有 Python 加载 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 热专家驻留 VRAM、冷专家走 CPU DDR5，配合三级 KV（VRAM/锁页内存/NVMe）
- DFlash2 块级推测解码：草稿成块预测、目标模型并行验证后整块接受
- 本地原生提供 OpenAI/Anthropic/Gemini 三种 API 协议端点
- 一键 MoE-Turbo.cmd 完成环境/引擎/模型自动配置，无需管理员权限

## 适用场景

- 在 8GB 显存的 Windows 笔记本上本地运行 35B 稀疏 MoE 模型
- 为已有的 OpenAI/Anthropic/Gemini 客户端提供本地推理后端
- 在本地处理长文档与大型代码库的全量上下文会话
- 通过 Python API 在代码内直接加载模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7:  High-performance local MoE inference engine for Windows · Full 1M context · OpenAI / Anthropic / Gemini native APIs
> L53: |⇄|**OpenAI / Anthropic / Gemini APIs**|Three native local streaming protocols ready for whatever client or SDK you
> L99: You'll want **Windows 10 / 11 x64**, ideally with an **8 GB+ NVIDIA RTX 40 series GPU** (RTX 20 / 30 / 50 are suppo

## 星数曲线

```mermaid
xychart-beta
    title "appergb/MoE-Turbo 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 102 --> 111
    line [103, 105, 106, 108, 110, 110]
```

2026-12-26 103 → 2027-01-02 110（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8070667cad6d` · [字段定义](../../DATASET.md)*
