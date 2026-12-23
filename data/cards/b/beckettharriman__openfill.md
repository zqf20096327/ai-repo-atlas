# beckettharriman/openfill

⭐ 430 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/beckettharriman/openfill) · [官网](https://github.com/beckettharriman/openfill/releases) · 个人维护

**为 GIMP 3/PhotoCraft 提供本地 GPU 生成式填充与去物的插件**

以插件形式嵌入 GIMP 3.2 与 PhotoCraft 的图像编辑工具，通过本地 ComfyUI 后端提供提示词填充、物体移除、画布扩展、文生图、背景去除（BiRefNet）与放大（Real-ESRGAN/SeedVR2）。生成仅在 127.0.0.1 本机运行，结果落在新图层并单步撤销；模型经模型管理器按显存与磁盘推荐下载并做 SHA-256 校验。可选云后端（OpenRouter/OpenAI 兼容/Gemini）默认关闭。需 NVIDIA 或 RX 7000+ AMD 显卡，Windows/Linux/macOS 可用，处于 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在编辑器内完成填充/去物/扩图/文生图/放大，结果写入新图层且单步撤销
- 本地 ComfyUI 运行，仅监听 127.0.0.1，无账号无遥测，文件按 SHA-256 校验
- 模型管理器按显存与磁盘推荐模型，并可识别已有的 SD1.5/SDXL/FLUX.1 Fill 文件
- 支持远程 GPU（Tailscale/SSH 配对）与 AMD RX 7000+ 显卡

## 适用场景

- 在 GIMP 3 里用提示词填充选区或抹掉照片中的物体
- 不想订阅 Photoshop 生成式工具、希望图像数据不出本机
- 笔记本编辑、台式机跑 GPU 的远程生成工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L15: I moved to GIMP 3 as my Photoshop replacement after paying Adobe an outrageously expensive cancellation fee. GIMP t
> L30: Generation runs in ComfyUI on your machine, listening on `127.0.0.1` only. The network comes into it only when you 

## 星数曲线

```mermaid
xychart-beta
    title "beckettharriman/openfill 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 314 --> 440
    line [324, 341, 353, 356, 361, 367, 369, 370, 374, 376, 377, 378, 381, 386, 387, 389, 392, 394, 399, 400, 402, 423, 430]
```

2026-11-24 324 → 2026-12-23 430（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a49b7cf16c6f` · [字段定义](../../DATASET.md)*
