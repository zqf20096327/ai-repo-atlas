# CennoxX/spotify-ai-blocker

⭐ 169 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/CennoxX/spotify-ai-blocker) · 个人维护

**在 Spotify 网页版自动屏蔽 AI 生成音乐的浏览器脚本**

一个 Tampermonkey/Violentmonkey 用户脚本，运行于 Spotify Web Player：每日从 GitHub 拉取社区维护的 AI 音乐艺术家 CSV 清单，通过挂钩页面内部 fetch 请求捕获访问令牌、从 localStorage 读取用户名，再调用 Spotify 私有 API 逐个屏蔽艺术家，并用 localStorage 记录已屏蔽对象与运行日期避免重复请求。屏蔽对账号全局生效。README 明确提示 Spotify 无官方屏蔽 API，脚本模拟网页请求可能违反其服务条款，使用风险自负。另提供无需安装脚本的在线清单检索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日更新，自动拉取社区维护的 AI 艺术家 CSV 清单
- 挂钩 Spotify 内部 fetch 请求捕获访问令牌并调用私有 API 屏蔽
- Shift + 右键可匿名上报正在播放/打开的 AI 艺术家
- 聚合 loved.music、Zoundhub、Spotify AI Blocklist 等数据源

## 适用场景

- 在 Spotify 网页播放时自动屏蔽清单内的 AI 艺术家
- 安装前先在线检索某艺术家是否在 AI 音乐清单中
- 向社区清单提交新发现的 AI 生成音乐艺术家

## 场景标签

 · 领域:浏览器工具/内容过滤

## 证据(README 行号)

> L6: **Block AI-generated music on Spotify**
> L39: 1. **List Fetching:** Daily loads a crowd-sourced CSV list of artists generating AI music from GitHub.
> L42: 4. **Blocking:** Sends POST requests with access token and username to Spotify’s private API to block each artist.

## 星数曲线

```mermaid
xychart-beta
    title "CennoxX/spotify-ai-blocker 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 154 --> 170
    line [155, 157, 158, 159, 160, 162, 164, 166, 167, 168, 169, 169]
```

2026-11-26 155 → 2026-12-25 169（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5ff867649b09` · [字段定义](../../DATASET.md)*
