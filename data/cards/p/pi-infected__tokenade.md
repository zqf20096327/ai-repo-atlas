# pi-infected/tokenade

⭐ 74 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/pi-infected/tokenade) · [官网](https://tokenade.net) · 个人维护

**本地压缩 AI 编码代理 token 消耗的 Rust CLI 工具**

单一 Rust 二进制，插在编码代理（Claude Code、Codex、Cursor、Copilot CLI 等）与模型之间，在计费前剥离模型不需要的内容：折叠冗长的测试/构建日志、去重重复读取、包装 MCP 服务器压缩大结果、把网页转成紧凑 Markdown，并将 PDF/Office/音视频转文本。每个折叠带哈希，可用 expand-ref 还原原文。通过 `tokenade install` 自动探测本机代理并按 hooks/插件/本地代理等方式接入，节省账本与仪表盘留在本机。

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

- 命令输出折叠、读取去重与 prompt-cache 感知压缩
- MCP 服务器包装与传输中大结果压缩
- 秘密凭据从日志/缓存/折叠内容中清除
- 支持本地 whisper/tesseract 时提供音视频转录与 OCR

## 适用场景

- 降低长会话下编码代理的 token 账单
- 让代理少读整文件、用 map/skeleton 定位代码
- 把 PDF/音视频等文档转为代理可用的文本
- 审计本机代理接入与节省情况（dashboard/gain）

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Tokenade is a single Rust binary that sits between your coding agent (Claude
> L113: `tokenade install` detects the agents on your machine and wires each through

## 星数曲线

```mermaid
xychart-beta
    title "pi-infected/tokenade 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 52 --> 76
    line [54, 55, 56, 57, 60, 61, 62, 65, 66, 70, 71, 73, 74, 74]
```

2026-11-19 54 → 2026-12-18 74（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4be7d8a754eb` · [字段定义](../../DATASET.md)*
