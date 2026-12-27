# vok-sh/vok

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/vok-sh/vok) · [官网](https://vok.sh) · 组织维护

**给开发者的零 Python 本地 LLM/多模态推理引擎与自托管编译器**

以自研 LLVM 语言（TypeScript 语法）构建的平台：Track 1 用单个原生二进制在本地提供 OpenAI/Anthropic/MCP 风格的 LLM 服务并带 /monitor 仪表盘；Track 2 在进程内运行 25+ 多模态模型家族（图像/视频/3D/语音/OCR），零 Python、零 PyTorch；Track 3 提供编译到静态原生二进制的编译器、.vhtml 实时 Web 应用与 VokDB 数据库。处于 Developer Preview 0.y.z，语法与 ABI 在 1.0 前仍会变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制提供 OpenAI/Anthropic/MCP API 与 /monitor 仪表盘
- 25+ 多模态模型家族进程内 GPU 推理，零 Python/PyTorch/ComfyUI
- 编译器经 LLVM 产出约 984 KiB 静态原生二进制
- VokDB 兼容 PostgreSQL 16 wire protocol，含 SIMD 列式 SQL

## 适用场景

- 在本地 GPU/CPU 上运行并服务 LLM，无需云账号
- 命令行生成图像、视频、转写语音、输出 3D GLB 模型
- 用 TypeScript 语法编写编译为原生二进制的程序与 Web 应用

## 场景标签

`推理引擎` `多模态` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Zero-Python local LLM & multimodal (image, video, audio, 3D) inference engine — built in a self-hosted LLVM langua
> L29: vok serve qwen3.5-0.8b          # starter model (CPU or GPU) over OpenAI / Anthropic / MCP API + /monitor
> L94: ## Maturity (Developer Preview `0.y.z`)

## 星数曲线

```mermaid
xychart-beta
    title "vok-sh/vok 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-27"]
    y-axis "stars" 38 --> 42
    line [39, 41, 41]
```

2026-12-21 39 → 2026-12-27 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d0ce558bd523` · [字段定义](../../DATASET.md)*
