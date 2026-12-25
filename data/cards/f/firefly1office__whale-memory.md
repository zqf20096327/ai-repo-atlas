# firefly1office/whale-memory

⭐ 6 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/firefly1office/whale-memory) · [官网](https://www.npmjs.com/package/whale-memory-core) · 个人维护 · 中文 README

**为 AI 伴生角色提供自传式长期记忆的 MCP 记忆库**

给 AI 角色记录经历的本地记忆库：一条经历分 then（当时写下即固定）与 later（只追加不改写）两层，支持翻回某一天查看当时的视角，问答时两个答案各有出处。通过 MCP 协议接入支持 stdio/HTTP 的客户端，也可作为 npm 包在 JavaScript 中直接读写、命令行操作或由 Python 进程调用。记忆明文存储在用户本机目录，单写者模型，明确不做用户画像；字面检索有上限，可接本机模型核对召回。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- then/later 两层追加式记忆结构，改主意只往后加，旧看法不被覆盖
- 支持时间点回放：只看某天之前写下的内容
- 通过 MCP（stdio/HTTP）接入 Claude Desktop、Cursor、Cherry Studio 等客户端
- 内置 backup/restore-check/doctor 备份与体检命令

## 适用场景

- 给 AI 伴生角色记录日常经历并保留想法的变化过程
- 在 MCP 客户端中为角色添加长期记忆能力
- 需要区分「当时怎么想」和「后来怎么看」的记忆问答

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **给 AI 角色写她自己的过去。** 当时怎么想、后来怎么改——旧看法不会被覆盖，改主意只往后追加。
> L15: **支持 MCP 的客户端**（Claude Desktop、Cursor、Cherry Studio 等）：新增一个 MCP 服务器，连接类型选 stdio，填：
> L46: **记忆存在哪**：默认在你的用户目录下（Windows 是 `%USERPROFILE%\.whale-memory\data`，macOS 和 Linux 是 `~/.whale-memory/data`）。想换地方，在参数末

## 星数曲线

```mermaid
xychart-beta
    title "firefly1office/whale-memory 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-14 3 → 2026-12-25 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `cdd22ec6e829` · [字段定义](../../DATASET.md)*
