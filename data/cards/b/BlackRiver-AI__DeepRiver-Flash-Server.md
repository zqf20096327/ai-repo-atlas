# BlackRiver-AI/DeepRiver-Flash-Server

⭐ 7 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/BlackRiver-AI/DeepRiver-Flash-Server) · [官网](https://github.com/BlackRiver-AI/DeepRiver-Flash-Server#readme) · 组织维护

**面向 AMD Strix Halo 的本地 DeepSeek 大模型推理服务器**

在单台 128 GB 统一内存的 AMD Strix Halo 机器上运行完整 DeepSeek V4.1 Flash 1214 checkpoint（384 专家、1M 上下文）的本地推理服务器。checkpoint 无法整体装入内存，项目将其分为设备驻留、主机映射只读、NVMe 流式三类存储，靠四个机制工作：带 LRU 缓存的专家流式读取、SSD 逐行读取 Engram 表、DSpark 投机解码、按组件持久化 prompt 缓存。引擎为固定 commit 的上游 Gufo 加六补丁系列，提供 OpenAI/Anthropic 兼容 HTTP 接口；README 明确验证记录限于单机单会话配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家流式加载：40 层全部 384 专家经 89.3 GiB 缓存从 NVMe 流式读取
- SSD 逐行读取 103 GiB Engram 表，不整体上传
- DSpark 三段式投机解码，贪心输出与不开投机时字节一致
- OpenAI 与 Anthropic 兼容 HTTP 端点（/v1/chat/completions、/v1/messages）

## 适用场景

- 在单台 128 GB Strix Halo 机器上本地运行完整 384 专家 checkpoint
- 通过 OpenAI 兼容接口接入本地代理/agent 工作流
- 复现其验证与基准测试流程

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A local, OpenAI-compatible inference server that runs the complete DeepSeek V4.1 Flash 1214 checkpoint — all 384 rou
> L14: DeepRiver is not a new inference engine. It is the upstream Gufo engine at a pinned commit, a six-patch series that
> L148:     C["OpenAI / Anthropic client"] --> H["HTTP server<br/>/v1/chat/completions<br/>/v1/messages"]
> L153: The server is OpenAI- and Anthropic-compatible at the edge and single-provider underneath. A request either restor

## 星数曲线

```mermaid
xychart-beta
    title "BlackRiver-AI/DeepRiver-Flash-Server 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 4 --> 8
    line [5, 7, 7]
```

2026-12-17 5 → 2026-12-24 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `217e41e09d4f` · [字段定义](../../DATASET.md)*
