# versyxdigital/versyxdesk

⭐ 8 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/versyxdigital/versyxdesk) · [官网](https://versyx.digital/versyxdesk) · 组织维护

**给 Windows 用户的局域网加密远程桌面，可选 AI 协作侧栏**

由两个独立 .exe（客户端与主机）组成的 Windows 远程桌面工具，通过 TLS 1.3 双向认证在局域网或 Tailscale 上点对点连接，无需 VNC 服务端或 Windows Pro RDP 许可。提供 60 FPS 桌面捕获、系统音频传输、多显示器切换、剪贴板同步、文件拖放传输，并可直接连接既有 RDP/VNC。可选 AI 侧栏接入 Claude/ChatGPT/Ollama 或 CLI agent，带审批门、保护区与 Esc 中断控制；提供 MCP 端点（17 个工具）供外部 agent 使用。仅支持 Windows 10/11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个独立 .exe 实现 1-click 配对链接与 LAN/Tailscale 自动发现
- TLS 1.3 双向认证、证书绑定 Access Token 的点对点直连
- AI 侧栏支持 Anthropic/OpenAI/Ollama 与本地 CLI agent，含审批门与保护区
- 内置 Windows 11 Sandbox 一键离线试用，本地离线 OCR 与 UI Automation

## 适用场景

- 在局域网或 Tailscale 上查看和控制家里的 Windows 电脑
- 不想配置 VNC 或没有 Windows Pro RDP 许可时远程连接
- 让 AI agent 在受控模式下代为操作远程桌面
- 在完全离线的沙箱里先试用全部功能

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: **VersyxDesk** lets you view and control your Windows PCs over your local network or Tailscale with **two lightweig
> L18: When you want a hand, switch on the **AI sidebar** to work alongside your preferred AI model or local coding agent 
> L25: - **Bring Your Own AI** — Works with **Anthropic Claude**, **OpenAI / ChatGPT**, **Local Ollama**, your installed C

## 星数曲线

```mermaid
xychart-beta
    title "versyxdigital/versyxdesk 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 8, 8]
```

2026-12-21 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `10748833fc42` · [字段定义](../../DATASET.md)*
