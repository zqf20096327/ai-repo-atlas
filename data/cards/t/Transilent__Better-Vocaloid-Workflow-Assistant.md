# Transilent/Better-Vocaloid-Workflow-Assistant

⭐ 41 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Transilent/Better-Vocaloid-Workflow-Assistant) · 个人维护 · 中文 README

**Windows 歌声合成工作台，附带本地 MCP 服务器供 AI agent 调用**

面向歌声合成翻唱与人声项目的 Windows 桌面工具，将前期准备（人声/伴奏分离、音符转录、参考人声注入）到后期（渲染 QA、人声修复、16 轨混音、PV 输出、16+ 格式工程互转）整合进单一工作区，导出默认写新文件不覆盖源工程。本身不捆绑商业歌声库与合成引擎，最终渲染仍在 Synthesizer V、VOCALOID、OpenUtau、ACE Studio、TuneLab 等编辑器中完成。另以 PyPI 包 vwa-mcp 与 Agent Skill 形式暴露 10 个 MCP 工具、23 个 song_ops 动作供 agent 调用。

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

- 16+ 歌声合成工程格式读取与互转（SVP/USTX/VPR/ACEP/VSQX 等）
- vwa-mcp 提供 10 个 MCP 工具与 23 个 song_ops 动作供 AI agent 使用
- 分离/转录/参考注入支持中粤日英歌词识别与对齐
- 自动检测 NVIDIA CUDA/DirectML/WebGPU/CPU 并提供组件与模型管理器

## 适用场景

- 为翻唱项目批量做音频分离与音符转录
- 在多个歌声合成编辑器格式之间转换工程文件
- 让本地 AI agent 通过 MCP 检查乐句、附加汉字拼音或批量风格编译
- 混音、渲染对比与 PV 视频交付

## 场景标签

 · 领域:音乐制作/歌声合成工具

## 证据(README 行号)

> L33: VWA (Vocaloid Workflow Assistant) is a song-centric Windows desktop tool that groups common pre- and post-productio
> L86: VWA ships both a cross-platform pure-Python package **`vwa-mcp`** on PyPI and the Official MCP Registry (`io.github

## 星数曲线

```mermaid
xychart-beta
    title "Transilent/Better-Vocaloid-Workflow-Assistant 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-12-23 40 → 2026-12-26 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b0578cfac0ee` · [字段定义](../../DATASET.md)*
