# HEGOM61ita/OffGallery

⭐ 15 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/HEGOM61ita/OffGallery) · [官网](https://offgallery.app) · 个人维护

**本地离线的摄影师照片 AI 编目工具，兼容 Lightroom 工作流**

面向摄影师的本地照片智能编目系统：用 SigLIP 做多语言语义搜索、视觉相似检索，LLM 视觉模型生成标签/描述/标题，BioCLIP2 识别约 45 万物种，并提供美学评分、GPS 离线地理分级与统计功能。全部模型本地运行、照片不出本机，安装后搜索无需联网。支持 19 种 RAW 格式，可导入 Lightroom .lrcat 目录并与 Lightroom、Darktable、digiKam 等软件双向同步 XMP 元数据。Windows/Linux 提供图形安装向导，macOS 用脚本安装；安装器要求至少 20 GB 可用空间（含自动标签为 25 GB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SigLIP 多语言原生语义搜索（google/siglip-so400m），查询无需翻译
- LLM 生成标签/描述/标题，支持 6 种界面与内容语言；Ollama 与 LM Studio 后端插件自动发现
- BioCLIP2 物种识别（约 45 万种，7 级分类）与 DINOv2、美学/技术评分
- 19 种 RAW 格式支持及与 Lightroom 等的 XMP 双向同步

## 适用场景

- 不出本地电脑地用自然语言搜索数千张 RAW 照片
- 为照片批量生成标签与描述并写回 XMP 供 Lightroom 使用
- 野生动物摄影师离线识别照片中的物种并分级地理信息

## 场景标签

`语义搜索` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L18:  Analisi semantica ed estetica delle tue foto con AI locale. Zero cloud. Zero compromessi.
> L96: |**Analisi AI**|CLIP · DINOv2 · BioCLIP2 · LLM Vision · Score Estetico · Score Tecnico · Geotag|
> L97: |**Device per-modello**|Ogni modello AI assegnabile a GPU o CPU individualmente; auto-ottimizzazione con budget VRA

## 星数曲线

```mermaid
xychart-beta
    title "HEGOM61ita/OffGallery 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `aa4fe07abb55` · [字段定义](../../DATASET.md)*
