# lsqingfeng/qingdb

⭐ 3 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/lsqingfeng/qingdb) · 个人维护 · 中文 README

**轻量级桌面数据库客户端：连接多数据源查询 SQL，内置 AI 对话联动**

基于 Wails v2 + Go 纯驱动 + Vue 3 构建的原生桌面数据库客户端，支持达梦 DM8、MySQL、TiDB、PostgreSQL、SQLite、Redis 六类数据源，内置 SSH 隧道转发与 Navicat .ncx 连接配置导入。打包体积约 36 MB，冷启动即可使用。AI 部分：兼容 DeepSeek、通义千问、本地 Ollama 及任意 OpenAI Compatible 接口的对话面板，带 7 个跨连接只读工具，写操作须用户在工作区二次确认。连接凭据以 AES-256-GCM 加密落盘，声明零遥测。从源码构建需 Go、Node.js 与 Wails CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 CGO 纯 Go 驱动连接达梦 DM8/MySQL/TiDB/PostgreSQL/SQLite/Redis
- AI 对话与主工作区联动，内置 7 个只读操作工具
- Navicat .ncx 连接配置一键导入，含 SSH 隧道与加密密码
- AES-256-GCM 本地加密落盘，声明零遥测

## 适用场景

- 日常联调国产数据库与开源库时快速查表、跑 SQL、改记录
- 从 Navicat 迁移连接配置到轻量客户端
- 通过 AI 对话查看表结构与只读查询结果
- 经 SSH 隧道访问内网数据库与 Redis

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: 轻量级原生桌面数据库客户端，基于 Wails v2 + Go 零 CGO 驱动 + Vue 3 / TypeScript / CodeMirror 6 构建。
> L32: - **AI 对话与主工作区真联动**

## 星数曲线

```mermaid
xychart-beta
    title "lsqingfeng/qingdb 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c2c35f850871` · [字段定义](../../DATASET.md)*
