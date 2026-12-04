# l-wn/ClusterChat

⭐ 58 · JavaScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/l-wn/ClusterChat) · [官网](https://clusterchat.io) · 个人维护

**让小群体把各自 GPU 拼起来在浏览器里跑一个 27B 模型**

ClusterChat 将一个 27B 模型（Qwen3.8-27B q8）按层拆分到群组成员的多台机器上，通过 WebGPU 在浏览器标签页中各借出部分显存，WebRTC 点对点互联组成集群，无中心主机，成员中途退出可由其他持有者接续。使用者打开邀请链接即可在浏览器聊天，或通过 npx 安装的 CLI 从终端借出 GPU，并以本地 Anthropic/OpenAI 兼容 API 供 opencode、Claude Code 等编码 agent 使用。采用推测解码加速跨机传输，邀请码存于链接 fragment 不经过服务器；聊天为分片处理而非端到端加密，公开 demo 不宜发送私人内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型分片到多个浏览器/终端节点，单机装不下的 27B 模型可集体运行
- 提供本地 Anthropic 与 OpenAI 兼容 API（127.0.0.1:4747）供编码 agent 接入
- 推测解码（prompt lookup + 多 token 预测头）每趟最多校验 7 个 token
- 浏览器零安装使用，终端节点经 Dawn 运行同一套内核，输出逐 token 一致

## 适用场景

- 朋友/实验室/社团成员合凑 GPU 共用一个本地大模型聊天
- 小团队用自己的闲置 GPU 给多个编码 agent 提供推理服务
- 无浏览器服务器通过一条命令借出 GPU 参与集群

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L34: ClusterChat splits a 27B model across the machines of everyone in a group, so
> L38: coding agents** on it through local Anthropic and OpenAI APIs. Many people and
> L83: the same time. It works like a torrent, except people share the work of

## 星数曲线

```mermaid
xychart-beta
    title "l-wn/ClusterChat 星数(近 10 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-20", "2026-12-03", "2026-12-04"]
    y-axis "stars" 20 --> 61
    line [23, 39, 44, 53, 54, 55, 56, 57, 58, 58]
```

2026-10-30 23 → 2026-12-04 58（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d496b5be0916` · [字段定义](../../DATASET.md)*
