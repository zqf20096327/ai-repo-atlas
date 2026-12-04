# Valtora/Nojoin

⭐ 89 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/Valtora/Nojoin) · [官网](https://www.nojoin.co.uk) · 组织维护

**自托管会议记录工具：浏览器录制转写，无会议机器人**

Nojoin 是自托管的会议笔记服务：从浏览器捕获 Meet、Teams、Zoom 通话音频，在用户自己的硬件上转写，无机器人加入会议。内置 MCP 服务器向 Claude、ChatGPT 等客户端提供 32 个工具（19 个可写入），支持跨会议说话人声纹识别、运行中的 Meeting Edge 提示、基于音频的发言时长分析，以及日历同步、全文搜索、任务管理与 PDF/Word 导出。需 Docker Compose 运行，另有开发者管理的付费实例服务（£24.99/人/月）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器端录制 Meet/Teams/Zoom，无机器人入会，音频留在本地
- 内置 MCP 服务器提供 32 个工具供 Claude/ChatGPT 读写会议库
- 声纹跨会议识别说话人，可人工校正后重建
- 支持 API 提供商、Claude/ChatGPT 订阅或本机 Ollama 完全本地处理

## 适用场景

- 自托管记录线上会议并生成转写与笔记
- 让 Claude/ChatGPT 通过 MCP 检索和编辑全部会议记录
- 在无会议机器人加入的前提下保留会议音频与说话人信息

## 场景标签

`语音识别` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L1: Nojoin: open-source meeting notes on a server you own. Records Meet, Teams and Zoom from your browser, with no bot i
> L12: - **Your assistant works on your meetings.** A built-in MCP server gives Claude, ChatGPT and other clients 32 tools

## 星数曲线

```mermaid
xychart-beta
    title "Valtora/Nojoin 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-12-04"]
    y-axis "stars" 84 --> 90
    line [86, 85, 86, 87, 89, 89]
```

2026-11-01 86 → 2026-12-04 89（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `78312d5b3757` · [字段定义](../../DATASET.md)*
