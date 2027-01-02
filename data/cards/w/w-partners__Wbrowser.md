# w-partners/Wbrowser

⭐ 31 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/w-partners/Wbrowser) · 组织维护

**让 AI 助手或终端驱动你已登录的真实 Chrome 浏览器**

一个约 2,600 行的 JavaScript/Python/shell 工具（MIT 许可）：用户在专属 Chrome 配置中手动登录一次后，终端命令或 AI 助手即可通过本地引擎驱动该已登录窗口执行打开页面、读取内容、点击元素等操作。通过 MCP（本地 stdio）注册到 Claude CLI 等助手运行时，也提供 HTTP 模式供远程调用。代理在独立标签页工作，不触碰用户正在阅读的标签；密码不经 AI，可选本地加密保险库（AES-256-GCM）。支持 Windows/macOS/Linux/WSL，依赖系统 Chrome，Chrome 136+ 因调试端口限制需使用专用配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 驱动用户已手动登录的真实 Chrome，无需复制 profile 或交出密码
- 注册为 MCP 服务器（本地 stdio），Claude CLI 自动注册
- 可选本地加密凭据保险库（AES-256-GCM，scrypt 派生密钥）
- 支持 Windows/macOS/Linux/WSL，无显示器时自动转 headless

## 适用场景

- 让 AI 助手操作我登录后的邮箱、后台或内部工具
- 在终端用命令驱动已登录的浏览器完成重复操作
- 手动操作到一半把标签页交给 AI 接着做

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L196: skill **and registers wbrowser as an MCP server** so your assistant both knows the tool
> L201: 🔵 The MCP registration is **local stdio** — no port, no token, no network exposure; only

## 星数曲线

```mermaid
xychart-beta
    title "w-partners/Wbrowser 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-03 31 → 2027-01-02 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `61c07594b625` · [字段定义](../../DATASET.md)*
