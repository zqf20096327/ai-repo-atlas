# rishadbaniya/justless

⭐ 16 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/rishadbaniya/justless) · 个人维护

**为编码 agent 压缩命令输出与构建本地代码图的 Rust CLI**

一个本地 Rust 二进制，为编码 agent 提供上下文层：压缩命令输出（如 380 行失败测试压缩为 9 行并附带 run ID，可按字节回放原行）、构建 31 语言代码图与文件大纲、执行受影响测试选择、PR 影响面审查、60 规则密钥脱敏、19 工具 MCP。通过 hooks/MCP/CLI 接入多个编码 agent，全部数据存于本地 .justless/ 索引与归档，无网络调用。构建需 Rust 1.91+ 和 C 编译器；另提供 Homebrew formula 与 --lite 精简构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令输出压缩，每处裁剪可经 log/expand/recall 回放原始行
- 31 语言代码图查询与离线 HTML 交互图（零 CDN）
- 60 规则密钥脱敏，脱敏先于内容进入模型上下文
- 支持 12 个编码 agent 的自动 hooks 与 19 工具 MCP

## 适用场景

- 让编码 agent 读取更少的工具输出以降低 token 消耗
- 大型仓库中查询符号关系与生成文件大纲
- PR 审查时生成影响面档案而非平铺 diff
- 在进入模型上下文前对命令输出做密钥脱敏

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  One local Rust binary for your coding agent's entire context layer. Exact originals on demand.
> L28: Instead of gluing together separate shell wrappers, repo-map tools, AST servers, test selectors, proxies, and secre
> L76:  Architecture diagram: 12 coding agents connect via hooks, MCP, or CLI to the local justless binary, which compacts

## 星数曲线

```mermaid
xychart-beta
    title "rishadbaniya/justless 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-30"]
    y-axis "stars" 8 --> 18
    line [9, 10, 11, 12, 14, 15, 17, 16, 16]
```

2026-12-01 9 → 2026-12-30 16（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9cdbe62c18f0` · [字段定义](../../DATASET.md)*
