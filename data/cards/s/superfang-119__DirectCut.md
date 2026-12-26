# superfang-119/DirectCut

⭐ 21 · C++ · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/superfang-119/DirectCut) · [官网](https://github.com/superfang-119/DirectCut/releases/tag/v1.0.0) · 个人维护

**本地优先的 AI 视频制作与 4K60 NLE 桌面应用**

将 AI 前期制作、多 Agent 团队导演工作台、配乐/作曲工作台与 4K60 非线性剪辑合并为单一 C++20 + WebGPU + Electron 桌面应用，按 7 个阶段组织（Ctrl+1–7）。核心机制：148 个工具的统一 MCP 服务器（Streamable HTTP :47920 与 stdio CLI），供外部 AI agent 检索与控制时间线；生成式 AI 推理通过外部 Tela 引擎按需安装（不捆绑权重），并提供 Edit-Only 模式隐藏 AI 阶段。单文件 .dcut 容器，无损兼容 .room/.dstudio。仅提供 Windows x64 发行版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 148 工具统一 MCP（:47920 Streamable HTTP + stdio），外部 AI agent 可全软件控制
- 消费级 GPU 4 档 VRAM 预设（6G–32G+）、--spill-dir 与量化 VAE
- WebGPU 4K 145+ FPS 实时预览（缓存 338+ FPS）、NVENC/AV1/ProRes/HDR 导出
- DirectML ONNX 本地模型：SlimSAM 抠像、Spleeter 分离、Kokoro TTS、SenseVoice ASR、Silero-VAD 等

## 适用场景

- 在一个桌面应用里完成 AI 前期制作到 4K 剪辑导出的完整流程
- 让外部 AI agent 通过 MCP 直接操作时间线、批量剪辑与导出
- 6GB 显存的消费级显卡上运行本地多 Agent 制作流程
- 对旧版 .room / .dstudio 项目做无损兼容读写

## 场景标签

`多智能体` `图像视频处理` · 领域:Agent 开发

## 证据(README 行号)

> L33: AI filmmaking breaks when character cards, crowd extras, infinite canvas DAGs, generative video/image/music synthes
> L55: - **Zero Bundled Tela Binary or Model Weights**: DirectCut installers and portable executables **do NOT bundle `tel

## 星数曲线

```mermaid
xychart-beta
    title "superfang-119/DirectCut 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5 --> 22
    line [6, 11, 13, 16, 18, 19, 20, 21, 21]
```

2026-12-18 6 → 2026-12-26 21（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `dece0bf323a0` · [字段定义](../../DATASET.md)*
