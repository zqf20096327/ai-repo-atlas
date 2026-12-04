# hyperionaidev/smolmaxxing

⭐ 1,205 · Objective-C++ · MIT · 推送 2026-12-03 · [GitHub](https://github.com/hyperionaidev/smolmaxxing) · [官网](https://hyperion-ai.com/products/smolmaxxing) · 组织维护

**在电视盒/旧手机/Kindle 等小设备上运行大模型的技术集合**

在电视盒、旧手机、越狱 iPad、Kindle、MacBook 等 9 种小内存设备上运行 LLM 的工程集合：主体是对 llama.cpp 的补丁（1-bit 查表内核、裁剪词表输出行、MoE 专家按需从闪存分页读取、稠密模型流式加载），M1 设备另用独立 Metal+NEON 引擎（inkling-metal）。仓库提供各设备的实测速度、设置文档、模型文件重建工具、基准日志与 171 次实验的实验记录，并接受社区提交设备数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 llama.cpp 的补丁：1-bit LUT 内核、headless 模式、MoE 专家闪存分页
- 在约 1 GB RAM 设备上运行 8B/16B MoE，手机上运行 35B/80B 模型
- M1 上独立 Objective-C++/Metal+NEON 引擎与 OpenAI 兼容 ink-server
- 附实测基准（results.jsonl）、模型重建工具与 171 次实验的实验记录

## 适用场景

- 在手头的电视盒/旧手机/单板计算机上跑一个本地 LLM
- 为无 dotprod 或 32 位 ARM 设备寻找可用的内核方案
- 参考其实验记录学习小内存推理的工程技巧

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L86: Most of the devices run on a patch over llama.cpp, while the 8 GB Apple M1 (`inkling-metal/`) uses a standalone het
> L90: - **Experts paged from flash.** A mixture-of-experts model only uses a few experts per token. We keep the popular o
> L97: The quickest start is a ready-made model file from Hugging Face. The TV box and iPad files need the patched llama.c

## 星数曲线

```mermaid
xychart-beta
    title "hyperionaidev/smolmaxxing 星数(近 19 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 570 --> 1262
    line [627, 688, 740, 875, 963, 996, 1026, 1059, 1087, 1107, 1123, 1131, 1144, 1154, 1160, 1168, 1176, 1189, 1205]
```

2026-11-13 627 → 2026-12-04 1,205（+578）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0408bea72512` · [字段定义](../../DATASET.md)*
