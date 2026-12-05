# pi-infected/tokenade

⭐ 65 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/pi-infected/tokenade) · [官网](https://tokenade.net) · 组织维护

**本地压缩 AI 编程 agent 的 token 消耗，自动折叠冗余输出**

Tokenade 是一个 Rust 单二进制工具，部署在编程 agent（Claude Code、Codex、Cursor、Copilot CLI 等）与模型之间，在计费前剥离构建日志、整文件读取、冗长 MCP 载荷与重复上下文，并保留可按需还原的哈希引用。通过 hooks、插件或本地 LLM 代理通道接入受支持的 agent，提供命令压缩、读取去重、代码智能查询、MCP 包装、文档/媒体转文本、密钥脱敏与本地节省统计仪表盘。npm 提供预编译二进制，也可从源码用 cargo 构建。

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

- 命令输出压缩与读取去重，折叠内容带哈希可完整还原
- 通过 hooks/插件/本地 LLM 代理三种通道接入多种编程 agent
- 支持 PDF/Office/音视频/图片转文本（whisper、tesseract 可选）
- 节省账本与仪表盘留在本地，自动更新带签名校验

## 适用场景

- 降低长时间 agent 编程会话的 token 账单
- 让 agent 少读整文件、多定位关键代码片段
- 审计与还原被压缩的 agent 上下文内容

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: Tokenade is a single Rust binary that sits between your coding agent (Claude
> L113: `tokenade install` detects the agents on your machine and wires each through

## 星数曲线

```mermaid
xychart-beta
    title "pi-infected/tokenade 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 10 --> 70
    line [23, 15, 40, 41, 43, 44, 47, 49, 54, 55, 56, 57, 60, 61, 62, 65, 65]
```

2026-11-02 23 → 2026-12-05 65（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bbd690b355c9` · [字段定义](../../DATASET.md)*
