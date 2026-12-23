# hystax/optscale-kompressor

⭐ 100 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hystax/optscale-kompressor) · 组织维护

**为编码 agent 压缩 API 账单的本地确定性提示压缩代理**

以单个 Rust 二进制实现的本地代理，位于编码 agent 与模型提供方之间：移除 agent 每轮重复发送的工具输出，并在 Claude Code 场景下维持提供方的提示缓存以减少缓存失效。README 称在 Terminal-Bench 2.1 上按真实账单测得 Codex 与 Claude Code 账单下降约 20%+，确定性运行、不含模型。安装覆盖 Linux/macOS/Windows/FreeBSD 的多种包格式，也支持 cargo 与源码构建；`wrap` 子命令支持 codex、claude、opencode、aider 等客户端接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 Rust 二进制，本地确定性压缩，不含模型
- 支持 OpenAI 24 小时提示缓存保留（可配置，默认关闭）
- wrap 子命令接入 codex/claude/opencode/aider/cursor 等客户端
- 可作为 MCP 服务器前置并压缩工具返回结果

## 适用场景

- 降低 Codex / Claude Code 编码会话的 API 账单
- 在订阅计划下腾出更多可用上下文空间
- 为任意客户端配置本地代理以压缩请求流量
- 查看单文件压缩的解释与省略标记输出

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: OptScale Kompressor sits between a coding agent and its model provider. It
> L277: kompressor serve                                    # every surface on 127.0.0.1:8817

## 星数曲线

```mermaid
xychart-beta
    title "hystax/optscale-kompressor 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 70 --> 102
    line [72, 74, 75, 76, 77, 79, 85, 86, 87, 89, 91, 93, 94, 95, 96, 97, 100]
```

2026-11-26 72 → 2026-12-23 100（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `996479143266` · [字段定义](../../DATASET.md)*
