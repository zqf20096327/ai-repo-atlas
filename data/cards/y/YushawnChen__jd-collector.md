# YushawnChen/jd-collector

⭐ 3 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/YushawnChen/jd-collector) · [官网](https://yushawnchen.github.io/jd-collector/) · 个人维护 · 中文 README

**求职者一键收集职位描述到本地文件，供 AI 分析**

以书签按钮（bookmarklet）加本地页面的形式运行：在 LinkedIn、Indeed、飞书招聘等职位页点一下 Grab JD 即保存完整职位内容（标题、公司、地点、薪资、截止日期、全文），支持星级、备注、语言过滤与去重提示，导出 JSON 或 CSV。无服务器、无账号、页面锁定不联网，数据留在本机；桌面 Chrome/Edge/Brave/Arc/Safari 可用，也可下载 docs/index.html 离线使用。自身不做分析，分析交给用户自己的 AI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键抓取职位全文并整理为单一文件（JSON/CSV）
- 支持 LinkedIn、Indeed、飞书招聘、Moka 等多站点，中文英文可用
- 本地优先：无服务器、无账号、页面锁死不可联网
- 星标、备注、搜索与重复保存提示

## 适用场景

- 批量收集 30 个职位后交给 AI 归纳共性技能要求
- 求职期间集中管理并星标筛选感兴趣的岗位
- 把职位描述导出成文件附加到 ChatGPT/Claude 对话中对照简历分析

## 场景标签

`网页抓取` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L13: Click Grab JD on a job post, go back, press Cmd+V: the job is saved in your list
> L26: JD Collector doesn't analyze anything. It makes sure the AI gets every job you liked, complete and tidy.
> L73: Yes. Your jobs stay on your computer: no server, no account, no tracking. The page is locked so it can't connect to

## 星数曲线

```mermaid
xychart-beta
    title "YushawnChen/jd-collector 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `af5537756fad` · [字段定义](../../DATASET.md)*
