# Transilent/Better-Vocaloid-Workflow-Assistant

⭐ 44 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Transilent/Better-Vocaloid-Workflow-Assistant) · [官网](https://vwa.transilent.dev) · 个人维护 · 中文 README

**歌声合成本地工作台与 MCP 服务器，服务 AI agent**

面向 Windows x64 的歌声合成歌曲制作桌面工具，将翻唱/人声项目的前后期步骤整合到一个工作区：人声/伴奏分离、自动转写（本地音视频或 B 站链接）、参考人声注入既有乐谱、歌词审校与快速调音、渲染 QA 对比、Vocal Repair、16 轨混音、PV 视频与 16+ 项目格式互转。默认不覆盖源文件。通过 PyPI 包 vwa-mcp 提供 MCP 服务器（10 个工具、25 个 song_ops 动作），并附可安装 Agent Skill。自身不捆绑商业歌声库或合成引擎，最终渲染仍在外部编辑器中完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人声/伴奏分离、自动转写与参考人声注入乐谱
- 16+ 项目格式读取与转换（SVP/VPR/ACEP/USTX/MusicXML 等）
- vwa-mcp 提供 MCP 服务器与可安装 Agent Skill
- 自动硬件检测：NVIDIA CUDA / DirectML / WebGPU / CPU

## 适用场景

- 为翻唱项目批量分离人声并自动生成转写乐谱
- 把导出的工程直接发送到 TuneLab 或 ACE Studio
- 让 AI agent 通过 MCP 调用乐谱审校与格式转换能力
- 多轨混音与 PV 成片交付

## 场景标签

 · 领域:音乐制作/歌声合成工具

## 证据(README 行号)

> L37: VWA (Vocaloid Workflow Assistant) is a song-centric Windows desktop tool that groups common pre- and post-productio
> L50:  - Automatic tempo estimation, note transcription, reference pitch extraction, independent MIDI shared-note suppres
> L92: VWA ships both a cross-platform pure-Python package **`vwa-mcp`** on PyPI and the Official MCP Registry (`io.github

## 星数曲线

```mermaid
xychart-beta
    title "Transilent/Better-Vocaloid-Workflow-Assistant 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 43, 44, 44]
```

2026-12-23 40 → 2027-01-01 44（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `af52f5901877` · [字段定义](../../DATASET.md)*
