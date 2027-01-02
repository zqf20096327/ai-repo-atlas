# fcwu/deskduet

⭐ 4,221 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/fcwu/deskduet) · 个人维护 · 中文 README

**浏览器中的 Ubuntu/Debian 桌面容器，供人与 AI 代理共用**

将 Ubuntu/Debian 桌面装入 Docker 容器，通过浏览器访问：支持 VNC 画面与 WebRTC 视频音频流（Wayland 风格），提供 CJK 输入、剪贴板同步、文件拖拽与 HTTPS 反向代理部署。面向 AI 代理的部分：通过 MCP 或 HTTP API 暴露截图、鼠标、键盘、窗口与浏览器控制，支持 MODE=agent、输入审批、动作日志与屏幕录制等机制。容器入口为 Rust 程序 vncd；图像发布到 ghcr.io，含 amd64/arm64 多标签，提供 xfce4/gnome/labwc 三种桌面形态。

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

- 通过 MCP 或 HTTP API 提供截图、鼠标、键盘、窗口与 DevTools 浏览器控制
- WebRTC 传输 H.264 视频与 Opus 音频，无需宿主声卡设备
- MODE=agent 模式含输入审批（APPROVAL_REQUIRED）、旧屏输入拒绝与动作日志
- 三种桌面形态（xfce4/gnome/labwc），镜像覆盖 amd64 与 arm64

## 适用场景

- 在浏览器中随时查看并接管 AI 代理正在操作的桌面
- 为 computer-use 代理提供带审批与录制的隔离运行环境
- 远程访问带声音的 Linux 桌面而无需在宿主机装桌面环境

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: DeskDuet puts an Ubuntu or Debian desktop in a Docker container and opens it in your browser. Look in whenever you l
> L11: Your AI agent works on the same desktop at the same time, through MCP or an HTTP API: screenshots, mouse, keyboard,

## 星数曲线

```mermaid
xychart-beta
    title "fcwu/deskduet 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25", "2027-01-02"]
    y-axis "stars" 4216 --> 4223
    line [4217, 4218, 4217, 4219, 4220, 4221, 4222, 4221, 4221]
```

2026-12-12 4,217 → 2027-01-02 4,221（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `98208ac555c8` · [字段定义](../../DATASET.md)*
