# hassancs91/VidTSX-STUDIO

⭐ 28 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/hassancs91/VidTSX-STUDIO) · [官网](https://vidtsx.com) · 个人维护

**Windows 本地优先 AI 视频工作室：AI 助手剪辑口播视频并生成动效**

面向 Windows 的本地优先视频创作应用：AI 助手对口播 footage 做转写、静默/口误自动剪除、TSX 镜头插入与导出排队；TSX Creator 从提示词生成 Remotion 动效合成并支持迭代修改；另含图像/视频生成、本地 whisper 转写、3D 模型生成、Agent 与节点式 Flows。用户自带 API key（经 Windows DPAPI 加密存储）或使用本地模型，无账号、默认无遥测。发布 Windows x64 安装包，macOS/Linux 需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 剪辑助手：转写、Auto Cut、TSX 镜头落轨、逐卡接受/拒绝变更
- 本地模型全离线：SD/FLUX 图像、Wan/LTX 视频、whisper.cpp 转写
- TSX Builder 从提示词生成 Remotion 合成，支持 2D/3D/物理
- 统一渲染队列与本地 API/MCP 服务器（默认关闭，127.0.0.1）

## 适用场景

- 口播视频一站式剪辑、加字幕并导出
- 用提示词生成社媒动效图与短视频
- 离线生成图像/视频/转写，密钥不出本机
- 用 Agents 或 Flows 批量产出品牌化内容

## 场景标签

`视频生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L3:  A free app that edits your talking-head videos with an AI assistant and makes motion graphics, images and video cli
> L48: - Import your clips (4K HEVC included — edits run on proxies), transcribe them (AssemblyAI, ElevenLabs or local whi
> L81: - **Local open-source models** — run SD 1.5 / SDXL / SD3 / FLUX (GGUF) fully on-device via `sd-cli`, which the app 

## 星数曲线

```mermaid
xychart-beta
    title "hassancs91/VidTSX-STUDIO 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 28
    line [11, 12, 15, 16, 20, 22, 23, 26, 27, 27]
```

2026-12-17 11 → 2027-01-02 27（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8758ee042f85` · [字段定义](../../DATASET.md)*
