# Rogala/FrugalSDCPP

⭐ 5 · Go · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Rogala/FrugalSDCPP) · 个人维护

**弱配置电脑（纯 CPU 或 2-4GB 显卡）的本地图像生成界面**

基于 stable-diffusion.cpp (sdcpp) 的浏览器界面程序，面向只有处理器或 2-4 GB 显存的电脑。支持文生图、IMG2IMG、Inpaint、Outpaint、ControlNet、编辑六种模式，LTX-2.3 生成带声音视频，以及 ESRGAN/MoSR 等放大。核心机制是把官方 bf16/fp16/fp8 权重转成 int8/int4 以降低体积与内存占用；自动匹配模型的文本编码器、VAE 与采样参数。NVIDIA 需另下载 CUDA 引擎，Vulkan/CPU 引擎随包附带。所有处理本地运行，不外传提示词与图片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- bf16/fp16/fp8 模型量化为 int8/int4，约一半或四分之一大小与内存
- 六种模式：Create、IMG2IMG、Inpaint、Outpaint、ControlNet、Edit
- CPU、NVIDIA (CUDA)、AMD/Intel 等显卡 (Vulkan) 均可运行，GPU 失败可回退 CPU
- 首次启动检测硬件并自动选择模型格式与图片尺寸；界面支持 9 种语言

## 适用场景

- 在只有处理器或低显存显卡的电脑上本地生成图片
- 把官方大模型量化后在小显存设备上运行
- 家用局域网内多设备（含手机）访问同一生成服务
- 本地生成带声音的短视频

## 场景标签

`图像生成` `模型量化` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Pictures for weak PCs: a processor only, or a small graphics card (2–4 GB). Videos with sound from 8 GB.**
> L6: A simple browser interface on top of stable-diffusion.cpp (sdcpp).
> L44: - **Any hardware:** a processor alone (from old ones to the newest Intel and AMD Zen 4/5), NVIDIA (CUDA), AMD, Inte

## 星数曲线

```mermaid
xychart-beta
    title "Rogala/FrugalSDCPP 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-31 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8335a82bd28b` · [字段定义](../../DATASET.md)*
