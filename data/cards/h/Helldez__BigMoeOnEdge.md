# Helldez/BigMoeOnEdge

⭐ 1,713 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Helldez/BigMoeOnEdge) · 个人维护 · 中文 README

**在内存不足的设备上运行超大 MoE 模型的本地推理引擎**

基于 llama.cpp 公共 API 的推理引擎：以 VRAM/RAM/Flash 三级缓存按需从闪存读取专家权重，使超出内存容量的 MoE GGUF 模型可在手机、笔记本与台式机上运行，输出与全量内存运行逐字节一致。内置 --auto 规划器，读取模型头并测量机器（内存、存储速度、CPU/GPU/NPU）后决定权重分布与缓存大小。以桌面/手机应用、CLI（bmoe-cli）与本地服务器（bmoe-server，暴露 OpenAI 与 Anthropic API）形式提供，覆盖 Android/iOS/macOS/Windows/Linux。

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

- 三级缓存（VRAM/RAM/Flash）流式读取专家权重，模型可大于内存
- --auto 规划器测量机器后自动决定权重放置、缓存大小与线程
- bmoe-server 兼容 OpenAI 与 Anthropic API，支持流式、工具调用与图像
- 支持任意 MoE GGUF 与任意量化，无按模型编写的代码

## 适用场景

- 在 12-16 GB 内存的手机或笔记本上运行百亿级 MoE 模型
- 本地起一个 OpenAI 兼容服务器给编码 Agent 使用
- 混合使用 CPU、多张不同厂商显卡与 NPU 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: and Linux. It is built on llama.cpp.
> L39: You run it as a desktop or phone app, or as `bmoe-server`, which speaks the OpenAI and Anthropic APIs
> L145: With `--auto` the planner reads the model's header and measures the machine: memory, storage speed,

## 星数曲线

```mermaid
xychart-beta
    title "Helldez/BigMoeOnEdge 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1039 --> 1774
    line [1100, 1128, 1170, 1200, 1217, 1253, 1276, 1296, 1326, 1364, 1402, 1429, 1454, 1499, 1528, 1566, 1602, 1618, 1645, 1656, 1673, 1682, 1686, 1695, 1704, 1705, 1713]
```

2026-11-25 1,100 → 2026-12-24 1,713（+613）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a6efe9a5a16b` · [字段定义](../../DATASET.md)*
