# sagedockerfile/topaz-photo-ai-3-pro-portable

⭐ 150 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/sagedockerfile/topaz-photo-ai-3-pro-portable) · 个人维护

**Windows x64 离线本地 AI 图像处理运行时打包（v2.3.5）**

自称 Topaz Photo AI 3 Pro 的便携版仓库，将预编译的 CUDA、TensorRT、DirectML 运行时打包到隔离目录，面向 Windows 10/11 用户在本地运行量化模型（FP8/INT4/GGUF），无需系统级 Python 或修改 CUDA PATH。提供批量队列与工作流持久化、可选 localhost API 服务器，全部离线执行。安装方式为门户页面提供的安装命令或下载 .zip 解压。需 NVIDIA CUDA 12+ 或 DirectML GPU，最低 6 GB VRAM。仓库含 src/workspace.py 与 config/settings.json。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包 CUDA/TensorRT/DirectML 预编译运行时到隔离目录
- 支持 FP8/INT4/GGUF 量化模型的本地运行与 VRAM 管理
- 批量队列与工作流持久化，100% 离线执行
- 可选 localhost API 服务器

## 适用场景

- 在 Windows 本地离线运行量化 AI 图像模型
- 避免全局 Python/CUDA 环境冲突的便携式部署
- 用消费级 GPU（8-24 GB VRAM）运行大模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: **Topaz Photo AI 3 Pro** is a self-contained, portable 64-bit AI generation and local inference workspace for Windo
> L21: - **100% Offline Local Execution**: Runs entirely on your local hardware with an optional localhost API server.

## 星数曲线

```mermaid
xychart-beta
    title "sagedockerfile/topaz-photo-ai-3-pro-portable 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 149 --> 157
    line [156, 150]
```

2026-12-02 156 → 2026-12-03 150（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `07989296edca` · [字段定义](../../DATASET.md)*
