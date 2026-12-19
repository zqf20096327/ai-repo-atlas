# pi-infected/tokenade

⭐ 75 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/pi-infected/tokenade) · [官网](https://tokenade.net) · 个人维护

**为 Claude Code 等 AI 编码代理本地压缩 token 用量的 CLI 代理层**

Tokenade 是一个 Rust 单二进制工具，安装后位于编码代理（Claude Code、Codex、Cursor、Copilot CLI 等）与模型之间，在输出被计费前压缩模型无需看到的内容：命令输出折叠、已读内容去重、MCP 载荷压缩、文档/音视频转文本（可选用本地 whisper/tesseract）、密钥脱敏；所有折叠内容带哈希、可按需恢复原文。通过 hooks/插件/本地代理三种通道接入各代理，节省账本与仪表盘留在本机，支持每日签名校验的自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制，本地运行，节省记录不上传
- 命令输出折叠与已读内容去重，折叠内容带哈希可恢复
- 按代理提供 hooks/插件/本地 LLM 代理三种接入通道
- PDF/Office/音视频/图片转文本，可选用本地 whisper 与 tesseract

## 适用场景

- 降低 Claude Code/Codex 等代理长会话的 token 消耗
- 让代理读取构建日志时只看到失败与关键行
- 本地离线环境通过缓存嵌入模型目录运行

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: Tokenade is a single Rust binary that sits between your coding agent (Claude
> L113: `tokenade install` detects the agents on your machine and wires each through

## 星数曲线

```mermaid
xychart-beta
    title "pi-infected/tokenade 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 53 --> 77
    line [55, 56, 57, 60, 61, 62, 65, 66, 70, 71, 73, 74, 75]
```

2026-11-20 55 → 2026-12-19 75（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7d58293402be` · [字段定义](../../DATASET.md)*
