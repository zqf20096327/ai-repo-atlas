# gufo-org/gufo

⭐ 1,681 · C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**面向 AMD Ryzen AI APU 的本地推理引擎：单二进制服务多类模型**

面向配备统一内存的 AMD Ryzen AI 机器（Strix Halo、Gorgon Halo、Strix Point、Gorgon Point，32–192 GiB）的开源推理引擎，以单个二进制提供语言与视觉、嵌入、重排序、语音识别与合成、图像、视频和音乐模型服务，暴露 OpenAI 兼容 API。内核针对 RDNA 3.5 调优，支持 Linux 与 Windows。按模型类别与槽位管理（每槽至多两个模型），内置面向 coding agent 长对话的缓存，支持模型扩展与跨两台机器的 USB4 组合运行。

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

- 单二进制提供文本/嵌入/语音/图像/视频/音乐模型的 OpenAI 兼容 API
- 内核为 AMD 统一内存 APU（RDNA 3.5）编写与调优
- 面向 coding agent 重发长对话场景的缓存
- 模型扩展机制与 Loom 包运行支持；两台机器经 USB4 联合运行大模型

## 适用场景

- 在 Strix Halo 等 Ryzen AI 机器上本地部署大模型并提供 API 服务
- 为 coding agent 提供带缓存的本地推理后端
- 同一台机器上组合运行文本模型与语音/图像伴随模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Gufo is an open-source inference engine for AMD Ryzen AI machines with
> L17: recognition, speech synthesis, image, video and music models over
> L18: OpenAI-compatible APIs, from a single binary with kernels tuned

## 星数曲线

```mermaid
xychart-beta
    title "gufo-org/gufo 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1194 --> 1725
    line [1238, 1250, 1259, 1278, 1287, 1295, 1303, 1313, 1325, 1339, 1351, 1376, 1400, 1426, 1450, 1497, 1517, 1536, 1552, 1562, 1577, 1589, 1616, 1642, 1655, 1681]
```

2026-11-22 1,238 → 2026-12-21 1,681（+443）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `17e6e083a0a8` · [字段定义](../../DATASET.md)*
