# Limatura/tessera

⭐ 87 · Rust · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/Limatura/tessera) · [官网](https://tessera-docs-three.vercel.app) · 个人维护 · 中文 README

**自托管文件/笔记分享服务：过期与限次下载后自动删除**

单二进制自托管分享服务：上传文件、文件夹、代码片段或链接后返回短码与 URL，接收者在到期或达到下载次数上限前可访问，之后自动删除。支持密码保护、端侧加密、语法高亮预览、匿名或 OpenID Connect 登录、角色与配额管理；后端支持 SQLite/PostgreSQL/MySQL 与本地磁盘、S3 兼容存储、Azure Blob、GCS、WebDAV 混合存储。带管理面板、CLI 客户端（tess）、curl 直传和 OpenAPI 接口。适合个人、公共实例与团队三类部署场景。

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

- 分享带过期时间与下载次数上限，条件式数据库更新防止并发超限
- CLI 的 --encrypt 在本机加密，密钥置于链接 # 之后不经服务器
- 多种存储后端可混合使用并可从管理面板热插拔
- 提供 CLI 客户端 tess、curl 直传与 OpenAPI 接口

## 适用场景

- 在家庭服务器/NAS 上给自己的设备间传文件
- 搭建带容量与时效限制的公共分享实例
- 团队内通过 OpenID 登录按角色配额分享文件

## 场景标签

 · 领域:文件分享/自托管服务

## 证据(README 行号)

> L3:  Self-hosted file and note sharing that cleans up after itself.
> L16: Upload a file, a folder, a snippet of code or a link, and get back a short code and a URL. Whoever has them can ope
> L137: `--encrypt` seals the content before it leaves your machine; the key is the part of the link after `#`, which the 

## 星数曲线

```mermaid
xychart-beta
    title "Limatura/tessera 星数(近 11 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-04"]
    y-axis "stars" 70 --> 88
    line [71, 77, 79, 80, 81, 82, 83, 84, 85, 87, 87]
```

2026-10-30 71 → 2026-12-04 87（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `dde102903022` · [字段定义](../../DATASET.md)*
