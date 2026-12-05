# hystax/optscale-kompressor

⭐ 86 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/hystax/optscale-kompressor) · 组织维护

**面向编码 agent 的确定性提示压缩 Rust 二进制，降低 LLM 账单**

以代理形式部署在编码 agent 与模型提供方之间，确定性压缩每轮重复发送的工具输出（同一输入每轮压缩为相同字节），并保持 prompt cache 不失效；被移除的内容保留可检索性。针对 Claude Code 提供 Anthropic 专属 profile：仅压缩未缓存尾部、以 max_tokens:1 每 4.5 分钟 ping 保活缓存、按真实缓存价格决策。单个 Rust 二进制，本地运行；README 给出 Terminal-Bench 2.1 上的自测账单数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性压缩：同一输入每轮输出相同字节，不破坏 prompt cache
- Anthropic profile：仅压缩未缓存尾部、缓存保活 ping、按缓存价格计价
- 移除的内容可检索还原，支持 codex/Claude Code 包装运行
- 单 Rust 二进制本地运行，无需上传数据

## 适用场景

- 降低 Codex/Claude Code 长任务的 API 账单
- 减少长日志任务下的上下文窗口占用
- 团队多人多 agent 共用一套压缩代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: OptScale Kompressor sits between a coding agent and its model provider. It
> L68: Kompressor's Anthropic profile answers it in three parts:
> L51: which has grown into a platform? Kompressor is deliberately just a compressor,

## 星数曲线

```mermaid
xychart-beta
    title "hystax/optscale-kompressor 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 71 --> 87
    line [72, 74, 75, 76, 77, 79, 85, 86]
```

2026-11-26 72 → 2026-12-05 86（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bacb39c596ee` · [字段定义](../../DATASET.md)*
