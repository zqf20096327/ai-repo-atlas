# gufo-org/gufo

⭐ 1,655 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**面向 AMD Ryzen AI 统一内存设备的开源推理引擎**

针对配备统一内存的 AMD Ryzen AI 机器（Strix Halo/Gorgon Halo/Strix Point/Gorgon Point，32–192 GiB）的推理引擎，以单一二进制提供文本、视觉、嵌入、重排序、语音识别/合成、图像、视频与音乐模型服务，内核针对 RDNA 3.5 调优，通过 OpenAI 兼容 API 暴露。每类模型槽位最多两个模型，缓存面向重复发送长对话的编码 agent 设计，支持扩展机制引入自选模型，并可用 USB4 将大模型分布到两台机器。自有代码为 MIT，模型权重保留各自发布方的许可条款。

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

- 单一二进制服务文本/嵌入/语音/图像/视频/音乐等多类模型，OpenAI 兼容 API
- 内核为 AMD 统一内存 APU 编写并在 Strix Halo 上调优
- 面向编码 agent 的缓存机制与扩展注册表（gufo extension install）
- 两台机器经 USB4 联合运行单个大模型

## 适用场景

- 在 Strix Halo 等本地设备上离线运行大语言模型
- 为本地编码 agent 提供 API 服务与长对话缓存
- 本地部署语音识别、语音合成与图像生成服务

## 场景标签

`推理引擎` `图像生成` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L14: Gufo is an open-source inference engine for AMD Ryzen AI machines with
> L17: recognition, speech synthesis, image, video and music models over
> L23: and checks each one against the original before optimizing it. Its cache is built for coding agents that

## 星数曲线

```mermaid
xychart-beta
    title "gufo-org/gufo 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1190 --> 1697
    line [1232, 1238, 1250, 1259, 1278, 1287, 1295, 1303, 1313, 1325, 1339, 1351, 1376, 1400, 1426, 1450, 1497, 1517, 1536, 1552, 1562, 1577, 1589, 1616, 1642, 1655]
```

2026-11-21 1,232 → 2026-12-20 1,655（+423）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `20bd525ff855` · [字段定义](../../DATASET.md)*
