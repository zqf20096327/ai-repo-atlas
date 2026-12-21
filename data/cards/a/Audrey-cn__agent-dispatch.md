# Audrey-cn/agent-dispatch

⭐ 158 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Audrey-cn/agent-dispatch) · 个人维护 · 中文 README

**给常用 AI 客户端提供本机多模型网关入口的桌面端与 CLI**

本地运行的模型网关：在统一本机入口后接入多个供应商，支持 OpenAI Chat Completions/Responses、Anthropic Messages 与 Google Gemini 原生协议，自动转换请求并修复不兼容的参数与工具回执。提供模型编排、单模型兜底（识图代读与故障备援）、联网搜索扩展、直连与代理线路切换，以及在「请求与用量」中记录每次转发明细。提供 macOS/Windows/Linux 桌面安装包，源码以 Node.js 22.13+ 运行。网关只监听本机回环地址。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI、Anthropic、Gemini 三种协议并转换/修复参数与工具回执
- 单模型兜底：识图代读与 HTTP 429/503 时的故障备援
- 请求与用量面板记录实际转发、辅助调用与备援路径
- 桌面安装包（DMG/DEB/AppImage/安装版）与开发沙盒

## 适用场景

- 在多个客户端里用同一本机入口接入不同模型供应商
- 供应商限流或拒收图片时自动切换备援或代读模型
- 核对每次请求的实际转发路径与用量明细

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **本地 AI 模型网关与协议兼容修复工具** · 下载桌面版 · English · 升级与恢复 · 开发指南
> L35: 1. 在「供应商 → 添加供应商」选择套餐，核对地址和协议后填写密钥。从候选项中选择模型，也可以拉取账户目录或手填模型 ID。候选项不代表账户已有权限。支持 OpenAI Chat Completions、Responses、An
> L97: 使用 Node.js 22.13+ 和 npm，在项目根目录执行。

## 星数曲线

```mermaid
xychart-beta
    title "Audrey-cn/agent-dispatch 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 43 --> 168
    line [53, 99, 137, 158]
```

2026-12-18 53 → 2026-12-21 158（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d3dd0107984a` · [字段定义](../../DATASET.md)*
