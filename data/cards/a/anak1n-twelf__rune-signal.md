# anak1n-twelf/rune-signal

⭐ 16 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/anak1n-twelf/rune-signal) · 个人维护

**OpenCode Rune 插件：在首页与新会话页展示用量、节奏与点阵动效**

Signal 是 OpenCode Rune 宿主应用的插件，在 Home 会话列表上方与新会话输入框下方两个槽位渲染信息块：当日 token、会话数、花费、连续天数、14 天活动条、22 种可选组件与 3 种主题，外加每帧重绘的点阵背景动效。数据全部来自应用已有的会话与模型记录及本地 OpenCode 服务器，不存储新数据、不联网。以文件夹拷贝方式安装，要求 Windows 或 Linux、Rune 1.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- home.main 与 new-session.composer.after 两个屏幕槽位，不新增标签页
- 22 种组件、6 个槽位、3 种主题（Ink/Aurora/Lava lamp）
- 16 种点阵背景动效，会话思考时加速、系统要求减少动效时冻结
- 仅使用官方 API，无网络请求，配置存于 Rune 插件商店

## 适用场景

- 在 Rune 首页一屏查看当日 token 消耗、会话数与花费
- 通过 14 天活动条观察自己的使用节奏与活跃时段
- 为新会话页添加跟随会话状态的装饰性背景动效

## 场景标签

 · 领域:开发者工具/插件

## 证据(README 行号)

> L16: Signal is a quiet layer over the two screens you open most. It reads the sessions and models the app already
> L21: - **Two slots.** `home.main` and `new-session.composer.after`; the rest of the shell is untouched.
> L24: - **Official APIs only.** Sessions, Models, Server (local only), `Images.CreateSurface` and the plugin Store (contr

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-signal 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 17
    line [8, 9, 10, 12, 11, 13, 14, 16, 16]
```

2026-12-06 8 → 2026-12-26 16（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4dddb283e54f` · [字段定义](../../DATASET.md)*
