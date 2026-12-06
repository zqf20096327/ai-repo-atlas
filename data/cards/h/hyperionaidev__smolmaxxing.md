# hyperionaidev/smolmaxxing

⭐ 1,221 · Objective-C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/hyperionaidev/smolmaxxing) · [官网](https://hyperion-ai.com/products/smolmaxxing) · 组织维护

**在电视盒/旧手机等小设备上运行大模型的方法与实测集**

一个让 260K 到 80B 参数模型在 1 GB 级内存设备上运行的工程项目：基于对 llama.cpp 的补丁和独立的 Metal/NEON 引擎，通过 1-bit 查找表内核、裁剪词表、MoE 专家从闪存按需分页、稠密模型流式读取等手段扩展可运行模型规模；README 记录了 9 台设备（电视盒、越狱 iPad、Android 手机、Kindle、M1 Mac）的实测速度，提供各设备的设置文档、模型文件下载与重建脚本，并接受社区提交结果。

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

- 对 llama.cpp 的补丁：1-bit LUT 内核、无 dotdotprod 内核版本、专家分页与闪存流式读取
- M1 设备使用独立 Objective-C++/Metal + ARM64 NEON/SDOT 引擎（inkling-metal/）并提供 OpenAI 兼容 ink-server
- 9 台设备的实测数据（results.jsonl 与原始日志），171 个实验的完整记录
- 提供 SmolChat TV 应用，开机即启动离线聊天服务

## 适用场景

- 在闲置电视盒/旧平板上离线运行本地聊天模型
- 在无 dotdotprod 扩展或 32 位 ARM 的旧设备上部署推理
- 为超过内存的 MoE 模型配置闪存分页方案并复现基准

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  smolmaxxing: run the biggest model you can on the smallest hardware you own. 260K to 80B parameters.
> L86: Most of the devices run on a patch over llama.cpp, while the 8 GB Apple M1 (`inkling-metal/`) uses a standalone het

## 星数曲线

```mermaid
xychart-beta
    title "hyperionaidev/smolmaxxing 星数(近 21 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 568 --> 1280
    line [627, 688, 740, 875, 963, 996, 1026, 1059, 1087, 1107, 1123, 1131, 1144, 1154, 1160, 1168, 1176, 1189, 1205, 1217, 1221]
```

2026-11-13 627 → 2026-12-06 1,221（+594）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5c76cfd102fa` · [字段定义](../../DATASET.md)*
