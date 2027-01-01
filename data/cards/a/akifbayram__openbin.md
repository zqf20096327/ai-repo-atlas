# akifbayram/openbin

⭐ 10 · TypeScript · AGPL-3.0 · 推送 2026-11-19 · [GitHub](https://github.com/akifbayram/openbin) · [官网](https://openbin.app) · 个人维护

**自托管家庭储物箱清单工具：QR 标签管理物品，可选接入 AI**

用二维码标签管理实体收纳箱的自托管库存系统：打印并粘贴 QR 标签，扫码即可查看箱内物品；支持多用户协作、照片上传、JSON/CSV/ZIP 全量导出与自动数据库备份。AI 部分包括拍照自动填写物品清单、自然语言命令与批量重组建议，用户自带 API key 或配置服务器级 fallback，并内置 MCP server 供 AI 助手直接访问库存。单 Node.js 进程 + SQLite 存储，Docker 一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍照让 AI 自动填写箱内物品，支持自然语言命令
- QR 标签打印与扫码查看内容，多用户协作
- 内置 MCP server，AI 助手可直接读写库存
- 自带 MCP server（Model Context Protocol）接入 AI 助手

## 适用场景

- 整理家里各种储物箱，扫码知道箱里有什么
- 多人共同维护仓库/车库/工作室的物品清单
- 通过 MCP 让 Claude 等 AI 助手查询和管理库存

## 场景标签

 · 领域:家庭管理/库存工具

## 证据(README 行号)

> L9:  Inventory with intelligence. Organize physical storage bins with QR codes, photo recognition, and multi-user collab
> L15: - **AI assisted autofill** — Capture photos, and the assistant autofills the items in each bin. Bring your own AI.
> L67: |**AI (server-wide fallback)**|||

## 星数曲线

```mermaid
xychart-beta
    title "akifbayram/openbin 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e02fd03096ec` · [字段定义](../../DATASET.md)*
