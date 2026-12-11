# cogwheel0/conduit

⭐ 2,587 · Dart · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/cogwheel0/conduit) · [官网](https://conduit.mobile) · 组织维护

**面向自托管 LLM 用户的原生 iOS/Android/桌面聊天客户端**

基于 Flutter 的原生移动与桌面客户端，用于连接 Open WebUI、LibreChat 自托管服务器，或直接连 OpenAI 兼容端点、Ollama、OpenRouter、Apple 本地模型与 Hermes agent 服务器。提供 WebSocket 流式回复、代码/数学/Mermaid 渲染、语音输入与语音通话、文件夹与置顶管理、桌面小组件，以及反向代理认证、LDAP/SSO 等多种登录路径。聊天数据优先保存在设备本地，不经过维护者运营的后端。iOS 16+/Android 7.0+，可从应用商店安装或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Open WebUI、LibreChat、Direct（OpenAI 兼容/Ollama/OpenRouter）、Apple 本地/云模型、Hermes 六种连接方式
- 聊天记录优先存于设备本地，凭据存于 Keychain/Keystore
- 本地渲染代码高亮、Mermaid、LaTeX、推理与工具调用区块
- 语音输入、语音通话模式及 iOS/Android 桌面小组件

## 适用场景

- 在手机上使用自托管的 Open WebUI 或 LibreChat 服务
- 直连本地 Ollama 或 LM Studio 模型聊天
- 在移动端查看并运行 Hermes agent 的定时任务
- 通过 Tailscale 从外部访问家中的服务器

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10:  A native iOS and Android client for Open WebUI, LibreChat, your own model endpoints, and Hermes agents, with a des
> L84: screen. Conduit is a real Flutter app built to close that gap, and as of 4.0 it

## 星数曲线

```mermaid
xychart-beta
    title "cogwheel0/conduit 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2428 --> 2601
    line [2442, 2449, 2457, 2462, 2466, 2473, 2481, 2485, 2488, 2492, 2505, 2514, 2525, 2529, 2533, 2541, 2546, 2553, 2557, 2567, 2572, 2578, 2587, 2587]
```

2026-11-12 2,442 → 2026-12-11 2,587（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c7bf1d6b409a` · [字段定义](../../DATASET.md)*
