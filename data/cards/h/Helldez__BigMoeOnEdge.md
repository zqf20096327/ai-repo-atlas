# Helldez/BigMoeOnEdge

⭐ 1,723 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Helldez/BigMoeOnEdge) · 个人维护 · 中文 README

**在内存不足的设备上流式运行超大 MoE 模型的引擎**

基于 llama.cpp 公共 API 构建的 MoE 推理引擎：把每 token 必读权重与高频专家保留在 VRAM/RAM，其余专家按需从闪存原位读取（只读不写盘）。--auto 规划器读取模型头并测量内存、存储与各计算设备，自动决定权重放置、缓存大小与线程。以桌面/手机应用、bmoe-cli、bmoe-server 形态分发，服务器实现 OpenAI 与 Anthropic API 兼容端点，可一键接入多种编码 Agent，并带自己的文件操作 Agent。提供五平台安装包与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级缓存（VRAM→RAM→Flash）专家流式读取，只读不磨损硬盘
- --auto 规划器按实测硬件自动生成运行方案并记录最快配置
- bmoe-server 提供 OpenAI（/v1/chat/completions、/v1/responses）与 Anthropic（/v1/messages）API，含流式、工具调用与图像
- 支持 Android/iOS/macOS/Windows/Linux 及 CUDA/HIP/Vulkan/OpenCL/Metal/NPU 后端

## 适用场景

- 在 12-16 GB 内存的手机或笔记本上运行数十至数百 GB 的 MoE 模型
- 本地启动 OpenAI 兼容服务器供编码 Agent 连接
- 为单卡或多卡 NVIDIA/AMD 桌面自动生成推理部署方案
- 在租用 GPU 服务器上按需流式加载超大 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Run Mixture-of-Experts models larger than your device's memory. The engine keeps the weights every
> L43: You run it as a desktop or phone app, or as `bmoe-server`, which speaks the OpenAI and Anthropic APIs
> L143: memory runs on it whole. The engine uses llama.cpp's public API, so its quantizations, tokenizers and

## 星数曲线

```mermaid
xychart-beta
    title "Helldez/BigMoeOnEdge 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1115 --> 1778
    line [1170, 1200, 1217, 1253, 1276, 1296, 1326, 1364, 1402, 1429, 1454, 1499, 1528, 1566, 1602, 1618, 1645, 1656, 1673, 1682, 1686, 1695, 1704, 1705, 1713, 1719, 1723]
```

2026-11-27 1,170 → 2026-12-26 1,723（+553）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d49b50de9b93` · [字段定义](../../DATASET.md)*
