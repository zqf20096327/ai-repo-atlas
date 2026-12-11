# KrisTHL181/zhihu-toolkit

⭐ 33 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/KrisTHL181/zhihu-toolkit) · 个人维护

**把终端变成知乎全功能客户端的 CLI 工具包**

zhihu-cli 是一个非官方的知乎命令行客户端与开发者工具包：一次认证后可在终端浏览热榜/问答/知乎日报、搜索、将文章/回答/视频等保存为带 YAML frontmatter 的 Markdown、发布与编辑内容、进行点赞评论等社交交互，并批量导出结构化 JSON。面向命令行用户、创作者与需要数据管道的开发者。机制上通过 cURL/扫码导入 Cookie、ZSE v4 签名与 curl_cffi 模拟 Chrome TLS 指纹发起请求；库 API 为只读，发布与交互仅限 CLI。提供多账户配置切换与可选依赖组（nlp/creator/llm/mcp 等）。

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

- 内容保存为 Markdown（增量下载、批量并发、manifest 驱动）
- ZSE v4 请求签名与 curl_cffi TLS 指纹模拟
- 提供受支持的 Python 库 API（只读），含每线程 profile 绑定与速率限制
- 可选 mcp 依赖组提供 zhihu-mcp server 入口

## 适用场景

- 在终端离线批量备份知乎文章与回答为 Markdown
- 批量导出个人创作与活动数据接入自有数据管道
- 用命令行发布和更新知乎回答与文章
- 分析创作者收益数据并生成趋势图表

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L15: **zhihu-cli** turns your terminal into a full-featured Zhihu client. Authenticate once, then browse, search, downlo
> L134: pip install "zhihu-toolkit[mcp]"          # click2mcp (the zhihu-mcp server entry point)
> L131: pip install "zhihu-toolkit[llm]"          # openai (zhihu agora ai, zhihu chat bot)

## 星数曲线

```mermaid
xychart-beta
    title "KrisTHL181/zhihu-toolkit 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-11"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-12 30 → 2026-12-11 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `c9dea2703b12` · [字段定义](../../DATASET.md)*
