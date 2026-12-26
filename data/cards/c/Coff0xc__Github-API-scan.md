# Coff0xc/Github-API-scan

⭐ 95 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Coff0xc/Github-API-scan) · 个人维护 · 中文 README

**扫描 GitHub/本地 git 仓库中泄露的 AI API 密钥并验证有效性**

以 Python 脚本（main_v2.2.py）运行的密钥泄露扫描工具：针对指定组织、仓库或本地 git 目录，从文件与历史提交中提取密钥形态，按熵值与路径过滤示例串，绑定最近的 base_url（含中转地址），向该地址发起验证并区分 valid/invalid/quota_exceeded 等状态。结果写入本地 SQLite，含 SSRF 防护、Fernet 数据库加密、密钥掩码预览与 SHA-256 指纹；配套 Flask 仪表盘、findings.json 导出、处置状态管理（open/notified/rotated/false_positive）及 Discord/Slack 通知。远程扫描需显式传入 --target-org/--target-repo 与 --authorized 授权参数，仅限单个组织/仓库范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提取 (key, base_url) 配对并向中转地址验证密钥有效性
- 本地 git 历史扫描：读取唯一 blob，删除文件仍可被检出
- 密钥掩码预览与 SHA-256 指纹，完整密钥仅存本地加密数据库
- Web 仪表盘支持处置标记、统计图表与 token 保护的导出接口

## 适用场景

- 审计自己组织仓库中是否意外提交了 AI API 密钥
- 密钥轮换后跟踪每条泄露记录的处置状态
- 扫描本地仓库的完整 git 历史查找旧提交中的泄露
- 漏洞赏金场景下向代码所有者报告泄露位置

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6: Each finding is a <code>(key, base_url)</code> pair: the scanner asks that address whether the key still works, then
> L217: Set `AI_FILTER_ENABLED=1` if you want a model to drop rows that look like examples. It is off unless you turn it o
> L225: Open `http://127.0.0.1:5000`. It binds to this machine only, unless you set `DASHBOARD_HOST`. Any other address pu

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/Github-API-scan 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-14", "2026-12-19", "2026-12-23", "2026-12-26"]
    y-axis "stars" 88 --> 96
    line [89, 91, 92, 93, 94, 95, 95]
```

2026-11-27 89 → 2026-12-26 95（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ba217a96a455` · [字段定义](../../DATASET.md)*
