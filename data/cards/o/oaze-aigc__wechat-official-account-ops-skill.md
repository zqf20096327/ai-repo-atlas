# oaze-aigc/wechat-official-account-ops-skill

⭐ 42 · MIT · 推送 2026-12-22 · [GitHub](https://github.com/oaze-aigc/wechat-official-account-ops-skill) · 组织维护 · 中文 README

**自媒体运营者的微信公众号全链路自动托管 skill**

运行在 Muse 环境下的 wechat-official-account skill：触发词「帮我托管微信公众号」后，Muse 接管账号登录态，skill 负责热点选题、800–1500 字原创写稿、授权真实照片配图、报纸感排版、定时群发的全链路流程，发表前需管理员扫码确认（微信安全机制）。安装方式为 git clone 后复制到 custom-skills 目录。无 Muse 环境时只能作流程文档参考，无法执行自动托管。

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

- 选题→写稿→配图→排版→定时群发全链路流程
- 仅使用 Unsplash/Pexels/Pixabay/Openverse/Wikimedia 授权照片并逐张核许可证
- 保留平台 AI 声明与图片来源标注
- 发表前管理员扫码确认，掉线时停下等待扫码

## 适用场景

- 个人订阅号交给 agent 托管，早晚各三篇定时群发
- 地市级自媒体做本地热点优先的内容运营
- 服务号按月节奏备稿存草稿、人工终审后群发

## 场景标签

`AI 写作` `工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: 这是一个运行在 Muse 环境下的 wechat-official-account skill：账号托管由 Muse 完成，skill 把公众号自动化全链路写成可复用流程。面向想把公众号交给 agent 托管、但不想搬运洗稿的自媒体
> L25: **运行环境**：需要在 Muse 环境下使用——账号登录态接管和定时群发由 Muse 完成，skill 负责选题 → 写稿 → 配图 → 排版 → 定时群发的全链路。没有 Muse 环境时，skill 只能当流程文档参考，跑不了

## 星数曲线

```mermaid
xychart-beta
    title "oaze-aigc/wechat-official-account-ops-skill 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6 --> 45
    line [9, 10, 16, 42]
```

2026-12-18 9 → 2026-12-23 42（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fe63e46f4f08` · [字段定义](../../DATASET.md)*
