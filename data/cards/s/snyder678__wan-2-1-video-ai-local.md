# snyder678/wan-2-1-video-ai-local

⭐ 142 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/snyder678/wan-2-1-video-ai-local) · 个人维护

**Windows 便携版 ComfyUI 打包环境：本地运行 Wan 2.1 视频生成模型**

面向 Windows 10/11 的自包含便携式 AI 生成与本地推理工作区，打包 Wan 2.1 视频模型与 ComfyUI。将预编译的 CUDA、TensorRT、DirectML 运行时装入隔离目录，支持 FP8/INT4/GGUF 量化模型，无需修改全局 Python 或 CUDA PATH。宣称 6 GB 显存起步、12 GB 以上推荐，可 100% 离线运行并提供可选 localhost API 服务器；安装方式为门户 setup 命令或下载 .zip 解压。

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

- 自包含便携目录，无需全局 Python 或 CUDA PATH 修改
- 支持 FP8 / INT4 / GGUF 量化模型在 8–24 GB 消费级 GPU 上运行
- 打包预编译 CUDA / TensorRT / DirectML 运行时
- 批处理队列与工作流持久化，可选 localhost API 服务器

## 适用场景

- 本地离线生成 Wan 2.1 视频
- 在消费级显卡上运行量化视频模型
- 避免污染全局 Python 环境地运行 ComfyUI 工作流

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **Wan 2.1 Video AI Local ComfyUI Installer** is a self-contained, portable 64-bit AI generation and local inference
> L34: |**GPU**|NVIDIA RTX / GTX (CUDA 12+) or AMD/Intel (DirectML)|

## 星数曲线

```mermaid
xychart-beta
    title "snyder678/wan-2-1-video-ai-local 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 141 --> 150
    line [149, 142]
```

2026-12-02 149 → 2026-12-03 142（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `4745261df01b` · [字段定义](../../DATASET.md)*
