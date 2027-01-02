# yunwei37/modelos

⭐ 118 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yunwei37/modelos) · [官网](https://arxiv.org/abs/2612.35986) · 个人维护 · 中文 README

**裸机 LLM 推理/训练操作系统：开机即以 HTTP 服务模型**

用 Rust 编写、面向模型的操作系统：无进程、无用户空间、无文件系统，内核直接管理模型权重、KV 缓存、专家与 GPU 程序，从 ring 0 驱动 GPU，并直接沿用 cuBLAS/SGLang 等生产二进制中的 GPU kernel，在单核上完成 tokenization、batching、GPU 启动并响应 HTTP/SSE 请求。针对 OS 级递归自我改进（RSI）设计：Agent 可通过 HTTP Control Interface 修改 16 个可插拔 OS Unit 的参数与策略、或整体替换 OS 镜像，每次更改可撤销。README 未给出构建与启动的安装步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ring 0 直接驱动 GPU，HTTP/SSE 服务与 GPU 启动运行在同一核上
- 16 个可插拔 OS Unit，经 HTTP Tuning API 与 Policy Loader 运行时修改
- 更改控制器先写撤销步骤再应用更改，支持失败回滚与整体 OS 镜像替换
- park/wake 机制：模型状态可驻留 host RAM 或冷 NVMe 后唤醒

## 适用场景

- 在裸机或 GPU 直通的 KVM 虚机上直接启动并提供模型 HTTP 服务
- 多模型共享单卡显存、按需借还 VRAM 的服务场景
- 让 Agent 在真实流量上做可撤销的参数与策略调优实验

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L13: ModelOS is an operating system built for models, written in Rust. It has no
> L18: HTTP/SSE requests with tokenization, batching and GPU launch all on one core.
> L26:  RSI loop of four stages joined in a circle. Faster OS, so models run faster: a Control Interface over HTTP, with a

## 星数曲线

```mermaid
xychart-beta
    title "yunwei37/modelos 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 93 --> 119
    line [95, 98, 100, 104, 107, 108, 111, 112, 114, 115, 116, 117, 117]
```

2026-12-04 95 → 2027-01-02 117（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `75bdc12eea3e` · [字段定义](../../DATASET.md)*
