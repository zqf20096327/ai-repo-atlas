# waseemnasir2k26/sitebot-in-a-box

⭐ 14 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/waseemnasir2k26/sitebot-in-a-box) · [官网](https://skynetjoe.com) · 个人维护

**面向小型企业销售演示的网站本地爬取问答聊天挂件**

爬取目标网站并构建本地索引，提供仅基于该站内容作答、附来源链接的聊天挂件；无法回答时明确拒绝。答案分五类（full/partial/correction/soft miss/refuse），默认离线哈希嵌入无需 API key，可用 Groq/Gemini/Ollama 润色单句答案。内置爬虫不执行 JavaScript，不支持 PDF/图片/登录页，定位为自托管演示服务器而非高流量托管服务。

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

- 仅从站点页面作答并附来源链接，无法回答时明确拒绝
- 五种答案类型判定：完整/部分/数字纠正/软缺失/拒绝
- 默认离线哈希嵌入，无需 API key 与模型下载即可跑演示
- 可选 crawl4ai 爬虫与 Groq/Gemini/Ollama 作为 LLM 后端

## 适用场景

- 在客户自己的内容上做聊天机器人销售演示
- 小站主把站点问答索引保留在自己本地磁盘
- 离线跑内置示例站点验证 RAG 流程

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: sitebot-in-a-box crawls a website and serves a chat widget that answers only from that site's pages, links the sourc
> L24: **What it does not do:** it has no conversation memory, the built-in crawler does not run JavaScript (use `--crawle
> L61: **The keyless mock is a demo.** It picks the best matching sentences from the pages, so its wording is plain. With 

## 星数曲线

```mermaid
xychart-beta
    title "waseemnasir2k26/sitebot-in-a-box 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-21", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `bbae8a0541fd` · [字段定义](../../DATASET.md)*
