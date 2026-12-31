# Ju571nK/lodeline

⭐ 17 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Ju571nK/lodeline) · [官网](https://lodeline.dev) · 个人维护

**扫描 AI 编码代理配置并评分安全暴露面的本地工具**

读取 Claude Code、Codex、Cursor、Gemini CLI 等编码代理的配置文件，对 sandbox、hooks、权限、MCP 服务器设置等安全面进行评估并打分（CRITICAL 至 low），检测无沙箱、宽匹配 hook、本地命令 MCP 服务器、空 deny 列表、指令文件中的提示注入等问题。默认只测量不阻断，支持 --fail-on 阈值接入 CI；可选 fleet 模式通过 mTLS 将多机 posture 事件汇总到中央服务器并可输入 SIEM。Rust 编写，Apache-2.0，单人维护，当前为 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单命令扫描并评分代理配置安全面（权限、hooks、sandbox、MCP）
- 检测 8 类以上具体误配置项（如 broad_matcher、mcp_server_local_command）
- daemon 监听配置变更并重新评分，每 24 小时复评
- lodeline-mcp 以 MCP 暴露只读评分，供 AI 客户端读取自身 posture

## 适用场景

- 在 CI 中用 --fail-on 阈值拦截高风险代理配置合入
- 多台机器运行编码代理时汇总查看各主机风险
- 审计克隆仓库中 .claude/settings.json 的命令与插件配置

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **A config scanner for AI coding agents.** Claude Code, Codex, and Cursor can run
> L131: Lodeline is **alpha**, built and maintained by one person. It **measures posture and

## 星数曲线

```mermaid
xychart-beta
    title "Ju571nK/lodeline 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `65dbd03aae9d` · [字段定义](../../DATASET.md)*
