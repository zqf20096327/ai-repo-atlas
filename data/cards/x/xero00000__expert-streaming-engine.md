# xero00000/expert-streaming-engine

⭐ 48 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xero00000/expert-streaming-engine) · [官网](https://github.com/xero00000/expert-streaming-engine/releases/latest) · 个人维护

**让消费级 PC 跨 GPU/RAM/NVMe 流式运行大型本地 MoE 模型**

基于 ik_llama.cpp 与 llama.cpp 构建的本地推理引擎，将多块不匹配的消费级 GPU、内存与 NVMe 组合为分层存储，流式加载跨三层（VRAM/内存/NVMe）的 MoE 模型与大上下文 KV 缓存。提供 --kv-auto 动态扩容、TMU 纹理压缩 KV、多 GPU io_uring 加载器等运行时特性，附带 ese 编码 agent CLI 与 ESE Studio 桌面/Android 应用，支持 Windows/Linux/Android。MIT 许可，提供已发布版本下载、CI 与社区 Discord，另附 Vane DSL 与训练配套组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 层流式架构：VRAM SLRU + 锁页内存 + io_uring O_DIRECT NVMe
- --kv-auto 预扫描 VRAM 自动计算上下文上限并在线扩容
- 硬件 TMU 纹理 KV 压缩（CUDA 与 Vulkan，33/33 一致性）
- 一键 ESE Studio 桌面与 Android 应用及 Desktop LAN Server

## 适用场景

- 在 8–10 GB 显卡上本地运行大型 MoE 模型与百万 token 上下文
- 用闲置的游戏 GPU 组成多卡本地推理服务器
- 从笔记本或 Android 设备通过 LAN 远程操控多 GPU 工作站

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Built on `ik_llama.cpp` and `llama.cpp`, ESE turns mismatched consumer GPUs, regular PC RAM, NVMe storage, and Andro
> L34: Most local inference engines hit a hard wall as soon as a model or conversation outgrows a single card's VRAM. ESE 

## 星数曲线

```mermaid
xychart-beta
    title "xero00000/expert-streaming-engine 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 50
    line [21, 22, 25, 26, 29, 30, 31, 33, 35, 36, 37, 48, 48]
```

2026-12-02 21 → 2027-01-01 48（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `92d17900d936` · [字段定义](../../DATASET.md)*
