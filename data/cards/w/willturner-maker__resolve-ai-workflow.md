# willturner-maker/resolve-ai-workflow

⭐ 45 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/willturner-maker/resolve-ai-workflow) · 个人维护

**在 Mac 上用本地 LLM 通过 MCP 驱动 DaVinci Resolve 剪辑的脚本化工作流**

提供一套安装与启停脚本，在单台 Apple Silicon Mac 上组装本地后期制作工作站：Splash 引擎在本地服务 Qwen 模型（OpenAI/Anthropic 兼容 API），OpenCode 作为 agent 通过三个 Resolve MCP 服务器（社区版 37 工具、高级取证版 18 工具、官方 ResolveMCP 19 工具）读取时间线、规划并执行剪辑、渲染并做 ffprobe 验证；另有 Blender 无头标题渲染、whisper.cpp 本地转录、可选视觉插件与 Prometheus/Grafana 监控。编辑路径不依赖云服务与 API key。限制：需 DaVinci Resolve Studio 付费版（21.1 起外部脚本仅限 Studio）与 ≥48 GB 统一内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 Resolve MCP 服务器合计 74 个工具，含 dry-run/confirm-token 守护
- OpenCode agent 读取时间线、执行剪辑并用 ffprobe 自检渲染输出
- 全本地运行：无云依赖，编辑路径无需 API key
- Blender 无头渲染透明 EXR 标题并导入 Resolve

## 适用场景

- 在一台 Mac 上搭建全本地 AI 辅助剪辑工作流
- 让 agent 自动执行时间线剪辑、打标记、渲染并验证输出
- 用本地 whisper 转录生成时间线字幕
- 通过仪表盘观测本地 LLM 引擎的缓存与吞吐指标

## 场景标签

`工作流自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L11: A complete, scripted post-production workstation: **OpenCode driven by a
> L12: fully local LLM**, operating **DaVinci Resolve Studio** through three MCP
> L36: |**Community `davinci-resolve` MCP** (samuelgursky/davinci-resolve-mcp, pinned 5.14.36)|The hands: 37 action-dispat

## 星数曲线

```mermaid
xychart-beta
    title "willturner-maker/resolve-ai-workflow 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 37 --> 46
    line [38, 40, 45]
```

2026-12-10 38 → 2026-12-18 45（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `8f9a00c68bd3` · [字段定义](../../DATASET.md)*
