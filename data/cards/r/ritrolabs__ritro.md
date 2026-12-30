# ritrolabs/ritro

⭐ 13 · TypeScript · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/ritrolabs/ritro) · [官网](https://ritro.vercel.app) · 个人维护

**个人链接存档工具：AI 自动打标签并定时把存档推回给你**

面向个人用户的链接存档服务：保存即返回、读取页面标题/描述/预览图后由 Gemini 异步添加 3-5 个标签，支持标签/集合筛选与全文搜索；核心回访机制是每日邮件推送最多 5 条存档与随机 Surprise me。技术栈为 Next.js+Supabase Postgres+QStash 队列+Resend 邮件，托管在 Vercel；提供 Chrome 扩展（暂需 Load unpacked）与 bookmarklet。安全机制含链接公网校验、重定向复查、行级安全与签名回调。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保存与 AI 打标签异步解耦，保存即时完成不等待 AI
- Gemini 生成 3-5 个标签，失败任务经 QStash 重试与每日补队
- 每日邮件摘要推送最多 5 条存档，支持 JSON 全量导出
- 链接保存前做公网校验、重定向逐跳复查并拒绝私有 IP

## 适用场景

- 保存稍后想读的链接并自动归类打标
- 每天通过邮件回顾积压存档、找回遗忘内容
- 跨浏览器（扩展/bookmarklet）一键收藏当前页面

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L6: Save in a second, let AI tag it, and Ritro brings it back once you've forgotten it.
> L18: Most bookmarks are saved once and never opened again. Ritro is built around the part other tools leave out: **getti
> L96: Without them, bookmarks still save; they just don't get AI tags.

## 星数曲线

```mermaid
xychart-beta
    title "ritrolabs/ritro 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `aa1e15e0ed84` · [字段定义](../../DATASET.md)*
