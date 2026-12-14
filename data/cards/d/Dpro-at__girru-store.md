# Dpro-at/girru-store

⭐ 3 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Dpro-at/girru-store) · [官网](https://girru.dev/apps) · 组织维护

**Girru AI 桌面助手的官方内容商店仓库：应用/MCP/技能目录**

本仓库是 Girru 桌面 AI 助手的商店数据源，Girru 通过读取其中的 index.json（及 setups.json、avatars.json）获取可添加的项目，无需发版即可上新。项目类型覆盖 app、MCP server、skill、specialty 与 setup（一键添加的现成 agent 团队配置）。每项以独立文件夹与 manifest 描述，包内文件数量（≤300）与体积（≤5MB）受限，迁移仅允许建表语句；索引由维护者以 Ed25519 + ML-DSA-65 签名，客户端校验 SHA-256 后写入。贡献流程要求安全审查与 PR 检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- index.json 索引由 Ed25519 + ML-DSA-65 双签名，客户端校验后使用
- 应用包沙箱化：文件类型/数量/体积受限，迁移仅限自身建表，隔离宿主数据
- setup 提供一键添加的 agent 团队配置（1-8 个 agent，含定时任务）
- build-index 脚本生成并校验索引，PR 时自动检查

## 适用场景

- 为 Girru 桌面助手添加应用、MCP server 或技能
- 一键部署成套的 agent 团队（如营销、销售分工）
- 向商店提交自己的应用或 2D/3D 头像供他人安装

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: Everything people can add to Girru: apps, MCP servers, skills, specialties, setups and avatars. The Store inside Gir
> L25: - `kind`: `app`, `mcp`, `skill`, `specialty` or `setup` (it must match the folder it is in).

## 星数曲线

```mermaid
xychart-beta
    title "Dpro-at/girru-store 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `f17a62ea8862` · [字段定义](../../DATASET.md)*
