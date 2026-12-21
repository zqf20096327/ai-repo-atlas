# mymark21/tt-bridge

⭐ 24 · JavaScript · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/mymark21/tt-bridge) · 个人维护 · 中文 README

**让 Claude Code、Codex 等 Agent 接管本机 Chrome 的桥梁**

由 Chrome 扩展、本机 daemon 和 CLI 三部分组成：AI Agent 通过 CLI 发命令，daemon 在 127.0.0.1 上校验 token 并路由到扩展，扩展经 chrome.debugger（CDP）操作用户当前打开的 Chrome，复用登录态与扩展。支持目标锁定、多 Profile 切换、原生键盘输入、视口仿真、截图、Cookie 掩码查看与站点经验库。需 Chrome 与 Node.js ≥18，从 GitHub Release zip 安装，不含云端服务。CC BY-NC 4.0 许可，商业使用需单独授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 CDP 接管用户当前 Chrome，复用登录态与扩展，不导出 Cookie
- instance/window/tab 三层目标锁定，目标离线明确报错
- CDP 可信键盘输入，支持 Notion、Slate 等富文本编辑器
- 安全设计：仅绑定回环地址、Bearer token、日志与 Cookie 脱敏

## 适用场景

- 让 Agent 操作依赖已登录账号的后台系统或 SaaS
- 把网页操作沉淀成可重复的抓取、填表、截图流程
- 跨多个 Chrome Profile 管理和切换自动化目标

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: TT Bridge 由三部分组成：一个 Chrome 扩展、一个只监听本机的 daemon、一个给 AI 调用的 CLI。AI 通过 CLI 发命令，daemon 把命令转给扩展，扩展再用 `chrome.debugger`（CD
> L143: **CLI** 是 AI 实际调用的入口。它只连接本机 daemon，读取 `~/.config/tt-bridge/token`，把命令以 JSON 发出去。
> L197: - 这是免费核心。云端同步、团队共享、托管站点包、远程中继、审计 / SSO / RBAC、编排、录制回放等商业功能不在这个仓库里。公开版会持续移植免费功能和安全修复，边界见 PORTING.md。

## 星数曲线

```mermaid
xychart-beta
    title "mymark21/tt-bridge 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-22 24 → 2026-12-21 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `84858456df46` · [字段定义](../../DATASET.md)*
