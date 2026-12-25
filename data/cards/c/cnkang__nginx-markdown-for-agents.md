# cnkang/nginx-markdown-for-agents

⭐ 25 · Python · BSD-2-Clause · 推送 2026-12-24 · [GitHub](https://github.com/cnkang/nginx-markdown-for-agents) · 个人维护 · 中文 README

**自托管 NGINX 模块：按请求向 AI agent 提供 HTML 页面的 Markdown 版本**

以动态模块形式接入现有 NGINX，在边缘完成 HTML→Markdown 转换（Rust 转换器经 FFI 调用）。客户端发送 Accept: text/markdown 时返回 Markdown，浏览器仍获得原 HTML；也可通过 User-Agent map 对特定爬虫强制返回 Markdown，且不改写发往上游的 Accept 头。提供 20 个指令：流式/全缓冲转换、内存与时间限额、错误策略、缓存感知（ETag/条件请求）、Prometheus 指标，并处理 gzip/deflate/Brotli 响应。无需改造应用或另建内容 API。no-transform 响应跳过转换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTTP 内容协商：同一 URL 按客户端返回 HTML 或 Markdown
- 通过 User-Agent map 定向匹配 ClaudeBot 等 AI 爬虫
- 有界流式/全缓冲转换，含内存/时间/解压限额与错误策略
- 缓存感知（ETag、Vary: Accept）与 Prometheus 指标

## 适用场景

- 让 AI agent 直接读取现有 HTML 站点的 Markdown 版本
- 降低 agent 抓取页面时的 token 消耗
- 针对特定 AI 爬虫定向输出 Markdown 而不影响浏览器用户

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L33: NGINX Markdown for Agents adds a machine-friendly Markdown representation to
> L35: receive Markdown. Browsers and other clients keep receiving the original HTML.
> L161: |Content negotiation|Return Markdown on request or for selected bots|

## 星数曲线

```mermaid
xychart-beta
    title "cnkang/nginx-markdown-for-agents 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-26 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `ca2bc00a097c` · [字段定义](../../DATASET.md)*
