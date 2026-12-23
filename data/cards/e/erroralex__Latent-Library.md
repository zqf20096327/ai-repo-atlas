# erroralex/Latent-Library

⭐ 98 · Java · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/erroralex/Latent-Library) · [官网](https://github.com/erroralex/Latent-Library/releases) · 个人维护

**AI 生成图像的本地桌面素材管理器**

面向 AI 图像生成用户的桌面端素材管理应用：统一解析 ComfyUI、Automatic1111/Forge、InvokeAI、SwarmUI、NovelAI 等格式的生成元数据，基于 SQLite FTS5 提供即时搜索，支持智能集合、重复图检测、热键快速分类、隐私元数据清除与实时文件夹监控。内置 WD14 ONNX 模型在本地离线生成图像标签，无外部 API 调用。提供 Windows/Linux/macOS 免安装包，自带 Java 21 运行时。许可为 MIT 加 Commons Clause，限制转售与付费托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一解析 ComfyUI/A1111/InvokeAI/SwarmUI/NovelAI 等生成元数据
- SQLite FTS5 全文搜索与虚拟滚动支持数万张图
- 内置 WD14 ONNX 模型本地离线自动打标，无需外部 API
- 智能集合、重复检测、热键排序与元数据隐私清除

## 适用场景

- 集中管理本地 AI 生成图像并按模型/采样器/LoRA 过滤
- 清理准备分享图片中的隐藏提示词与工作流信息
- 离线为整个图库批量生成描述性标签
- 配合 Docker 化 ComfyUI 输出目录实时归档新图

## 场景标签

 · 领域:AI 图像生态/桌面工具

## 证据(README 行号)

> L12: A high-performance desktop asset manager built for the AI image generation ecosystem. It unifies metadata parsing a
> L69: * **AI Auto-Tagger:** Integrated **WD14 ONNX** model for local image interrogation. Automatically generate descript

## 星数曲线

```mermaid
xychart-beta
    title "erroralex/Latent-Library 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-12", "2026-12-22", "2026-12-23"]
    y-axis "stars" 94 --> 99
    line [95, 96, 97, 98, 98]
```

2026-11-24 95 → 2026-12-23 98（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b386a4557f08` · [字段定义](../../DATASET.md)*
