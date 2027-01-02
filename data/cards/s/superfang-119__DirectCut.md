# superfang-119/DirectCut

⭐ 22 · C++ · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/superfang-119/DirectCut) · [官网](https://github.com/superfang-119/DirectCut/releases/tag/v1.0.0) · 组织维护 · 中文 README

**本地优先的 AI 视频制作与 4K60 剪辑统一桌面应用**

基于 C++20 + WebGPU + Electron 35 的 Windows 桌面应用，将 AI 前期制作、多 Agent 剪辑指挥、音乐制作工作室与 4K60 非线性剪辑合并为七阶段工作流（Ctrl+1–7）。通过统一的 148 工具 MCP 服务（HTTP/stdio）供外部 Agent 控制，提供 4 档 VRAM 预设、.dcut v2 单文件容器及对 .room/.dstudio 项目的无损兼容。剪辑核心不捆绑模型权重，生成式 AI 依赖可选外置 Tela 引擎；纯剪辑可用 Edit-Only 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 148 工具统一 MCP 控制面（HTTP :47920 与 stdio，5 组权限、?compact=1 压缩）
- 4K WebGPU 预览与 NVENC/AV1/ProRes HDR 导出，DirectML ONNX 运行 SlimSAM 抠像、Kokoro TTS、SenseVoice ASR 等本地模型
- 多 Agent 剪辑指挥：暂停帧标注、session_id 续跑、CREW_MEMORY.md 人工审批门
- .dcut v2 容器无损兼容 .room/.dstudio，支持 FCPXML/EDL 导出

## 适用场景

- 本地生成式 AI 视频从剧本到成片的一条龙制作
- 让外部 Agent 通过 MCP 自动化操作剪辑与导出
- 仅作纯剪辑时启用 Edit-Only 模式做 4K60 时间线剪辑
- 低显存消费级 GPU 上按 6G–32G 预设运行 AI 制作流程

## 场景标签

`多智能体` `语音合成` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L29:  DirectCut v2.12.0 unifies AI pre-production, Multi-Agent Crew Director Workbench, Extras Casting, Dedicated Music 
> L33: AI filmmaking breaks when character cards, crowd extras, infinite canvas DAGs, generative video/image/music synthes
> L76: - **Zero Bundled Tela Binary or Model Weights**: DirectCut installers and portable executables **do NOT bundle `tel

## 星数曲线

```mermaid
xychart-beta
    title "superfang-119/DirectCut 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 23
    line [6, 11, 13, 16, 18, 19, 20, 21, 22, 22]
```

2026-12-18 6 → 2027-01-02 22（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3f554abb7dbb` · [字段定义](../../DATASET.md)*
