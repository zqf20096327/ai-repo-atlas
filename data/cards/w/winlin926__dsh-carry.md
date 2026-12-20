# winlin926/dsh-carry

⭐ 25 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/winlin926/dsh-carry) · [官网](https://awesome-dsh-plugin.com/p/winlin926/dsh-carry/) · 个人维护 · 中文 README

**DSH 手机远程控制插件：扫码续聊、审批工具、预览文件**

DeepSeek Harness（DSH）的远程控制插件，将电脑上运行中的 DSH 会话延伸到手机浏览器：扫码配对后可在手机上继续对话、审批工具请求、下载工作区文件并预览 HTML 页面。配对依赖主机指纹校验与设备授权列表；跨网络访问支持 Tailscale funnel 一键公网、cloudflared 临时隧道降级、Caddy VPS 等自选方案，并在公网与局域网间自动建立 WebRTC 直连切换。运行要求 Node.js >= 24.9.0 与 DSH 0.2.2-rc.1 至 0.3.0；手机端无需安装 App。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 手机浏览器扫码即用：续聊、审批工具、预览工作区文件与 HTML
- Tailscale funnel 一键公网 HTTPS，无 Tailscale 时降级 cloudflared 临时隧道
- 公网与局域网双线路自动容灾，WebRTC 局域网直连无感切换
- 首次公网配对主机指纹校验，已授权设备可重命名或撤销

## 适用场景

- 离开工位时用手机查看长任务回复并发送后续指令
- 在手机上审批等待授权的工具执行请求
- 外出或跨网络时扫码继续电脑上的 DSH 会话
- 在手机浏览器核对生成产物和预览网页

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14: `dsh-carry` 是 DeepSeek Harness（DSH）的远程控制插件，让你用手机浏览器接入电脑上正在运行的 DSH 实例。扫码配对后即可继续会话、审批工具请求、查看工作区文件或预览 HTML 页面——可用的会话、模
> L43: 电脑端面板分为两个页签：「**连接与设备**」（首屏扫码主卡、已授权设备、公网与线路摘要、本机指纹与版本更新）与「**网络与公网**」（一键开启公网、固定公网域名与可复制接入命令、自托管中继、底部折叠的电脑代理与局域网 HTTPS

## 星数曲线

```mermaid
xychart-beta
    title "winlin926/dsh-carry 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1 --> 27
    line [3, 5, 16, 21, 25]
```

2026-11-29 3 → 2026-12-20 25（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7c9af5e5716a` · [字段定义](../../DATASET.md)*
