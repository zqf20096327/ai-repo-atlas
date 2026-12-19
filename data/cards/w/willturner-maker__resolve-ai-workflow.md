# willturner-maker/resolve-ai-workflow

⭐ 45 · Shell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/willturner-maker/resolve-ai-workflow) · 个人维护

**在 Mac 上用本地 LLM 经 MCP 驱动 DaVinci Resolve 的脚本化后期工作流**

以脚本形式交付的整套后期制作工作站：install.sh 组装 Splash 本地 LLM 引擎、OpenCode agent、三个 Resolve MCP 服务器（社区 37 工具、进阶 18 工具、官方 19 工具，合计 74 工具）、无头 Blender 字幕/内容管线、splash-dashboard 观测面板与 Prismor 安全层。面向拥有 Apple Silicon Mac 与 DaVinci Resolve Studio 的用户，数据全程留在本机，编辑路径无需云 API key。要求 ≥48 GB 统一内存、Homebrew、Python 3.11+、Node 20+；模型下载量达数十 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 Resolve MCP 服务器合计 74 工具，带 dry-run/confirm-token/自动归档护栏
- Splash 引擎提供 OpenAI 与 Anthropic 兼容 API 及持久前缀缓存
- 每次渲染经 ffprobe 校验（帧数/编解码/时长）后才被采信
- 可选视觉组件（OpenCV YuNet/SFace、MediaPipe）与本地图像生成、whisper.cpp 转写

## 适用场景

- 让本地 agent 读取时间线、规划并执行剪辑与调色
- 在无云环境下完成字幕转写与图像素材生成
- 通过 :8280 仪表盘观测 KV 驻留与前缀缓存命中率
- Blender 无头渲染透明 EXR 标题并导入 Resolve

## 场景标签

`工作流自动化` `图像生成` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L11: A complete, scripted post-production workstation: **OpenCode driven by a
> L12: fully local LLM**, operating **DaVinci Resolve Studio** through three MCP
> L14: and a **live observability dashboard** — on one Apple Silicon Mac, no cloud,

## 星数曲线

```mermaid
xychart-beta
    title "willturner-maker/resolve-ai-workflow 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 37 --> 46
    line [38, 40, 45, 45]
```

2026-12-10 38 → 2026-12-19 45（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `23207fc2309c` · [字段定义](../../DATASET.md)*
