# blendbunjaku/optimaizr

⭐ 259 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/blendbunjaku/optimaizr) · [官网](https://optimaizr.com) · 个人维护

**本地 CLI：为 AI 编码代理找出并省下浪费的 token 开销**

读取 Claude Code、Codex、opencode 已保留的本地日志（~/.claude、~/.codex、opencode 数据库），统计 token 与费用去向，识别冷缓存重写等浪费场景；提供缓存倒计时状态行、发送前拦截高价消息的 guard、实时监控 live、会话成本排行 sessions、一键应用修复（如 200K 压缩）及前后对比 results。全部本地运行，不上传数据；要求 Node 20.11+（读 opencode 历史需 22.13+）。通过 npx 运行，另提供 VS Code 扩展与 Claude Code 插件形式。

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

- 读取 Claude Code/Codex/opencode 本地日志，无需改代理本身
- guard 在消息发出前拦截缓存过期的高价调用
- results 在自身用量上对比修改前后成本
- 支持 VS Code 扩展与 Claude Code 插件（/plugin 安装）

## 适用场景

- 长会话编码代理使用后定位最贵的对话与缓存浪费
- 缓存过期前收到提醒，避免整段对话重写
- 应用压缩等修复后验证是否真的省钱

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L27: telemetry. It reads the logs your agents already keep (`~/.claude`, `~/.codex`,
> L180: |`optimaizr`|Where your tokens go, and what to fix first|

## 星数曲线

```mermaid
xychart-beta
    title "blendbunjaku/optimaizr 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-07"]
    y-axis "stars" 134 --> 270
    line [145, 218, 221, 236, 239, 243, 244, 247, 249, 253, 254, 255, 256, 257, 258, 259, 259]
```

2026-11-07 145 → 2026-12-07 259（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ca2caf536bf2` · [字段定义](../../DATASET.md)*
