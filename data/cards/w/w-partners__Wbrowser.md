# w-partners/Wbrowser

⭐ 31 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/w-partners/Wbrowser) · 组织维护 · 中文 README

**让 AI 助手驱动你已登录的 Chrome，跨平台 MCP 就绪**

一个终端 CLI/MCP 服务器：用户手动在专用 Chrome 配置中登录一次，之后 AI 助手或终端可在该已登录的真实 Chrome 窗口中打开标签页、读取屏幕、点击元素，实现登录态下的浏览自动化。支持 Windows/macOS/Linux/WSL；通过 MCP stdio 注册到助手，提供加密 vault 存凭据（引擎读取，模型不接触密码）；不复制用户数据，仅持有会话 cookie。限制：Chrome 调试端口无认证，同用户任意进程可接入；Chrome 136+ 需专用配置手动登录。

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

- 驱动用户已手动登录的真实 Chrome 窗口，会话持久化
- MCP stdio 本地注册，支持 Claude CLI 等助手运行时
- 本地加密 vault（AES-256-GCM）存凭据，模型不接触密码
- 支持 Windows/macOS/Linux/WSL 与无头服务器模式

## 适用场景

- 让 AI 助手操作我已登录的邮箱、后台或内部系统
- 把手工做到一半的标签页交给 AI 接着完成
- 在无头服务器上自动化带登录态的浏览任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: Wbrowser gives it a seat at **a real Chrome that you sign into once, by hand.**
> L196: skill **and registers wbrowser as an MCP server** so your assistant both knows the tool
> L201: 🔵 The MCP registration is **local stdio** — no port, no token, no network exposure; only

## 星数曲线

```mermaid
xychart-beta
    title "w-partners/Wbrowser 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-20 31 → 2026-12-19 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fe30c73cc1a5` · [字段定义](../../DATASET.md)*
