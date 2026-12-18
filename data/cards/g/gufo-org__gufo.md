# gufo-org/gufo

⭐ 1,616 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**面向 AMD Strix Halo 单机的开源推理引擎，提供多模态模型服务**

Gufo 是一个开源推理引擎，专为 AMD Strix Halo（Ryzen AI MAX+ 395，gfx1151）单机设计，利用其最高 128 GiB 统一内存。单个二进制内提供文本、嵌入、语音、图像与视频模型服务，暴露 OpenAI 兼容 API，缓存机制面向重发长对话的编码 agent，扩展机制允许用户接入自己的模型。支持 Linux 与 Windows。模型经质量报告与独立参照对比后方可优化。Gufo 代码为 MIT 许可，各模型权重沿用发布方条款，部分为非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制提供文本、嵌入、语音、图像与视频模型，OpenAI 兼容 API
- 缓存机制面向重发长对话的编码 agent
- 扩展注册表可在不改动引擎的情况下加装模型（gufo extension install）
- 模型可经 USB4 跨两台 Strix Halo 机器运行

## 适用场景

- 在 Ryzen AI MAX+ 395 工作站上本地部署文本与图像模型服务
- 为本地编码 agent 提供带长对话缓存的推理后端
- 通过 OpenAI 兼容 API 接入 Open WebUI、OpenAI SDK、Codex 等客户端
- 本地运行语音识别、TTS 与视频生成模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Gufo is an open-source inference engine for one machine: AMD Strix Halo, the
> L16: unified memory. It serves text, embedding, speech, image and video models over
> L17: OpenAI-compatible APIs, from a single binary with kernels tuned for that chip.

## 星数曲线

```mermaid
xychart-beta
    title "gufo-org/gufo 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1175 --> 1656
    line [1215, 1225, 1232, 1238, 1250, 1259, 1278, 1287, 1295, 1303, 1313, 1325, 1339, 1351, 1376, 1400, 1426, 1450, 1497, 1517, 1536, 1552, 1562, 1577, 1589, 1616]
```

2026-11-19 1,215 → 2026-12-18 1,616（+401）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `91b5b01b93f1` · [字段定义](../../DATASET.md)*
