# btsouth/toolport

⭐ 249 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/btsouth/toolport) · [官网](https://toolport.app) · 个人维护

**为编码 agent 统一检查配置、密钥、skills 与 token 用量的 CLI/网关**

面向同时使用多个编码 agent 的开发者：一条 npx 命令扫描各 agent 的 MCP 服务器配置差异、明文密钥、失效 skills/规则链接及首轮 token 占用，密钥可迁入系统钥匙串。桌面应用（Windows/macOS/Linux）额外提供本地 MCP 网关——一次添加服务器供所有 agent 共用，支持工具定义固定、变更告警、Ask/Strict 调用审批与访问集控制。可提交 toolport.toml 使仓库配置可复现，支持 CI 中 scan --check。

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

- 单命令检查 40+ agent 的密钥泄露、MCP 漂移、skills 健康与 turn-0 token 预算
- 本地 MCP 网关：一次配置多 agent 共用，含工具固定与注入检测
- 离线读取本地 agent 转录，分析 token 消耗与缓存中断
- toolport.toml 清单实现仓库级 agent 配置复现与导出/导入

## 适用场景

- 检查多个编码 agent 配置中的明文 API 密钥并迁入钥匙串
- 统一管理各 agent 的 MCP 服务器与 skills 加载
- 分析各 agent 的 token 消耗与上下文占用
- 团队仓库内共享一致的 agent 配置

## 场景标签

 · 领域:开发者工具/AI agent 基础设施

## 证据(README 行号)

> L10: **One setup for every coding agent.**
> L122: - **A local gateway for MCP.** Add a server once and every agent reaches it through
> L50: |`npx @toolport/cli`|Check every agent: secrets on disk, MCP drift, skills and rules health, turn-0 token budget|

## 星数曲线

```mermaid
xychart-beta
    title "btsouth/toolport 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 237 --> 250
    line [238, 239, 240, 241, 242, 243, 245, 246, 247, 248, 249, 249]
```

2026-11-08 238 → 2026-12-08 249（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6059adf08ef6` · [字段定义](../../DATASET.md)*
