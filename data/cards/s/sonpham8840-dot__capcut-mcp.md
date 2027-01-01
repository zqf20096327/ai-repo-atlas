# sonpham8840-dot/capcut-mcp

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/sonpham8840-dot/capcut-mcp) · 个人维护

**让 Claude/Codex 驱动 CapCut 桌面版剪辑的 MCP server**

一个 Model Context Protocol 服务器，提供 157 个工具，使 Claude Code 与 OpenAI Codex 能读取、编辑并驱动 macOS 与 Windows 上的 CapCut 桌面项目：构建时间线、添加文本/字幕/特效、对象跟踪、人脸检测安全区检查、逐帧预览并通过 CapCut 本身导出视频。macOS 通过 Accessibility 驱动界面，Windows 使用 UI Automation；内置 supervisor 进程支持每日 git 自动更新、崩溃自愈与工具列表热重载，并提供端到端自检以应对 CapCut 版本变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 157 个 MCP 工具覆盖时间线、文本、字幕、特效、跟踪与导出
- 支持 Claude Code 与 OpenAI Codex 两种客户端接入
- supervisor 机制实现每日自动更新、进程自愈与会话内热重载
- capcut_ui_selfcheck 对未知 CapCut 版本做端到端自检

## 适用场景

- 用自然语言把多段素材剪成带自动字幕的项目
- 自动为标题做 TikTok 安全区检查并逐帧预览
- 批量查找最佳镜头、剪掉口误后导出 1080p

## 场景标签

`视频生成` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: **CapCut MCP** is a Model Context Protocol (MCP) server that lets **Claude Code** and **OpenAI Codex** read, edit a
> L14: drive **CapCut desktop** projects on **macOS and Windows**. It is AI video editing automation for CapCut: the AI bu
> L51: - **macOS:** `capcut_ui.py` + `CapCutHelper.app` (Accessibility).

## 星数曲线

```mermaid
xychart-beta
    title "sonpham8840-dot/capcut-mcp 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `98cf2d3de1d0` · [字段定义](../../DATASET.md)*
