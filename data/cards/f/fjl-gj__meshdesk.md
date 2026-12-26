# fjl-gj/meshdesk

⭐ 3 · Dart · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/fjl-gj/meshdesk) · [官网](https://meshdeskai.com) · 组织维护 · 中文 README

**在手机上控制多台电脑的 AI 编程代理会话**

MeshDesk 由运行在电脑端的 Bridge 与 Android/Web 客户端组成：Bridge 启动并接入多个编码代理 CLI（Codex、Claude Code、Antigravity、DeepSeek Harness、OpenCode、WorkBuddy），读取会话历史并向配对设备流式传输事件。用户可在手机上续聊会话、语音下达任务、审批代理的命令请求、审查 Git diff、预览本地 dev server 页面，并监控多台电脑的状态。同网段通过 LAN 配对免账号使用，远程走 Cloud Relay 或自建中继，配对客户端与 Bridge 之间用 X25519/AES-256-GCM 加密。Bridge 另提供默认只读的 OpenAI 兼容本地 API。桌面端提供 Windows/macOS/Linux 安装包，Android 为 ARM64 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 6 种编码代理 CLI，支持会话发现与续接（thread/resume、--resume、ACP）
- 手机端审批命令、审查 Git diff、语音输入与本地网页预览
- LAN 配对免账号，远程经 Cloud Relay 或自建 Ubuntu 中继（yamux 隧道，无需公网 IP）
- 配对通信端到端加密（X25519 + HKDF-SHA256 + AES-256-GCM），中继只转发密文

## 适用场景

- 离开电脑时用手机继续与编码代理的对话
- 代理请求执行命令时在手机上读取并批准或拒绝
- 同时监控多台电脑上各项目的代理运行状态
- 为公司内网自建中继实现远程访问电脑上的代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Control **Codex, Claude Code, Antigravity, DeepSeek Harness, OpenCode** and **WorkBuddy** from Android. Your agents 
> L71: The **Bridge** runs on your computer. It starts agents, reads supported session histories and streams events to pai
> L89: The Bridge also serves an OpenAI-compatible API at `http://127.0.0.1:7890/local/v1` by default. It uses a local key

## 星数曲线

```mermaid
xychart-beta
    title "fjl-gj/meshdesk 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5eb5d6f86cb6` · [字段定义](../../DATASET.md)*
