# zou172866/Antigravity-agy-cmd

⭐ 98 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**给 Google Antigravity 加守门与自动路由的插件**

面向 Google Antigravity Desktop/IDE 的守护栏与自动路由插件：按任务规模路由（小改动直通、≥3 文件先出计划等批准），Stop 钩子自动重试失败的测试/构建直至通过或达上限，反捷径完整性守卫拦截假绿测试遮蔽、削弱断言、桩实现等行为，读-only Plan Mode 下阻止绕过，免费档默认屏蔽付费命令，卡壳时切换只读诊断或派发 Boost 子代理，右侧 Sidecar 面板提供实时控制与面板内更新（Ed25519/SHA-256 校验）。需 Node.js 20+ 与 Antigravity Desktop。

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

- Stop 钩子自动重试：测试失败阻止提前停止直至修绿或达上限
- 反捷径完整性守卫：拦截 `|| true` 假绿、削弱断言、零编辑假完成
- 按范围路由：小任务直通、3+ 文件先计划、批量/多模块任务匹配原生工作流
- 可选独立 MCP stdio 服务器供外部 MCP 客户端使用

## 适用场景

- 防止编码 agent 在测试未过时宣布完成
- 免费档账户避免误触付费命令消耗额度
- 多模块大改动前强制生成计划并等待批准
- 重复失败时自动切换只读诊断或 Boost 子代理排查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L22: Requires **Google Antigravity Desktop** and **Node.js 20+** (no Python). Run the pinned one-liner (verifies `SHA256
> L73: Coding agents still announce "all done" on red tests, mask failures with `|| true` or weakened assertions, skip app

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 51 --> 103
    line [55, 66, 72, 74, 75, 78, 82, 84, 86, 89, 90, 92, 95, 94, 96, 97, 98, 99, 98]
```

2026-11-26 55 → 2026-12-25 98（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `891847ea555e` · [字段定义](../../DATASET.md)*
