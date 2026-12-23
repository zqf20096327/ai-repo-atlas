# zou172866/Antigravity-agy-cmd

⭐ 98 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**Antigravity 桌面端/IDE 的护栏与自动路由插件**

面向 Google Antigravity Desktop/IDE 的后台守护插件：按任务规模自动路由（小改动直接执行，≥3 文件先出计划等批准），Stop 钩子自动重试阻止测试红着就停止，反走捷径守卫拦截伪绿测试命令（如 `|| true`）与削弱断言，卡壳时切换只读诊断或 Boost 子代理恢复，并限制付费专属命令与阻止 Plan Mode 绕过。右侧面板提供重试上限、账户档位与更新管理。依赖 Node.js 20+，通过一行脚本、离线 ZIP 或 Git clone 安装。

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

- Stop 钩子自动重试：测试失败阻止提前停止，直至通过或达到上限
- 反走捷径守卫：确定性本地钩子拦截伪绿命令与测试配置篡改，零额外配额
- 范围感知路由：小任务直通，3+ 文件或高风险修改先计划后批准
- 右方面板管理重试上限、档位切换与带 Ed25519/SHA-256 校验的更新

## 适用场景

- 阻止 coding agent 在测试未通过时提前宣告完成
- 防止 agent 用 `|| true` 或削弱断言掩盖失败
- 免费档账户避免误触付费专属命令
- 多文件改动先出计划经批准再执行

## 场景标签

 · 领域:开发者工具/IDE 插件

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L22: Requires **Google Antigravity Desktop** and **Node.js 20+** (no Python). Run the pinned one-liner (verifies `SHA256

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-23"]
    y-axis "stars" 51 --> 102
    line [55, 66, 72, 74, 75, 78, 82, 84, 86, 89, 90, 92, 95, 94, 96, 97, 98, 98]
```

2026-11-26 55 → 2026-12-23 98（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f0a5acd7d26f` · [字段定义](../../DATASET.md)*
