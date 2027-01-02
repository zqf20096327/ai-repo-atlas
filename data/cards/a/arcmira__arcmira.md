# arcmira/arcmira

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/arcmira/arcmira) · [官网](https://arcmira.com) · 组织维护

**为 AI agent 与终端提供 YouTube 语音内容检索、转录与监控**

Arcmira 是面向口语网络内容的搜索引擎，提供 YouTube 精确引文检索（带说话人、频道、日期与时间戳观看链接）、按说话人过滤、实体提及动量对比、赞助/自然推荐区分、负面提及检索、关键词实时监控（邮件/Slack/签名 webhook），以及对任意公开 YouTube 视频的按需转录。以 npm 全局 CLI 分发，零运行时依赖，Apache-2.0 许可；免费档每月 600 credits，付费档按 credits 计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 精确引文检索，返回说话人、频道、日期与时间戳观看链接
- 实体提及动量对比（accelerating/flat/fading/none 标签）
- 任意公开 YouTube 视频的说话人标注转录（免费档 600 credits/mo）
- 本地剪辑 MP4 至 1080p，视频不经 Arcmira 服务器

## 适用场景

- 追踪投资论点关键词、创始人、投资人在 YouTube 播客中的提及趋势
- 监控品牌被自然推荐还是付费广告朗读
- 检索竞品负面口碑作为外联切入点
- 为任意公开 YouTube 视频获取带说话人标签的转录文本

## 场景标签

`金融量化` `语音识别` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9:  Search, transcribe, and monitor YouTube with exact quotes, speaker attribution, momentum, dates, and a link to the 
> L233: Supported agents in `arcmira setup` include Claude Code, Codex, Antigravity, Gemini CLI, Grok Build (Cursor & CLI)

## 星数曲线

```mermaid
xychart-beta
    title "arcmira/arcmira 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-16", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `48897c290d12` · [字段定义](../../DATASET.md)*
