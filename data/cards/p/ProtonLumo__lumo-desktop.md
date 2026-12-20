# ProtonLumo/lumo-desktop

⭐ 154 · Rust · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/ProtonLumo/lumo-desktop) · [官网](https://proton.me/blog/lumo-desktop-features) · 组织维护

**Proton 隐私优先 AI 助手 Lumo 的桌面客户端**

用 Tauri 将 Lumo 网页应用封装为 macOS/Windows/Linux 原生桌面应用，远程加载 Proton 的 Lumo 网页端，并为 AI 助手提供本机能力：文件读写、shell 执行、网页读取、Proton Mail、Luminance 及任意 MCP 服务器连接器。每个工具带 auto-approve/ask/disabled 审批策略，凭据存于操作系统钥匙串，登录经用户浏览器完成以支持安全密钥。提供平台安装包，也可从源码构建（需 Node.js 22 与 Rust）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接器机制：本地文件、shell、浏览器与任意 MCP 服务器接入，附带 GitHub/Linear/Figma 等预设目录
- 逐工具审批策略（自动批准/询问/禁用），ask 工具等待用户确认后执行
- OAuth 令牌与 MCP 凭据存于系统钥匙串，浏览器登录支持安全密钥与 passkey
- 提供 macOS/Windows/Linux 签名安装包与自动更新

## 适用场景

- 在桌面端使用 Lumo AI 助手并让其操作本地文件与 shell
- 通过 MCP 连接 GitHub、Figma、Zendesk 等外部服务
- 需要逐工具审批控制 AI 操作权限的环境

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  The desktop app for Lumo, Proton's privacy-first AI assistant.
> L8: Lumo Desktop wraps the Lumo web app in a native Tauri shell and gives it access to your

## 星数曲线

```mermaid
xychart-beta
    title "ProtonLumo/lumo-desktop 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 65 --> 162
    line [73, 80, 84, 85, 89, 92, 95, 98, 101, 103, 109, 114, 119, 123, 124, 125, 135, 142, 143, 144, 146, 151, 152, 154, 154]
```

2026-11-21 73 → 2026-12-20 154（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8cb48f5fe8bb` · [字段定义](../../DATASET.md)*
