# gufo-org/gufo

⭐ 1,497 · C++ · MIT · 推送 2026-12-10 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**面向 AMD Strix Halo 单机的开源 AI 推理引擎，提供 OpenAI 兼容 API**

Gufo 是针对 AMD Strix Halo（Ryzen AI MAX+ 395，Radeon 8060S/gfx1151，最高 128 GiB 统一内存）这一款硬件的开源推理引擎，以单个二进制提供文本、嵌入、语音、图像与视频模型的推理服务，对外暴露 OpenAI 兼容 API，内核针对该芯片调优。每个用例只支持一个模型，并对照原始参考输出做质量报告；缓存针对编码 agent 重发长对话的场景设计；可通过扩展注册表添加自定义模型。运行于 Linux（发布构建与测试平台）与 Windows 原生环境，提供 Debian 包、Nix、源码构建与容器运行方式。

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

- 以单二进制服务文本、嵌入、语音、图像与视频模型，OpenAI 兼容 API
- 内核针对 Strix Halo（gfx1151）与 128 GiB 统一内存调优
- 面向编码 agent 的长对话缓存机制
- 扩展注册表可在不改动引擎的情况下添加模型

## 适用场景

- 在 Strix Halo 单机上通过 OpenAI 兼容 API 提供本地模型服务
- 为编码 agent 提供长对话缓存的推理后端
- 接入 Open WebUI、OpenAI SDK、Codex 等 OpenAI 客户端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Gufo is an open-source inference engine for one machine: AMD Strix Halo, the
> L17: OpenAI-compatible APIs, from a single binary with kernels tuned for that chip.
> L22: against the original before optimizing it. Its cache is built for coding agents

## 星数曲线

```mermaid
xychart-beta
    title "gufo-org/gufo 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1125 --> 1530
    line [1158, 1166, 1170, 1183, 1198, 1208, 1215, 1225, 1232, 1238, 1250, 1259, 1278, 1287, 1295, 1303, 1313, 1325, 1339, 1351, 1376, 1400, 1426, 1450, 1497, 1497]
```

2026-11-12 1,158 → 2026-12-11 1,497（+339）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0c0969d83bbc` · [字段定义](../../DATASET.md)*
