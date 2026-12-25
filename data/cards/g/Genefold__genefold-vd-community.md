# Genefold/genefold-vd-community

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Genefold/genefold-vd-community) · [官网](https://www.genefold.ai) · 个人维护

**自托管谱向量数据库：为长期上下文记录提供相似检索**

GeneFold-VD 是一个开源谱向量数据库（Community 版），从嵌入向量构建信号图并以 Lance 存储向量、图结构与特征值，支持 λτ 索引的相似查询。CLI 提供 build/append/ingest/remove/compact/gc 等事务性操作，附带可选只读 TCP 服务器（NDJSON 协议，支持 ping/query/laplacian 等动词）。定位为上下文检索基础设施：应用侧自行生成嵌入、查源记录、组装提示词。仅支持 Linux/macOS（依赖 POSIX flock），未支持 Windows；服务器无认证、限本机使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 谱索引：从嵌入向量构建信号图，支持 λτ 相似查询
- CLI 事务性操作：append/remove/compact/ingest/gc 基于 flock 锁
- 可选只读 TCP 服务器，NDJSON 协议与 CLI 查询同一分发路径
- 社区版与商业版区分，README 附三篇预印本研究依据

## 适用场景

- 将任务决策、笔记等长期历史存储为可检索记录，按需取回相关条目
- 通过检索较小记录集降低提示词 token 与模型调用成本
- 本地自托管向量检索服务（仅绑定 127.0.0.1）

## 场景标签

`向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: GeneFold-VD aims to be the best database for long-lived, searchable context
> L50: use on your data. GeneFold-VD provides vector storage and spectral search;
> L51: your application handles embedding, source-record lookup and prompt assembly.

## 星数曲线

```mermaid
xychart-beta
    title "Genefold/genefold-vd-community 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1fc642245214` · [字段定义](../../DATASET.md)*
