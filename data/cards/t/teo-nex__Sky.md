# teo-nex/Sky

⭐ 138 · Rust · MPL-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/teo-nex/Sky) · [官网](https://github.com/teo-nex/Sky/releases/latest) · 组织维护

**为 Codex 等 MCP agent 代理低成本模型完成编码任务以降低 API 开销**

Sky 以 MCP server 形式接入 Codex 等 agent：主模型负责决策，Sky 把相关文件交给更低成本的 worker 模型，在独立副本中写代码、修 bug、跑测试或审查 PR，返回带测试结果的补丁或审查报告。提供 $sky、$sky-review、$sky-cost、$sky-doctor、$sky-info 五个快捷技能，通过 sky_delegate/sky_status/sky_result 等工具交互，支持 SKY_DELEGATION 环境变量控制交接确认级别。默认开启遥测（可关闭），macOS/Windows/Linux 提供安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主模型决策 + 低成本 worker 在独立副本执行并跑测试，返回补丁或审查报告
- 五个 Codex 快捷技能：编码、PR 审查、成本对比、诊断、连接说明
- 通过保持请求前缀稳定利用 provider 的 token 缓存
- 支持 --model 指定 worker 模型及 Docker/Podman 运行方式

## 适用场景

- 让低成本模型执行修复与测试，主模型只做决策与验收
- 对 PR 做带文件、行号和复现步骤的审查
- 对比两次运行的输入、输出、缓存命中与 API 成本

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: **Sky 6.0.0 helps Codex and other MCP agents write code, fix bugs and review pull requests.** Your main model makes 
> L66: After a disconnect, use `sky_status` or `sky_result` with the original `project` and `request_id`. A fresh ID can s

## 星数曲线

```mermaid
xychart-beta
    title "teo-nex/Sky 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 124 --> 139
    line [125, 129, 130, 131, 132, 134, 137, 138, 138]
```

2026-12-21 125 → 2027-01-02 138（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `61dd10bac668` · [字段定义](../../DATASET.md)*
