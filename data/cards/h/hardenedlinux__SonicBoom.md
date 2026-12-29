# hardenedlinux/SonicBoom

⭐ 60 · C++ · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/hardenedlinux/SonicBoom) · [官网](https://hardenedvault.com/sonicboom/) · 组织维护

**单 .so 的 C++/CUDA AI 编译器运行时：LLM/图像/视频/TTS/训练七模态推理**

以 C++23 与 CUDA 编写、经 C ABI 暴露、以 GNU Guile 为一等语言，并通过 OpenAI 兼容 HTTP 服务（boom serve）提供本地推理。单库支持 LLM 生成、图像/视频生成、TTS、抠图、音效与多头分类七类模态，以及在量化 GGUF 上做 LoRA/QLoRA 训练，并有确定性输出与投机解码。安装以 Linux x86-64 的 tarball/Debian 包发布，另有 Vulkan 构建覆盖部分模态。对比数据均来自其自带基准测试脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 libsonicboom.so 驱动 LLM、图像、视频、TTS、抠图、音效、分类七类模态
- boom serve 提供 OpenAI 兼容服务、嵌入式 Web UI 与远程瘦客户端
- 在量化 7B–9B GGUF 上支持 QLoRA 训练，含 --resume 与 PEFT 导出
- 发布 Linux x86-64 tarball/Debian 包，另有零 CUDA 依赖的 Vulkan 构建

## 适用场景

- 在单张 8 GB 显卡上本地运行大模型推理与图像/视频/TTS 生成
- 对量化 GGUF 做本地 QLoRA 微调并导出适配器
- 通过 OpenAI 兼容接口在本地提供模型服务

## 场景标签

`语音合成` `视频生成` `微调` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L6: **An optimized AI compiler. No Python. One `.so`.**
> L16: SonicBoom is written from the ground up in C++ and CUDA, exposed through a
> L101: - **One gateway.** `boom serve --models-dir DIR` discovers seven model kinds
> L185: Linux x86-64 packages are published with every release; no build step and no

## 星数曲线

```mermaid
xychart-beta
    title "hardenedlinux/SonicBoom 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 34 --> 62
    line [37, 36, 37, 40, 41, 42, 43, 52, 51, 52, 59, 60, 60]
```

2026-11-30 37 → 2026-12-29 60（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `9d1cc0d9a26d` · [字段定义](../../DATASET.md)*
