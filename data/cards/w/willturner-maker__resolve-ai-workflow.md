# willturner-maker/resolve-ai-workflow

⭐ 45 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/willturner-maker/resolve-ai-workflow) · 个人维护

**在 Apple Silicon Mac 上用本地 LLM 驱动 DaVinci Resolve 剪辑的脚本化工作台**

提供安装与启停脚本，把本地 LLM 引擎（Splash，brew 安装）、OpenCode agent、三个 DaVinci Resolve MCP 服务器、无头 Blender 标题渲染管线与实时观测面板组装在一台 Mac Studio 上。数据默认不出本机，编辑路径无需 API key；唯一外联是可选的 Brave Search MCP。要求 DaVinci Resolve Studio（外部脚本功能）、≥48 GB 统一内存的 Apple Silicon、Homebrew、Python 3.11+ 与 Node 20+，模型下载达数十 GB。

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

- install.sh / start.sh 一键装配与启停整套工作台
- 三个 Resolve MCP 服务器合计 74 个工具，含 dry-run/确认令牌护栏
- 本地引擎提供 OpenAI 与 Anthropic 兼容 API，内置聊天 UI 与仪表盘
- 无头 Blender 渲染透明 EXR 并导入 Resolve，whisper.cpp 转录写入字幕轨

## 适用场景

- 在本地 Mac 上让 agent 读取时间线、规划并执行剪辑与调色
- 离线环境下完成转录、字幕与本地图像生成
- 通过仪表盘与 Prometheus 指标观测本地 LLM 引擎运行状态

## 场景标签

`图像生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11: A complete, scripted post-production workstation: **OpenCode driven by a
> L14: and a **live observability dashboard** — on one Apple Silicon Mac, no cloud,
> L64: - Apple Silicon Mac, ideally ≥48 GB unified memory (tuned here on 96 GB;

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `6f1e4dc4d10a` · [字段定义](../../DATASET.md)*
