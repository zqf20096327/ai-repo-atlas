# gufo-org/gufo

⭐ 1,450 · C++ · MIT · 推送 2026-12-08 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**面向 AMD Strix Halo 单机的一体化推理引擎**

为 AMD Strix Halo（Ryzen AI MAX+ 395，Radeon 8060S/gfx1151，最高 128 GiB 统一内存）设计的开源推理引擎，以单一二进制提供文本、嵌入、语音、图像与视频模型的推理服务，通过 OpenAI 兼容 API 对外暴露。面向拥有该硬件的用户，内置面向 coding agent 的缓存、模型扩展机制，每个模型附独立参照的质量报告。支持 Linux 与 Windows，Debian 包、Nix、容器与源码构建多种安装方式。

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

- 单二进制覆盖文本/嵌入/ASR/TTS/图像/视频模型，经 OpenAI 兼容 API 服务
- 针对 gfx1151 芯片调优的内核，支持最高 128 GiB 统一内存
- 为重发长对话的 coding agent 设计的缓存机制
- 扩展机制可接入自定义模型（gufo extension install）

## 适用场景

- 在 Strix Halo 机器上本地跑文本、语音、图像与视频模型
- 为 coding agent 提供本地 OpenAI 兼容 API 与长对话缓存
- 接入 Open WebUI、OpenAI SDK 或其他 agent 客户端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Gufo is an open-source inference engine for one machine: AMD Strix Halo, the
> L12: unified memory. It serves text, embedding, speech, image and video models over
> L13: OpenAI-compatible APIs, from a single binary with kernels tuned for that chip.

## 星数曲线

```mermaid
xychart-beta
    title "gufo-org/gufo 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1080 --> 1457
    line [1111, 1132, 1144, 1158, 1166, 1170, 1183, 1198, 1208, 1215, 1225, 1232, 1238, 1250, 1259, 1278, 1287, 1295, 1303, 1313, 1325, 1339, 1351, 1376, 1400, 1426, 1426]
```

2026-11-08 1,111 → 2026-12-08 1,426（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `40b9d63baff0` · [字段定义](../../DATASET.md)*
