# willturner-maker/resolve-ai-workflow

⭐ 49 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/willturner-maker/resolve-ai-workflow) · 个人维护

**在 Mac Studio 上用本地 LLM 驱动 DaVinci Resolve 后期工作站的脚本套件**

提供一套安装与启动脚本，把本地 LLM 引擎（Splash）、OpenCode 代理、三个 Resolve MCP 服务器、无头 Blender 渲染管线和实时监控面板组装在一台 Apple Silicon 机器上，实现无人值守的时间线读取、剪辑、渲染与校验（ffprobe 回读）。面向具备 DaVinci Resolve Studio 许可、能承受数十 GB 模型下载的本地化后期制作用户。限制：Resolve 21.1 起外部脚本需要 Studio 版；首个启动需下载模型且建议外接 SSD 作前缀缓存。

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

- install.sh 一键装配 OpenCode + 三个 Resolve MCP + 本地引擎
- start.sh/stop.sh 启动器，支持 --Qwen4 备用模型与 --no-metrics 参数
- 三路 MCP 合计 74 个工具，含 dry-run/confirm-token/自动归档护栏
- 可选 Blender 无头标题管线与本地图像生成（Draw Things）

## 适用场景

- 让本地代理读取时间线并代为执行剪辑与渲染任务
- 在没有云端与 API key 的环境下搭建后期制作工作站
- 为渲染结果做 ffprobe 自动校验与 Blender 标题生成

## 场景标签

 · 领域:音视频制作/本地 AI 工作流

## 证据(README 行号)

> L11: A complete, scripted post-production workstation: **OpenCode driven by a
> L29: |**Splash 1.9.2** (incoai/tap, brew)|Local LLM engine — daily default **Muse Glimmer 1.5 30B INT4-Q4_K** (since 202
> L31: |**Community `davinci-resolve` MCP** (samuelgursky/davinci-resolve-mcp, pinned 11.16.0)|The hands: 37 action-dispat

## 星数曲线

```mermaid
xychart-beta
    title "willturner-maker/resolve-ai-workflow 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 37 --> 50
    line [38, 40, 45, 46, 47, 48, 49, 49]
```

2026-12-10 38 → 2026-12-31 49（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `1e6ac964d8f7` · [字段定义](../../DATASET.md)*
