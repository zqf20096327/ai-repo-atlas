# VictorButoi/FleXray

⭐ 122 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/VictorButoi/FleXray) · [官网](https://flexray.csail.mit.edu/) · 组织维护

**给医生和研究者：对任意X光图像做全身解剖结构分割**

FleXray 是命令行工具与 Python 包（pip 包 flexray，导入为 fxr），对 PNG/JPEG/TIFF/BMP 及可选 DICOM 格式的 X 光图像输出解剖结构分割，每张图写入阈值掩码、逐通道概率与原始 logits 三类 .npy 数组及标签名文件。支持四级质量档推理、多模型集成平均与单标签过滤；预训练权重托管在 Hugging Face。另含训练发布：数据引擎 CLI 将图像/CT 体积打包为训练数据并渲染 DRR 样本，标签协调器将数据集原生掩码映射到统一协议，本地训练支持 CPU/CUDA。附带 MCP 服务器供 AI 客户端以自然语言调用分割。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对任意 X 光图输出阈值掩码、概率与 logits 三类 .npy 数组
- 支持多仓库集成平均、--subfolder 单成员推理与 --revision 版本锁定
- 提供 MCP 服务器，Claude Code/Claude Desktop 可自然语言调用分割
- 训练发布含数据引擎 CLI、DRR 渲染与标签协议协调系统

## 适用场景

- 批量给临床 X 光图像生成解剖结构分割掩码
- 用自有数据集微调出适配自定义标签协议的分割模型
- 把 CT 体积渲染为 DRR 样本扩充训练数据
- 通过 Claude 等客户端用自然语言调用分割并查看标签协议

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L23: FleXray (pip package `flexray`, imported as `fxr`) is a command-line tool and
> L35: FleXray is a segmentation model that outputs anatomical segmentations for

## 星数曲线

```mermaid
xychart-beta
    title "VictorButoi/FleXray 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 105 --> 123
    line [109, 110, 106, 113, 117, 118, 119, 120, 121, 122, 121, 122]
```

2026-11-01 109 → 2026-12-04 122（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `09bdca2cf8f6` · [字段定义](../../DATASET.md)*
