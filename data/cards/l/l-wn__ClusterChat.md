# l-wn/ClusterChat

⭐ 58 · JavaScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/l-wn/ClusterChat) · [官网](https://clusterchat.io) · 个人维护

**把一群人的 GPU 拼成浏览器里共享的一个 27B 模型**

ClusterChat 将一个 27B 模型（Qwen3.8-27B q8）切分到群组成员的机器上，各机器从浏览器标签页或终端命令借出 GPU 显存，共同运行整个模型。用户打开邀请链接即可在浏览器聊天（每集群最多 64 人），或通过 npm 包以本地 Anthropic/OpenAI API 接入 opencode、Claude Code 等编码代理。模型分片可冗余持有，成员中途退出回复不中断；邀请码存于链接 fragment 不经服务器，握手经签名，链接默认走中继以隐藏 IP。聊天需浏览器（WebGPU/WebRTC），终端借出需 Node 18+ 及 Dawn 可用的 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型分片跨成员机器聚合，单机无法运行的大模型可群体运行
- 无主机设计：分片多浏览器冗余，成员中途离开回复继续
- 本地 Anthropic/OpenAI API 桥接，供 opencode、Claude Code 等编码代理接入
- 投机解码（prompt lookup + 多 token 预测头）每趟检查最多 7 个 token

## 适用场景

- 实验室/朋友圈合凑 GPU 共享运行一个开源大模型聊天
- 团队用自己的 GPU 给多个编码代理提供本地推理后端
- 无需安装任何软件、开浏览器标签即可参与模型推理

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L34: ClusterChat splits a 27B model across the machines of everyone in a group, so
> L38: coding agents** on it through local Anthropic and OpenAI APIs. Many people and
> L238: with no GPU or browser needed, and serves it to your agent as local Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "l-wn/ClusterChat 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-20", "2026-12-03", "2026-12-06"]
    y-axis "stars" 43 --> 59
    line [44, 53, 54, 55, 56, 57, 58, 58]
```

2026-11-01 44 → 2026-12-06 58（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c9828cef23e1` · [字段定义](../../DATASET.md)*
