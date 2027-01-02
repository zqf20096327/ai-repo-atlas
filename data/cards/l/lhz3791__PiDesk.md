# lhz3791/PiDesk

⭐ 4 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lhz3791/PiDesk) · 个人维护 · 中文 README

**在单一桌面/手机应用中运行并切换 Pi、Codex CLI、OpenCode 编码代理**

基于 Tauri/Rust 的桌面工作台，将 Pi、Codex CLI 与 OpenCode 三个本地编码代理会话聚合在一个界面中：最多四栏并排分屏、跨代理切换、会话历史与转录检索、Git diff 审查与文件编辑、上下文用量与费用显示。配套 Android 应用可通过二维码配对在局域网或自建 relay 上远程查看与继续会话，端到端加密。复用用户已装的 CLI 及其模型、凭证与历史，不注入隐藏提示词。桌面端需要 Node.js 22.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 最多四个会话并排分屏，同项目内跨 CLI 切换代理
- Android 端扫码配对远程控制多台电脑，relay 转发密文
- Git diff 审查、会话转录搜索、上下文 token 与费用面板
- 零注入设计：模型调用与工具权限由原 CLI 自身掌控

## 适用场景

- 在一台手机上查看并继续多台电脑上运行的编码代理会话
- 同一项目里让不同 CLI 分工（改代码/跑测试/写文档）并分屏对照
- 审查代理改动：对照 Git diff、回溯历史轮次、fork 重试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  Pi, Codex CLI and OpenCode in one app
> L38: **You only need one CLI.** PiDesk uses your local installation, including its models, credentials, extensions and h
> L99: Open **Settings → Kernel manager** to change the default, install another CLI, open its configuration folder or upd

## 星数曲线

```mermaid
xychart-beta
    title "lhz3791/PiDesk 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `32a8b19b127e` · [字段定义](../../DATASET.md)*
