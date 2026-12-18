# l-wn/ClusterChat

⭐ 65 · JavaScript · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/l-wn/ClusterChat) · [官网](https://clusterchat.io) · 个人维护

**把大模型切分到多人 GPU 上、在浏览器里共同运行聊天**

ClusterChat 将一个模型按层切分到多名用户或个人多台机器的 GPU 上，各浏览器通过 WebRTC 协作推理，凑齐单卡放不下的显存。可直接在 /create 页面加载任意受支持的 Hugging Face 仓库（含 MoE 的 RAM/磁盘 expert offloading），q8 在线量化并用 commit hash 固定权重；通过本地 Anthropic/OpenAI 兼容 API 供 Claude Code、opencode 等编码 agent 接入，带共享 KV prefix caching 与推测解码。邀请码存于链接 fragment 不经过服务器；聊天仅保存在各自浏览器 IndexedDB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型切分跨多台机器协作推理，任意成员中途退出不中断回复
- 直接加载 Hugging Face 仓库（Qwen 3/3.5/3.8/4 含 MoE、Llama 3.x），浏览器内运行免安装
- npx 一条命令暴露本地 Anthropic/OpenAI API，供编码 agent 使用
- 推测解码每次往返最多校验 7 个 token，q8 全量权重切分结果 bit-identical

## 适用场景

- 朋友/团队/实验室凑多台机器的显存共同跑一个大模型聊天
- 用现有 2+ 台个人电脑组私有集群，给编码 agent 当后端
- 无 GPU 的笔记本通过 WebRTC 借用家里台式机的显卡跑 Claude Code

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L34: ClusterChat splits a model across the machines of a group, a team, or just your
> L40: with the link can **chat** in a browser tab, and anyone with a terminal can
> L41: **run their coding agents** on it through local Anthropic and OpenAI APIs with

## 星数曲线

```mermaid
xychart-beta
    title "l-wn/ClusterChat 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 55 --> 66
    line [56, 57, 58, 63, 64, 65, 65]
```

2026-11-19 56 → 2026-12-18 65（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c36b6ebaa219` · [字段定义](../../DATASET.md)*
