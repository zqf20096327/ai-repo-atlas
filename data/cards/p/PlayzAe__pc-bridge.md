# PlayzAe/pc-bridge

⭐ 5 · HTML · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/PlayzAe/pc-bridge) · 个人维护

**让免费网页版 AI 看屏、点击、操作 Windows 的桥接工具**

由浏览器扩展加本机小程序组成：用户在已打开的 AI 聊天网站里开启 PC Bridge 栏，AI 在聊天中写入命令，本机执行后将结果（截图、点击、打字、文件操作、PowerShell、代码审查）回传到聊天。支持 ChatGPT、Gemini、Qwen、DeepSeek、Duck.ai 等网页入口，无需 API key。提供 Auto/Manual/Bypass 三档权限模式，风险操作前弹窗确认；安装脚本自带校验与卸载程序，仅监听 127.0.0.1。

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

- 浏览器扩展 + 本机桥接程序，让网页聊天 AI 执行 PC 操作（截图/点击/打字/文件/PowerShell）
- Auto/Manual/Bypass 三档权限，风险操作前本机弹窗确认，部分操作即使在 Bypass 下也被封锁
- install.bat 自动下载私有 Python 与 Windows-MCP，无需 Node/npm/admin 权限，卸载脚本可清理
- Activity 页面与 activity.log 记录 AI 执行过的每条命令及允许/拒绝原因

## 适用场景

- 在免费网页 AI 聊天里直接操作我的 Windows 桌面和文件
- 让 AI 对我本机的代码做审查和修改
- 不想申请 API key，用已有聊天账号驱动 AI 自动化

## 场景标签

`GUI 自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L40: A browser extension plus a tiny program on your PC. The AI writes a command in the chat, your PC runs it, the resul
> L42: Meanwhile AI companies are out here charging $200 a month for an "agent" that opens a browser, clicks the wrong but

## 星数曲线

```mermaid
xychart-beta
    title "PlayzAe/pc-bridge 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-28 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `73068c04f8a9` · [字段定义](../../DATASET.md)*
