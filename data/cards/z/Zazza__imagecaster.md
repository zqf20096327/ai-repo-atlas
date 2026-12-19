# Zazza/imagecaster

⭐ 29 · Go · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Zazza/imagecaster) · 个人维护

**本地显卡上用自然语言生成与编辑图像的桌面应用**

由桌面端与服务器端组成的双程序架构：桌面端提供风格选择、提示词生成、后处理卡片（编辑、重绘、去物、修复、特效）、历史与队列；服务器端在显卡上运行 stable-diffusion.cpp 生成图像、llama.cpp 驱动本地提示词/视觉助手、ONNX Runtime + DWPose 做姿态检测。二者可分居局域网两台机器，无服务器时应用进入受限模式。模型按显存分版本从目录一键下载，照片不出本地网络。另提供 imagecaster-mcp 供 AI 客户端调用生成与编辑功能。Windows/Linux/macOS 提供免安装压缩包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语言模型将任意语言的描述合并为提示词，技术参数内置在风格中
- 12 张后处理卡片：指令编辑、重绘、去物/换物、旧照修复、特效、非 AI 校正与配方
- 应用与服务器可分处局域网两机，GPU 单队列按 VRAM 预算调度
- imagecaster-mcp 服务器使 Claude Desktop 等 AI 客户端可调用生成、upscale、编辑

## 适用场景

- 用自己的显卡在本地免费生成图像，照片不上传外部服务
- 对旧照片做修复、换装、去物等指令式批量编辑
- 家庭场景用 PIN 保护的安全模式过滤内容
- 通过 MCP 让 AI 代理代为生成和修饰图片

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A desktop app that turns a plain-language description into a finished image — on your own graphics card.**
> L21: - **Imagecaster Server** — runs the models on the graphics card: stable-diffusion.cpp for images, llama.cpp for the
> L112: A graphics card is recommended: NVIDIA uses the CUDA build, other cards the Vulkan build, Macs use Metal. Without 

## 星数曲线

```mermaid
xychart-beta
    title "Zazza/imagecaster 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-12-05", "2026-12-19"]
    y-axis "stars" 24 --> 30
    line [25, 26, 28, 29, 29]
```

2026-11-20 25 → 2026-12-19 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5746bf9a5022` · [字段定义](../../DATASET.md)*
