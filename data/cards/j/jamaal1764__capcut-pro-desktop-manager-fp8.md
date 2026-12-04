# jamaal1764/capcut-pro-desktop-manager-fp8

⭐ 74 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/jamaal1764/capcut-pro-desktop-manager-fp8) · [官网](https://befreg.com.py/channel.php?rel=capcut-pro-desktop-manager-fp8) · 个人维护

**给 Windows 用户的便携式本地量化模型推理运行环境**

自称面向 Windows 10/11 x64 的便携 AI 推理工作区：将预编译的 CUDA、TensorRT、DirectML 运行时打包在隔离目录中，无需修改全局 Python 或 CUDA PATH 即可本地运行 FP8/INT4/GGUF 量化模型。README 称支持 FlashAttention 与 TensorRT 加速、批量队列与工作流持久化、完全离线执行及本地 API 服务器。安装方式为从发布页获取安装命令或下载 zip 解压。README 未展示具体源码内容，仓库结构与描述间存在不一致（目录含 workspace.py，描述称便携包）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包预编译 CUDA/TensorRT/DirectML 运行时的隔离便携目录
- 支持 FP8/INT4/GGUF 量化模型，VRAM 目标 8–24 GB 消费级 GPU
- 宣称 100% 离线本地执行，附带可选 localhost API 服务器
- 批量队列与生成工作流的保存/重载

## 适用场景

- 在 Windows 本地 GPU 上运行量化模型
- 避免修改系统级 Python 与 CUDA 环境变量
- 离线环境下的本地模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **CapCut Pro Desktop Configuration Utility** is a self-contained, portable 64-bit AI generation and local inference
> L21: - **100% Offline Local Execution**: Runs entirely on your local hardware with an optional localhost API server.

## 星数曲线

```mermaid
xychart-beta
    title "jamaal1764/capcut-pro-desktop-manager-fp8 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 66 --> 170
    line [162, 153, 74]
```

2026-12-02 162 → 2026-12-04 74（-88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `c1a4f84a606a` · [字段定义](../../DATASET.md)*
