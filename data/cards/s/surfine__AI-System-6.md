# surfine/AI-System-6

⭐ 12 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/surfine/AI-System-6) · [官网](https://system6.aaronlau.me) · 个人维护 · 中文 README

**本地优先的 AI 写作桌面：保留从问题到成稿的完整路线**

以 Macintosh System 6 界面为设计约束的浏览器写作桌面：写作路线为问题清单→大纲→分节草稿→稿件→审阅台→项目光盘，AI 建议仅作为候选，须作者接受才进入稿件，每次模型运行留下带路由与引用范围的回执。支持 LM Studio、Ollama、DeepSeek 或自定义端点，无模型时非 AI 工具仍可用；服务器无状态，项目数据存于浏览器 IndexedDB 可导出。Node 24+ 运行，macOS 另有签名 beta 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 建议仅作候选，作者接受才进稿件，Review Desk 检查 AI 代言人漂移
- 每次模型运行留下回执（路由、重试、引用范围），不存凭据与思维链
- 自带构建门禁：软盘预算校验、中英文档一致性校验、evals 校验
- 十二种外观主题，内置 DOOM、OpenTTD、Bonsai City 等窗口应用

## 适用场景

- 从原始问题出发在本地完成一篇带引用的稿件
- 本地连接 LM Studio/Ollama 写作而不依赖云服务
- 需要可导出、无状态服务器的写作项目管理

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: **A local-first writing desk where the AI never becomes your voice.**
> L68: Your raw questions stay yours. The route from question to outline to section drafts to manuscript keeps every sourc
> L87: Question Sheet → Outline → Section Drafts → Manuscript → Review Desk → Project CD

## 星数曲线

```mermaid
xychart-beta
    title "surfine/AI-System-6 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-03 10 → 2026-12-11 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `69fd9406ff0a` · [字段定义](../../DATASET.md)*
