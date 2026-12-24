# cnkang/nginx-markdown-for-agents

⭐ 25 · Python · BSD-2-Clause · 推送 2026-12-21 · [GitHub](https://github.com/cnkang/nginx-markdown-for-agents) · 个人维护 · 中文 README

**为站点管理员按需向 AI agent 提供 Markdown 版网页的 NGINX 模块**

一个 NGINX 动态过滤模块：在边缘按 HTTP 内容协商返回 HTML 页面的 Markdown 表示——客户端发送 `Accept: text/markdown` 即收到 Markdown，浏览器仍收到原始 HTML；也可通过 User-Agent map 对特定 AI 爬虫强制返回 Markdown。转换由内嵌的 Rust 转换器经 FFI 完成，支持 gzip/deflate/Brotli 压缩响应、有界流式转换、ETag 缓存协商、错误策略与 Prometheus 指标。面向已运行 NGINX 的站点运维者，无需改写应用或另建抓取服务。当前版本线 v0.9.5，发布 1.0.0-rc.3 预发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 `Accept: text/markdown` 内容协商按需返回 Markdown，同一 URL 保持 HTML 兼容
- Rust 转换器经 FFI 集成，支持 gzip/deflate/Brotli 压缩响应处理
- 可通过 NGINX map 按 User-Agent 对指定爬虫（如 ClaudeBot）强制返回 Markdown
- 提供有界流式/全缓冲两种转换引擎、错误策略与 Prometheus 指标

## 适用场景

- 让 AI 爬虫直接读取页面的 Markdown 表示，减少浏览器噪音
- 为现有站点增加面向 agent 的内容格式而不改动应用代码
- 运维需控制转换内存/时间上限并监控指标的生产站点

## 场景标签

 · 领域:Web 服务器/运维工具

## 证据(README 行号)

> L33: NGINX Markdown for Agents adds a machine-friendly Markdown representation to
> L34: HTML pages that you already serve. Clients that send `Accept: text/markdown`
> L87: Add this directive inside an existing HTML location. Keep its `root` or `proxy_pass`.

## 星数曲线

```mermaid
xychart-beta
    title "cnkang/nginx-markdown-for-agents 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-25 25 → 2026-12-24 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `44c1de1b2349` · [字段定义](../../DATASET.md)*
