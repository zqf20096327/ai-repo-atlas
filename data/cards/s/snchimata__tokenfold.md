# snchimata/tokenfold

⭐ 636 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/snchimata/tokenfold) · 个人维护

**LLM 上下文无损压缩工具：本地压缩 schema 与日志、减少 token**

提供本地运行的上下文压缩 SDK 与多种入口：Python/TypeScript SDK 的 fit() 工作流可将文本、JSON、分组上下文适配到指定 token 预算，核心 Core 路径离线且不依赖模型，压缩可逆（exact JSON-value recovery）。另提供 MCP 服务器（供编码 agent 压缩 shell 输出）、监听 loopback 的本地代理（转发 OpenAI 兼容请求前做无损变换）、CLI 与 Rust 库。可选用 Select 评分器按相关性筛选内容，需单独获取权重与逐次授权。基准数字基于固定 fixtures，README 明示不代表普遍节省或质量保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Core 结构化压缩在 fixtures 上无损（45.6-63.9%），可精确还原 JSON 值
- stdio MCP 服务器暴露 compress/inspect/retrieve/stats 工具，预置 Git/diff/构建/测试日志过滤
- 本地代理监听 127.0.0.1:8787，转发前应用无损变换，凭据原样转发
- tokenfold init 支持 Claude Code 的 .mcp.json 项目级注册与 doctor 校验

## 适用场景

- 编码 agent 输出过大耗尽上下文窗口前压缩 shell/测试日志
- 让现有 OpenAI 兼容客户端通过本地代理减少发送 token
- 将 JSON 工具 schema 与 API 响应适配到指定 token 预算
- 按相关性从超预算上下文中筛选保留内容组

## 场景标签

 · 领域:LLM 基础设施/上下文与成本优化

## 证据(README 行号)

> L7:  Tokenfold Select brings query-aware relevance ranking to your LLM context. Fit complete context groups to a token b
> L135: |MCP|`tokenfold mcp serve`|Coding agents and editors; install the CLI first|
> L186: Start the local proxy once, then point an existing client at it. The proxy

## 星数曲线

```mermaid
xychart-beta
    title "snchimata/tokenfold 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 47 --> 689
    line [100, 101, 132, 159, 191, 229, 260, 290, 319, 349, 378, 395, 414, 440, 472, 492, 514, 479, 495, 573, 631, 636, 636]
```

2026-11-02 100 → 2026-12-05 636（+536）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c74177c7623c` · [字段定义](../../DATASET.md)*
