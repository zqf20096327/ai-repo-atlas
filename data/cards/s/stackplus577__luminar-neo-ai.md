# stackplus577/luminar-neo-ai

⭐ 180 · Rust · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/stackplus577/luminar-neo-ai) · [官网](https://stackplus577.github.io/luminar-neo-ai/) · 组织维护

**面向摄影爱好者的 Windows AI 照片编辑器参考文档**

Windows 平台的非破坏性照片编辑器参考页，围绕目录加图层栈组织，提供 Sky AI 天空替换、Eraser AI 物体移除、Portrait AI 人像修饰、Upscale AI 放大等模块，另有云推理的 Generative Fill。AI 模型在首次使用时下载并本地缓存，支持 RAW 格式读取、批量预设导出，附带 luminar-cli.exe 命令行工具用于批量预设、目录维护与无头导出。内容覆盖系统要求、配置路径、快捷键、CLI 选项与故障排查。面向需要批量一致结果的职业摄影师与修图师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sky AI/Eraser AI/Portrait AI/Upscale AI 四个本地推理模块，模型权重首次使用时下载
- Generative Fill 走云推理路径，本地/云端可按模块选择
- luminar-cli.exe 支持批量预设应用、目录维护与无头导出
- 读取 CR3/NEF/ARW/RAF/DNG 等 RAW 格式，可与 Photoshop/Lightroom 往返

## 适用场景

- 批量处理房产或活动拍摄照片的天空替换
- 放大裁切照片用于印刷或网页交付
- 通过 CLI 无头批量导出整组拍摄素材
- 不离开当前软件完成人像修饰与物体移除

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L19: Luminar Neo AI is a non-destructive photo editor that runs AI models locally or through cloud-assisted services dep
> L23: The editor exposes discrete AI modules: Sky AI replaces or blends skies with matched lighting, Eraser AI removes ob
> L168: Sky AI, Eraser AI, Portrait AI, and Upscale AI run on-device once their model weights are downloaded. Generative F

## 星数曲线

```mermaid
xychart-beta
    title "stackplus577/luminar-neo-ai 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 0 --> 197
    line [6, 73, 180]
```

2026-11-29 6 → 2026-12-02 180（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `96e645000917` · [字段定义](../../DATASET.md)*
