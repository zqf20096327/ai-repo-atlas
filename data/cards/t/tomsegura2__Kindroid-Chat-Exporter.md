# tomsegura2/Kindroid-Chat-Exporter

⭐ 10 · Python · Apache-2.0 · 推送 2026-07-20 · [GitHub](https://github.com/tomsegura2/Kindroid-Chat-Exporter) · 个人维护

**Kindroid 用户导出 AI 角色与群聊记录的 Python 工具**

通过 Kindroid 官方 API 下载用户自己账号下的单 AI 与群聊消息，本地保存为 JSON/JSONL/Markdown/纯文本/PDF。逐页成功后写入检查点，中断后可自动续传；对 429 限流与 5xx 错误按 Retry-After 与指数退避自动重试。API key 仅存内存、不落盘不写入导出文件，无遥测与外部服务器。为只读工具，不能自动发现 AI ID/Group ID，需 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经 Kindroid 官方 API 导出单 AI 与群聊历史
- 断点续传与限流/服务器错误的自动重试
- 五种导出格式：JSON、JSONL、纯文本、Markdown、PDF
- API key 仅存内存，无遥测、无外部服务器

## 适用场景

- 备份我在 Kindroid 里数千小时的对话记录
- 把导出的 JSONL 喂给本地分析工具或数据管道
- 把聊天记录转成 PDF 离线阅读与长期归档

## 场景标签

 · 领域:数据导出/备份工具

## 证据(README 行号)

> L7: A Python utility for exporting chat histories from Kindroid AI characters and group chats using Kindroid's official 
> L9: The exporter downloads your messages directly from Kindroid, saves them locally, supports automatic resume after int
> L23: The exporter uses Kindroid's documented API and accesses only conversations associated with your own account.

## 星数曲线

```mermaid
xychart-beta
    title "tomsegura2/Kindroid-Chat-Exporter 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `88bd7a581500` · [字段定义](../../DATASET.md)*
