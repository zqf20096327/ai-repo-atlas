# sxqib/antigravity-in-chrome

⭐ 4 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/sxqib/antigravity-in-chrome) · 个人维护

**让 Antigravity 操控用户真实 Chrome 浏览器的 MCP 插件**

由 Chrome 扩展与本地 MCP 服务器组成的插件，使 Google Antigravity 直接在用户的 Chrome/Brave/Edge/Arc 等真实浏览器配置文件中执行操作，保留已有登录与 Cookie，无需 headless 浏览器或 --remote-debugging-port。提供 25 个 MCP 工具（标签页、批量操作、页面感知、交互、诊断等）、browser_batch 单次往返链式调用、四档权限模式与提示注入隔离、多配置文件切换、/shortcuts 工作流录制与 GIF 演示导出。安装方式为 Antigravity CLI 或 git clone 加载未打包扩展。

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

- 25 个 MCP 工具覆盖标签页、批量操作、页面读取、交互与诊断
- browser_batch 单次往返链式调用，含逐步权限检查与 stop-on-error
- 四档权限模式、硬拦截 chrome:// 与商店页面、提示注入隔离
- 多浏览器多配置文件同时连接并用 switch_browser 切换

## 适用场景

- 让 Antigravity 测试本地 Web 应用并导出 GIF 复现
- 在已登录的 CRM/内部系统中自动化重复操作流程
- 整理大量标签页：汇总文档页并关闭重复页
- 录制一次工作流保存为 /shortcut 反复运行

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Browser-Use Chrome Extension & 25-Tool MCP Plugin for Google Antigravity**
> L76:     AGY["Google Antigravity"] <-->|"MCP (stdio JSON-RPC 2.0)"| MCP["Local MCP Server"]
> L32: - **Zero External Dependencies:** Pure Node.js (`>= 20`) MCP server + RFC 6455 WebSocket Hub + pure-JS GIF89a encod

## 星数曲线

```mermaid
xychart-beta
    title "sxqib/antigravity-in-chrome 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a42b2761aeb4` · [字段定义](../../DATASET.md)*
