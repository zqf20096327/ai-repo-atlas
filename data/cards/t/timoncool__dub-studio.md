# timoncool/dub-studio

⭐ 340 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/timoncool/dub-studio) · [官网](https://timoncool.github.io/dub-studio/) · 个人维护

**Windows 离线 AI 视频配音工作台：克隆原声配音并翻译字幕**

面向 Windows 用户的完全本地化视频配音工具：将视频按说话人分离、克隆音色并重配为目标语言，同时翻译字幕、对画面内嵌文字做 OCR 定位替换。管线为 Rust + 原生 C++/CUDA 引擎（GGUF/ONNX），单个 .exe 免 Python，模型与运行时由应用在首次运行时自行下载。支持五种模式（完整配音/画外音/字幕/趣味改写/转写）、批量处理、多语言导出，并内建 MCP 服务器供 Claude Code、Cursor 等代理驱动全部功能。重负载阶段可按需经 OpenRouter 卸载到云端，默认全部关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单原生 .exe，无 Python/torch，模型与 CUDA/ffmpeg 由应用一键下载
- 本地音色克隆（Higgs Audio v3 等 4 个引擎）与说话人分离、角色选角
- 画面内嵌文字 OCR 检测、模糊并在原位替换为本地化标题
- 内建 MCP 服务器（127.0.0.1:8793），代理可完成建项到导出全流程

## 适用场景

- 把外语视频整段配音成本地语言且保留说话人音色
- 给视频烧录翻译字幕或卡拉OK样式转写
- 把画面里的原文横幅/标题替换成目标语言
- 通过 Claude Code 等代理批量驱动配音流水线

## 场景标签

`语音合成` `语音识别` `OCR` · 领域:内容生成

## 证据(README 行号)

> L5: **Free, offline AI video dubbing studio for Windows — re-voice any video into another language with a cloned voice, 
> L21: **Dub Studio** turns any video into a dubbed version in another language — **with the speaker's own voice cloned, c
> L39: While Dub Studio is open it serves MCP at `http://127.0.0.1:8793/mcp`: an agent such as Claude Code, Claude Desktop

## 星数曲线

```mermaid
xychart-beta
    title "timoncool/dub-studio 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 210 --> 351
    line [221, 250, 258, 262, 266, 272, 276, 281, 285, 289, 293, 296, 300, 303, 309, 310, 316, 317, 319, 320, 323, 327, 331, 334, 337, 338, 340]
```

2026-11-07 221 → 2026-12-07 340（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ff1594c80b0c` · [字段定义](../../DATASET.md)*
