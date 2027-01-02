# Limatura/tessera

⭐ 102 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Limatura/tessera) · [官网](https://tessera-docs-three.vercel.app) · 个人维护 · 中文 README

**自托管文件与笔记分享服务，到期自动删除**

Tessera 是一个自托管的文件/文件夹/代码片段/链接分享服务：上传后获得短码和 URL，到期或达到下载次数上限后自动删除。以单个二进制运行，内置 Web 界面，支持 SQLite/PostgreSQL/MySQL 与本地磁盘/S3/Azure/GCS/WebDAV 多种存储后端。面向个人设备间传输、面向陌生人的公共实例、或通过 OpenID Connect 接入的团队组织三类场景。提供管理面板、CLI 客户端（tess）与 OpenAPI 接口，支持客户端加密与密码保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 过期与下载次数上限，一次性分享的并发检索由数据库条件更新保证
- 本地磁盘/S3/Azure Blob/GCS/WebDAV 存储后端可混合使用，管理面板动态增删
- CLI 客户端 tess 支持 --encrypt 客户端加密，密钥（URL # 后部分）服务器不可见
- OpenAPI 契约由服务端代码生成并在 CI 中 fuzz 测试

## 适用场景

- 在家庭服务器/NAS 上于自己的设备间传文件
- 搭建对陌生人开放的公共分享实例并限制容量与时效
- 团队通过 OIDC 登录、按角色和配额管理上传

## 场景标签

 · 领域:文件分享/自托管服务

## 证据(README 行号)

> L3:  Self-hosted file and note sharing that cleans up after itself.
> L17: Upload a file, a folder, a snippet of code or a link, and get back a short code and a URL. Whoever has them can ope

## 星数曲线

```mermaid
xychart-beta
    title "Limatura/tessera 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 86 --> 99
    line [87, 88, 89, 90, 91, 92, 95, 96, 97, 98, 98]
```

2026-12-04 87 → 2027-01-02 98（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1709053fb8aa` · [字段定义](../../DATASET.md)*
