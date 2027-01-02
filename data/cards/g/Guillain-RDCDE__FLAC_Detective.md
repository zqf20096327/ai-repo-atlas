# Guillain-RDCDE/FLAC_Detective

⭐ 30 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Guillain-RDCDE/FLAC_Detective) · [官网](https://pypi.org/project/flac-detective/) · 个人维护

**检测伪装成无损格式的有损转码音乐文件**

针对以 .flac 名义出售但实为有损压缩转码的音乐文件，提供检测工具。通过三类独立证据链协作判定：频谱分析、编码器运算痕迹读取、训练好的模型，判定结果需要至少两类证据一致才给出结论，以降低误报成本。输出四级判定（AUTHENTIC/WARNING/SUSPICIOUS/FAKE_CERTAIN），通过 pip 安装后以命令行方式扫描单个文件或整个音乐库，扫描过程只读不改。支持 MP3、AAC（含 HE-AAC v1/v2）、Vorbis、Opus、AC-3/E-AC-3 格式的检测。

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

- 三类独立证据（频谱/编码器运算/训练模型）需一致才判定
- 四级判定输出，校准为宁可漏报不误报
- 扫描过程只读文件，不修改任何内容
- 支持单文件与整个音乐库的批量扫描

## 适用场景

- 核查从网络下载或购买的无损音乐是否为有损转码伪装
- 批量扫描本地音乐库找出假 FLAC 文件
- 音乐收藏者在替换可疑文件前先获得风险分级提示

## 场景标签

 · 领域:音频工具/媒体文件检测

## 证据(README 行号)

> L9: > Independent kinds of evidence, spectral analysis, encoder arithmetic and a trained model; a verdict needs agreemen
> L25: A lossy codec throws away the top of the spectrum and never gives it back. FLAC Detective reads

## 星数曲线

```mermaid
xychart-beta
    title "Guillain-RDCDE/FLAC_Detective 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-12-03 28 → 2027-01-02 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b03b4243a623` · [字段定义](../../DATASET.md)*
