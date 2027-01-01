# CennoxX/spotify-ai-blocker

⭐ 170 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CennoxX/spotify-ai-blocker) · 个人维护

**在 Spotify Web 自动拉黑 AI 生成音乐艺人的用户脚本**

以 Tampermonkey/Violentmonkey 用户脚本形式在浏览器内运行：每日从 GitHub 拉取社区维护的 AI 音乐艺人 CSV 清单，劫持 Spotify 网页版内部 fetch 请求提取访问令牌，调用 Spotify 私有 API 将清单艺人加入屏蔽，并用 localStorage 记录已屏蔽对象与运行日期防止重复请求。屏蔽作用于账户级别，对所有设备生效；仅在 Web Player 中执行屏蔽操作。README 提示该脚本模拟网页播放器请求，可能违反 Spotify 服务条款。提供 GreasyFork 与 GitHub 两种安装入口。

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

- 每日更新社区维护的 AI 音乐艺人 CSV 清单
- 拦截 Spotify 网页版内部 fetch 请求获取访问令牌并调用私有 API 屏蔽
- 支持 Shift+右键匿名提交正在播放/已打开的 AI 艺人
- 聚合多个 CC BY 4.0/GPL-3.0/Unlicense 等来源的黑名单

## 适用场景

- 在 Spotify 上自动屏蔽 AI 生成音乐的艺人
- 不想装脚本时在网页上搜索确认某艺人是否为 AI 生成
- 向社区清单提交新的 AI 音乐艺人

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: Automatically blocks artists known for AI-generated music using a community-maintained list.
> L33: ## How It Works
> L42: 4. **Blocking:** Sends POST requests with access token and username to Spotify’s private API to block each artist.

## 星数曲线

```mermaid
xychart-beta
    title "CennoxX/spotify-ai-blocker 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 158 --> 171
    line [159, 160, 162, 164, 166, 167, 168, 169, 170, 170]
```

2026-12-03 159 → 2027-01-01 170（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fa394d5b511e` · [字段定义](../../DATASET.md)*
