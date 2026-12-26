# hyperionaidev/smolmaxxing

⭐ 1,283 · C · MIT · 推送 2026-12-06 · [GitHub](https://github.com/hyperionaidev/smolmaxxing) · [官网](https://hyperion-ai.com/products/smolmaxxing) · 组织维护

**在电视盒/旧手机等极小硬件上运行大模型的 llama.cpp 补丁集**

基于 llama.cpp 的补丁项目，目标是在电视盒、旧平板、手机、路由器等低配设备上运行尽可能大的语言模型（260K 到 80B 参数）。核心机制包括：为 Cortex-A55/A7 等芯片定制的 1-bit/2-bit/ternary 内核、裁剪低频词表输出行以减少 RAM 占用、MoE 专家按需从闪存分页读取、稠密模型超内存流式加载。仓库内含 9 台设备的实测数据、补丁、跨编译工具、基准结果与 SmolChat TV 应用；Apple Silicon Metal 引擎已移至独立的 smol-metal 仓库。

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

- 1-bit LUT 内核与针对无 dot-product 指令芯片的内核版本
- MoE 专家闪存分页：1 GB RAM 运行 8B/16B MoE，手机运行 35B/80B MoE
- 词表裁剪（headless）降低 RAM 占用
- 提供 zig 跨编译静态 aarch64/armv7 二进制的封装

## 适用场景

- 在闲置电视盒或旧平板上离线跑一个本地聊天模型
- 在只有几百 MB 可用 RAM 的设备上测试最小可行 LLM 推理
- 为 32 位 ARM 设备交叉编译 LLM 推理二进制

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: TV boxes, old phones and tablets, single-board computers and routers all have a CPU, some RAM and flash storage tha
> L99: Every device in this repo runs on a patch over llama.cpp. The main ideas:

## 星数曲线

```mermaid
xychart-beta
    title "hyperionaidev/smolmaxxing 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1131 --> 1296
    line [1144, 1154, 1160, 1168, 1176, 1189, 1205, 1217, 1221, 1222, 1227, 1236, 1237, 1246, 1256, 1259, 1260, 1263, 1264, 1269, 1272, 1276, 1280, 1282, 1283, 1283]
```

2026-11-27 1,144 → 2026-12-26 1,283（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `85793a567605` · [字段定义](../../DATASET.md)*
