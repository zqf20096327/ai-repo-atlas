# VictorButoi/FleXray

⭐ 125 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/VictorButoi/FleXray) · [官网](https://flexray.csail.mit.edu/) · 组织维护

**面向医疗场景的 X 光解剖结构分割 CLI 与 Python 库**

FleXray（PyPI 包名 flexray，导入名 fxr）是一个命令行工具和 Python 包，对 PNG/JPEG/TIFF/BMP 及 DICOM（可选扩展）格式的 X 光图像输出解剖结构分割：每个输入写入阈值化掩码、逐通道概率和原始 logits 三类 .npy 数组及标签名清单。预训练权重托管在 Hugging Face。除推理外还提供训练工具链：数据引擎 CLI 将图像/CT 体数据打包为训练数据集，标签协调器将各数据集掩码映射到统一协议，训练配置为 YAML 并支持微调与断点续训，本地训练限于单进程单 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 Python API 双入口，输出掩码、概率、logits 三类 .npy 数组
- 四个质量等级的推理模式，支持目录批量预测与多模型集成平均
- MCP server 使 Claude Code/Claude Desktop 可通过自然语言调用分割
- 完整训练工具链：数据打包、DRR 渲染、标签协议协调、配置化训练

## 适用场景

- 对临床 X 光图像批量生成解剖结构分割掩码
- 将自己的 X 光/CT 标注数据集打包并微调分割模型
- 在 AI 客户端中通过对话方式调用 X 光分割

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L23: FleXray (pip package `flexray`, imported as `fxr`) is a command-line tool and
> L35: FleXray is a segmentation model that outputs anatomical segmentations for
> L121: FleXray ships an MCP server, so AI clients such as Claude Code and Claude

## 星数曲线

```mermaid
xychart-beta
    title "VictorButoi/FleXray 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-24", "2026-12-26"]
    y-axis "stars" 119 --> 126
    line [120, 121, 122, 121, 122, 124, 125, 125]
```

2026-11-27 120 → 2026-12-26 125（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5328730bf357` · [字段定义](../../DATASET.md)*
