# vok-sh/vok

⭐ 46 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/vok-sh/vok) · [官网](https://vok.sh) · 组织维护

**面向开发者的零 Python 本地 LLM 与多模态推理引擎及 LLVM 编译器**

单一原生二进制提供本地 LLM 推理服务，暴露 OpenAI、Anthropic 与 MCP API 及 /monitor 监控页面，支持 NVIDIA/AMD/Apple GPU（CUDA/ROCm/Metal）与 CPU；另含 @vok/ai-media 模块，在进程内运行 25+ 多模态模型家族（图像生成、视频、3D、语音克隆/TTS/ASR、OCR），无 Python 与 PyTorch 依赖。同时包含自举的 LLVM 编译器（TypeScript 语法）、VokDB 数据库与实时 Web 应用框架。安装提供 curl 脚本、签名归档下载与源码构建三种方式。项目处于 0.y.z Developer Preview 阶段，语法与 ABI 在 1.0 前仍会变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单一原生二进制同时提供 OpenAI/Anthropic/MCP API 与 /monitor 仪表盘
- 25+ 原生多模态模型家族：图像/视频/3D/语音/OCR，零 Python、零 PyTorch
- 支持 Linux/macOS/Windows 安装脚本及 Ed25519 签名验证的归档下载
- 自托管 LLVM 编译器（TypeScript 语法）与 VokDB 数据库

## 适用场景

- 在本地 GPU 上部署兼容 OpenAI API 的 LLM 服务
- 命令行生成图像、视频、3D 模型与语音转录
- 编译 TypeScript 语法代码为静态原生二进制
- 搭建内置数据库与实时热更新的 Web 应用

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: **Zero-Python local LLM & multimodal (image, video, audio, 3D) inference engine — built in a self-hosted LLVM langua
> L24: ### Track 1 — Local LLM Serving (CUDA / ROCm / Metal / CPU)
> L26: One native binary serves OpenAI, Anthropic, and MCP APIs plus a live `/monitor` dashboard on NVIDIA, AMD and Apple 

## 星数曲线

```mermaid
xychart-beta
    title "vok-sh/vok 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 38 --> 47
    line [39, 41, 45, 46, 46]
```

2026-12-21 39 → 2027-01-02 46（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `c286b931c565` · [字段定义](../../DATASET.md)*
