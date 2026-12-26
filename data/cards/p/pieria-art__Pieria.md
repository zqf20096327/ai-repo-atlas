# pieria-art/Pieria

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/pieria-art/Pieria) · [官网](https://pieria.org) · 个人维护

**自托管的数字画框系统：把电视/显示器/墨水屏变成博物馆展墙**

将自有屏幕改造为美术馆展示墙：内置 2,800+ 公有领域馆藏画作、每幅配展签与缓慢平移缩放动画。支持两种部署路径——刷入 Raspberry Pi 一体镜像，或在任意带 Docker 的机器上运行策展服务器并接入多块屏幕。AI 部分为可选项：接 Gemini/OpenAI/Anthropic/OpenRouter 或本地 Ollama/LM Studio 后可解锁自动策展、元数据生成与多语言翻译；不接 AI 时开箱即用。AGPL v3 许可，无订阅无账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,800+ 公有领域馆藏画作分 28 个收藏包，含预制展签与焦点点
- Raspberry Pi 一体化镜像：手机热点配网，无 SSH 无配置文件，一键更新
- 可选 AI 引擎：元数据生成、翻译、RAG 策展，支持本地 Ollama/LM Studio 或云端 API
- 从 Met、Rijksmuseum、SMK、NASA、Wikimedia Commons 等来源检索下载高清原作

## 适用场景

- 把闲置电视或显示器变成展厅里的艺术画框
- 自托管场景下管理多块屏幕播放不同画集
- 给彩色墨水屏做低功耗常驻艺术展示
- 把自己的照片配上 AI 说明文字放上展墙

## 场景标签

 · 领域:智能家居/数字标牌

## 证据(README 行号)

> L11: Open source, self-hosted, no subscription, no account — and nothing a vendor can switch off.
> L95: ### Connect a Model (optional, in-app — applies to both paths)
> L96: Pieria works immediately without any AI — the starter art ships with full placards, and the

## 星数曲线

```mermaid
xychart-beta
    title "pieria-art/Pieria 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11 --> 18
    line [12, 15, 16, 17, 17]
```

2026-12-21 12 → 2026-12-26 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2f3d0f20ab50` · [字段定义](../../DATASET.md)*
