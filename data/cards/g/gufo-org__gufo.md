# gufo-org/gufo

⭐ 1,376 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**面向 AMD Strix Halo 单机的开源推理引擎**

针对 AMD Strix Halo（Ryzen AI MAX+ 395，Radeon 8060S/gfx1151，最高 128 GiB 统一内存）的推理引擎：单个二进制提供文本、嵌入、语音、图像与视频模型服务，暴露 OpenAI 兼容 API，内核针对该芯片调优。为重发长对话的编码 agent 设计缓存，通过扩展机制接入更多模型；每个模型附带质量报告，与独立参考输出对比。支持 Linux 与 Windows，通过 podman 容器或 Debian/Nix/源码方式安装。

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

- 单二进制提供文本/嵌入/语音/图像/视频模型的 OpenAI 兼容 API
- 内核针对 Strix Halo 芯片调优，支持最高 128 GiB 统一内存
- 为 coding agent 长对话重发场景设计的缓存
- 扩展注册表可安装官方与社区扩展以新增模型

## 适用场景

- 在 Strix Halo 单机上本地部署并服务多模态模型
- 为编码 agent 提供 OpenAI 兼容的本地推理端点
- 运行 ASR、TTS、图像与视频生成等工作负载

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Gufo is an open-source inference engine for one machine: AMD Strix Halo, the
> L13: OpenAI-compatible APIs, from a single binary with kernels tuned for that chip.
> L85: Any OpenAI client works with the base URL `http://localhost:8080/v1`: Open

## 星数曲线

```mermaid
xychart-beta
    title "gufo-org/gufo 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 857 --> 1423
    line [1020, 904, 1111, 1132, 1144, 1158, 1166, 1170, 1183, 1198, 1208, 1215, 1225, 1232, 1238, 1250, 1259, 1278, 1287, 1295, 1303, 1313, 1325, 1339, 1351, 1376]
```

2026-11-02 1,020 → 2026-12-05 1,376（+356）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `57df0c0452ad` · [字段定义](../../DATASET.md)*
