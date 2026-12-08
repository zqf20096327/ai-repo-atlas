# nouverse/nouride

⭐ 127 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/nouverse/nouride) · [官网](https://nouride.com) · 组织维护 · 中文 README

**在小盒子/迷你服务器上运行多 agent 的单进程 AI 守护程序**

以单个二进制守护进程形式在自有小型设备（树莓派、Orange Pi、NUC、LXC 等）上运行多个 AI agent，每个 agent 有独立人格、模型、聊天应用与工具配置；内存起点 64 MB，空闲 CPU 占用低于单核 1%。通过 Telegram/Discord/WhatsApp/网页面板对话，支持高风险命令审批、自主 Mission、定时任务、webhook、本地记忆与技能池。内置 Nougate 网关，可用已有 Claude/ChatGPT/Copilot/Gemini/Kiro 订阅账号登录替代 API key；数据留在本机，密钥加密存储。提供 Linux/macOS 一行安装脚本、Docker 镜像与各平台 tarball；许可证为 FSL-1.1-ALv2，Pro 版组件不在开源仓库内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制守护进程，64 MB 内存起步，适合迷你设备
- 多 agent 共享一个进程，各 agent 独立配置模型与聊天渠道
- 高风险命令需在聊天或面板中逐次/永久审批
- 内置 Nougate LLM 网关，支持订阅账号登录而非 API key

## 适用场景

- 在家庭 homelab 小设备上自托管 AI 助手
- 通过 Telegram/Discord/WhatsApp 与自建 agent 对话
- 给 agent 下达目标后由其按清单自主完成 Mission
- 本地保存对话、记忆与密钥的数据主权场景

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: Nouride runs a few AI agents on a small box you own, and uses very little of it.
> L8: Chat with them on Telegram, Discord, WhatsApp or right in your browser.
> L25:  A few agents, each its own. Every agent has its own personality, model, chat apps and tools. They all run in

## 星数曲线

```mermaid
xychart-beta
    title "nouverse/nouride 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 89 --> 130
    line [92, 97, 100, 101, 103, 104, 107, 109, 111, 113, 115, 116, 118, 120, 122, 124, 126, 127, 127]
```

2026-11-08 92 → 2026-12-08 127（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `424e9aaf582a` · [字段定义](../../DATASET.md)*
