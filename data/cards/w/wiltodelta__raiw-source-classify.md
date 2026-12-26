# wiltodelta/raiw-source-classify

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/wiltodelta/raiw-source-classify) · [官网](https://huggingface.co/wiltodelta/raiw-source-classify) · 个人维护

**给开发者检测 AI 生成图像并分类 10 家来源管线的 CPU 模型库**

提供统一的 AI 图像检测与开放集 10 提供商来源分类模型（openai/google/bytedance/flux/stable_diffusion/meta/midjourney/ideogram/firefly/xai + unknown），结合 512 维像素取证分支与 ONNX ViT-S/16 双分支，输出合成检测概率与版本归因。61 MB、CPU-only、Apache-2.0、pickle-free。通过 PyPI 包、CLI、transformers pipeline、Docker HTTP 微服务、GitHub Action、FiftyOne 插件等多种方式接入；README 声明其不是 SynthID 检测器，provider 标签不证明 SynthID 存在。附带 578 图开源基准与 20 模型对比榜。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 提供商开放集分类 + Stage-2 版本归因（version_subfamily）
- 61.34 MB ONNX 权重包，CPU 运行，pickle-free .npz 工件并附 SHA-256
- 多种接入方式：PyPI/CLI/Docker 微服务/transformers pipeline/GitHub Action/FiftyOne 插件
- 578 图开源基准（200 非 AI 误报陷阱 + 378 AI 图），配 20 模型交互榜单

## 适用场景

- 扫描数据集或代码仓库图像，过滤 AI 生成内容
- 识别图像来自哪家生成器及其导出版本管线
- 在无 GPU 环境（免费 CI runner）批量分类图像
- 作为 HTTP 服务供任意语言调用图像检测

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: This repository contains the unified (`61.34 MB`), CPU-only, Apache-2.0, pickle-free (`allow_pickle=False`) **AI ima
> L30: ## Quickstart (NumPy + ONNX Runtime CPU, no PyTorch required)

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/raiw-source-classify 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 9
    line [3, 6, 7, 8, 8]
```

2026-12-18 3 → 2026-12-26 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `abe8dc3ebe58` · [字段定义](../../DATASET.md)*
