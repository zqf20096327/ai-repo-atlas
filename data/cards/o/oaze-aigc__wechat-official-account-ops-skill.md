# oaze-aigc/wechat-official-account-ops-skill

⭐ 74 · MIT · 推送 2026-12-24 · [GitHub](https://github.com/oaze-aigc/wechat-official-account-ops-skill) · 个人维护 · 中文 README

**让自媒体运营者把公众号全链路交给 agent 托管的 skill**

运行在 Muse 环境下的微信公众号运营 skill：扫码接管账号登录态后，按每日流程执行热点选题、800–1500 字原创解读写稿、授权真实照片配图（逐张核许可证并标注来源）、报纸感排版、存草稿与定时群发；发表前的管理员扫码确认由用户完成。需要 Muse 环境才能跑自动托管，无 Muse 时仅可作流程文档参考。通过 git clone 安装到 custom-skills 目录，在 Muse 中说出触发词即可启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫码接管账号登录态，先只读核查账号档案
- 选题→写稿→配图→排版→草稿→定时发布全链路流程
- 只用授权真实照片（Unsplash/Pexels/Pixabay/Openverse/Wikimedia）并逐张核许可证
- 保留平台 AI 声明，发表前需管理员扫码确认

## 适用场景

- 个人订阅号托管日更，早晚定时群发
- 地市级自媒体做本地热点选题加全国热点补齐
- 企业服务号按月排期备稿、人工终审后群发
- 与其他 agent skill 组合成 content-automation 流水线

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15: 这是一个运行在 Muse 环境下的 wechat-official-account skill：账号托管由 Muse 完成，skill 把公众号自动化全链路写成可复用流程。面向想把公众号交给 agent 托管、但不想搬运洗稿的自媒
> L54: Muse 会自动托管账号并按全链路流程走：扫码登录接管 → 核查账号 → 定栏目定位 → 每日热点选题 → 原创写稿 → 授权真实照片配图 → 排版 → 存草稿或定时群发 → 发后回报标题与状态。账号名、栏目名、城市、发布时间都可

## 星数曲线

```mermaid
xychart-beta
    title "oaze-aigc/wechat-official-account-ops-skill 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 80
    line [9, 10, 16, 42, 64, 74]
```

2026-12-18 9 → 2026-12-25 74（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `279ce7c4e17e` · [字段定义](../../DATASET.md)*
