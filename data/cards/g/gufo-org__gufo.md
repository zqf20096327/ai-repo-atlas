# gufo-org/gufo

⭐ 1,788 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**面向 AMD Ryzen AI 统一内存设备的开源推理引擎**

为带统一内存的 AMD Ryzen AI 机器（Strix Halo/Gorgon Halo/Strix Point/Gorgon Point，32–192 GiB）提供的单二进制推理引擎，以 OpenAI 兼容 API 提供文本、嵌入、重排序、语音识别与合成、图像、视频与音乐模型服务。按模型类别与槽位管理（每槽至多两个模型），内核针对 RDNA 3.5 调优，缓存面向 coding agents 的长对话重发场景，支持扩展安装第三方模型，两台机器可经 USB4 联合运行大模型。运行于 Linux 与 Windows。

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
- 内核针对 RDNA 3.5 统一内存 APU 编写与调优
- 面向 coding agents 长对话的缓存机制，支持扩展注册表安装模型
- 支持两台机器经 USB4 联合运行单一大模型

## 适用场景

- 在 Strix Halo 等本地设备上托管多种模态的模型服务
- 为 coding agents 提供本地 OpenAI 兼容推理后端
- 按机器内存选择可容纳的模型类别并组合 companion 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Gufo is an open-source inference engine for AMD Ryzen AI machines with
> L18: OpenAI-compatible APIs, from a single binary with kernels tuned
> L115: Any OpenAI client works with the base URL `http://localhost:8080/v1`: Open

## 星数曲线

```mermaid
xychart-beta
    title "gufo-org/gufo 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1246 --> 1837
    line [1295, 1303, 1313, 1325, 1339, 1351, 1376, 1400, 1426, 1450, 1497, 1517, 1536, 1552, 1562, 1577, 1589, 1616, 1642, 1655, 1681, 1709, 1728, 1741, 1756, 1774, 1788]
```

2026-11-28 1,295 → 2026-12-27 1,788（+493）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3938dd697013` · [字段定义](../../DATASET.md)*
