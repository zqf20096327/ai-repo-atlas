# gufo-org/gufo

⭐ 1,426 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**面向 AMD Strix Halo 单机的开源推理引擎，统一提供多模态模型服务**

Gufo 是一个开源推理引擎，针对 AMD Strix Halo（Ryzen AI MAX+ 395，Radeon 8060S/gfx1151，最高 128 GiB 统一内存）单一机器调优内核，以单个二进制文件通过 OpenAI 兼容 API 提供文本、嵌入、语音、图像和视频模型服务。支持编码代理场景的长对话缓存、模型扩展注册表（gufo extension install），每个模型带质量报告并与独立参考对比。Linux 为主发布平台，原生支持 Windows；提供 Debian 包、Nix、源码构建等安装途径。自身代码 MIT 许可，模型权重遵循各自发布方条款。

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
- 内核针对 Strix Halo (gfx1151) 调优，支持 128 GiB 统一内存
- 为编码代理的长对话重发场景构建的缓存机制
- 扩展机制可添加额外模型（gufo extension install）

## 适用场景

- 在 AMD Strix Halo 单机上本地运行大模型推理服务
- 为编码代理（如 Codex、Open WebUI）提供本地 OpenAI 兼容后端
- 本地运行语音识别、TTS、图像与视频生成等多种模态模型

## 场景标签

`推理引擎` `多模态` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L10: Gufo is an open-source inference engine for one machine: AMD Strix Halo, the
> L13: OpenAI-compatible APIs, from a single binary with kernels tuned for that chip.
> L86: Any OpenAI client works with the base URL `http://localhost:8080/v1`: Open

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3d13e1ec6309` · [字段定义](../../DATASET.md)*
