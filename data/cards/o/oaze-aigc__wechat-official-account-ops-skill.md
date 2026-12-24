# oaze-aigc/wechat-official-account-ops-skill

⭐ 64 · MIT · 推送 2026-12-23 · [GitHub](https://github.com/oaze-aigc/wechat-official-account-ops-skill) · 组织维护 · 中文 README

**微信公众号全链路自动托管 skill：扫码接管账号到定时群发**

运行于 Muse 环境的 wechat-official-account skill，把公众号运营写成可复用流程：扫码登录接管 mp.weixin.qq.com 后，按选题→原创写稿→授权真实照片配图→报纸感排版→存草稿/定时群发的链路执行，发表前的管理员扫码确认由账号主人完成。skill 本身只负责流程，账号登录态接管与定时群发由 Muse 完成；缺 Muse 环境时只能作流程文档参考。通过 git clone 装入 custom-skills 目录，触发词「帮我托管微信公众号」。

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

- 扫码登录接管账号，先只读核查档案再执行任务
- 每组三篇配比（头条时效/民生暖闻/生活强相关）的原创写稿骨架
- 只使用授权真实照片（Unsplash/Pexels 等）并逐张核许可证标注来源
- 订阅号每日 1 次群发节奏的定时备稿与发布（06:50/18:50 备稿，可调）

## 适用场景

- 个人订阅号交给 agent 托管，早晚定时群发日更
- 地市级自媒体做本地热点优先的内容生产
- 企业服务号按月排期备稿、人工终审后群发
- 与定时任务、热点搜索 skill 串联成 content-automation 流水线

## 场景标签

`AI 写作` `工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: 这是一个运行在 Muse 环境下的 wechat-official-account skill：账号托管由 Muse 完成，skill 把公众号自动化全链路写成可复用流程。面向想把公众号交给 agent 托管、但不想搬运洗稿的自媒体
> L25: **运行环境**：需要在 Muse 环境下使用——账号登录态接管和定时群发由 Muse 完成，skill 负责选题 → 写稿 → 配图 → 排版 → 定时群发的全链路。没有 Muse 环境时，skill 只能当流程文档参考，跑不了

## 星数曲线

```mermaid
xychart-beta
    title "oaze-aigc/wechat-official-account-ops-skill 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4 --> 69
    line [9, 10, 16, 42, 64]
```

2026-12-18 9 → 2026-12-24 64（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ac876cd56f96` · [字段定义](../../DATASET.md)*
