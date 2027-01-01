# qingcaimaomao/LLM-SMDX

⭐ 7 · C · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/qingcaimaomao/LLM-SMDX) · 个人维护 · 中文 README

**仅几 MB 的 C 语言本地 LLM 推理运行时**

LLM-SMDX 是用 C 实现的本地 LLM 推理运行时，支持 GGUF 与 .mtmd 容器格式，默认 CPU 推理，OpenGL/Vulkan/OpenGL ES/CUDA 为可选后端。提供 CLI、HTTP 服务、completion 与多模态（图片输入）等多个工具，预编译产物含 x86_64 Linux GPU 库，可从源码用 build.sh 编译，支持 Android/Termux 环境。README 声明当前为技术预览版本，非生产级服务；部分代码使用 AI 辅助并经人工审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- C 实现的本地推理运行时，支持 GGUF 与 .mtmd 容器
- 默认 CPU 推理，Vulkan/OpenGL/CUDA 等为可选 GPU 后端
- 附带 CLI、HTTP 服务、completion、多模态多套工具
- 提供 x86_64 Linux 预编译 GPU 库，支持 Android/Termux

## 适用场景

- 在低端设备或 Android/Termux 上本地运行 GGUF 模型
- 本地起 HTTP 服务接入 LLM 推理
- 命令行做文本补全与图片多模态推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L35: LLM-SMDX 是一个用 C 实现的本地推理运行时
> L38: OpenGL Vulkan OpenGL ES CUDA 为可选后端

## 星数曲线

```mermaid
xychart-beta
    title "qingcaimaomao/LLM-SMDX 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-23 5 → 2027-01-01 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `798988a9b858` · [字段定义](../../DATASET.md)*
