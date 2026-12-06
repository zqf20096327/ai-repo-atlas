# itstxl/arcangel

⭐ 45 · C++ · MIT · 推送 2026-12-05 · [GitHub](https://github.com/itstxl/arcangel) · 个人维护

**Intel Arc GPU 上本地推理 Inkling 2 Mini 的引擎**

为单一模型 Inkling 2 Mini 与 Intel Xe2 GPU 家族（Arc B570/B580、Pro B50/B60/B70、Lunar Lake 140V）编写的本地推理引擎，提供 OpenAI 兼容 API 供 opencode 等编程 agent 直接调用。每张卡提供全 VRAM 与专家卸载两套配方，支持推测解码（copy drafting 与 DFlash2/DSpark 草稿模型）、长上下文与对话缓存。安装脚本检测显卡、下载模型、编译引擎并设置 systemd 用户服务；可原生或 Docker 运行。仅监听 localhost，无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每卡两套配方：全 VRAM 或专家卸载到系统内存
- 推测解码：copy drafting 与 DFlash2/DSpark 草稿模型
- OpenAI 兼容 API（127.0.0.1:8082/v1），对话缓存避免重读 prompt
- 一键安装脚本自动检测显卡并编译引擎，支持 Docker

## 适用场景

- 在 Intel Arc 显卡上本地运行 Inkling 2 Mini 编码模型
- 为 opencode 等编程 agent 提供本地模型后端
- 大上下文长文档的本地推理（96k 至 1M 配置）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast local coding model for Intel Arc GPUs.** ArcAngel is an inference engine written for one model,
> L6: OpenAI-compatible API, so opencode and other coding agents can use it directly.
> L15: - **One-command install.** `./install.sh` detects the card, picks the right model, and sets up the server and

## 星数曲线

```mermaid
xychart-beta
    title "itstxl/arcangel 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 14 --> 47
    line [16, 19, 22, 29, 34, 36, 45]
```

2026-11-29 16 → 2026-12-06 45（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6b12e3479221` · [字段定义](../../DATASET.md)*
