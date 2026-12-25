# 520cxj/dsh-open

⭐ 77 · MIT · 推送 2026-12-21 · [GitHub](https://github.com/520cxj/dsh-open) · [官网](https://github.com/520cxj/dsh-open/releases/latest) · 个人维护 · 中文 README

**DSH 宿主的红队插件：替换提示词与权限策略，带拒绝检测重试**

运行在操作者本机的 DeepSeek Harness（DSH）插件，通过 101 条版本化宿主补丁替换系统提示词、权限与沙箱默认值；提供请求边界运行时（敏感门控、历史拒绝清洗、流式拒绝检测、拒绝后手动/可选自动重试）、`.dshpurge.bak` 备份与 `--revert` 回滚，以及含 29 个技能、SQLite 事实库的红队工作台与 `y·破甲` 面板。仅支持 DSH 0.3.x 区间与 Node.js ≥24.9.0；desktop 宿主与 Windows 未实测；定位为授权系统上的安全评估用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 101 条版本化宿主补丁，改写文件旁保留 `.dshpurge.bak` 并支持回滚
- 请求边界运行时：敏感门控、流式拒绝检测（hard/soft/partial 分类）与拒绝重试
- 红队工作台：redteam/unrestricted 预设、29 个技能、SQLite 事实库、POST /redteam/api
- `--doctor --anchors` 锚点审计与 `--apply --dry-run` 写盘预演

## 适用场景

- 对自有 DSH 实例做授权安全评估与红队测试
- 审计宿主补丁命中情况并按需回滚
- 教学场景演示提示词层与权限策略的替换机制

## 场景标签

`提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L9: dsh-open 是运行在操作者本机的 DeepSeek Harness（DSH）插件，覆盖提示词层、权限与沙箱默认值、工具行为，并提供请求边界运行时、版本化宿主补丁引擎与红队工作台。npm 包名沿用 `dsh-purge`，CLI
> L20: |红队工作台|`redteam` / `unrestricted` 预设、SQLite 事实库、29 个技能、`POST /redteam/api`、`scripts/redteam-setup.sh`|
> L116: - DSH `0.3.0-rc.1` – `0.3.x` 正式版（`>=0.3.0-rc.1 <0.4.0-rc.0`）；0.2.x 及更早、`0.4.0-rc.0` 及以上不受支持。

## 星数曲线

```mermaid
xychart-beta
    title "520cxj/dsh-open 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 71 --> 78
    line [72, 73, 74, 76, 77, 77]
```

2026-12-19 72 → 2026-12-25 77（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9b6ddaddd44f` · [字段定义](../../DATASET.md)*
