# gufo-org/gufo

⭐ 1,873 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**AMD Ryzen AI 硬件的本地推理引擎，单二进制提供多种模型 API**

面向带统一内存的 AMD Ryzen AI 机器（Strix Halo、Gorgon Halo、Strix Point、Gorgon Point，32–192 GiB）的推理引擎：单一二进制内运行文本、视觉、嵌入、重排、语音识别与合成、图像、视频、音乐模型，通过 OpenAI 兼容 API 对外服务。内核针对 RDNA 3.5 调优，按类别/槽位管理模型（每槽至多两个），为编码 Agent 的长对话提供缓存，扩展机制可接入自选模型，还支持双机 USB4 跨机运行大模型。通过 Podman 容器快速启动，也提供 Debian/Arch 包、Nix、源码构建与 Windows 原生运行。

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

- 单一二进制服务语言、嵌入、重排、语音、图像、视频、音乐模型
- OpenAI 兼容 API，兼容 Open WebUI、OpenAI SDK、Codex 等
- 面向编码 Agent 的长对话缓存与扩展机制
- 模型逐个对照原始输出做质量校验，附质量报告

## 适用场景

- 在 Strix Halo 等本地机器上离线运行大模型
- 为本地部署的编码 Agent 提供缓存加速的推理服务
- 用一台设备同时跑文本与语音/图像伴随模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Gufo is an open-source inference engine for AMD Ryzen AI machines with
> L17: recognition, speech synthesis, image, video and music models over
> L18: OpenAI-compatible APIs, from a single binary with kernels tuned

## 星数曲线

```mermaid
xychart-beta
    title "gufo-org/gufo 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1257 --> 1929
    line [1313, 1325, 1339, 1351, 1376, 1400, 1426, 1450, 1497, 1517, 1536, 1552, 1562, 1577, 1589, 1616, 1642, 1655, 1681, 1709, 1728, 1741, 1756, 1774, 1788, 1821, 1873]
```

2026-12-01 1,313 → 2026-12-30 1,873（+560）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fbf99bd5c3c0` · [字段定义](../../DATASET.md)*
