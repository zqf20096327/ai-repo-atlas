# Guillain-RDCDE/FLAC_Detective

⭐ 29 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Guillain-RDCDE/FLAC_Detective) · [官网](https://pypi.org/project/flac-detective/) · 个人维护

**检测以假乱真的假无损音乐文件的 CLI 工具**

针对音乐库中伪装成 FLAC 的有损转码文件（MP3、AAC、Vorbis、Opus）的检测 CLI 工具。结合三类相互独立的证据——频谱分析、编码器运算痕迹与训练模型，判定需至少两方一致才输出定罪结论，降低误判成本。输出四级判定（AUTHENTIC/WARNING/SUSPICIOUS/FAKE_CERTAIN），仅读取文件不修改，支持扫描单个文件或整个音乐库，pip 安装，面向普通用户与音乐收藏者，另提供新手五分钟指南与文档站。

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

- 频谱分析、编码器运算与训练模型三类独立证据交叉判定
- 四级判定输出（含 FAKE_CERTAIN 定罪级结论）
- 只读取不修改文件的只读扫描
- 支持扫描单个文件或整个音乐库

## 适用场景

- 扫描下载的音乐库，找出伪装成无损的有损文件
- 购买无损音乐后核验文件是否为假 FLAC
- 替换已确认为假无损的文件前先批量检查

## 场景标签

 · 领域:音频处理/质量检测

## 证据(README 行号)

> L9: > Independent kinds of evidence, spectral analysis, encoder arithmetic and a trained model; a verdict needs agreemen
> L15: > MP3, AAC (HE-AAC v2 included), Vorbis and Opus, through independent kinds of evidence. A conviction needs two of 
> L31: flac-detective /path/to/music    # scan a file or a whole folder

## 星数曲线

```mermaid
xychart-beta
    title "Guillain-RDCDE/FLAC_Detective 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-19", "2026-12-21"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-22 28 → 2026-12-21 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `79372ebc3490` · [字段定义](../../DATASET.md)*
