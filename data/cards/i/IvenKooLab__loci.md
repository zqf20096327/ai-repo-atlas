# IvenKooLab/loci

⭐ 101 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/IvenKooLab/loci) · 组织维护 · 中文 README

**给 AI 编码工具的共享记忆库：混合检索、带引文问答、MCP 接入**

loci 把散落的笔记、项目文档与 agent 记忆整合为本机知识库，结合向量检索与 BM25 输出带 `file > section` 引文的答案。以 MCP 服务器为核心形态，可挂载到 Claude Desktop、Cursor 等 MCP 客户端，同一 LOCI_HOME 实例供多工具共享；另提供终端 CLI 与内置 Web 控制台作为备选前端。索引本地存储，embedding 与聊天请求发往用户配置的 provider，本地端点可全离线运行。附带决策替代链、记忆健康审计、精确键结构化状态等记忆治理机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量 + BM25 混合检索，答案附 `file > section` 引文，支持逐句核验
- MCP 服务器暴露 20+ 工具（检索、问答、记忆存取、结构化状态、健康审计等）
- 决策替代链（supersedes frontmatter）与记忆健康报告（引用/纠正/年龄）
- 提供 Python 与 Rust 原生两种构建，原生版索引为单个 SQLite 文件

## 适用场景

- 让多个 AI 编码工具共享同一份项目记忆与决策记录
- 在笔记库中检索决策并核验其是否仍有效
- 通过记忆健康报告清理长期未被引用或被纠正的过时笔记
- 完全离线环境下用 BM25 检索本地文档

## 场景标签

`Agent 记忆` `知识库管理` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L14: loci combines vector search with BM25 and returns answers with `file > section` citations. Your files and index sta
> L16: **MCP is the point.** Mount `loci-mcp` in Claude Desktop, Cursor, Cline or any other MCP host and your assistant ge

## 星数曲线

```mermaid
xychart-beta
    title "IvenKooLab/loci 星数(近 7 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-27", "2026-11-28"]
    y-axis "stars" 99 --> 103
    line [100, 101, 100, 101, 102, 101, 101]
```

2026-10-26 100 → 2026-11-28 101（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `578cb4ed2128` · [字段定义](../../DATASET.md)*
