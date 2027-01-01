# chenyumo166/moziAI-35B-A3B-MOE-MTP

⭐ 14 · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/chenyumo166/moziAI-35B-A3B-MOE-MTP) · 个人维护 · 中文 README

**本地部署的 Qwen4-35B-A3B 金融向量化量化模型构建（GGUF）**

基于阿里 Qwen4-35B-A3B（35B MoE，每 token 激活 3B）的本地部署构建：作者自研分层混合量化将模型压至单个 24.68 GiB GGUF 文件，并编写内嵌于 chat template 的三层任务分型协议（七维推理、主动检索声明、Loop 自校正循环），权重为纯 PTQ、无协议训练。引擎按可用显存自适应分配权重与 KV cache，其余驻留系统内存；默认上下文 256K，实测最高 512K，支持视觉投影器（可选）与图像/图表输入。面向想在单张消费级 GPU 上运行 35B 级 MoE 且需要现成协议格式的团队与个人开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层混合量化使 35B MoE 以 24.68 GiB 单文件在消费级 GPU 运行
- 协议层内嵌 GGUF 模板，无需模板参数即生效（120 题自测集 92%）
- 实测上下文档位 150K/256K/512K/500K，基座原生上限 1M
- 可选 586 MiB 视觉投影器，支持图像、图表与视频输入

## 适用场景

- 在单张 20 GB 显卡上本地运行 35B 级 MoE 模型
- 一次读入整本长文档做分析（500K 上下文档位）
- 需要现成的任务分型/检索声明对话模板格式

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L22: # MoziAier-35B V4.0 - a locally deployable hybrid-quantized build of Qwen4-35B-A3B
> L30: MoziAier-35B V4.0 is a local deployment build of **Qwen4-35B-A3B** - Alibaba Qwen's open-weight 35B MoE (35B total 
> L36: **Who it is for**: teams and individual developers who want 35B-class MoE on one local card, and who need a ready-m

## 星数曲线

```mermaid
xychart-beta
    title "chenyumo166/moziAI-35B-A3B-MOE-MTP 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-16", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b3546f099a98` · [字段定义](../../DATASET.md)*
