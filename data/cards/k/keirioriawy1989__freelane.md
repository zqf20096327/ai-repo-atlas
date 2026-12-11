# keirioriawy1989/freelane

⭐ 177 · MIT · 推送 2026-12-10 · [GitHub](https://github.com/keirioriawy1989/freelane) · 组织维护

**开发者免费 AI API：13 个模型共用一个 OpenAI 兼容端点**

Freelane 将 13 个模型放在同一个 OpenAI 兼容端点之后，无需注册账号或付费，首次请求返回使用协议、确认后获得 24 小时访问。提供两种用法：在 PowerShell 窗口内直接与模型对话（支持 /model 切换、流式输出、token 统计），或由一条命令自动安装并配置 OpenCode，把全部 13 个模型写入 opencode.json。访问方式为 PowerShell 一行命令安装；README 未说明服务端部署方式。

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

- 13 个模型共用一个 base URL，仅换模型 ID
- OpenAI 兼容 /v1/chat/completions 与 /v1/models，支持流式
- PowerShell 内置聊天客户端与 OpenCode 一键配置
- 无账号体系，以使用协议换取 24 小时访问

## 适用场景

- 给 OpenCode 配一个免注册的免费模型提供方
- 在 PowerShell 里直接向语言模型提问或让它写脚本
- 对比不同模型家族对同一问题的回答

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L52: Freelane is a free AI API for developers and curious people who want to work with strong language models without pa
> L54: It sits in front of a catalog of 13 models and speaks the same protocol as the well-known Chat Completions API. In 

## 星数曲线

```mermaid
xychart-beta
    title "keirioriawy1989/freelane 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 56 --> 188
    line [67, 177, 177]
```

2026-12-09 67 → 2026-12-11 177（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c71a411497d6` · [字段定义](../../DATASET.md)*
