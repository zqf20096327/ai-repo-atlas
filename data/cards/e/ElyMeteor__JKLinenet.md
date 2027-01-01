# ElyMeteor/JKLinenet

⭐ 10 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ElyMeteor/JKLinenet) · 个人维护 · 中文 README

**面向动漫创作者与开发者的轻量级线稿提取模型**

一个约 8.85M 参数的动漫线稿提取模型，将插画转换为原分辨率的线稿图像。单权重文件（约 34 MB）独立运行，推理时无需外部预训练模型或数据依赖。采用编解码网络，同时从局部裁剪与整页低分辨率两个视角观察图像，通过风格标量输入在同一套权重下切换取舍轮廓与密集细节两种线稿风格。仅依赖 torch、numpy、pillow，支持 GPU 与 CPU；提供 CLI 推理脚本与 Python API，MIT 协议开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单权重文件独立运行，推理时无外部预训练模型或数据依赖
- 支持任意尺寸输入并输出原分辨率线稿，不做下采样损失
- 同一套权重通过风格标量（0/1）切换取舍轮廓与密集细节两种风格
- 提供 CLI 推理脚本与 Python API 两种使用方式

## 适用场景

- 将插画或漫画页面批量转换为线稿
- 在上色或临摹流程中提取主体轮廓线条
- 在 CPU 环境下对大图做原分辨率线稿推理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: A lightweight anime lineart extraction model (~8.85M parameters, ~34 MB weights) that turns illustrations into clean
> L52: from jkl import load_jkl, infer_whole_page, prob_to_lineart_u8
> L69: - **Decoder** — merges back to full resolution with RGB skip connections and outputs a per-pixel ink map.

## 星数曲线

```mermaid
xychart-beta
    title "ElyMeteor/JKLinenet 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 11
    line [3, 4, 5, 6, 8, 7, 9, 10, 10]
```

2026-12-12 3 → 2027-01-01 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `343f5c9bd46b` · [字段定义](../../DATASET.md)*
