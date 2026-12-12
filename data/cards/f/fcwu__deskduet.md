# fcwu/deskduet

⭐ 4,217 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/fcwu/deskduet) · 个人维护 · 中文 README

**浏览器中的 Ubuntu/Debian 桌面容器，供人与 AI agent 共同操作**

以 Docker 镜像形式提供 Ubuntu 26.04/24.04 或 Debian 13 桌面（Xfce/GNOME/labwc），用户在浏览器中通过 VNC 或 WebRTC 使用，入口程序为单个 Rust 程序 vncd。设置 AGENT_API=true 后，AI agent 可通过 HTTP API 或 MCP 执行截图、鼠标、键盘与窗口列表操作。另有窗口尺寸自适应、拖拽上传文件、CJK 输入法透传、双向剪贴板、反向代理与子路径部署等桌面功能。旧名 docker-ubuntu-vnc-desktop，6.x 后停止更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AGENT_API=true 后提供截图、点击、键入、拖动、窗口列表的 HTTP API 与 MCP 端点
- Wayland 桌面（labwc/26.04 GNOME）经 WebRTC 提供 H.264 视频与 Opus 声音
- 宿主机输入法透传输入中日韩文字，桌面无需自带输入法
- 支持 Caddy/nginx/Cloudflare Tunnel 反向代理与子路径部署

## 适用场景

- 在浏览器里远程使用完整的 Ubuntu/Debian 桌面
- 让 AI agent 通过 MCP 操作桌面完成截图、打开终端、浏览网页等任务
- 用自然语言让 Claude 检查本地 Web 应用页面是否显示异常

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: DeskDuet is a Docker image with an Ubuntu or Debian desktop that a person uses in the browser while an AI agent driv
> L58: - **Agent API and MCP** for AI agents: screenshots, mouse, keyboard and the window list; see Agent API and MCP.
> L169: With `AGENT_API=true` the container is a desktop for AI agents: they can take screenshots, click, type and list wi


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a05d211212b0` · [字段定义](../../DATASET.md)*
