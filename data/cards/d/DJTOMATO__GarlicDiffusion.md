# DJTOMATO/GarlicDiffusion

⭐ 8 · C · GPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/DJTOMATO/GarlicDiffusion) · [官网](https://djtomato.github.io/GarlicDiffusion) · 个人维护

**在 PS4 主机 GPU 上离线运行 Stable Diffusion 的 homebrew**

以 PS4 homebrew PKG 形式发布的本地文生图与放大工具，直接在 PS4/PS4 Slim/PS4 Pro 的 GCN GPU 上通过 22 个手写 OpenCL 计算内核运行 SD 1.5 与 SDXL，并内置 Real-ESRGAN 做 1080p/4K 放大，全程离线运行。提供 DualShock 4 操作的电视端 Studio 界面、浏览器 Web Studio（端口 8081）、自动面部/眼睛修复（ADetailer 式裁切重绘）、Kohya LoRA 零 VRAM 融合、GPU 温度监控降频保护，以及 A1111/OpenAI 兼容 API 和 Discord Bot 接口。需 GoldHEN 环境，模型从 GitHub/Hugging Face 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SD 1.5 与 SDXL 双引擎，22 个 OpenCL GCN 内核经 PM4 命令缓冲派发
- 内置 Real-ESRGAN 放大（512→1080p，PS4 Pro 可至 4K）
- 自动动漫面部检测与高清重绘修复（ADetailer）
- A1111 /sdapi/v1/txt2img 与 OpenAI /v1/images/generations 兼容 API

## 适用场景

- 在 PS4 上无需 PC 离线生成动漫图像与壁纸
- 用 Real-ESRGAN 把低分辨率图放大到 1080p/4K
- 给局域网内其他设备提供 OpenAI 兼容的文生图 API

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: **Native Stable Diffusion 1.5, SDXL & Real-ESRGAN 1080p/4K AI Upscaling running directly on a PlayStation 4 or PS4 P
> L43: |**Dual SD 1.5 & SDXL GCN Engine**|22 custom zero-scratch OpenCL GCN (`gfx701`) compute kernels dispatched via hand
> L101: - A **PS4, PS4 Slim, or PS4 Pro** running GoldHEN (tested on FW 11.00; compatible with 9.00–12.50+ homebrew setups

## 星数曲线

```mermaid
xychart-beta
    title "DJTOMATO/GarlicDiffusion 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-16", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 9
    line [4, 5, 6, 7, 6, 7, 8, 8]
```

2026-12-03 4 → 2027-01-01 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `fe7159580b01` · [字段定义](../../DATASET.md)*
