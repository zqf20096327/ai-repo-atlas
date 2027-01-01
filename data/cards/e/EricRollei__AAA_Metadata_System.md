# EricRollei/AAA_Metadata_System

⭐ 14 · Python · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/EricRollei/AAA_Metadata_System) · 个人维护

**给 ComfyUI 生成的图像写标准元数据的节点包**

面向 ComfyUI 的自定义节点包，核心是统一保存节点：支持 PNG/JPG/WebP/TIFF/PSD/APNG/SVG 七种格式，写入标准 XMP/IPTC 字段与 hcai 命名空间的生成记录，使 Lightroom、XnView MP、Capture One 等照片软件可按提示词、模型、LoRA 检索图像。运行时从工作流实际执行中采集参数而非从图推断。元数据写入依赖系统安装的 ExifTool，无 ExifTool 时仍可保存图像和 sidecar。全包含 82 个节点，并有已弃用的旧版节点菜单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成参数（模型/采样/seed/哈希）以 XMP 与 hcai JSON 记录写入图像文件
- PSD 与分层 TIFF 支持图层（8/16 位）与 ICC 色彩管理
- 82 个节点：加载、元数据查询/过滤、LoRA 加载器、重复图查找等
- 从工作流运行时采集实际参数，兼容 switch/wildcard/LLM 改写

## 适用场景

- 在 Lightroom 里按 LoRA 名称或采样器检索生成的图像
- 把带图层的生成结果交付给 Photoshop 后期流程
- 对已生成的 PNG 批量回填可检索的元数据
- 管理 LoRA/Checkpoint 的测试、评分与文件整理

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # AAA Metadata System for ComfyUI
> L13: Connect your images and press Queue. No wiring of prompts, models or seeds: the node watches the workflow run and r
> L100: **ComfyUI Manager / Comfy Registry** - search for **AAA Metadata System** (registry id `aaa-metadata-system`), ins

## 星数曲线

```mermaid
xychart-beta
    title "EricRollei/AAA_Metadata_System 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9c526ad7c5c1` · [字段定义](../../DATASET.md)*
