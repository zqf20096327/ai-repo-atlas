# tianma-if/edgeever

⭐ 3,918 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/tianma-if/edgeever) · [官网](https://edgeever.org) · 个人维护 · 中文 README

**开源笔记与知识库应用，提供全平台同步与 AI Agent 集成**

EdgeEver 是一个开源的笔记与个人知识库工作区，保留三栏布局（目录树·笔记列表·编辑器），支持富文本与 Markdown 双模式编辑、多维表格、思维导图、Mermaid 图表、信息海报等笔记类型。数据架构开放，内置 AI 助手（BYOK 接入 OpenAI/Anthropic/Gemini 兼容端点）与 MCP/ACP Agent 协议。可在 Cloudflare 免费额度内 Serverless 部署，或用 Docker 自托管到 VPS/NAS。提供 Web、macOS、Windows、Linux、iOS、Android 客户端与浏览器剪藏扩展。iOS 应用要求非中国大陆 Apple ID。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三栏工作流 + 富文本/Markdown 双模式编辑器，支持 1 GiB 分块流式上传
- BYOK AI 助手兼容 OpenAI、Anthropic、Gemini 及自定义端点
- 内置 Remote MCP（按笔记本读写权限）与桌面 ACP 驱动本地 Agent
- Cloudflare 免费额度 Serverless 部署或 Docker 一键自托管

## 适用场景

- 搭建多设备即时同步的个人知识库
- 从 20+ 平台（小红书、知乎、B 站等）结构化剪藏网页内容
- 用对话方式生成思维导图、图表与信息海报
- 从 Evernote/Obsidian/Notion 等一键迁移笔记

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L26: EdgeEver is a modern, open-source notes and knowledge base workspace. It preserves the classic, high-efficiency thr
> L82: |**AI & Agent Collaboration**|• **Companion AI Assistant & BYOK**: Sidebar AI for summaries, proofreading, translat
> L92: Cloudflare is the recommended zero-server deployment. Docker is available for users who prefer a VPS, NAS, or home 

## 星数曲线

```mermaid
xychart-beta
    title "tianma-if/edgeever 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2402 --> 4055
    line [3058, 3071, 2539, 3167, 3189, 3206, 3218, 3231, 3243, 3252, 3278, 3328, 3392, 3436, 3458, 3475, 3495, 3524, 3559, 3605, 3666, 3732, 3801, 3846, 3872, 3918]
```

2026-11-01 3,058 → 2026-12-04 3,918（+860）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `4eafbfdb767d` · [字段定义](../../DATASET.md)*
