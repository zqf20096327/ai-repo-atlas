# Helldez/BigMoeOnEdge

⭐ 1,656 · C++ · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Helldez/BigMoeOnEdge) · 个人维护

**在手机/笔记本/边缘设备上运行超出内存的 MoE 大模型**

构建在 llama.cpp 公共 API 之上的 MoE 推理引擎：将每 token 必读权重与高频专家留在 VRAM/RAM，其余专家按需从闪存原地读取（不写盘），按 VRAM→RAM→Flash 三级缓存组织。提供桌面/手机应用与 bmoe-cli/bmoe-server，服务器暴露 OpenAI 与 Anthropic 兼容 API 并带 Web UI；planner 以 --auto 读取模型头并实测机器后自动决定权重放置、缓存与线程。以各平台安装包发布，另可源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 MoE GGUF、任意量化均可加载，输出与全量驻留内存的模型逐字节一致
- --auto 规划器实测内存/存储/CPU/GPU/NPU 后自动生成分层放置方案
- bmoe-server 提供 OpenAI/Anthropic 兼容 API，支持流式、工具调用与图像
- 覆盖 Android/iOS/macOS/Windows/Linux，支持 CUDA、ROCm、Vulkan、Metal、Hexagon NPU

## 适用场景

- 在 12GB 手机或 16GB 笔记本上运行几十上百 B 的 MoE 模型
- 本地起 OpenAI 兼容服务端供编码 agent 连接
- 在仅有 CPU 或单张小显存显卡的机器上做 LLM 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: and Linux. It is built on llama.cpp.
> L39: You run it as a desktop or phone app, or as `bmoe-server`, which speaks the OpenAI and Anthropic APIs
> L107: The server speaks the OpenAI API (`/v1/chat/completions`, `/v1/responses`) and the Anthropic one

## 星数曲线

```mermaid
xychart-beta
    title "Helldez/BigMoeOnEdge 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 946 --> 1720
    line [1010, 1030, 1040, 1056, 1071, 1085, 1100, 1128, 1170, 1200, 1217, 1253, 1276, 1296, 1326, 1364, 1402, 1429, 1454, 1499, 1528, 1566, 1602, 1618, 1645, 1656]
```

2026-11-18 1,010 → 2026-12-17 1,656（+646）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `0ee06bedc1e6` · [字段定义](../../DATASET.md)*
