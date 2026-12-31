# micha42-dot/Fooocus_Advanced

⭐ 18 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/micha42-dot/Fooocus_Advanced) · 个人维护

**Fooocus 的延续分支：专注提示词的 SDXL 文生图工具**

Fooocus（mashb1t 1-Up Edition）的继续维护分支，定位为文生图与图像编辑工具，让使用者更专注于提示词与生成。新增功能包括画布框选构图、分块 SDXL 细节放大 2.0、AYS 10 步快速生成、可选 SAM 3 检测增强、APG/CFG++/PAG 引导、DeepCache 与 ToMeSD 加速、自适应显存管理，以及可选通过 fal.ai/Replicate 调用外部图像模型并做本地 SDXL 低降噪精修。Windows 提供打包安装（含 Python Embedded），首次启动自动安装依赖并下载默认模型，可用参数禁止自动下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布框选构图：在框内写提示词控制主体位置
- 分块 SDXL 细节放大 2.0 与 AYS 10 步快速生成
- DeepCache/ToMeSD/torch.compile 加速与性能测量报告工具
- 可选 fal.ai/Replicate 外部 API 模型，返回结果可做本地 SDXL 精修

## 适用场景

- 用提示词生成 SDXL 图像并在框中控制主体位置
- 对生成图做高分辨率细节放大
- 低显存环境下运行并自动选择注意力后端
- 对比优化前后的生成耗时、峰值显存与输出一致性

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: I consider Fooocus to be one of the most beautiful and elegant text-to-image tools, and I still regard SDXL as a rel
> L11: - **Compose with Boxes** lets you draw boxes on the canvas and write a prompt in each one to guide where subjects a
> L25: - **Optional external image models via fal.ai or Replicate**, including Krea 2, FLUX.1 Krea, FLUX.2 Klein, Nano Ban

## 星数曲线

```mermaid
xychart-beta
    title "micha42-dot/Fooocus_Advanced 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-30", "2026-12-31"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-17 17 → 2026-12-31 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `cd46ddfc0a85` · [字段定义](../../DATASET.md)*
