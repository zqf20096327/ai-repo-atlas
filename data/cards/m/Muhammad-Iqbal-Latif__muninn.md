# Muhammad-Iqbal-Latif/muninn

⭐ 40 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Muhammad-Iqbal-Latif/muninn) · 个人维护

**面向网络安全求职者的 24/7 AI 职位 scout，推送 Discord 提醒**

以 Python 编写的自动化职位搜寻管道，每 15 分钟抓取 30+ 个 ATS 与远程职位板（Greenhouse、Ashby、Lever 等），经两阶段过滤：Stage-1 做地域与工作模式预筛（巴基斯坦境内 onsite/hybrid/remote，境外仅 100% remote），Stage-2 用 LLM 对最长 14,000 字符的完整职位描述做结构化匹配，带 Pydantic 校验与回退模型。SQLite 去重并按优先级排队，以 15 分钟节奏滴灌推送 Discord 卡片，附直接申请链接与简短求职附言。可部署在 GitHub Actions、本地 systemd 或 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段检索+重排：地理/工作模式守卫 + LLM 全文审查（Pydantic 严格校验）
- SQLite 持久内存按 URL 与 (company, title) 哈希去重，优先级滴灌队列
- 支持 Gemini/Groq/OpenRouter/本地 Ollama，一个环境变量切换
- GitHub Actions 免费运行 24/7，缓存持久化 SQLite

## 适用场景

- 自动盯梢远程网络安全岗位并用 Discord 推送
- 过滤掉异地 onsite/hybrid 与需安全审查的职位噪音
- 为每个匹配岗位生成简短个性化申请附言

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Named after Odin's raven of memory and intelligence — scouting 30+ direct ATS &amp; remote job boards every 15 minu
> L25: 3. **Structured LLM Matching (Zero Paid Subscriptions):** Uses **Gemini (`gemini-3.1-flash-lite`)** with automatic 
> L68: `.github/workflows/hunt.yml` runs automatically at **`*/15 * * * *` (every 15 minutes, 24/7)** with `actions/cache`

## 星数曲线

```mermaid
xychart-beta
    title "Muhammad-Iqbal-Latif/muninn 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 29 --> 41
    line [30, 37, 40, 40]
```

2026-12-30 30 → 2027-01-02 40（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ab84f9f35fd7` · [字段定义](../../DATASET.md)*
