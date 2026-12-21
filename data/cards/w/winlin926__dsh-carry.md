# winlin926/dsh-carry

⭐ 25 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/winlin926/dsh-carry) · [官网](https://awesome-dsh-plugin.com/p/winlin926/dsh-carry/) · 个人维护 · 中文 README

**DSH 插件：手机扫码远程控制电脑上的 AI 会话**

DeepSeek Harness（DSH）的远程控制插件：手机浏览器扫码即可接管电脑上运行的 DSH，继续对话、审批工具调用、查看工作区文件与预览 HTML。会话与文件保留在电脑本地，手机仅作显示与操作端。支持局域网直连与公网接入（Tailscale/Cloudflare 通道或 FRP/Caddy/DDNS 等自定义域名），提供双端防休眠、设备指纹校验、权限隔离与通知推送；可选用 Docker 部署自建中转服务器实现多机切换。需 DSH 0.2.x/0.3.x 及指定版本 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机扫码连接官方原生 Web 界面，免装 App，可添加到主屏幕全屏使用
- 一键开启外网：优先 Tailscale 固定地址，自动兜底 cloudflared 临时通道，多条域名并发测速
- 手机端控制中心：切换局域网/公网、电脑防休眠、屏幕常亮、待审批与长任务完成提醒
- 双端指纹校验与权限隔离：手机仅管理本机设备，连接与端口设置锁定在电脑端

## 适用场景

- 长任务运行时离开工位，用手机查看流式回复并补充指令
- 手机上直接审批工具调用或回答 AI 提问
- 外出用 4G/5G 时通过公网线路继续访问家里的 DSH
- 有多台电脑时通过自建服务器在手机上切换主机

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: `dsh-carry` 是 DeepSeek Harness（DSH）的远程控制插件。手机浏览器扫码即可接管电脑上正在运行的 DSH——继续对话、审批工具调用、查看工作区文件或预览 HTML 页面。所有模型、会话与文件都留在你的电
> L48: - **DSH 桌面版**：打开「插件 → 添加插件」，搜索 `@winlin926/dsh-carry` 安装。

## 星数曲线

```mermaid
xychart-beta
    title "winlin926/dsh-carry 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1 --> 27
    line [3, 5, 16, 21, 25, 25]
```

2026-11-29 3 → 2026-12-21 25（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `bb3d6c80b977` · [字段定义](../../DATASET.md)*
