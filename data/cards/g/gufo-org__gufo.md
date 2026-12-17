# gufo-org/gufo

⭐ 1,616 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**面向 AMD Strix Halo 单机的开源推理引擎，提供 OpenAI 兼容 API**

针对 AMD Ryzen AI MAX+ 395（gfx1151，最高 128 GiB 统一内存）的推理引擎，单个二进制内提供文本、嵌入、语音、图像与视频模型服务，通过 OpenAI 兼容 API 暴露，支持 Linux 与 Windows。机制上为每个用例固定一个模型并对照原始参考做质量报告，缓存针对 coding agent 的长对话重发场景设计，扩展机制允许接入更多模型。自身代码 MIT，模型权重沿用各发布方许可。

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

- 文本/嵌入/语音/图像/视频模型由单二进制提供，OpenAI 兼容 API
- 针对 gfx1151 芯片调优内核，支持最高 128 GiB 统一内存
- 缓存为 coding agent 重发长对话场景设计
- 扩展注册表可安装社区模型扩展

## 适用场景

- 在 Strix Halo 主机上用 OpenAI SDK 或 Codex 等 agent 调用本地模型
- 为本地应用提供语音识别、TTS、图像与视频生成接口
- 长上下文 coding agent 场景下的本地推理服务

## 场景标签

`推理引擎` `语音合成` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L14: Gufo is an open-source inference engine for one machine: AMD Strix Halo, the
> L17: OpenAI-compatible APIs, from a single binary with kernels tuned for that chip.
> L89: Any OpenAI client works with the base URL `http://localhost:8080/v1`: Open

## 星数曲线

```mermaid
xychart-beta
    title "gufo-org/gufo 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1170 --> 1627
    line [1208, 1215, 1225, 1232, 1238, 1250, 1259, 1278, 1287, 1295, 1303, 1313, 1325, 1339, 1351, 1376, 1400, 1426, 1450, 1497, 1517, 1536, 1552, 1562, 1577, 1589]
```

2026-11-18 1,208 → 2026-12-17 1,589（+381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3f7c82b6e694` · [字段定义](../../DATASET.md)*
