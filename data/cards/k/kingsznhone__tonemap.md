# kingsznhone/tonemap

⭐ 5 · C++ · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/kingsznhone/tonemap) · [官网](https://apps.microsoft.com/detail/9NBNGCPGL5B7) · 个人维护 · 中文 README

**为音频工作者提供 GPU 频谱与母带分析的桌面工具及 CLI**

基于 WebGL2 与 Vulkan 计算的音频频谱与母带分析工具，功能覆盖同步压缩小波（SSWT）/VQT/STFT 频谱、EBU R128 响度与 LRA、削波标记、Hi-Res/无损真实性检查、立体声相位矢量示波器与谐波游标，支持最长 24 小时录音与 PNG 导出。通过 FFmpeg 读取 39 种音频格式，完全离线运行。提供 Windows 桌面 GUI 与 Linux x64 CLI（GitHub Releases 单文件 ~23 MB），CLI 与 GUI 共享同一 C++20 DSP 核心，向多模态 AI agent 与自动化 QC 管线输出结构化 JSON 结果；官方提供 71 项实验室校准自检。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebGL2 频谱渲染与 Vulkan GPU 计算后端，含零依赖 CPU AVX2+FMA/vDSP/PFFFT 回退
- EBU Tech 3341/3342 官方测试向量通过的自校准套件（71 项测试）
- AI-Ready CLI：共享同一 DSP 核心，输出结构化 JSON 供 agent/QC 调用
- 内置 8 种语言界面，39 种音频格式离线读取，无遥测

## 适用场景

- 检查音频文件是否为真 Hi-Res/无损（谐波与 brickwall 分析）
- 母带制作前查看响度、LRA、削波与频谱分布
- 在自动化质检管线中用 CLI 批量输出声学指标 JSON

## 场景标签

 · 领域:音频/DSP 工具

## 证据(README 行号)

> L6:  High-Performance GPU Audio Spectrogram, Mastering Analyzer &amp; AI-Ready Acoustic CLI
> L72: Tonemap includes a native command-line engine sharing the exact same C++20 DSP core — giving multimodal AI agents, 
> L88: |**GitHub Releases**|Windows Portable EXEs (GUI & CLI) · Linux x64 CLI Tarball|**100% free**, ~23 MB standalone sin

## 星数曲线

```mermaid
xychart-beta
    title "kingsznhone/tonemap 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-25 4 → 2026-12-29 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ed9087d071a8` · [字段定义](../../DATASET.md)*
