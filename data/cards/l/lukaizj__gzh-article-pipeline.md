# lukaizj/gzh-article-pipeline

⭐ 52 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/lukaizj/gzh-article-pipeline) · 个人维护 · 中文 README

**给公众号运营者的选题-写作-配图-发布-复盘 AI 流水线 Skill**

打包为 Skill 的微信公众号内容生产流水线，供 Codex / Antigravity / Claude Code 直接调用，覆盖选题、写稿、封面配图、排版质检、草稿推送与后台复盘全流程。选题联动 aihot 与 last30days 两个第三方 Skill 输出 6～8 个方案；写稿执行双轮去 AI 味复核与 9 项离线质检（validate_article.py）；配图由模型一次合成 21:9 封面与 3:4 贴图，API 限流时接管本机 Chrome Gemini 网页版出图；复盘复用 Chrome 登录态拉取完读率、eCPM 等数据并计算爆发倍率。推草稿箱需配置微信 AppID/密钥/IP 白名单；免密钥复盘与 429 网页接管需 macOS + Chrome。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- aihot × last30days 双引擎三轨选题，按 2h/24h/7d 时间窗输出带转发归因的方案
- validate_article.py 九项离线质检与标题四维打分，支持三档字数模式
- 模型一次合成 21:9 封面与 3:4 4K 贴图，429 限流自动接管本机 Chrome Gemini 出图
- 免 appid/appsecret 的后台复盘，基于账号基线计算爆发倍率识别黑马

## 适用场景

- 为公众号批量产出并推送长图文草稿
- 从全网热搜交叉挑选适合做小绿书贴图的选题
- 写完稿后离线跑质检与标题评分再发布
- 复盘已发文数据并回写经验库校准下期选题

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14:  集“热搜选品、剧情/实景 4K 出图、千字排版、9 项质检、草稿直推与后台复盘”于一体的公众号双轨流水线
> L15:  基于「奇点造物所」近 200 篇长图文与小绿书实操数据打磨，支持 Codex / Antigravity / Claude Code 直接调用。
> L72: |**写一篇**|`用 gzh-article-pipeline 写这篇：<URL>`|验活、写稿、配图、9 项质检并推草稿箱|

## 星数曲线

```mermaid
xychart-beta
    title "lukaizj/gzh-article-pipeline 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 18 --> 55
    line [21, 27, 29, 31, 36, 41, 50, 52, 52]
```

2026-11-26 21 → 2026-12-08 52（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `faddce1c791b` · [字段定义](../../DATASET.md)*
