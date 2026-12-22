# HengXin666/HX-CF-Drive

⭐ 5 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/HengXin666/HX-CF-Drive) · [官网](https://hengxin666.github.io/HX-CF-Drive/) · 个人维护 · 中文 README

**自托管者：在 Cloudflare 免费额度上用 Telegram 频道搭建网盘**

一个完全运行在 Cloudflare 免费额度上的 Serverless 网盘网关：Workers + D1 存目录树与元数据，文件按 19 MiB 分片存入 Telegram 私有频道（Bot 池 × 频道池打散），不使用 R2、Durable Object 和 VPS。提供 Web 前端（React + TypeScript）、REST API、WebDAV、签名永久直链、分享链接、图床接口（PicGo/ShareX）、远程 MCP 服务器与 Agent Skill。README 明确提示文件存于 Telegram，存储账号或频道失效会导致文件丢失，仅建议作为备份副本而非唯一副本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件按 19 MiB 分片经 Bot 池写入多个 Telegram 私有频道，额度占用低
- 对外提供 REST API、WebDAV、签名直链、MCP 服务器与 Agent Skill 多种接入方式
- 支持 sha256 秒传、分片断点续传、Range 并行下载
- 内置回收站、定时维护与令牌按目录/权限隔离

## 适用场景

- 把 Cloudflare 免费额度当网盘，做图床和公开分享素材
- 给 rclone / RaiDrive / Infuse 挂一个 WebDAV 网盘
- 让 AI Agent 通过 MCP 或 SKILL.md 直接读写我的文件
- 为大文件做第二、第三份备份副本

## 场景标签

 · 领域:云存储/自托管服务

## 证据(README 行号)

> L5:  全部跑在 Cloudflare 上的网盘网关, 把 Telegram 私有频道当作块存储。
> L7:  目录树放在 D1, 文件切成 19 MiB 分片存进 Telegram, 不使用 R2 和 Durable Object。 对外提供 REST API, WebDAV, 签名直链, 分享链接, 以及给 AI Agent 用的 Sk
> L133: |MCP|`/api/v1/mcp`, 远程 HTTP MCP 服务器, 工具 list / stat / search / upload / link / share, 鉴权同 REST (配置示例)|
> L136: |Agent Skill|`skills/hx-cf-drive/SKILL.md`, 部署后也发布在 `/skill.md`|

## 星数曲线

```mermaid
xychart-beta
    title "HengXin666/HX-CF-Drive 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-22"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-14 3 → 2026-12-22 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `6c8edcb68a9f` · [字段定义](../../DATASET.md)*
