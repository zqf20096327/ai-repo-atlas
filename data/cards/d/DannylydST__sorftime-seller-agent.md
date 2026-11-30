# DannylydST/sorftime-seller-agent

⭐ 53 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/DannylydST/sorftime-seller-agent) · [官网](https://open-intl.sorftime.com) · 组织维护 · 中文 README

**给跨境电商卖家的 AI 选品与竞品情报 MCP 技能**

Sorftime 出品的 MCP 技能包，向 AI agent 提供 124 个电商数据查询工具，覆盖 Amazon、Walmart、TikTok Shop、Shopee、TEMU、1688、Mercado Libre 8 个端点及 Reddit/Quora 社媒聆听；包含关键词趋势、竞品 SP 广告结构、卖家画像、专利检索（数据来自智慧芽）与 Hidden Profit Index 选品算法。按 MIT 开源，数据查询按 credits 计费，注册后提供免费试用包。安装方式为将技能文件夹放入 AI 工具的 skills 目录并用 install.py 配置 Account-SK，或通过官网 MCP 服务页一键配置原生服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 124 个 MCP 工具，按平台拆分为 8 个端点，单一 Account-SK 共享配额
- 支持从技能包构建 8 个单平台版本（build_packages.py），同一源码修复后全量重建
- 提供端点健康检查、工具矩阵生成与本地 schema 新鲜度守卫脚本
- 双注册站点：中国大陆站（手机/微信、人民币）与国际站（邮箱/Google、PayPal/Stripe）

## 适用场景

- 用自然语言向 AI agent 查询 Amazon 类目实时商品列表与关键词趋势
- 逆向分析竞品的 Sponsored Products 广告关键词与投放结构
- 通过图片或关键词检索亚马逊专利并查看法律状态
- 跨境卖家监测 Reddit/Quora 上的海外社媒需求信号

## 场景标签

 · 领域:跨境电商/市场情报

## 证据(README 行号)

> L9: > **AI-powered product research, competitor analysis, and keyword intelligence for Amazon, Walmart, TikTok Shop, Sho
> L11: > Open source. Free trial. Works with any MCP-compatible AI agent — Claude Code, Codex, Cursor, OpenClaw, and more.

## 星数曲线

```mermaid
xychart-beta
    title "DannylydST/sorftime-seller-agent 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 38 --> 54
    line [40, 41, 42, 43, 39, 44, 45, 47, 48, 49, 50, 51, 52, 53, 53]
```

2026-10-28 40 → 2026-11-30 53（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `57944229f22a` · [字段定义](../../DATASET.md)*
