# Audrey-cn/agent-dispatch

⭐ 99 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Audrey-cn/agent-dispatch) · 个人维护 · 中文 README

**本地多模型网关，统一接入各供应商并调度模型与工具**

提供桌面端与 CLI 两种形态的本地 AI 模型网关：客户端以同一本机入口访问不同供应商，网关转换请求、修复不兼容的参数与工具回执，并记录转发与用量。支持 OpenAI Chat Completions、Responses、Anthropic Messages 与 Google Gemini 原生接口，提供模型槽位编排、识图代读、故障备援、联网搜索与直连/代理线路切换等扩展能力。网关监听本机回环地址；macOS 安装包未经 Apple 公证。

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

- 兼容 OpenAI、Anthropic Messages 与 Google Gemini 原生接口的本地网关
- 模型编排与单模型兜底：识图代读、限流时全局备援接手
- 请求与用量页记录实际转发、辅助调用与备援路径
- 提供 macOS/Windows/Linux 安装包，断线后可按记录还原连接

## 适用场景

- 在常用客户端中用统一入口切换不同供应商的模型
- 主模型限流或拒收图片时自动由备援或代读模型接手
- 排查客户端与上游之间的参数与工具回执兼容问题

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **本地 AI 模型网关与协议兼容修复工具** · 下载桌面版 · English · 升级与恢复 · 开发指南
> L5: 在常用客户端里选择模型，用同一个本机入口接入不同供应商。Dispatch 转换请求、修复不兼容的参数与工具回执，并在「请求与用量」中记录实际发生的转发、辅助调用及备援。
> L35: 1. 在「供应商 → 添加供应商」选择套餐，核对地址和协议后填写密钥。从候选项中选择模型，也可以拉取账户目录或手填模型 ID。候选项不代表账户已有权限。支持 OpenAI Chat Completions、Responses、An

## 星数曲线

```mermaid
xychart-beta
    title "Audrey-cn/agent-dispatch 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 49 --> 103
    line [53, 99]
```

2026-12-18 53 → 2026-12-19 99（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9f7f726b66f0` · [字段定义](../../DATASET.md)*
