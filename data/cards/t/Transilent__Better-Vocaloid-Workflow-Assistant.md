# Transilent/Better-Vocaloid-Workflow-Assistant

⭐ 43 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Transilent/Better-Vocaloid-Workflow-Assistant) · [官网](https://vwa.transilent.dev) · 个人维护 · 中文 README

**给歌声合成用户的 Windows 工作台，兼作 AI agent 的 MCP 服务器**

面向歌声合成翻唱/人声项目的 Windows 桌面工作台，将前后期常见步骤整合到一个工作区：人声/伴奏分离、音符转写与参考注入、审校与快速调音、渲染 QA、人声修复、16 轨混音、PV 视频交付及 16+ 种项目格式互转。不捆绑商业声库与合成引擎，最终渲染仍在 Synthesizer V、VOCALOID、OpenUtau、TuneLab、ACE Studio 等编辑器中完成。同时提供 vwa-mcp Python 包与本地 MCP 服务器（10 个工具、25 个 song_ops 操作），供 AI agent 调用短语检视、格式转换等能力。默认导出写新文件，不覆盖源音频与工程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16+ 种歌声合成项目格式读取与互转（SVP/USTX/VPR/ACEP/UST 等）
- 本地 MCP 服务器：10 个稳定工具、25 个 song_ops 操作供 AI agent 调用
- 分离/转写支持 NVIDIA CUDA、DirectML、WebGPU 或 CPU，自动检测
- 内置 16 轨实时混音器与 REAPER .rpp 导出

## 适用场景

- 从音频或 B 站视频自动转写并注入参考人声到既有乐谱
- 在多个歌声合成编辑器格式间转换工程文件
- 对人声干声做调音修复、混音与 PV 交付
- 让本地 AI agent 通过 MCP 检视与调校合成工程

## 场景标签

`语音识别` `语音合成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5:  Open-source desktop companion workbench for singing-voice synthesis on Windows
> L33: VWA (Vocaloid Workflow Assistant) is a song-centric Windows desktop tool that groups common pre- and post-productio
> L86: VWA ships both a cross-platform pure-Python package **`vwa-mcp`** on PyPI and the Official MCP Registry (`io.github

## 星数曲线

```mermaid
xychart-beta
    title "Transilent/Better-Vocaloid-Workflow-Assistant 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43]
```

2026-12-23 40 → 2026-12-28 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `55a487e291c7` · [字段定义](../../DATASET.md)*
