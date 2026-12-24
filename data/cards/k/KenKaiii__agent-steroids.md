# KenKaiii/agent-steroids

⭐ 28 · Rust · AGPL-3.0 · 推送 2026-11-19 · [GitHub](https://github.com/KenKaiii/agent-steroids) · [官网](https://www.kenkais.com) · 个人维护

**供编程 agent 检索本地开源代码语料库的 Rust CLI**

将真实开源仓库下载到本机并建立可搜索语料库，供用户或其编程 agent 在写代码前检索最新实现；单个 Rust 二进制，无需服务端、API key 或运行时。仓库以 tarball 流式下载并过滤（去掉图片/文档/lock 文件），用共享 zstd 字典压缩，检索采用 trigram 索引加正则确认。提供交互浏览、正则搜索、标签、衰减清理、 starter pack 批量导入 500 仓库等命令。AGPL-3.0 许可。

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

- 单二进制本地运行：无 server、无 API key、无月费，离线可用
- tarball 流式过滤加共享 zstd 字典压缩，40 仓库约 145 MB
- trigram 索引加正则确认的本地检索，支持 500 仓库 starter pack
- 支持标签切片、衰减清理、便携 SSD 语料库配置

## 适用场景

- 让 Claude Code/Cursor 等 agent 在写代码前读本机仓库的最新实现
- 离线环境下检索特定主题的真实代码示例
- 按类别批量维护一个常用开源代码语料库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14:  macOS · Linux · Windows · one command · no server, no API key, no monthly fee
> L29: Real projects, downloaded to your machine. Your agent **reads them before it writes.**
> L123: |`steroids search '<regex>'`|What your agent calls. Results spread across projects|

## 星数曲线

```mermaid
xychart-beta
    title "KenKaiii/agent-steroids 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-22", "2026-12-24"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-25 27 → 2026-12-24 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `79e4fccaa5e9` · [字段定义](../../DATASET.md)*
