# Fanghua-Yu/SUPIR

⭐ 5,719 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/Fanghua-Yu/SUPIR) · [官网](http://supir.xpixel.group/) · 组织维护 · 中文 README

**基于扩散模型的照片级真实感图像修复工具，面向研究者与开发者**

CVPR2024 论文《Scaling Up to Excellence》的配套实现，通过模型放大策略对真实场景下的退化图像做修复与超分辨率。依赖 SDXL 与 LLaVA v1.5 13B 等模型权重，提供 SUPIR-v0Q/v0F 两个检查点，支持命令行批量推理与 Gradio 交互界面，另提供 suppixel.ai 在线服务（需账号与额度）。安装需 clone 仓库并以 conda/pip 装依赖，CUDA_VISIBLE_DEVICES 用法表明面向 GPU 环境。声明仅限非商业用途，商用需书面许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 SUPIR-v0Q 与 SUPIR-v0F 两个预训练检查点（Baidu Netdisk/Google Drive 下载）
- 支持命令行批量推理与 Gradio 交互两种运行方式
- 提供质量导向/保真导向两组经验超参数配置
- 附 RealPhoto60 测试集与 arXiv 论文

## 适用场景

- 对低清/退化照片做修复与 2× 放大
- 复现 CVPR2024 图像修复论文实验
- 本地部署 Gradio 服务处理图像

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L1: ## (CVPR2024) Scaling Up to Excellence: Practicing Model Scaling for Photo-Realistic Image Restoration In the Wild
> L36: * LLaVA v1.5 13B
> L64: -- python test.py [options]

## 星数曲线

```mermaid
xychart-beta
    title "Fanghua-Yu/SUPIR 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5715 --> 5719
    line [5718, 5716, 5716]
```

2026-12-31 5,718 → 2027-01-02 5,716（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bb4ed80f3590` · [字段定义](../../DATASET.md)*
