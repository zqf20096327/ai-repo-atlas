# dokyit/Trek

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/dokyit/Trek) · [官网](https://trekdesktop.com) · 个人维护

**从一个收件箱运行多个编码 agent 的开源桌面应用**

用 Rust + GPUI 构建的原生桌面应用，把 Claude Code、Codex、OpenCode 等 CLI 编码 agent 以及 API 与本地模型接入统一收件箱：线程等待审批、全文搜索、逐轮回退、git worktree、内置终端/浏览器/iOS Simulator 工具。通过驱动各厂商自己的 CLI 复用已有订阅，不复制凭证；API/本地模型走 Trek 自带工具与审批门。提供 macOS/Windows/Linux 安装包、iPhone 伴侣应用与 Android 浏览器遥控，桌面应用免费，iOS 伴侣应用有可选付费订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 ACP 协议接入任意 agent，并列出 15+ 具体支持的 CLI agent
- 分阶段线程审批机制：agent 请求执行命令时暂停等待用户放行
- iPhone/iPad 伴侣应用与 Android 浏览器遥控，可在移动端处理审批
- 逐轮变更查看与撤销、git worktree 分支隔离

## 适用场景

- 同时管理多个编码 agent 的线程与审批
- 把编码 agent 的审批和进度接到手机上处理
- 给 agent 线程配独立 git 分支并逐轮审查改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A free, open-source native desktop app that runs your coding agents from one inbox.
> L141: Trek drives each vendor's own CLI, so your subscriptions work as they do in the terminal. Trek never copies or sen
> L176:  API and local models get Trek's own tools (read, edit, write, run) behind the same approval gates.

## 星数曲线

```mermaid
xychart-beta
    title "dokyit/Trek 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 18 --> 39
    line [19, 28, 29, 31, 32, 34, 35, 36, 38, 38]
```

2026-11-30 19 → 2026-12-19 38（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eb8a400e1ee2` · [字段定义](../../DATASET.md)*
