# joeygoesgrey/Linkedln-Automation-Framework

⭐ 28 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/joeygoesgrey/Linkedln-Automation-Framework) · [官网](https://laf-ui.vercel.app/) · 个人维护

**用真实浏览器以拟人方式自动发布与互动 LinkedIn 内容**

Python 编写的 LinkedIn 自动化工具，通过 Selenium 驱动真实 Chromium 浏览器以页面操作（非私有 API）完成发帖、定时发布、图片上传、转发、个人主页互动与内容日历生成。五个命令各司其职：post/engage/pursue/repost/generate-calendar。评论与转发文字可由 OpenAI 按帖子内容和指定语气生成，也可用 --no-ai 关闭。内置去重记录、动作间隔、跳过推广帖等机制，每步写入日志，错误以错误码+修复建议输出。需自备 LinkedIn 账号与 OpenAI key。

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

- 五个子命令：发帖/信息流互动/单人主页运营/转发/内容日历
- AI 生成评论与转发文字，支持语气参数（perspectives）
- engage_state.json 去重，不重复点赞或评论同一帖
- 带 40+ 错误码的故障排查表与日志记录

## 适用场景

- 按 topics.txt 自动排期发布 LinkedIn 帖子
- 让 AI 代替我给信息流帖子写评论并点赞
- 针对特定关键词的人群主页做互动跟进
- 为某个细分领域批量生成内容日历

## 场景标签

`浏览器自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L10: LAF is a Python tool that drives a real Chromium browser and does human-like
> L57: - AI comments: writes comments from the post text with OpenAI.
> L114: 3. Set up AI. Add `OPENAI_API_KEY` to `.env`. You can skip this and pass

## 星数曲线

```mermaid
xychart-beta
    title "joeygoesgrey/Linkedln-Automation-Framework 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-18", "2026-12-19"]
    y-axis "stars" 26 --> 29
    line [28, 27, 28, 28]
```

2026-11-20 28 → 2026-12-19 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6f88395ce0c4` · [字段定义](../../DATASET.md)*
