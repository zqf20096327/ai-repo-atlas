# pi-infected/tokenade

⭐ 77 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/pi-infected/tokenade) · [官网](https://tokenade.net) · 组织维护

**给 AI 编码代理本地压缩 token 账单的 CLI 工具**

Tokenade 是单个 Rust 二进制，部署在编码代理（Claude Code、Codex、Cursor 等）与模型之间：在计费前折叠构建日志、整文件读取、冗长 MCP 载荷与重复上下文，并保留哈希以便按需还原原始字节。功能覆盖命令输出压缩、读取去重、代码语义检索、MCP 包装优化、文档转文本、密钥脱敏。通过 hooks/插件/本地代理等通道接入各代理，节流账本与仪表盘留在本地。Node ≥ 18，可选 whisper/tesseract 处理音视频与图像。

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

- 命令输出压缩与读取去重，折叠内容可凭哈希精确还原
- 代码智能检索（map/query/skeleton/impact/semantic search）
- MCP 服务器包装与传输中结果压缩
- secret 脱敏与本地节流账本/仪表盘

## 适用场景

- 降低长会话下编码代理的 token 消耗
- 让代理少读整文件、快速定位代码
- 把 PDF/Office/音视频文件转成代理可用的文本

## 场景标签

 · 领域:开发者工具/AI 编码代理基础设施

## 证据(README 行号)

> L20: Tokenade is a single Rust binary that sits between your coding agent (Claude
> L22: model. It strips what the model never needed to see — 2,000-line build logs,

## 星数曲线

```mermaid
xychart-beta
    title "pi-infected/tokenade 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 54 --> 79
    line [56, 57, 60, 61, 62, 65, 66, 70, 71, 73, 74, 75, 76, 77, 77]
```

2026-11-26 56 → 2026-12-25 77（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `428700cf92de` · [字段定义](../../DATASET.md)*
