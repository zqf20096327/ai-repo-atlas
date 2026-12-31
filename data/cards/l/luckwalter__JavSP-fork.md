# luckwalter/JavSP-fork

⭐ 48 · Python · GPL-3.0 · 推送 2026-11-26 · [GitHub](https://github.com/luckwalter/JavSP-fork) · 个人维护 · 中文 README

**自用 AV 元数据刮削器 fork：Web 界面、多站汇总、本地 LLM 翻译**

Yuukiy/JavSP 的派生分支，原命令行刮削器之上新增 WebUI 与 Windows 桌面 exe。功能：番号识别、19 个站点数据汇总生成 NFO 与封面（Emby/Jellyfin/Kodi 兼容）、多线程抓取、渠道健康监控与熔断、结果审阅页、命名规则构建器、应用内一键升级。翻译引擎含百度/必应/Google/Claude/OpenAI 兼容（可接本地 Ollama），仅翻译标题与简介。交付形态为 Docker/NAS、pip 本地运行、Windows exe；GPL-3.0，仅建议内网使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个刮削源汇总生成 NFO，每站点字段贡献透传
- 渠道健康监控：连续失败 2 次熔断，冷却递增半开恢复
- 标题/简介翻译支持五类引擎，译文可审阅后落盘
- 多形态交付：Docker/NAS、pip、Windows 桌面 exe，应用内一键升级

## 适用场景

- 为 Emby/Jellyfin/Kodi 媒体库批量整理影片元数据与封面
- 在 NAS 上用 Docker 挂载 share 目录刮削整理
- 用本地 Ollama 模型翻译标题与剧情简介

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L11: 本项目基于 Yuukiy/JavSP 派生改造。原项目是一个命令行工具，本 fork 在其成熟的爬虫与元数据能力之上，**新增了 Web 界面与桌面程序**：打开浏览器（或桌面窗口）即可扫描影片目录、刮削元数据、预览信息并整理入库
> L25: - **标题与剧情简介翻译**：支持百度 / 必应 / Google / Claude / OpenAI 兼容（含本地 Ollama）五类引擎，目标语种可选 7 种

## 星数曲线

```mermaid
xychart-beta
    title "luckwalter/JavSP-fork 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 41 --> 50
    line [42, 43, 44, 43, 44, 45, 46, 47, 48, 49, 48]
```

2026-12-02 42 → 2026-12-31 48（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c2d1e4bb52ad` · [字段定义](../../DATASET.md)*
