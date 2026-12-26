# AH64-dll/OpenEdit

⭐ 64 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/AH64-dll/OpenEdit) · [官网](https://ah64-dll.github.io/OpenEdit/) · 个人维护

**本地 MCP 驱动的 AI 视频编辑器，含转写与渲染**

以桌面应用（Rune）运行的本地视频编辑器，核心功能包括媒体导入、时间线剪辑、图形字幕、项目历史与 MP4 导出（CPU H.264 预设）。AI 相关机制：通过 MCP 服务器将编辑引擎接入 Codex/OpenCode 等 agent 宿主，agent 可读取项目简报、媒体样本与历史并提交带标签的修改提案，用户在编辑器内逐条批准或拒绝；连接被限制为不能自行运行脚本、渲染或应用编辑。提供 Linux x86-64 预编译包与源码构建路径，Windows x64 提供解压安装包。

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

- 编辑引擎以本地 MCP 服务器形式暴露给 agent 宿主
- agent 提案需用户逐条评审批准，连接无自主渲染/应用编辑权限
- 基于 MLT/FFmpeg 的时间线渲染与已验证 MP4 导出
- 项目元数据存于 .open_edit/edit_graph.db（SQLite）

## 适用场景

- 在本地离线完成视频剪辑与导出
- 让 AI agent 阅读项目记录并提出剪辑修改提案
- 逐条审核并应用 agent 生成的编辑操作

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L17: ## Work with an agent
> L21: **Mark for AI** saves a timestamped instruction. In Aero, **Skills & project memory** opens persistent project guid
> L25: The prepared local checkout is ready to launch. For a fresh extraction, install `uv`, FFmpeg with libx264, FFprobe,

## 星数曲线

```mermaid
xychart-beta
    title "AH64-dll/OpenEdit 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-17", "2026-12-26"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-11-27 62 → 2026-12-26 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `36aa6d8b1cfc` · [字段定义](../../DATASET.md)*
