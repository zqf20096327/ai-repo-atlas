# Lemoine08/comfyui-desktop-suite

⭐ 180 · Go · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/Lemoine08/comfyui-desktop-suite) · 个人维护

**面向 Windows 用户的 ComfyUI 预配置便携版与安装包分发**

将 ComfyUI 打包为 Windows 10/11 x64 的预配置发行版，提供 Setup 安装程序与便携 ZIP 两种形式。捆绑嵌入式 Python 3.12 运行时、CUDA 12.6/Triton/SageAttention-2 轮子与 C++ 运行库，支持 FP8、GGUF、EXL2 量化权重加载与显存卸载，内置 OpenAI 兼容 REST API 服务器与带批量队列的 WebUI。安装方式为下载可执行文件、解压 ZIP 或运行一条 PowerShell 远程脚本命令；ZIP 带密码保护（README 标注为 2026）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预编译 Windows x64 便携环境，含 CUDA 12.6、Triton、SageAttention-2 轮子
- 嵌入式 Python 3.12 零依赖运行时与自动模型检查点下载
- 支持 FP8/GGUF/EXL2 量化权重加载与 VRAM offloading
- 本地 OpenAI 兼容 REST API 服务器与批量队列 WebUI

## 适用场景

- 在 Windows 上以解压即用的方式运行 ComfyUI
- 加载量化模型并利用显存卸载降低 VRAM 占用
- 通过本地 API 服务器批量排队执行任务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: **ComfyUI** (`v2.4.3`) is a pre-configured 64-bit Windows 10/11 distribution bundling `ComfyuiDesktopSuite-Setup.exe
> L28: - Precompiled Windows x64 portable environment with CUDA 12.6, Triton, and SageAttention-2 wheels
> L31: - Local OpenAI-compatible REST API server and WebUI dashboard with batch queue support


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `0740f834e325` · [字段定义](../../DATASET.md)*
