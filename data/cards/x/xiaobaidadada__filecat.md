# xiaobaidadada/filecat

⭐ 108 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/xiaobaidadada/filecat) · [官网](https://docs.filecat.xiaobaidadada.fun/#/en/) · 个人维护 · 中文 README

**自部署 Web 文件服务器，集成 AI Agent 与服务器运维功能**

FileCat 是一个自部署的 Web 文件服务器与轻量级服务器管理工具，提供文件浏览上传下载、在线预览与 Office 编辑、WebDAV/SMB/SFTP/S3 挂载与对外服务、内网穿透、Web 终端、RDP 远程桌面、CI/CD 工作流、Git 管理、系统监控与多用户权限体系。其中 AI Agent 需自行配置 API 后接入大语言模型辅助运维与文件处理，并可对接 QQ/企业微信/飞书/钉钉机器人。UI 采用 filebrowser 实现，支持 npm/二进制/Docker/源码安装。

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

- 文件管理与在线预览：图片、视频、Office、Markdown、代码等格式
- 网盘与协议挂载：百度网盘/SFTP/S3/WebDAV/SMB 挂载为本地目录
- AI Agent 辅助运维与文件处理（需自行配置 API）
- 内网穿透、Web 终端、RDP 远程桌面与系统监控

## 适用场景

- 通过浏览器随时随地管理服务器上的文件
- 把内网服务暴露到公网或在多内网间通信
- 搭建文件私有云并对外提供 SMB/WebDAV/SFTP 服务
- 接入机器人后通过 AI 辅助服务器运维

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: FileCat 是一个需要自己部署的 Web 文件服务器，同时也是一款**轻量级服务器管理工具**。部署后，你可以随时随地通过浏览器管理服务器上的文件，并享受丰富的运维功能。
> L34: > **核心理念**：以文件管理为核心，融合 AI Agent、远程桌面、内网穿透、系统监控等能力，让服务器管理变得更简单。
> L55: |AI Agent|集成大语言模型智能辅助运维与文件处理（需自行配置 API），支持接入 QQ / 企业微信 / 飞书 / 钉钉 机器人|

## 星数曲线

```mermaid
xychart-beta
    title "xiaobaidadada/filecat 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 103 --> 109
    line [104, 105, 104, 105, 106, 107, 108, 108]
```

2026-10-27 104 → 2026-11-29 108（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `9051530c0ad8` · [字段定义](../../DATASET.md)*
