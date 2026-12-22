# willturner-maker/resolve-ai-workflow

⭐ 46 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/willturner-maker/resolve-ai-workflow) · 个人维护

**在 Apple Silicon Mac 上用本地 LLM 经 MCP 驱动 DaVinci Resolve 的工作站脚本**

一套脚本化的后期制作工作站安装与启动工具：通过 brew 安装 Splash 本地 LLM 引擎（默认运行 Qwen 模型，提供 OpenAI/Anthropic 兼容 API），以 OpenCode 作为代理操作者，经由三个 MCP 服务器（社区 davinci-resolve、davinci-resolve-advanced、官方 ResolveMCP）读写 DaVinci Resolve Studio 的时间线、渲染队列与项目数据库；另含 Blender 无头渲染标题管线、whisper.cpp 本地转录、可选 Draw Things 图像生成与视觉插件。数据不出机，编辑路径无需 API key。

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

- install.sh 一键装配：本地 LLM 引擎、三个 Resolve MCP 服务器、启动器
- MCP 服务器合计 74 个工具，含 dry-run/confirm-token/自动归档等防护机制
- whisper.cpp 本地转录写入字幕轨，Blender 无头渲染透明 EXR 序列
- splash-dashboard 与 Prometheus/Grafana 提供引擎可观测性

## 适用场景

- 让本地 LLM 代理读取并执行 Resolve 时间线剪辑与渲染
- 在无云端、无 API key 的环境下搭建 AI 辅助后期工作流
- 用 Blender 脚本批量生成 3D 标题并导入 Resolve

## 场景标签

`工作流自动化` `语音识别` `图像生成` `LLM 可观测性` · 领域:效率与自动化

## 证据(README 行号)

> L11: A complete, scripted post-production workstation: **OpenCode driven by a
> L12: fully local LLM**, operating **DaVinci Resolve Studio** through three MCP
> L13: servers, with **Blender rendered headless** for titles and generated content,
> L84: bash install.sh            # everything below, wired into OpenCode

## 星数曲线

```mermaid
xychart-beta
    title "willturner-maker/resolve-ai-workflow 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 37 --> 47
    line [38, 40, 45, 46, 46]
```

2026-12-10 38 → 2026-12-22 46（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `a2197a00526c` · [字段定义](../../DATASET.md)*
